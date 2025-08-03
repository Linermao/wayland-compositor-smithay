# 标准的窗口建立流程

Wayland 客户端在创建窗口时，需依循一套标准的初始化流程，以与合成器（Compositor）建立通信、分配角色并协商窗口属性。整体可拆分为以下四个阶段：


## 建立连接，获取全局信息

客户端通过 Unix 套接字连接到合成器（默认环境变量 `$WAYLAND_DISPLAY` 提供路径），连接成功后，合成器会将核心的全局管理对象 `wl_registry` 暴露给客户端。客户端通过监听 `wl_registry` 上的全局对象注册事件，逐步获知当前会话支持的所有全局接口。

```bash
[ 592692.482] {Default Queue}  -> wl_display#1.get_registry(new id wl_registry#2)
[ 592692.512] {Default Queue}  -> wl_display#1.sync(new id wl_callback#3)
[ 592692.565] {Display Queue} wl_display#1.delete_id(3)
[ 592692.568] {Default Queue} wl_registry#2.global(1, "wl_seat", 9)
[ 592692.574] {Default Queue}  -> wl_registry#2.bind(1, "wl_seat", 9, new id [unknown]#4)
[ 592692.577] {Default Queue} wl_registry#2.global(2, "wl_data_device_manager", 3)
[ 592692.580] {Default Queue}  -> wl_registry#2.bind(2, "wl_data_device_manager", 1, new id [unknown]#5)
[ 592692.582] {Default Queue}  -> wl_data_device_manager#5.get_data_device(new id wl_data_device#6, wl_seat#4)
[ 592692.585] {Default Queue} wl_registry#2.global(3, "wl_compositor", 6)
[ 592692.588] {Default Queue}  -> wl_registry#2.bind(3, "wl_compositor", 6, new id [unknown]#7)
[ 592692.590] {Default Queue} wl_registry#2.global(4, "wl_subcompositor", 1)
[ 592692.593] {Default Queue}  -> wl_registry#2.bind(4, "wl_subcompositor", 1, new id [unknown]#8)
[ 592692.595] {Default Queue} wl_registry#2.global(5, "wl_shm", 1)
[ 592692.597] {Default Queue}  -> wl_registry#2.bind(5, "wl_shm", 1, new id [unknown]#9)
```

这些全局接口由合成器在 `Display` 初始化时注册，客户端通过调用 `wl_registry.bind()`，绑定所需的全局接口，并使用绑定后的接口实现窗口创建、输入事件处理等功能。

## 获取 Toplevel 角色

客户端必须首先通过 `wl_compositor` 创建一个 `wl_surface`，再通过 `xdg_wm_base` 请求分配角色，之后进入到 `XdgShellHandler` 的 `new_toplevel()` 中处理，此步骤标志着窗口的「激活」，合成器会通过 `configure` 回调对其发送初始的尺寸建议与行为约束（如是否支持全屏、最大化等）。

```bash
[ 592692.987] {Default Queue}  -> wl_compositor#7.create_surface(new id wl_surface#27)
[ 592706.011] {Default Queue}  -> wl_compositor#7.create_surface(new id wl_surface#31)
...
[ 592706.046] {Default Queue}  -> xdg_wm_base#20.get_xdg_surface(new id xdg_surface#35, wl_surface#31)
[ 592706.049] {Default Queue}  -> xdg_surface#35.get_toplevel(new id xdg_toplevel#36)
[ 592706.053] {Default Queue}  -> zxdg_decoration_manager_v1#15.get_toplevel_decoration(new id zxdg_toplevel_decoration_v1#37, xdg_toplevel#36)
[ 592706.056] {Default Queue}  -> xdg_toplevel#36.set_app_id("kitty")
[ 592706.060] {Default Queue}  -> xdg_toplevel#36.set_title("kitty")
```

## 协商窗口信息（configure / ack\_configure）

在客户端与合成器之间，`configure` / `ack_configure` 是核心的同步机制，用于协商窗口的大小与状态，并确保绘制结果不会出现撕裂或丢帧。

```bash
[ 592710.612] {Default Queue} xdg_toplevel#36.configure(1720, 1440, array[16])
[ 592710.616] {Default Queue} wl_callback#38.done(54503)
[ 592710.618] {Default Queue} xdg_surface#35.configure(54503)
[ 592710.621] {Default Queue}  -> xdg_surface#35.ack_configure(54503)
[ 592710.624] {Default Queue}  -> wl_compositor#7.create_region(new id wl_region#38)
[ 592710.627] {Default Queue}  -> wl_region#38.add(0, 0, 1720, 1440)
[ 592710.629] {Default Queue}  -> wl_surface#31.set_opaque_region(wl_region#38)
[ 592710.631] {Default Queue}  -> wl_region#38.destroy()
[ 592710.634] {Default Queue}  -> xdg_surface#35.set_window_geometry(0, 0, 1720, 1440)
```

合成器可能会多次发送 `configure`，但客户端只需 ack 最后一次有效的 serial 即可。该机制确保窗口尺寸变更是双向确认的，只有 ack 后合成器才会认为窗口已准备好渲染。

```bash
[ 592711.363] {Default Queue} xdg_toplevel#36.configure(1695, 1400, array[20])
...
[ 592711.411] {Default Queue} xdg_toplevel#36.configure(1695, 1400, array[24])
...
[ 592711.425] {Default Queue} xdg_toplevel#36.configure(1691, 1396, array[24])
...
[ 592711.483] {Default Queue} xdg_surface#35.configure(54504)
[ 592711.486] {Default Queue}  -> xdg_surface#35.ack_configure(54504)
[ 592711.489] {Default Queue}  -> wl_compositor#7.create_region(new id wl_region#39)
[ 592711.491] {Default Queue}  -> wl_region#39.add(0, 0, 1691, 1396)
[ 592711.494] {Default Queue}  -> wl_surface#31.set_opaque_region(wl_region#39)
[ 592711.497] {Default Queue}  -> wl_region#39.destroy()
[ 592711.502] {Default Queue}  -> xdg_surface#35.set_window_geometry(0, 0, 1691, 1396)
[ 592711.505] {Default Queue}  -> wp_viewport#33.set_destination(1691, 1396)
```


## 提交绘制内容（重绘请求）

完成协商并准备好图像缓冲区后，客户端需通过提交 `wl_surface.commit()`，将渲染内容发送给合成器进行合成。

```bash
[1107104.421] {Default Queue}  -> wl_surface#31.attach(wl_buffer#53, 0, 0)
[1107104.424] {Default Queue}  -> wl_surface#31.damage(0, 0, 2147483647, 2147483647)
[1107104.426] {Default Queue}  -> wl_surface#31.commit()
[1107104.428]  -> wl_display#1.sync(new id wl_callback#34)
```

此时，窗口已经可以在屏幕中正确显示并响应用户事件。

## 总结

| 阶段   | 描述                                   |
| ---- | ------------------------------------ |
| 链接建立 | 创建连接、拉取全局协议对象                        |
| 分配角色 | 创建 surface 并获取 toplevel 属性           |
| 协商属性 | configure / ack\_configure 协调窗口尺寸与状态 |
| 绘制提交 | attach buffer + commit，触发合成器绘制       |
