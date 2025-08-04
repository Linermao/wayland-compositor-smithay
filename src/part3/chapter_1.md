# 输入事件的产生

在 Linux 下，输入事件主要由内核通过设备文件（如 `/dev/input/event*`）捕获，而用户空间通常使用 `libinput` 作为输入设备的统一管理库。`libinput` 负责抽象和规范化各种硬件输入事件（如键盘、鼠标、触摸板、触摸屏等），并将其以统一格式发送给上层应用或合成器。

## libinput 的作用

- **设备检测与管理**：自动识别连接的输入设备，并对设备进行配置和管理。
- **事件过滤与处理**：实现手势识别、自然滚动、键盘修正等功能。
- **统一事件接口**：为合成器提供统一的输入事件回调接口，简化设备异构的复杂性。

## 输入事件流向

1. **内核驱动**：捕获底层硬件事件，写入 `/dev/input/event*` 设备文件。
2. **libinput**：监听对应设备文件，读取原始输入事件，进行预处理和过滤。
3. **合成器接收**：合成器（如基于 Smithay 的 Wayland compositor）通过 `libinput` 提供的接口获取处理后的事件。
4. **事件分发**：合成器根据输入设备和上下文状态，将事件发送到对应的客户端窗口或焦点对象。

## Smithay 中的输入事件处理


在 winit 后端下，输入事件直接由 winit 进行转发，我们可以直接获取到对应的输入事件 event：

```rust
match event {
    ...
    WinitEvent::Input(event) => state.process_input_event(event),
    ...
}  
```

Smithay 也内置了对 `libinput` 的支持，通过集成 `calloop` 事件循环监听 `libinput` 事件源：

- 初始化 libinput 上下文，绑定输入设备路径。
- 将 libinput 文件描述符注册到事件循环。
- 在事件回调中调用 `libinput_dispatch()`，读取并处理输入事件。
- 根据事件类型（键盘按键、指针移动、触摸事件等）调用对应的处理逻辑，如更新焦点、生成 Wayland 输入事件。

我们可以在 smithay/anvil 的 `udev.rs` 文件下查看到对应的代码：

```rust
/*
 * Initialize libinput backend
 */
let mut libinput_context = Libinput::new_with_udev::<LibinputSessionInterface<LibSeatSession>>(
    state.backend_data.session.clone().into(),
);
libinput_context.udev_assign_seat(&state.seat_name).unwrap();
let libinput_backend = LibinputInputBackend::new(libinput_context.clone());
/*
 * Bind all our objects that get driven by the event loop
 */
event_loop
    .handle()
    .insert_source(libinput_backend, move |mut event, _, data| {
        let dh = data.backend_data.dh.clone();
        if let InputEvent::DeviceAdded { device } = &mut event {
            if device.has_capability(DeviceCapability::Keyboard) {
                if let Some(led_state) = data.seat.get_keyboard().map(|keyboard| keyboard.led_state()) {
                    device.led_update(led_state.into());
                }
                data.backend_data.keyboards.push(device.clone());
            }
        } else if let InputEvent::DeviceRemoved { ref device } = event {
            if device.has_capability(DeviceCapability::Keyboard) {
                data.backend_data.keyboards.retain(|item| item != device);
            }
        }

        data.process_input_event(&dh, event)
    })
    .unwrap();
```

实际上，两种后端启动后都由 `process_input_event()` 函数进行统一的处理。
