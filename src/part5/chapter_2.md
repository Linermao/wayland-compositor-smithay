# xwayland 协议

在 Wayland 架构下，原生应用需通过 Wayland 协议与 Compositor 进行通信。但当前 Linux 桌面软件生态中，仍有大量基于 X11 的应用尚未迁移至 Wayland。为了兼容这些应用，XWayland 提供了一套桥接机制，使得 Wayland Compositor 能够托管 X11 应用窗口，从而保障传统应用的可用性。

XWayland 是一个运行在 Wayland 上的 X 服务器（Xwayland 进程），其核心作用是：

- 拦截所有 X11 应用的绘图请求；
- 将窗口绘制结果转交给 Wayland Compositor；
- 模拟必要的 X11 特性（窗口类型、输入事件等）以实现兼容性；
- 与 Wayland Compositor 通过特殊协议交互，例如 xwayland_surface_v1；
