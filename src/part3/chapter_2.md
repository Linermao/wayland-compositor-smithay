# 键盘

在 Wayland 通信过程中，一个完整的合成器需要支持键盘事件的转发，这主要通过 `wl_seat` 和 `wl_keyboard` 接口完成。

下面是一个客户端与合成器之间的通信日志片段（开启 WAYLAND_DEBUG=1 观察）：

```rust
[3582079.459] {Default Queue}  -> wl_seat#4.get_keyboard(new id wl_keyboard#30)
[3582091.926] {Default Queue} wl_keyboard#30.keymap(1, fd 6, 65528)
[3582095.829] {Default Queue} wl_keyboard#30.repeat_info(25, 600)
[3582096.565] {Default Queue} wl_keyboard#30.enter(63579, wl_surface#31, array[0])
[3582096.566] {Default Queue} wl_keyboard#30.modifiers(63580, 0, 0, 0, 0)
[3582222.911] {Default Queue} wl_keyboard#30.modifiers(63584, 0, 0, 0, 0)
[3583711.285] {Default Queue} wl_keyboard#30.modifiers(63587, 0, 0, 0, 0)
[3583711.297] {Default Queue} wl_keyboard#30.key(63588, 152486628, 2, 1)
[3583740.000] {Default Queue} wl_keyboard#30.key(63590, 152486657, 3, 1)
[3583790.127] {Default Queue} wl_keyboard#30.key(63592, 152486707, 4, 1)
[3583842.099] {Default Queue} wl_keyboard#30.key(63595, 152486759, 2, 0)
[3583842.116] {Default Queue} wl_keyboard#30.key(63596, 152486759, 3, 0)
[3583910.370] {Default Queue} wl_keyboard#30.key(63598, 152486828, 4, 0)
[3584585.369] {Default Queue} wl_keyboard#30.leave(63600, wl_surface#31)
```

主要涉及以下操作流程：

1. 获取 Keyboard 接口（客户端发起）

```text
-> wl_seat#4.get_keyboard(new id wl_keyboard#30)
```

客户端从合成器提供的 `wl_seat` 对象中获取一个 `wl_keyboard` 接口，用于接收键盘事件。

2. 下发键盘映射（keymap）

```text 
wl_keyboard#30.keymap(1, fd 6, 65528)
```

合成器发送 `keymap` 信息，客户端通过传入的 `fd` 和大小，读取键位映射表（通常是 xkb 格式），用于解释按键代码。

* `1` 表示映射格式（目前为 `WL_KEYBOARD_KEYMAP_FORMAT_XKB_V1`）
* `fd 6` 是映射文件的文件描述符
* `65528` 是映射文件大小（单位：字节）

3. 设置按键重复信息

```text
wl_keyboard#30.repeat_info(25, 600)
```

告诉客户端当前的重复按键行为：

* `25` 表示重复速率（key repeats per second）
* `600` 表示初始延迟（milliseconds）

4. 键盘焦点进入（enter）

```text
wl_keyboard#30.enter(63579, wl_surface#31, array[0])
```

键盘焦点进入 `wl_surface#31`，客户端应将该表面视为当前拥有输入焦点的窗口。

5. 发送修饰键状态（modifiers）

```text
wl_keyboard#30.modifiers(serial, depressed, latched, locked, group)
```

发送当前的修饰键（如 Shift、Ctrl、Alt）状态：

* `depressed`：当前按下的修饰键
* `latched`：临时锁定的修饰键
* `locked`：永久锁定的修饰键
* `group`：当前的布局组（比如中英文）

6. 发送按键事件（key）

```text
wl_keyboard#30.key(serial, time, keycode, state)
```

* `keycode`：原始键码（通常是 evdev 中定义的）
* `state`：按下（1）或释放（0）
* `time`：事件发生时间（毫秒）

例如：

```text
wl_keyboard#30.key(63588, 152486628, 2, 1)
```

表示 keycode 2（通常是 `1` 键）被按下。

7. 键盘焦点离开（leave）

```text
wl_keyboard#30.leave(63600, wl_surface#31)
```

焦点离开某个表面，客户端应取消该窗口的键盘聚焦状态。

