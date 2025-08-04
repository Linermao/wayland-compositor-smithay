# xdg-shell 协议

xdg-shell 协议是 wayland 的标准扩展协议，描述了应用窗口的语义。它定义了两个 wl_surface 角色："toplevel" 用于你的顶层应用窗口；"popup" 则用于诸如上下文菜单、下拉菜单、工具提示等等——它们是顶层窗口的子集。

有了这些，你可以将其归结于一个树状结构，顶层是根，弹出式或附加式窗口处于顶层的子叶上。该协议还定义了一个定位器接口，用于辅助定位弹窗，并提供有关窗口周围事物的那些信息。

更详细的信息可以在这里查看：

- [https://wayland.arktoria.org/7-xdg-shell-basics/index.html](https://wayland.arktoria.org/7-xdg-shell-basics/index.html)
- [https://wayland.app/protocols/xdg-shell](https://wayland.app/protocols/xdg-shell)

总而言之，xdg-shell 是创建窗口角色必须实现的内容，好在 Smithay 已经将这一块封装的足够优秀了。

我们观察到 `handlers/xdg_shell.rs` 文件夹：

```rust
impl XdgShellHandler for Smallvil {
    fn xdg_shell_state(&mut self) -> &mut XdgShellState {
    }

    fn new_toplevel(&mut self, surface: ToplevelSurface) {
    }

    fn new_popup(&mut self, surface: PopupSurface, _positioner: PositionerState) {
    }

    fn reposition_request(&mut self, surface: PopupSurface, positioner: PositionerState, token: u32) {
    }

    fn move_request(&mut self, surface: ToplevelSurface, seat: wl_seat::WlSeat, serial: Serial) {
    }

    fn resize_request(
        &mut self,
        surface: ToplevelSurface,
        seat: wl_seat::WlSeat,
        serial: Serial,
        edges: xdg_toplevel::ResizeEdge,
    ) {
    }

    fn grab(&mut self, _surface: PopupSurface, _seat: wl_seat::WlSeat, _serial: Serial) {
    }
}

// Xdg Shell
delegate_xdg_shell!(Smallvil);
```

有这样的一个 trait 实现，根据函数名可以发现，这里实际在处理 client 发起的一些 xdg-shell 事件，而事件的监听已经在 `delegate_xdg_shell!()` 宏中被统一定义了，无需我们进行处理，监听到事件后会自动的进入对应的函数中进行处理。

我们关注 `new_toplevel()` 函数：

```rust
    fn new_toplevel(&mut self, surface: ToplevelSurface) {
        let window = Window::new_wayland_window(surface);
        self.space.map_element(window, (0, 0), false);
    }
```

该函数响应了客户端发起的 `xdg_surface::get_toplevel` 请求。`ToplevelSurface` 表示一个顶层窗口，Smithay 使用 `Window` 类型对其进行封装，作为窗口管理的统一抽象单元。

在这里，我们通过 `Window::new_wayland_window` 将该 surface 与其顶层角色（Toplevel）关联起来，并构造出一个 `Window` 实例。随后，调用 `space.map_element()` 将该窗口加入 compositor 的 `space`（窗口空间管理器）中进行管理与布局。

`space` 中只存放 `Window` 实例的逻辑坐标，以左上角为 (0,0)，x轴水平向右，y轴垂直向下（如果没有特殊说明，Smithay 中的坐标都是如此）。

这一过程实现了 surface → toplevel → window 的封装绑定，使窗口能够在后续的渲染与输入流程中被统一处理。

`XdgShellHandler` 还封装了多种事件处理，如全屏等，由读者自行探索。