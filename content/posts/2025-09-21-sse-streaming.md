---
title: "流式输出不是把答案切碎推出去：SSE 为什么要拆成两个请求"
date: 2025-09-21T21:00:00+08:00
aliases: ["/posts/2026-09-27-pseudo-streaming/", "/posts/2025-09-14-pseudo-streaming/", "/posts/2025-09-14-sse-streaming/"]
draft: false
tags: ["SSE", "FastAPI", "LangGraph", "工程"]
categories: ["工程"]
summary: "第一版是整张图跑完、把答案切 4 字一段推出去。前端看着像打字机，首字延迟一点没省。改成真流式要解决的不是切片大小，是三个接线问题：连接怎么拆、队列怎么绑、断开怎么收；以及一个开关——要不要流式，交给用户决定。"
ShowToc: true
TocOpen: false
---

## 先说结论

真流式和假流式的差别不在「切多碎」，在**什么时候开始推**。假流式的起点是整张图跑完，真流式的起点是模型吐出第一个 token。要做到后者，一次请求不够——必须把「发问题」和「收答案」拆成两个连接，中间靠一个 `task_id` 和一个队列把它们绑上。

SSE 本身不复杂：基于普通 HTTP，服务器往浏览器单向推，浏览器原生支持，不用握手也不用额外协议。复杂的是**在一条已经有状态的链路里，找到那个真正能流式产出的点**。

还有一件常被当成「体验优化」的事：**这个能力必须能被关掉。** 流式不是永远更好——弱网、网关缓冲、要整段复制答案、调用方是程序，这些情况下非流式反而更合适。所以入口只有一个，用 `is_stream` 分叉，开关放在用户手上。

## 第一版：跑完再切

最早的做法很短，短到看不出问题：

```python
final_answer = await asyncio.to_thread(_sync_stream)   # 整张图跑完

for i in range(0, len(final_answer), 4):
    piece = final_answer[i:i+4]
    yield f"data: {json.dumps({'type': 'token', 'content': piece})}\n\n"
    await asyncio.sleep(0.02)
```

每 4 个字切一段，每段之间睡 20 毫秒。前端用 `EventSource` 接，效果就是标准打字机。

当时这么做的理由有三条，都成立：LangGraph 的 `app.stream(state)` 吐出来的不是文本增量，是「节点名 → 该节点输出」；`answer_output` 跑完才有一个完整的 `answer`；前端只要打字机效果，切一段推一段最省事。

**但它有一个致命性质：推迟的是最长的路径。** 整图跑完才切第一刀，所以首字延迟 = 检索时间 + 生成时间。假流式在这条路径上一点没省，只是把「等待」搬到了后面。

代价还有两条：

- **跑图期间前端全黑。** 四路召回加融合重排要两三秒，用户面对的是一个空屏，任何反馈都没有。
- **生成中途失败就什么都没有。** 跑了 5 秒，最后一个节点抛异常，前端收不到任何东西。

## 真流式能省的，和省不掉的

这里必须先把边界划清楚，否则「你不是真流式吗，为什么首字还要三秒」这个问题答不上来。

整条链路里，**能从中间持续产出文本的只有 LLM 生成这一步**，它在 `answer_output` 节点里。前面的商品名确认、四路召回、RRF 融合、cross-encoder 重排，都是「算完才有结果」的——没有中间产物可以推。

所以：

| | 假流式 | 真流式 |
|---|---|---|
| 首字延迟 | 整图 + 整段生成 | 整图 + 第一个 token |
| 跑图期间 | 全黑 | 可推进度事件 |
| 生成中断 | 全部丢失 | 已推的部分保留 |

**能省的**：整段生成那几秒。**省不掉的**：检索那两三秒。

而它对「跑图期间黑屏」是**根治**的——这是真流式真正的增量，比首字延迟更重要：可以一边跑图一边推 `progress` 事件，用户能看到「正在检索知识库」「正在重排」。假流式做不到，因为它手里根本还没有连接，也没有队列。

## 拆成两个请求

