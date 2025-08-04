# Smallvil

smallvil 是 smithay 提供的最小合成器的实现代码，总共不到 1k 行，非常适合初步了解与使用。

使用 git 克隆 smallvil 代码

```bash
git clone https://github.com/Smithay/smithay.git
cp -r smithay/smallvil ./
```

修改 `Cargo.toml` 中 smithay 引用的内容：

```toml
[dependencies.smithay]
version = "^0.7"
default-features = false
features = [
    "backend_winit",
    "wayland_frontend", 
    "desktop"
    ]
git = "https://github.com/Smithay/smithay.git"
```

执行 `cargo run`，等待编译结束后，应该会弹出一个黑色窗口，在终端中寻找一下，可以看到这一条信息：

```bash
INFO smithay::wayland::socket: Created new socket name=Some("wayland-2")
```

此时我们打开另一个终端，启动一个应用进行测试：

```bash
# kitty 是一个终端模拟器，也可以使用其他的 wayland 软件替代
# num 为找到的数字
WAYLAND_DISPLAY=wayland-<num> kitty
```

![start](./imgs/start.png)

此时右侧应该会正常渲染出 kitty 终端的内容。

## Wayland 通信内容

终止 kitty 窗口，此时输入

```bash
WAYLAND_DEBUG=1 WAYLAND_DISPLAY=wayland-<num> kitty
```

此时会弹出大量的交互信息，大致内容如下：

```bash
[ 294999.161] {Default Queue}  -> wl_display#1.get_registry(new id wl_registry#2)
[ 294999.189] {Default Queue}  -> wl_display#1.sync(new id wl_callback#3)
[ 295004.128] {Display Queue} wl_display#1.delete_id(3)
[ 295004.137] {Default Queue} wl_registry#2.global(1, "wl_compositor", 5)
[ 295004.141] {Default Queue}  -> wl_registry#2.bind(1, "wl_compositor", 5, new id [unknown]#4)
[ 295004.144] {Default Queue} wl_registry#2.global(2, "wl_subcompositor", 1)
[ 295004.148] {Default Queue}  -> wl_registry#2.bind(2, "wl_subcompositor", 1, new id [unknown]#5)
[ 295004.151] {Default Queue} wl_registry#2.global(3, "xdg_wm_base", 6)
[ 295004.155] {Default Queue}  -> wl_registry#2.bind(3, "xdg_wm_base", 6, new id [unknown]#6)
[ 295004.159] {Default Queue} wl_registry#2.global(4, "wl_shm", 2)
[ 295004.162] {Default Queue}  -> wl_registry#2.bind(4, "wl_shm", 1, new id [unknown]#7)
[ 295004.166] {Default Queue} wl_registry#2.global(5, "zxdg_output_manager_v1", 3)
[ 295004.169] {Default Queue} wl_registry#2.global(6, "wl_data_device_manager", 3)
[ 295004.173] {Default Queue}  -> wl_registry#2.bind(6, "wl_data_device_manager", 1, new id [unknown]#8)
[ 295004.176] {Default Queue} wl_registry#2.global(7, "wl_seat", 9)
[ 295004.179] {Default Queue}  -> wl_registry#2.bind(7, "wl_seat", 9, new id [unknown]#9)
[ 295004.181] {Default Queue}  -> wl_data_device_manager#8.get_data_device(new id wl_data_device#10, wl_seat#9)
[ 295004.184] {Default Queue} wl_registry#2.global(8, "wl_output", 4)
[ 295004.186] {Default Queue}  -> wl_registry#2.bind(8, "wl_output", 4, new id [unknown]#11)
[ 295004.189] {Default Queue} wl_callback#3.done(0)
......

[ 295196.989] {mesa egl surface queue}  -> wl_surface#14.damage(0, 0, 2147483647, 2147483647)
[ 295201.564] {mesa egl surface queue}  -> wl_surface#14.commit()
[ 295201.574] {mesa egl surface queue}  -> wl_display#1.sync(new id wl_callback#61)
[ 295201.587] {Default Queue}  -> wl_surface#14.commit()
[ 295221.306] {Default Queue}  -> wl_surface#37.attach(wl_buffer#20, 0, 0)
[ 295221.317] {Default Queue}  -> wl_surface#37.damage(0, 0, 846, 24)
[ 295221.319] {Default Queue}  -> wl_surface#37.commit()
[ 295230.224] {Default Queue}  -> wl_surface#14.frame(new id wl_callback#62)
[ 295230.235] {Default Queue}  -> wl_surface#14.commit()
......
```

这说明此时的 compositor 是成功运行的，能够与 wayland client 进行协议交互。

