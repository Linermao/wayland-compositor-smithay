# 从 TTY 启动后端（DRM/KMS 模式）

本章将会了解 Linux DRM/KMS 子模块的工作原理，真正的开始了解如何从字符界面，启动一个图形化界面。

为了不引入复杂的内容，我们这里以单显示器，单GPU为例做分析。

想要完成本章的内容，首先需要有一个带有 GPU 显卡的环境。

本章代码来源： [smithay/anvil](https://github.com/Smithay/smithay/tree/master/anvil)