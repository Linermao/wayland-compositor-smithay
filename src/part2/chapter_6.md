# 窗口与表面

## 窗口抽象

在 Smithay 中，窗口通过以下结构进行抽象：

```rust
/// Represents a single application window
#[derive(Debug, Clone)]
pub struct Window(pub(crate) Arc<WindowInner>);

#[derive(Debug)]
pub(crate) struct WindowInner {
    pub(crate) id: usize,
    surface: WindowSurface,
    bbox: Mutex<Rectangle<i32, Logical>>,
    pub(crate) z_index: AtomicU8,
    user_data: UserDataMap,
}
```

`Window` 是一个对内部 `WindowInner` 的引用封装，内部通过 `Arc` 实现线程安全的引用计数。由于 `Window` 本身实现了轻量级的 `Clone`，复制开销几乎为零，适合作为窗口管理系统中的基础句柄类型，便于在渲染、布局、输入分发等多个子系统中高效传递和共享窗口对象。

`WindowInner` 中包含窗口的唯一标识符（`id`）、其对应的 Wayland surface（`WindowSurface`）、逻辑边界框（`bbox`），层级信息（`z_index`），以及可扩展的用户数据存储（`UserDataMap`），构成窗口管理的核心元数据结构。

## 表面抽象

对于 WindowSurface 来说，有两种类型：

- xdg-shell 协议指定的 toplevel surface
- xwayland 协议指定的 x11 surface

```rust
/// Represents the surface of a [`Window`]
#[derive(Debug)]
pub enum WindowSurface {
    /// An xdg toplevel surface
    Wayland(ToplevelSurface),
    /// An X11 surface
    #[cfg(feature = "xwayland")]
    X11(X11Surface),
}
```

目前我们只考虑 `ToplevelSurface` 的内容：

```rust
/// A handle to a toplevel surface
#[derive(Debug, Clone)]
pub struct ToplevelSurface {
    wl_surface: wl_surface::WlSurface,
    shell_surface: xdg_toplevel::XdgToplevel,
}
```

在 Wayland 协议中，`ToplevelSurface` 实际上是由一个 `wl_surface` 和一个 `xdg_toplevel` 共同组成的结构。其中，`wl_surface` 是 Wayland 协议中最基础的表面（surface）对象，几乎所有可见内容的绘制都依赖于它。它作为客户端与合成器之间的共享缓冲区的接口，承载了像素内容、输入区域、帧回调等基本功能。

而 `xdg_toplevel` 则是 `xdg_surface` 的一个角色（role），用于定义一个“顶层窗口”，即具有窗口管理属性的 surface，如标题、大小、全屏、最大化等行为。它是 `xdg-shell` 协议中的一部分，为传统桌面类应用提供了一套丰富的窗口管理语义。

简单来说，`wl_surface` 负责显示内容的基础能力，而 `xdg_toplevel` 提供了窗口的管理语义。这种设计使得协议本身具有高度的可组合性，也便于 compositor 根据不同角色做出相应处理。

## configure 与 ack_configure

在 Wayland 协议中，`xdg_surface` 和 `xdg_toplevel` 等角色采用了 `configure` / `ack_configure` 机制，以确保窗口状态的同步与渲染流的一致性，是防止视觉撕裂、确保布局协商正确性的关键流程。

以 `ToplevelSurface` 为例，其内部通过 `send_configure_internal()` 函数生成并发送 `configure` 请求：

```rust
fn send_configure_internal(&self, reposition_token: Option<u32>) -> Serial {
    let configure = compositor::with_states(&self.wl_surface, |states| {
        let mut attributes = states
            .data_map
            .get::<XdgPopupSurfaceData>()
            .unwrap()
            .lock()
            .unwrap();

        let pending = attributes
            .server_pending
            .take()
            .unwrap_or_else(|| *attributes.current_server_state());

        let configure = PopupConfigure {
            state: pending,
            serial: SERIAL_COUNTER.next_serial(),
            reposition_token,
        };

        attributes.pending_configures.push(configure);
        attributes.initial_configure_sent = true;

        configure
    });
    let serial = configure.serial;
    self::handlers::send_popup_configure(&self.shell_surface, configure);
    serial
}
```

该函数从当前 `wl_surface` 的状态中提取出 `pending_state`，构造一个 `PopupConfigure` 实例，并为其分配一个唯一的 `serial`。随后，该配置被缓存至 `pending_configures` 中并通过协议发送至客户端。

客户端收到 `configure` 事件后，不应立即修改窗口状态，而是等待准备好新的 buffer（通常由绘制线程完成）后，通过 `ack_configure(serial)` 向合成器确认接受了指定序列号的配置。这种机制确保：

* **状态协商具有事务性**：客户端不会在接收配置时立即响应，而是在确认能正确处理配置后再应答。
* **避免重复冗余更新**：无论合成器或客户端进行了多少次中间状态修改，只有最终一次配置才会生效。
* **保证帧一致性与无撕裂渲染**：合成器仅在收到 `ack_configure` 且客户端提交新 buffer 后才会合成新帧。

Smithay 对这一机制进行了良好的封装，通过 `send_pending_configure()` 判断是否存在待更新的配置：

```rust
pub fn send_pending_configure(&self) -> Result<Option<Serial>, PopupConfigureError> {
    if self.has_pending_changes() {
        self.send_configure().map(Some)
    } else {
        Ok(None)
    }
}
```

这种设计遵循了 Wayland 的“请求-确认”协商模式，有效地解决了异步系统中状态不同步的问题，也为窗口的动画过渡、自适应布局等提供了稳定的基础。

这里有一个特殊的情况，`with_pending_state()` 的状态累计会与上一次的结果做对比，因此第一次提交的时候需要使用 `send_state()` 直接提交一份，第一次提交的判断由 `is_initial_configure_sent()` 函数判断，这里由读者自行理解。