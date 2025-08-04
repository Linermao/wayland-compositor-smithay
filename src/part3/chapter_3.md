# 鼠标


下面是一个客户端与合成器之间的通信日志片段（开启 WAYLAND_DEBUG=1 观察）：

```bash
[ 717705.304] {Default Queue}  -> wl_seat#4.get_pointer(new id wl_pointer#28)
[ 717705.305] {Default Queue}  -> wp_cursor_shape_manager_v1#12.get_pointer(new id wp_cursor_shape_device_v1#29, wl_pointer#28)
[ 717722.288] {Default Queue} wl_pointer#28.enter(71524, wl_surface#31, 1500.83984375, 664.73046875)
[ 717722.291] {Default Queue} wl_pointer#28.frame()
[ 718880.371] {Default Queue} wl_pointer#28.motion(153916765, 1520.37890625, 675.54687500)
[ 718880.374] {Default Queue} wl_pointer#28.frame()
[ 718888.369] {Default Queue} wl_pointer#28.motion(153916773, 1521.37890625, 675.54687500)
...
[ 718888.371] {Default Queue} wl_pointer#28.frame()
[ 718912.469] {Default Queue} wl_pointer#28.motion(153916797, 1523.37890625, 674.54687500)
[ 718912.477] {Default Queue} wl_pointer#28.frame()
[ 718920.469] {Default Queue} wl_pointer#28.motion(153916805, 1525.37890625, 672.54687500)
[ 718920.477] {Default Queue} wl_pointer#28.frame()
[ 718928.472] {Default Queue} wl_pointer#28.motion(153916813, 1526.37890625, 671.54687500)
[ 718928.480] {Default Queue} wl_pointer#28.frame()
[ 719280.747] {Default Queue} wl_pointer#28.button(71527, 153917165, 272, 1)
[ 719280.889] {Default Queue} wl_pointer#28.frame()
[ 719384.940] {Default Queue} wl_pointer#28.button(71528, 153917269, 272, 0)
[ 719385.022] {Default Queue} wl_pointer#28.frame()
[ 719816.464] {Default Queue} wl_pointer#28.button(71529, 153917701, 273, 1)
[ 719816.556] {Default Queue} wl_pointer#28.frame()
```

鼠标事件大致可以分为两类：

1. 鼠标移动事件

对应日志中的：

```bash
wl_pointer#28.motion(...)
wl_pointer#28.frame()
```

这表示用户在移动鼠标，合成器会将新的指针坐标（相对于目标 wl_surface）发送给客户端。

motion 表示位置变化，后跟一个 `frame()` 表示该次事件发送结束。

这些事件连续触发，会造成一系列的坐标更新。

2. 鼠标点击事件

对应日志中的：

```bash
wl_pointer#28.button(...)
wl_pointer#28.frame()
```

button 事件表示鼠标按键状态发生变化：

- 第四个参数（如 272 或 273）表示哪个按钮（左键、中键、右键等）
- 第五个参数是状态（1 表示按下，0 表示释放）

通常一组按下+释放事件组成一次点击，frame 表示一组事件结束。

同样的，底层的通信交互已经由 Smithay 自动转发，我们只关注高级模块的实现，本章只介绍 `Motion` 与 `Button`，其余如滚轮等内容由读者自行了解。

## PointerMotion & PointerAbsoluteMotion

PointerMotion 和 PointerAbsoluteMotion 都用于描述指针的移动事件，不过它们在表示方式和应用场景上有所不同：

- PointerMotion：

    表示相对移动的事件，也就是相对于上一个位置移动了多少。它通常用于传统的鼠标设备，设备本身只报告“移动了多少”，而不关心当前绝对位置。

- PointerAbsoluteMotion：

    表示绝对位置的事件，也就是指针当前所处的坐标，通常是归一化到一定范围（例如 [0.0, 1.0] 或基于输出分辨率的像素坐标）。这种事件更常见于触控板、触摸屏或绘图板等绝对定位设备。

换句话说，PointerMotion 是“往右移动了 10 像素”，而 PointerAbsoluteMotion 是“现在指针在 (x=1280, y=720) 的位置”。

PointerMotion 更多的使用在 3D 游戏中。如果以 tty 模式启动，PointerMotion 是必须需要实现的鼠标功能。

观察 `input.rs` 中的实现：

```rust
    InputEvent::PointerMotionAbsolute { event, .. } => {
        let output = self.space.outputs().next().unwrap();

        let output_geo = self.space.output_geometry(output).unwrap();

        let pos = event.position_transformed(output_geo.size) + output_geo.loc.to_f64();

        let serial = SERIAL_COUNTER.next_serial();

        let pointer = self.seat.get_pointer().unwrap();

        let under = self.surface_under(pos);

        pointer.motion(
            self,
            under,
            &MotionEvent {
                location: pos,
                serial,
                time: event.time_msec(),
            },
        );
        pointer.frame(self);
    }
```