更完整的内容参考：[https://wayland.app/protocols/wayland#wl_keyboard](https://wayland.app/protocols/wayland#wl_keyboard)

## Smithay 实现

在 Smithay 中，这些信息的发送会自动处理，我们只需要维护高层模块即可：

`state.rs`： 初始化创建 keyboard 信息：

```rust
    // Notify clients that we have a keyboard, for the sake of the example we assume thatkeyboard is always present.
    // You may want to track keyboard hot-plug in real compositor.
    seat.add_keyboard(Default::default(), 200, 25).unwrap();
```

焦点进入离开由 `KeyboardHandle::set_focus()` 控制，并发送 `enter/leave` 事件：

```rust
    /// Set the current focus of this keyboard
    ///
    /// If the new focus is different from the previous one, any previous focus
    /// will be sent a [`wl_keyboard::Event::Leave`](wayland_server::protocol::wl_keyboard::Event::Leave)
    /// event, and if the new focus is not `None`,
    /// a [`wl_keyboard::Event::Enter`](wayland_server::protocol::wl_keyboard::Event::Enter) event will be sent.
    #[instrument(level = "debug", parent = &self.arc.span, skip(self, data, focus), fields(focus = focus.is_some()))]
    pub fn set_focus(&self, data: &mut D, focus: Option<<D as SeatHandler>::KeyboardFocus>, serial: Serial) {
        let mut guard = self.arc.internal.lock().unwrap();
        guard.pending_focus.clone_from(&focus);
        let seat = self.get_seat(data);
        guard.with_grab(data, &seat, |data, handle, grab| {
            grab.set_focus(data, handle, focus, serial);
        });
    }
```

键盘事件的转发由 `input()` 处理：

```rust
    /// Handle a keystroke
    ///
    /// All keystrokes from the input backend should be fed _in order_ to this method of the
    /// keyboard handler. It will internally track the state of the keymap.
    ///
    /// The `filter` argument is expected to be a closure which will peek at the generated input
    /// as interpreted by the keymap before it is forwarded to the focused client. If this closure
    /// returns [`FilterResult::Forward`], the input will not be sent to the client. If it returns
    /// [`FilterResult::Intercept`] a value can be passed to be returned by the whole function.
    /// This mechanism can be used to implement compositor-level key bindings for example.
    ///
    /// The module [`keysyms`] exposes definitions of all possible keysyms to be compared against.
    /// This includes non-character keysyms, such as XF86 special keys.
    #[instrument(level = "trace", parent = &self.arc.span, skip(self, data, filter))]
    pub fn input<T, F>(
        &self,
        data: &mut D,
        keycode: Keycode,
        state: KeyState,
        serial: Serial,
        time: u32,
        filter: F,
    ) -> Option<T>
    where
        F: FnOnce(&mut D, &ModifiersState, KeysymHandle<'_>) -> FilterResult<T>,
    {
        let (filter_result, mods_changed) = self.input_intercept(data, keycode, state, filter);
        if let FilterResult::Intercept(val) = filter_result {
            // the filter returned `FilterResult::Intercept(T)`, we do not forward to client
            trace!("Input was intercepted by filter");
            return Some(val);
        }

        self.input_forward(data, keycode, state, serial, time, mods_changed);
        None
    }
```

具体的实现可以在 `input.rs` 文件中查看 `InputEvent::Keyboard` 下的处理，这里不多介绍。

## 快捷键实现

想要在 Smithay 中实现快捷键，首先需要了解键盘输入是如何转化为可读信息的：

合成器需要维护一个 xkb_state 来将原始 keycode（硬件码）翻译为 keysym（键盘符号），配合使用 xkbcommon 实现符号解析：

- 原始：`keycode = 38`（硬件码）
- 解析后：`keysym = "a"`

在按下某个按键时，通过 `keysym_get_name()` 得到硬件码对应的可读 ASCII 码，并且将其按照优先级排序后，排列成当前按下键，交与 `action_keys()` 函数处理快捷键事件。

快捷键响应链：  
  `键盘事件 → 按键状态判定（按下/释放） → 匹配组合键 → 执行对应指令`

```rust
    keyboard.input::<(), _>(
        self,
        event.key_code(),
        event_state,
        serial,
        time,
        |state, _modifiers, keysym_handle| {
            match event_state {
                KeyState::Pressed => {
                    let mut pressed_keys_name: Vec<String> =
                        keyboard.with_pressed_keysyms(|keysym_handles| {
                            keysym_handles
                                .iter()
                                .map(|keysym_handle| {
                                    let keysym_value = keysym_handle.modified_sym();
                                    let name = keysym_get_name(keysym_value);
                                    name
                                })
                                .collect()
                        });

                    pressed_keys_name
                        .sort_by_key(|key| priority_map.get(key).cloned().unwrap_or(3));

                    let keys = pressed_keys_name.join("+");

                    #[cfg(feature = "trace_input")]
                    info!("Keys: {:?}", keys);

                    // if get keybindings, do not send keyboard event to clients
                    if data.action_keys(keys, serial) {
                        return FilterResult::Intercept(());
                    }
                }
                KeyState::Released => {
                    let keysym_value = keysym_handle.modified_sym();
                    let name = keysym_get_name(keysym_value);
                }
            }
            FilterResult::Forward
        },
    );
```

一个可能的案件示例如下：

```rust
["Control_L", "Shift_L", "t"] -> Keys: "Control_L+Shift_L+t"
```

`priority_map` 用于定义修饰键优先级，比如 Ctrl < Alt < Shift < 普通键，使得快捷键按常规顺序排列，输出统一的字符串。

```rust
    // priority: Ctrl > Shift > Alt
    let priority_map: HashMap<String, i32> = [
            ("Super_L", 0),
            ("Control_L", 1),
            ("Control_R", 1),
            ("Shift_L", 2),
            ("Shift_R", 2),
            ("Alt_L", 3),
            ("Alt_R", 3),
        ]
        .into_iter()
        .map(|(k, v)| (k.to_string(), v))
        .collect();
```

`action_keys()` 函数用来处理自定义的快捷键绑定事件，内容由读者自行设计。