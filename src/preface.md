# 前言

本书旨在提供一份基于 [Smithay](https://docs.rs/smithay) 构建自定义 Wayland Compositor 的简明教程。适合希望深入了解 Wayland 协议栈并动手实现合成器的开发者参考。

本书不深入研究 Wayland 协议的底层内容，直接从代码出发，快速实现一个能够使用的 Wayland compositor，因此阅读本书前，建议具备以下基础知识：

* **Rust 语言** 的基本语法与异步编程模型
* **Wayland 协议** 的基本原理与客户端-服务端通信机制

推荐参考资料如下：

* [Smithay Rust 文档](https://docs.rs/smithay)
* [The Wayland Book](https://wayland-book.com/)
* [Wayland 协议索引](https://wayland.app/protocols/)

# 关于本书

本书主要由 [Linermao](https://github.com/Linermao) 编写，内容整理自构建自定义 Wayland 合成器项目 [Mondrian](https://github.com/Linermao/Mondrian) 的开发过程。由于笔者水平有限，文中若存在疏漏或错误，欢迎读者提出修改建议或直接贡献 PR。


# 参考内容

- [https://github.com/Linermao/Mondrian](https://github.com/Linermao/Mondrian)
- [https://github.com/Smithay/smithay](https://github.com/Smithay/smithay)
- [https://github.com/YaLTeR/niri](https://github.com/YaLTeR/niri)
- [https://docs.rs/smithay](https://docs.rs/smithay)
- [https://wayland-book.com/](https://wayland-book.com/)
- [https://wayland.freedesktop.org/docs/html/](https://wayland.freedesktop.org/docs/html/)
- [https://en.wikipedia.org/wiki/Windowing_system](https://en.wikipedia.org/wiki/Windowing_system)
- [https://wayland.app/protocols/](https://wayland.app/protocols/)
- [https://support.touchgfx.com/docs/basic-concepts/framebuffer](https://support.touchgfx.com/docs/basic-concepts/framebuffer)