# EventLoop 事件分发机制

在基于 Smithay 构建的 Wayland Compositor 中，事件循环（EventLoop）是整个系统运行的核心。所有的输入、输出、客户端请求、时间驱动逻辑，乃至后台任务的调度都依赖于该机制完成事件的监听与响应。

## 架构概览

Smithay 采用 calloop 作为主事件循环框架，其优势在于：

- 可插拔式事件源管理（source registration）
- 高性能的非阻塞式事件分发
- 原生支持定时器、通道等常用异步通信模型

在 `main.rs` 中可以看到对 `event_loop` 的定义：

```rust
    let mut event_loop: EventLoop<CalloopData> = EventLoop::try_new()?;
    ...
    event_loop.run(None, &mut data, move |_| {
        // Smallvil is running
    })?;
```

代码执行到 `event_loop.run()` 时就进入了事件循环，会不停的监听可能触发的事件，并且执行其回调函数，直到显式退出程序。

我们可以在 `winit.rs` 的 `init_winit()` 函数中找到这一段：

```rust
    let (mut backend, winit) = winit::init()?;
    ...
    event_loop.handle().insert_source(winit, move |event, _, data| {
        //
    })
```



这一段的作用就是通过 `handle()` 函数获取操作入口，使用 `insert_source` 函数来注册 `事件源（EventSource）`，其会将一个监听对象添加到主循环中，并且绑定一个处理函数（回调闭包），每当事件产生时，就会调用这个函数。

这里在监听所有可能的事件内容，`winit` 会转发所有产生的事件类型，例如输入，重绘等。所有的事件触发后按照顺序排列，由 `event_loop` 调度（轮询），实现了合成器的主循环。

使用事件分发机制，能够带来模块化的好处，代码实现非常高效。

事件循环可以绑定多个事件源，常见类别如下：

| 类型          | 来源              | 示例事件                        |
| ----------- | --------------- | --------------------------- |
| 输入设备        | libinput        | PointerMotion、KeyboardKey 等 |
| 图形输出        | DRM/KMS, Winit  | 热插拔、显示尺寸改变                  |
| Wayland 客户端 | WaylandSocket   | 请求窗口创建、buffer attach        |
| 定时器         | calloop Timer   | 动画帧调度、超时                    |
| 自定义通道       | calloop Channel | 后台任务返回、信号触发                 |