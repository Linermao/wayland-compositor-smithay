# GPU 设备

在基于 DRM/KMS（Direct Rendering Manager / Kernel Mode Setting）的图形系统中，Wayland Compositor 需要首先找到一个合适的图形设备节点（GPU），以便用于后续的图像渲染和显示输出。

可以通过以下命令查看系统中可用的 GPU 设备节点（DRM 设备）：

```bash
ls /dev/dri/
```

常见结果可能包括：

- `/dev/dri/card0`：主 GPU 节点，用于 KMS（显示输出）
- `/dev/dri/renderD128`：Render 节点，仅用于图像渲染，无显示权限，通常供 mesa、vulkan 使用


```rust
    /*
     * Initialize the compositor
     */
    let primary_gpu = if let Ok(var) = std::env::var("ANVIL_DRM_DEVICE") {
        DrmNode::from_path(var).expect("Invalid drm device path")
    } else {
        primary_gpu(session.seat())
            .unwrap()
            .and_then(|x| DrmNode::from_path(x).ok()?.node_with_type(NodeType::Render)?.ok())
            .unwrap_or_else(|| {
                all_gpus(session.seat())
                    .unwrap()
                    .into_iter()
                    .find_map(|x| DrmNode::from_path(x).ok())
                    .expect("No GPU!")
            })
    };
    info!("Using {} as primary gpu.", primary_gpu);
```

初始化系统中的主 GPU，并依次注册所有可用的 DRM（Direct Rendering Manager）设备，确保图形合成器可以在多 GPU 环境中正确工作。

- 首先尝试从已选定的主 GPU（primary_gpu）获取其 Primary 类型的节点（一般用于显示输出），以便在多显卡环境下确保有渲染能力的 GPU 被优先初始化。
- 然后在 udev 后端提供的设备列表中查找与该主节点对应的设备，并调用 state.device_added 注册该主设备（完成内部初始化，如 GBM 设备、输出信息等）。
- 随后遍历系统中其余的 DRM 设备，跳过主设备后尝试逐个初始化它们，如果失败则输出错误信息并跳过。

```rust
    // We try to initialize the primary node before others to make sure
    // any display only node can fall back to the primary node for rendering
    let primary_node = primary_gpu
        .node_with_type(NodeType::Primary)
        .and_then(|node| node.ok());
    let primary_device = udev_backend.device_list().find(|(device_id, _)| {
        primary_node
            .map(|primary_node| *device_id == primary_node.dev_id())
            .unwrap_or(false)
            || *device_id == primary_gpu.dev_id()
    });

    if let Some((device_id, path)) = primary_device {
        let node = DrmNode::from_dev_id(device_id).expect("failed to get primary node");
        state
            .device_added(node, path)
            .expect("failed to initialize primary node");
    }

    let primary_device_id = primary_device.map(|(device_id, _)| device_id);
    for (device_id, path) in udev_backend.device_list() {
        if Some(device_id) == primary_device_id {
            continue;
        }

        if let Err(err) = DrmNode::from_dev_id(device_id)
            .map_err(DeviceAddError::DrmNode)
            .and_then(|node| state.device_added(node, path))
        {
            error!("Skipping device {device_id}: {err}");
        }
    }
```

在 `device_added()` 函数中，系统完成了对 DRM 设备的初始化流程。该过程包括通过文件描述符创建 `DrmDevice` 实例，并设置相应的事件通知机制，用于响应热插拔等显示事件。同时，还初始化了与 GPU 交互所需的 GBM（Generic Buffer Management）设备，用于后续的缓冲区分配与管理，确保图形渲染链中能够正确创建、导出及复用 DMA-BUF 缓冲区。

```rust
fn device_added(&mut self, node: DrmNode, path: &Path) -> Result<(), DeviceAddError> { 
    ...
    let (drm, notifier) = DrmDevice::new(fd.clone(), true).map_err(DeviceAddError::DrmDevice)?;
    let gbm = GbmDevice::new(fd).map_err(DeviceAddError::GbmDevice)?;
    ...
}
```

之后会进行一次 kick-off 处理，将此时已经链接的显示器初始化，这里由读者自行了解。 