# 垂直同步

VBlank（Vertical Blank）即“垂直消隐”，是显示控制器从一帧的最后一行扫描完毕，到下一帧的第一行开始扫描之间的时间窗口。在这段时间内，显存内容不会被读取用于显示，因此是更新图像内容的最佳时机。

在现代显示架构中，为了实现 垂直同步（VSync），合成器必须等待显示器进入 VBlank 周期之后再提交新的帧缓冲。这可以有效避免撕裂（tearing）现象，提升显示的稳定性与视觉流畅性。

在使用 Winit 作为后端时，图形帧的重绘（`Redraw`）通常由 Winit 内部事件循环自动调度和触发，合成器只需在接收到相关事件时进行相应处理即可。而在 TTY 模式下，由于缺乏事件驱动的图形系统，帧重绘的时机需要由合成器显式控制。

此时，帧的提交与更新应与显示器的刷新周期保持同步，以避免画面撕裂等问题。具体而言，系统需依据显示器的垂直刷新信号（VSync）安排绘制操作，确保在每次垂直同步前完成一帧内容的渲染与提交。这一过程通常通过监听 DRM 提供的 vblank 事件或结合显示管线的 page flip 回调机制实现，以实现精准的帧时控制与稳定的帧率输出。

在 `device_added()` 函数中，合成器通过 `handle.insert_source()` 向事件循环中注册了一个来自 DRM 后端的事件源（notifier）。该事件源将监听 DRM 的异步事件，并在事件发生时回调提供的闭包函数。

```rust
    let registration_token = self
        .handle
        .insert_source(
            notifier,
            move |event, metadata, data: &mut AnvilState<_>| match event {
                DrmEvent::VBlank(crtc) => {
                    profiling::scope!("vblank", &format!("{crtc:?}"));
                    data.frame_finish(node, crtc, metadata);
                }
                DrmEvent::Error(error) => {
                    error!("{:?}", error);
                }
            },
        )
        .unwrap();
```

- 当监听到 `DrmEvent::VBlank(crtc)` 时，说明目标显示管线（crtc）已进入 VBlank 阶段，合成器此时调用 `data.frame_finish(node, crtc, metadata)`，完成当前帧的收尾工作。该函数通常用于执行页面翻转（page flip）、释放缓冲区、启动下一帧绘制等操作。

```rust
    fn frame_finish(&mut self, dev_id: DrmNode, crtc: crtc::Handle, metadata: &mut Option<DrmEventMetadata>) {
        ...
        let submit_result = surface
            .drm_output
            .frame_submitted()
            .map_err(Into::<SwapBuffersError>::into);

        ...

        if schedule_render {
            ...
            // draw next frame
            self.handle
                .insert_source(timer, move |_, _, data| {
                    data.render(dev_id, Some(crtc), next_frame_target);
                    TimeoutAction::Drop
                })
                .expect("failed to schedule frame timer");
        }
    }
```

`frame_submitted()` 函数的核心作用是标记当前帧已提交，并进行帧缓冲的轮转管理。该函数必须在接收到对应 DrmDevice 的 VBlank 事件之后调用，否则内部的 swapchain（帧缓冲队列）将因缺乏释放而耗尽缓冲区，导致渲染阻塞。函数首先将 pending_frame 移交为 current_frame，如果此时已有等待提交的 `queued_frame`，则立即触发一次提交。该流程确保帧缓冲持续流转、资源按需释放，并返回与提交帧相关联的用户数据。

```rust
    /// Marks the current frame as submitted.
    ///
    /// *Note*: Needs to be called, after the vblank event of the matching [`DrmDevice`](super::DrmDevice)
    /// was received after calling [`DrmCompositor::queue_frame`] on this surface.
    /// Otherwise the underlying swapchain will run out of buffers eventually.
    #[profiling::function]
    pub fn frame_submitted(&mut self) -> FrameResult<Option<U>, A, F> {
        if let Some(PendingFrame { mut frame, user_data }) = self.pending_frame.take() {
            std::mem::swap(&mut frame, &mut self.current_frame);
            if self.queued_frame.is_some() {
                self.submit()?;
            }
            Ok(Some(user_data))
        } else {
            Ok(None)
        }
    }
```

在 `render_surface()` 中，若当前帧成功完成渲染，则会调用 `queue_frame()` 将帧提交至 `drm_output`，并附带输出的呈现反馈信息。这一操作标志着下一帧的渲染准备工作已完成，并进入等待显示的阶段。结合此前的 `frame_submitted()` 与 VBlank 驱动的回调机制，整个渲染循环就此闭环：

> 渲染 → 提交 → 等待 VBlank → 标记提交 → 准备下一帧，持续驱动合成器稳定输出画面。

```rust
#[allow(clippy::too_many_arguments)]
#[profiling::function]
fn render_surface<'a>( ... ) -> Result<(bool, RenderElementStates), SwapBuffersError> {
    ...
    if rendered {
        let output_presentation_feedback = take_presentation_feedback(output, space, &states);
        surface
            .drm_output
            .queue_frame(Some(output_presentation_feedback))
            .map_err(Into::<SwapBuffersError>::into)?;
    }

    Ok((rendered, states))
}
```