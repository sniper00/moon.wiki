# 开发环境搭建

## 安装IDE

moon框架层API基本都有代码注解, 推荐使用 vscode 获得代码提示能力。安装 [vscode](https://code.visualstudio.com/) 并安装 [lua-language-server插件](https://marketplace.visualstudio.com/items?itemName=sumneko.lua)。

## 快速开始

[点击下载预编译版本](https://github.com/sniper00/moon/releases/tag/prebuilt), 
这里提供了 windows, linux, macos(arm版) 下的预编译文件，用于学习使用。

## 编译

#### 1. 安装支持 C++23 的编译器(vs2022 17.5+, gcc 13+, clang 16+) support C++23

#### 2. `moon` 使用 `premake5` 作为跨平台构建工具, 安装并放到可执行文件搜索目录 (Linux/Macos 的 `PATH`, windows 的 `Path` 环境变量)

- `premake5` 下载链接：[https://premake.github.io/download](https://github.com/premake/premake-core/releases/tag/v5.0.0-beta2)

- 在 MacOS 下可以直接使用 `brew install premake` 安装

#### 3. Clone moon 源码

```shell
git clone --recursive https://github.com/sniper00/moon.git
```

#### 4. 编译

```shell
# premake5 build # Build Debug 版本
premake5 build --release
```

或者编译并运行

```shell
premake5 run --release example/test/main_test.lua
```

**编译完成后可执行文件路径在 `build/bin/Release/` 或者 `build/bin/Debug/` 目录下**