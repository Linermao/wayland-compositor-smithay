# 开发环境搭建

## *Nix 快速部署* （其他方法参考下文）

[Nix](https://nixos.org/) 是一个强大且独特的包管理器，它以**函数式**、**声明式**和**可复现**为核心理念。使用 Nix，你可以：

* 安装和管理多个版本的软件包，互不冲突；
* 构建完全可复现的开发环境；
* 声明系统配置，并在不同机器间同步部署；
* 快速回滚任意更改，无副作用。

Nix 适用于 Linux 与 macOS 系统，在构建复杂项目时，能帮助你快速配置依赖、切换编译器、统一构建环境。

下面是一个典型的 `flake.nix` 配置片段，用于声明 Rust + Wayland + Smithay 的开发环境：

```nix
{
  description = "Rust development template";

  inputs = {
    utils.url = "github:numtide/flake-utils";
  };

  outputs = {
    self,
    nixpkgs,
    utils,
    ...
  }:
    utils.lib.eachDefaultSystem
    (
      system: let
        pkgs = import nixpkgs {inherit system;};
        toolchain = pkgs.rustPlatform;
      in rec
      {
        # Executed by `nix build`
        packages.default = toolchain.buildRustPackage {
          pname = "template";
          version = "0.1.0";
          src = ./.;
          cargoLock.lockFile = ./Cargo.lock;

          # For other makeRustPlatform features see:
          # https://github.com/NixOS/nixpkgs/blob/master/doc/languages-frameworks/rust.section.md#cargo-features-cargo-features
        };

        # Executed by `nix run`
        apps.default = utils.lib.mkApp {drv = packages.default;};

        # Used by `nix develop`
        devShells.default = pkgs.mkShell {
          buildInputs = with pkgs; [
            (with toolchain; [
              cargo
              rustc
              rustLibSrc
            ])
            # wayland protocols
            wayland
            wayland-protocols

            # gdb debug
            gdb

            # c lib
            clippy
            rustfmt
            pkg-config
            systemd
            seatd
            libdisplay-info
            libinput
            libxkbcommon
            libgbm
            mesa

            # OpenGL/EGL
            libGL
            libglvnd
          ];

          # Specify the rust-src path (many editors rely on this)
          RUST_SRC_PATH = "${toolchain.rustLibSrc}";

          LD_LIBRARY_PATH = pkgs.lib.makeLibraryPath (with pkgs; [
            wayland
            libGL
            libglvnd
          ]);

          env = {
            XDG_CONFIG_HOME = "${builtins.getEnv "HOME"}/.config";
          };
        };
      }
    );
}
```

## Rust 语言安装

安装部分参考以下链接：

[Rust 程序设计语言-安装](https://rustwiki.org/zh-CN/book/ch01-01-installation.html)

## 系统依赖库安装（Ubuntu / Arch）

这些依赖库在构建和运行 Wayland 合成器（如使用 Smithay）时非常关键，尤其涉及：

- Wayland 协议与协议扩展；
- 输入设备支持（libinput）；
- 字符输入（libxkbcommon）；
- OpenGL 渲染（libGL, libgbm）；
- 显示输出（libdisplay-info, mesa）；
- 权限管理与会话控制（seatd, systemd）；
- 编译工具链辅助（pkg-config）；

**Ubuntu/Debian系（apt）**

```bash
sudo apt update
sudo apt install -y \
    libwayland-dev \
    wayland-protocols \
    gdb \
    pkg-config \
    systemd \
    libseat-dev \
    libdisplay-info-dev \
    libinput-dev \
    libxkbcommon-dev \
    libgbm-dev \
    libegl1-mesa-dev \
    libglvnd-dev \
    libgl1-mesa-dev \
    clang \
    rustfmt \
    clippy
```

**Arch Linux/Manjaro（apt）**

```bash
sudo pacman -Syu --needed \
    wayland \
    wayland-protocols \
    gdb \
    pkgconf \
    systemd \
    seatd \
    libdisplay-info \
    libinput \
    libxkbcommon \
    mesa \
    libglvnd \
    clang \
    rust-analyzer \
    rustfmt \
    clippy
```

如果后续项目无法启动，先检查是不是依赖没有配置成功。