AbsoluteMotion 的实现非常简单，获取到绝对坐标，判断是否有 surface 包含此座标（surface_under），然后向这个 surface 发送 pointer 事件，由 Smithay 自动处理。

Motion 的实现相对复杂一些，还需要处理鼠标是否被锁定，如果被锁定，则不传递 `motion()`，只发送 `relative_motion()`，用来通知客户端鼠标的移动距离；未被锁定时，才会处理 enter/leave 事件。

（此代码实现可以在 anvil/input.rs 中找到）

```rust
fn on_pointer_move<B: InputBackend>(&mut self, _dh: DisplayHandle, evt: B::PointerMotionEvent) {
    let mut pointer_location = self.pointer.current_location();
    let serial = SCOUNTER.next_serial();
    let pointer = self.pointer.clone();
    let under = self.surface_under(pointer_location);
    let mut pointer_locked = false;
    let mut pointer_confined = false;
    let mut confine_region = None;
    if let Some((surface, surface_loc)) = under
        .as_ref()
        .and_then(|(target, l)| Some((target.wl_surface()?, l)))
    {
        with_pointer_constraint(&surface, &pointer, |constraint| match constraint {
            Some(constraint) if constraint.is_active() => {
                // Constraint does not apply if not within region
                if !constraint.region().map_or(true, |x| {
                    x.contains((pointer_location - *surface_loc).to_i32_round())
                }) {
                    return;
                }
                match &*constraint {
                    PointerConstraint::Locked(_locked) => {
                        pointer_locked = true;
                    }
                    PointerConstraint::Confined(confine) => {
                        pointer_confined = true;
                        confine_region = confine.region().cloned();
                    }
                }
            }
            _ => {}
        });
    }
    pointer.relative_motion(
        self,
        under.clone(),
        &RelativeMotionEvent {
            delta: evt.delta(),
            delta_unaccel: evt.delta_unaccel(),
            utime: evt.time(),
        },
    );
    // If pointer is locked, only emit relative motion
    if pointer_locked {
        pointer.frame(self);
        return;
    }
    pointer_location += evt.delta();
    // clamp to screen limits
    // this event is never generated by winit
    pointer_location = self.clamp_coords(pointer_location);
    let new_under = self.surface_under(pointer_location);
    // If confined, don't move pointer if it would go outside surface or region
    if pointer_confined {
        if let Some((surface, surface_loc)) = &under {
            if new_under.as_ref().and_then(|(under, _)| under.wl_surface()) != surface.wl_surface() {
                pointer.frame(self);
                return;
            }
            if let Some(region) = confine_region {
                if !region.contains((pointer_location - *surface_loc).to_i32_round()) {
                    pointer.frame(self);
                    return;
                }
            }
        }
    }
    pointer.motion(
        self,
        under,
        &MotionEvent {
            location: pointer_location,
            serial,
            time: evt.time_msec(),
        },
    );
    pointer.frame(self);
    // If pointer is now in a constraint region, activate it
    // TODO Anywhere else pointer is moved needs to do this
    if let Some((under, surface_location)) =
        new_under.and_then(|(target, loc)| Some((target.wl_surface()?.into_owned(), loc)))
    {
        with_pointer_constraint(&under, &pointer, |constraint| match constraint {
            Some(constraint) if !constraint.is_active() => {
                let point = (pointer_location - surface_location).to_i32_round();
                if constraint.region().map_or(true, |region| region.contains(point)) {
                    constraint.activate();
                }
            }
            _ => {}
        });
    }
}
```

## PointerButton

PointerButton 的实现也非常简单，相比 AbsoluteMotion，还需要处理 focus 的更新，包括 window 的层叠关系，keyboard 的 focus。

```rust
    InputEvent::PointerButton { event, .. } => {
        let pointer = self.seat.get_pointer().unwrap();
        let keyboard = self.seat.get_keyboard().unwrap();

        let serial = SERIAL_COUNTER.next_serial();

        let button = event.button_code();

        let button_state = event.state();

        if ButtonState::Pressed == button_state && !pointer.is_grabbed() {
            if let Some((window, _loc)) = self
                .space
                .element_under(pointer.current_location())
                .map(|(w, l)| (w.clone(), l))
            {
                self.space.raise_element(&window, true);
                keyboard.set_focus(
                    self,
                    Some(window.toplevel().unwrap().wl_surface().clone()),
                    serial,
                );
                self.space.elements().for_each(|window| {
                    window.toplevel().unwrap().send_pending_configure();
                });
            } else {
                self.space.elements().for_each(|window| {
                    window.set_activated(false);
                    window.toplevel().unwrap().send_pending_configure();
                });
                keyboard.set_focus(self, Option::<WlSurface>::None, serial);
            }
        };

        pointer.button(
            self,
            &ButtonEvent {
                button,
                state: button_state,
                serial,
                time: event.time_msec(),
            },
        );
        pointer.frame(self);
    }
```