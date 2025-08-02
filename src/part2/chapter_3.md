# 套接字接口

在 `state.rs` 中，初始化了许多状态变量，大部分的我们不需要深入了解，Smithay 已经自动的处理了许多底层的逻辑，这里我们重点关注 `socket_name` 这个变量：

`Wayland` 是一个基于 `UNIX 域套接字（UNIX domain socket）` 的通信协议，`Client` 与 `Compositor` 之间的所有协议交互，都是通过一个共享的本地套接字进行的。

`socket_name` 由 `init_wayland_listener()` 得到：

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

`ListeningSocketSource::new_auto()` 会自动创建一个新的 **UNIX 域套接字**，并监听客户端连接请求。默认在 `/run/user/UID/` 下创建 socket 文件，例如 wayland-0。本地调试时我们需要设置环境变量 `WAYLAND_DISPLAY=wayland-<num>` 来绑定测试的 Compositor。