```
① POST /query {is_stream:true}  → 返回 task_id，不跑图
② GET  /stream/{task_id}        → 建 SSE 长连接
③ 后台跑图：confirm → 四路 → join → rrf → rerank → answer_output
④ answer_output：llm.stream() 每吐一片 → push_sse_event("delta")
⑤ sse_generator：从队列取 → 打包 → yield → 前端逐字渲染
```

第一跳**只是「安排」**：生成 `task_id`，把跑图丢进后台任务（和文件导入那条流程一样的 `BackgroundTasks` 语义），立刻返回。前端拿到 `task_id` 才开始订阅。

`is_stream=false` 时整段跳过 ②~⑤：一次 POST 等完整 JSON，没有队列，也没有 `EventSource`。这个分叉后面单独说。

这一步的好处容易被忽略：**前端在 100 毫秒内就拿到了「任务已受理」的确定性反馈**，而不是对着一个还没响应的 POST 干等。

## 为什么不能在一个请求里 yield

这是最容易被跳过、也最容易踩坑的一步。三个理由，按分量排：

**一、时序根本没变。** 如果 `POST /query` 直接返回 `StreamingResponse`，图就必须在这个生成器里跑。图跑完才轮到生成，那和假流式的时序一模一样，只是切片的代码从函数末尾挪到了生成器里。**拆开的目的不是「更快」，是让推送和跑图解耦。**

**二、图是同步的，会把事件循环堵死。** `app.stream(state)` 是同步生成器，直接在 `async` 生成器里跑，整个 worker 都卡住。必须 `asyncio.to_thread` 扔到线程池。既然已经在另一个线程里跑，它和 HTTP 连接本来就分属两边——那不如彻底分开。

**三、断连要能收。** 生成器每一轮可以检查 `request.is_disconnected()` 然后退出。放在一个请求里，图跑到一半客户端就没了，你连「他走了」这件事都不知道，还得把整段跑完再往一个死连接写。

第 1 条是关键。**很多人以为拆两个请求是为了性能，其实是为了让「跑」和「推」不互相拖住。**

## 队列是绑定点

`task_id` 的作用是给两边找同一个队列：

```python
_task_stream: Dict[str, queue.Queue] = {}     # key: task_id

def push_sse_event(task_id, event, data):     # 生产端
    q = _task_stream.get(task_id)
    if q:
        q.put({"event": event, "data": data})
```

消费端在 `sse_generator` 里，有一个细节值得单说：

```python
msg = await loop.run_in_executor(None, sse_queue.get, True, 1)
```

`queue.Queue.get` 是**同步阻塞**的，直接调用会堵住协程，所以扔进线程池。后面那个 `1` 是超时秒数——它不是为了等数据，而是**给自己一个定期回到循环顶部的机会**，好执行下面那句：

```python
if await request.is_disconnected():
    return
```

没有这个超时，`get()` 会一直挂着，客户端早就断了，你还占着连接和队列。

为什么用 `task_id` 而不是 `session_id` 绑队列：同一个会话里用户可能连问两句，两个任务的 delta 会混进同一个队列，前端拼出来的句子就是两段答案交错。

## 队列里推什么

真流式不是只推答案。三类事件各有各的用处：

| 事件 | 谁推 | 前端拿来做什么 |
|---|---|---|
| `progress` | 各节点 | 显示「正在检索知识库」「正在重排」，填住跑图那几秒 |
| `delta` | `answer_output` 每个 chunk | 打字机 |
| `final` | 生成结束 | 收尾、解锁输入框，带完整 `answer` |

`final` 里那份完整答案是冗余的，但要留着：**前端中途丢帧或渲染出错时，可以用它整体修正**。流式传输在弱网下丢一段是常事，没有这个兜底，用户会看到一句缺字的话。

顺带一提，流式推的同时那边也在累积：`_call_llm_stream` 把每个 chunk 追加到 `full_answer`，最后写回 `state["answer"]`。所以推流和持久化用的是同一份数据，不会出现「推出去的和存下来的不一样」。

## 断开之后怎么收

两样东西要收，漏一样都是慢性病：

```python
try:
    while True:
        ...
finally:
    remove_sse_queue(task_id)      # 队列：不收就是内存泄漏
```

