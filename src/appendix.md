## Wayland Debug

```bash
# 开启全部 Debug 信息
WAYLAND_DEBUG=1
# 开启客户端 Debug 信息
WAYLAND_DEBUG=client
# 开启合成器 Debug 信息
WAYLAND_DEBUG=server

# 捕获指定 Debug 信息
WAYLAND_DEBUG=1 2>&1 | grep <info>
```

## Wayland Socket

```bash
# 切换到指定 wayland 套接字
WAYLAND_DISPLAY=wayland-1 # wayland-<num>
```

