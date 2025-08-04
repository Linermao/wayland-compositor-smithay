# Wayland 协议扩展支持

要实现一个功能完整、具备现代桌面体验的系统，仅依赖 Wayland 核心协议是远远不够的。核心协议只定义了基础的窗口管理与输入输出交互行为，无法涵盖如屏幕截图、屏幕共享、窗口层级控制、壁纸管理等高级功能。因此，需要借助一系列 Wayland 协议扩展（如 xdg-shell、wlr-layer-shell、xdg-output、ext-session-lock 等）来实现更丰富的桌面能力。