连接本身不用手动关——`StreamingResponse` 关闭时底层那条 SSE 长连接会一起关。生成器 `return` 出来，`StreamingResponse` 就结束了。

异常也分两类：`ConnectionResetError` / `BrokenPipeError` 是客户端走了，直接 `return`；`asyncio.CancelledError` 是服务端取消，要 `raise` 出去，让外层知道它被成功取消了。**这两个不能合在一起处理**，否则取消信号会被吞掉。

## 开关交给用户

聊天页上方有个 checkbox，默认勾着：

```html
<input type="checkbox" id="streamToggle" checked> 流式输出
```

它不改变后端能力，只决定前端走哪条路。用户的选择跟着问题一起发出去：

```js
const isStream = streamToggle.checked;

if (!isStream) {
  const data = await submitQuery(text);   // 等完整 JSON
  finalizeBotAnswer(botEl, data.answer);
  return;
}
const { task_id } = await submitQuery(text);
const es = new EventSource(`/stream/${task_id}`);
```

后端一个入口，按 `is_stream` 分叉，返回类型不同，跑的是同一张图：

```python
if request.is_stream:
    return StreamingResponse(...)   # text/event-stream

# 同步图必须离开事件循环
await asyncio.to_thread(
    service.run_query_graph, task_id, session_id, query_text
)
return QueryResponse(answer=..., task_id=task_id)
```

非流式那条为什么要 `to_thread`：`app.stream()` 是同步生成器，直接在 `async def` 里调，整个 worker 会被堵住，同一个进程里别人的流式请求也跟着卡。

**分叉只在「怎么返回」，不在「返回什么」。** 两条路跑同一张图、同一份 prompt、同一个 `answer`，最后都写进 `task_result`。这一点必须守住——否则用户一切换开关，同一个问题会得到两个口径的答案，那比不给开关更糟。

非流式下 `task_id` 只剩一个用处：给 `task_result` 当 key。前端不会拿它去订阅任何东西。

### 开关什么时候生效

按**下一次提问**生效，不打断正在进行的那条流。中途切换要收两样东西：旧的 `EventSource` 必须 `close()`，否则它继续往已经废弃的 DOM 节点里写；后端那个 `task_id` 的队列还没人取，得靠生成器的超时循环发现自己没人要了再退出。

不追求「中途换轨」。把一条已经开始的流接到另一条路上，收益是零，复杂度是全部的。

### 默认开，但关掉的人不是嫌字跳得快

默认勾上，因为绝大多数使用者是人：等两三秒时看得到「正在检索」，比对着空屏好。

关掉的人通常在这三种处境里：

- **弱网或网关缓冲。** `X-Accel-Buffering: no` 只对 nginx 有效，有些网关照样攒够一个 buffer 才吐，前端看到的是几段几段地蹦，不如直接等整段。
- **要复制整段答案。** 流式期间文本一直在长，选区会被打断，手机上尤其难受。
- **调用方是程序。** 脚本、批处理、别的服务，它们要一个 JSON，不要打字机。

这三种都不该由开发者替用户判断，所以开关放在界面上，而不是写死在代码里。

### 它同时是一条降级通道

这是「让用户控制」最实际的价值，跟偏好无关：**线上 SSE 出问题时，第一个自救动作就是把开关关掉。**

网关缓冲、`keep-alive` 被中间层改写、某些企业代理直接吃掉 `text/event-stream`，这些故障都在你的代码之外，改不了。但只要非流式那条路是通的，用户关掉开关就能继续用。一条链路两种传输形态，等于自带一个降级开关。

反过来说：**如果非流式那条路从来没被真正跑过，这个开关就是假的。** 它得一直在测，不能等到流式挂掉的那天才第一次被打开。

## 一句话总结

假流式优化的是「字吐出来的节奏」，真流式优化的是「第一个字什么时候出来，以及出来之前你在看什么」。前者是观感，后者是信息——**而用户真正焦虑的，从来不是字出得慢，是不知道系统还在不在干活。**

留一个开关，是因为你并不知道用户此刻在什么网络上、拿什么设备、要拿这段答案做什么。默认替他选一次，但把选择权还回去。
