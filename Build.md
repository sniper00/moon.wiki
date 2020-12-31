
## 安装C++17编译器

### windows
安装 Visual Studio 2017+ 即可。如果需要离线安装，下面的命令是制作只包含C++的离线安装包,注意自己指定输出目录：
```
.\vs_community.exe --layout D:\vs2017offline --lang En-us --add Microsoft.VisualStudio.Workload.NativeDesktop --includeRecommended
```

### centos
- 安装```GCC 8.x```
```shell
yum install epel-release
yum install centos-release-scl-rh
yum install devtoolset-8-gcc devtoolset-8-gcc-c++
# 若要在启动的时候就生效，可以放置到~/.bashrc之中即可
source /opt/rh/devtoolset-8/enable
```

- 安装```clang```
```shell
yum install centos-release-scl-rh
yum install llvm-toolset-7.0-clang-devel llvm-toolset-7.0-clang-libs llvm-toolset-7.0-clang-tools-extra
# 若要在启动的时候就生效，可以放置到~/.bashrc之中即可
source /opt/rh/llvm-toolset-7.0/enable
```

### mac osx
安装```LLVM``` 9.0+版本:

MacOsX中Clang与LLVM版本对应关系
https://en.wikipedia.org/wiki/Xcode#Xcode_7.0_-

## 编译

- [获取最新的premake5](https://premake.github.io/download.html)。选择自己的平台，把下载好的`premake`可执行文件复制到源码中```premake5.lua```同级目录。

- windows
```shell
    # vs2017 or vs2019
    premake5.exe vs2017
    # 打开visual studio编译
```

- linux
```shell
    # 默认采用gcc编译，中括号表示可选项: clang
    ./premake5 gmake [--cc=clang]
    # 默认debug版本，中括号表示可选项: release版本
    make clean [config=release]
    make [config=release]
```

- macosx
```shell
    # 只支持使用clang编译
    ./premake5 gmake --cc=clang
    # 默认debug版本，中括号表示可选项: release版本
    make clean [config=release]
    make [config=release]
```


