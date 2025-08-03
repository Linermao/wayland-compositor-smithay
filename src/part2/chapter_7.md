## 合成器事件

在 Wayland 协议中，`wl_surface::commit()` 是客户端与合成器之间最核心的交互点。每当客户端希望更新其状态（例如 buffer、位置、子表面结构或配置回调），都会调用 `commit()` 将这一帧的状态提交至合成器端。

Smithay 通过实现 `CompositorHandler` trait 来响应这些提交事件，其中 `commit()` 是事件处理的主入口。以下是该函数的简化实现：

```rust
impl CompositorHandler for Smallvil {
    fn compositor_state(&mut self) -> &mut CompositorState {
        &mut self.compositor_state
    }

    fn client_compositor_state<'a>(&self, client: &'a Client) -> &'a CompositorClientState {
        &client.get_data::<ClientState>().unwrap().compositor_state
    }

    fn commit(&mut self, surface: &WlSurface) {
        on_commit_buffer_handler::<Self>(surface);
        if !is_sync_subsurface(surface) {
            let mut root = surface.clone();
            while let Some(parent) = get_parent(&root) {
                root = parent;
            }
            if let Some(window) = self
                .space
                .elements()
                .find(|w| w.toplevel().unwrap().wl_surface() == &root)
            {
                window.on_commit();
            }
        };

        xdg_shell::handle_commit(&mut self.popups, &self.space, surface);
        resize_grab::handle_commit(&mut self.space, surface);
    }
}
```

### 核心处理流程解析：

1. **`on_commit_buffer_handler(surface)`**

* 检查是否提交了新的 buffer，并处理其生命周期（例如 attach、release、damage）。
* 判断是否为首帧绘制，或触发重绘逻辑。

2. **子表面同步判断**

* Wayland 允许通过 `subsurface` 机制构建复合窗口结构（如有边框的窗口）。
* 若该 surface 不是同步的子表面，则向上遍历找到根 `wl_surface`。

3. **找到顶层窗口并调用 `on_commit()`**

* 将根窗口映射到 `Window` 类型，并触发其 `on_commit()` 方法，以通知其进行对应状态更新，例如重新布局或刷新合成区域，实际上是修改 `wl_surface` 绑定的内容与状态。

4. **`xdg_shell::handle_commit()`**

* 处理 `xdg_surface` 和 `xdg_popup` 等窗口的状态提交，例如 ack\_configure、窗口定位等逻辑，更新高级窗口管理语义。

5. **`resize_grab::handle_commit()`**

* 若当前正处于 resize 操作中，此处会处理相关的状态同步，例如窗口边界的变更。

`commit()` 是 Wayland 客户端向合成器传递所有绘制和状态更改的中心接口。它在合成器中承担：

* buffer 管理（attach、release）
* surface 层级与父子关系解析
* 合成器状态的统一调度入口
* 为动画、布局、popup、resize 等模块提供精确的事件同步点

在 Smithay 的实现中，这一函数将协议事件、窗口状态、合成行为串联为一个流畅的响应管道，是窗口管理和合成机制中的关键环节。