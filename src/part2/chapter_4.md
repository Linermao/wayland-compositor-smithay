# Wayland Display 与客户端通信

`Wayland` 是基于 `UNIX 域套接字（UNIX domain socket）` 的本地通信协议，客户端（Client）与合成器（Compositor）之间所有的协议交互均通过共享的本地套接字完成。

在 Smithay 框架中，`Display` 对 `wayland_server::Display` 进行了封装，作为 Wayland 服务端的核心，负责全局对象的注册管理和事件分发。其主要职责是监听客户端的连接请求，这些请求通过 Unix 域套接字传递，默认套接字路径通常位于 `/run/user/$UID/wayland-0`。

## Display 的创建与全局对象注册

在 `main.rs` 中，初始化 `Display` 实例：

```rust
let display: Display<Smallvil> = Display::new()?;
let display_handle = display.handle();
```

这里的 `Display::new()` 除了创建底层的 Wayland 显示对象外，还会自动注册诸如 `wl_compositor`、`wl_shm` 等核心全局对象，这些对象是客户端启动时必须查询和绑定的接口，确保客户端能够正确识别和使用合成器提供的功能。

## 监听套接字的创建与事件循环集成

在 `state.rs` 中，函数 `init_wayland_listener` 负责完成监听套接字的创建和与事件循环的绑定：

```rust
fn init_wayland_listener(
    display: Display<Smallvil>,
    event_loop: &mut EventLoop<CalloopData>,
) -> OsString {
    // Creates a new listening socket, automatically choosing the next available `wayland` socket name.
    let listening_socket = ListeningSocketSource::new_auto().unwrap();

    // Get the name of the listening socket.
    // Clients will connect to this socket.
    let socket_name = listening_socket.socket_name().to_os_string();

    let loop_handle = event_loop.handle();

    loop_handle
        .insert_source(listening_socket, move |client_stream, _, state| {
            // Inside the callback, you should insert the client into the display.
            //
            // You may also associate some data with the client when inserting the client.
            state
                .display_handle
                .insert_client(client_stream, Arc::new(ClientState::default()))
                .unwrap();
        })
        .expect("Failed to init the wayland event source.");

    // You also need to add the display itself to the event loop, so that client events will be processed by wayland-server.
    loop_handle
        .insert_source(
            Generic::new(display, Interest::READ, Mode::Level),
            |_, display, state| {
                // Safety: we don't drop the display
                unsafe {
                    display.get_mut().dispatch_clients(&mut state.state).unwrap();
                }
                Ok(PostAction::Continue)
            },
        )
        .unwrap();

    socket_name
}
```

- `ListeningSocketSource::new_auto()` 会在默认路径下自动创建一个唯一的 UNIX 域套接字文件（如 `/run/user/UID/wayland-0`），监听客户端的连接请求。
- 事件循环注册的回调负责将连接的客户端流插入 `Display`，建立客户端与合成器之间的通信桥梁。
- 同时，将 `Display` 对象本身注册到事件循环，通过回调 `dispatch_clients()` 函数，确保事件能够被正确分发，处理客户端发来的协议消息。

`dispatch_clients()` 是处理事件的核心步骤，用于解析与分配回调，这里由读者自行深入了解。

客户端通过设置环境变量 `WAYLAND_DISPLAY` 指定连接的套接字名称，从而实现与合成器的通信。

| 功能     | 说明                                       |
| ------ | ---------------------------------------- |
| 套接字管理  | 接受客户端通过 Unix Socket 发来的连接                |
| 客户端管理  | 为每个连接生成一个 `Client` 实例                    |
| 协议分发   | 根据客户端发来的事件，调用注册的 handler（`dispatch` 实现） |
| 全局服务注册 | 提供 `wl_compositor`、`wl_shell` 等服务供客户端绑定  |