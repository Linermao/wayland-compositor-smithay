# Linux 图形栈

在 Linux 系统中，图形用户界面（GUI）是一个高度模块化的系统工程，涵盖了输入处理、图像渲染、窗口管理以及与图形硬件的交互等多个关键环节。在这一体系中，**显示服务器（Display Server）** 扮演着核心中介的角色：一方面，它接收来自图形应用程序的请求（如绘制图像、创建窗口、处理输入焦点等），另一方面，它与底层图形硬件和输入设备进行通信，负责将渲染结果呈现到屏幕上，并将输入事件（如键盘、鼠标、触摸等）传递给相应的客户端应用。

在传统架构中，X11 显示服务器承担这一职责。而在现代图形系统中，**Wayland** 协议提出了更简洁、效率更高的设计：客户端直接负责自身的窗口内容渲染，**Wayland Compositor** 则作为新的显示服务器，负责合成多个客户端的渲染结果，并管理输入分发、窗口栈、输出设备等。

因此，**Wayland Compositor 实际上承担了 Display Server 的职责**，它是整个图形系统的中心枢纽，既向上为客户端提供标准协议支持（如 `xdg-shell`、`wl_seat` 等），又向下管理输出设备（如 DRM/KMS）和输入设备（如 libinput 提供的键盘、鼠标、触摸板等），实现图形系统的完整闭环。

![display-server](./imgs/display-server.png)

在实现 TTY 模式下的渲染时，以下的概念需要读者了解：

## OpenGL/GLES

OpenGL（Open Graphics Library） 与其精简版 OpenGL ES（Embedded Systems） 是广泛使用的跨平台图形渲染 API，用于执行图形计算和渲染操作。在嵌入式或资源受限的环境中，OpenGL ES 更为常用，其接口更加轻量，适合直接在 TTY 裸机模式下运行。

在本项目中，OpenGL ES 被用于执行 GPU 加速的图形渲染任务。具体包括：

- 几何图形的绘制（如窗口、装饰、阴影）；
- 着色器程序的编译与执行；
- 将渲染内容输出到帧缓冲（Framebuffer）中，供后续显示。

在 TTY 环境下，合成器通过 OpenGL ES 执行图形绘制操作，如几何图元绘制、纹理映射和着色器执行，最终将图像渲染到 GPU 管理的缓冲区（Framebuffer）中。

## EGL

EGL 是连接 OpenGL ES 与本地窗口系统（如 X11、Wayland、或裸设备如 GBM）的中间接口库。其职责包括：

- 初始化图形上下文；
- 创建渲染表面（EGLSurface）；
- 在渲染器与底层硬件（GBM、DRM）之间建立连接；
- 管理 buffer swap（如 eglSwapBuffers()）与同步机制。

在 TTY 环境中，EGL 通常与 GBM 配合使用，将 GPU buffer 分配出来供 OpenGL ES 使用，建立渲染到显示设备之间的桥梁。

## GBM（Generic Buffer Management）

GBM 是 Mesa 提供的一个用于和内核 DRM 系统交互的库，它的主要功能是：

- 分配可被 GPU 渲染的缓冲区（bo：buffer object）；
- 将这些缓冲区导出为 DMA-BUF handle，用于与 DRM 或其他进程共享；
- 为 EGL 提供可渲染的 EGLNativeWindowType。

GBM 允许在没有窗口系统的场景下（如 TTY 模式）创建 OpenGL 可用的 framebuffer，从而支持嵌入式系统和裸机合成器的图形输出。

## Mesa3D

Mesa3D 是开源图形栈的核心，提供了 OpenGL、OpenGL ES、EGL、GBM 等多个图形接口的完整实现。它在用户空间运行，并与内核空间的 DRM 驱动协同工作。

Mesa 提供以下功能：

- 实现 OpenGL / GLES API，并将其转译为 GPU 硬件可识别的命令；
- 管理 shader 编译、状态机、纹理、缓冲区等所有渲染细节；
- 实现 GBM 与 DRM 的绑定，支持 buffer 分配与传输；
- 调度 page flip 请求，通过 DRM 与显示硬件同步。

## DRM（Direct Rendering Manager）

*直接渲染管理器*（Direct Rendering Manager，缩写为 DRM）是 Linux 内核图形子系统的一部分，负责与 GPU（图形处理单元）通信。它允许用户空间程序（如图形服务器或 Wayland compositor）通过内核公开的接口，完成以下关键任务：

- 分配和管理图形缓冲区（buffer）
- 设置显示模式（分辨率、刷新率等）
- 与显示设备（显示器）建立连接
- 将 GPU 渲染结果显示到屏幕上 - PageFlip 页面翻转

DRM 是现代 Linux 图形栈的基础，允许程序绕过传统 X Server，直接操作 GPU，形成了“GPU 直连”的渲染路径。

![DRM](./imgs/DRM.png)

要想理解 DRM ，首先要理解两个关键子模块的工作内容：

_*GEM（Graphic Execution Manager）*_

*图形执行管理器*（Graphics Execution Manager，简称 GEM）是 DRM 子系统中的另一个重要模块，主要用于内存管理，即如何分配和管理 GPU 可访问的图形缓冲区（buffer）。

它提供了如下功能：

- 为用户空间分配 GPU 使用的显存或系统内存缓冲区
- 提供缓冲区在用户空间与内核空间之间的共享与引用机制
- 管理缓冲区的生命周期和同步（避免读写冲突）

帧缓冲区对象（framebuffer）是帧内存对象的抽象，它提供了像素源给到 CRTC。帧缓冲区依赖于底层内存管理器分配内存。

在程序中，使用 DRM 接口创建 framebuffer、EGL 创建的渲染目标，底层通常都通过 GEM 管理。GEM 的存在使得多种图形 API（OpenGL ES、Vulkan、视频解码等）可以统一、高效地访问 GPU 资源。

_*KMS（Kernel Mode Setting）*_

*内核模式设置*（Kernel Mode Setting，简称 KMS）是 DRM 的子系统，用于控制显示设备的“输出路径”，即显示管线。它允许在内核空间完成分辨率设置、刷新率调整、帧缓冲切换等操作，而不依赖用户空间的图形服务器。

KMS 将整个显示控制器的显示 pipeline 抽象成以下几个部分：

- *Plane（图层）*
  
  每个 plane 表示一块可渲染的图像区域，可独立组合显示输出。plane 分为三类：
  
  - Primary：主图层，必需。对应于整个屏幕内容，通常显示整个帧缓冲区。
  - Cursor：用于显示鼠标光标，通常是一个小图层，支持硬件加速。
  - Overlay：可选的叠加图层，用于视频加速或硬件合成。

- *CRTC（Cathode Ray Tube Controller）*
  
  控制图像从 plane 传送到 encoder，类似一个“图像流控制器”，主要用于管理显示设备的扫描和刷新。一个 CRTC 通常绑定一个主 plane，但也可能支持多个 overlay。

- *Encoder（编码器）*
  
  将图像信号从 GPU 转换为特定格式，如 HDMI、DP、eDP、VGA 等。

- *Connector（连接器）*
  
  表示实际的物理接口（如 HDMI 接口、DisplayPort 接口），对应连接的显示设备（monitor）。

> 🔄 工作流程示意：*_Plane → CRTC → Encoder → Connector → Monitor_*