# LaunchProxy

一个 Windows 下的轻量「启动代理 / 套壳启动器」。它自身是一个 GUI 程序（`WIN32` 子系统，无控制台窗口），启动时会把命令行参数原样透传，并按配置切换到指定工作目录、注入环境变量后拉起真正的目标程序。

构建阶段还会从目标程序（`EXE_FILE`）中提取图标、版本信息与清单，自动生成到 `win/` 目录，使生成的代理程序拥有与原程序一致的图标、公司名、产品名、版本号等元数据。

## 特性

- 无控制台窗口启动（`WIN32` 可执行文件），适合作为桌面程序的启动外壳
- 透传全部命令行参数给目标程序
- 支持相对工作目录，相对路径会基于代理程序所在目录解析
- 支持继承当前环境变量，并追加 / 覆盖自定义环境变量
- 构建时自动从目标 exe 提取：
  - 版本信息（公司名、版权、产品名、文件描述、文件 / 产品版本）→ `win/WinInfo.h`
  - 全部图标（PNG 与 DIB 格式，按尺寸去重并保留最优）→ `win/winLogo.ico`
  - 应用程序清单（视觉样式、UAC 级别、DPI 感知、系统兼容性声明）→ `win/winManifest.manifest`
- 静态链接 libgcc / libstdc++，产物无额外运行时依赖

## 目录结构

```
LaunchProxy/
├── CMakeLists.txt          # 主工程，定义代理程序 LauncherProxy
├── src/
│   ├── main.cpp            # 入口，仅调用 run()
│   └── info.hpp            # 启动配置（命令、工作目录、环境变量）与启动逻辑
├── extract/
│   ├── CMakeLists.txt      # 资源提取工具 extract
│   ├── extract.cpp         # 读取目标 exe 的版本信息 / 生成清单
│   └── extract_ico.hpp     # 从目标 exe 提取并写出 ICO 文件
└── win/
    ├── winRC.rc            # 资源脚本：图标 + 清单 + 版本信息
    ├── WinInfo.h           # 构建时生成，勿手动修改
    ├── winManifest.manifest# 构建时生成，勿手动修改
    └── winLogo.ico         # 构建时生成，勿手动修改
```

> `win/WinInfo.h`、`win/winManifest.manifest`、`win/winLogo.ico` 均为构建产物，已在 `.gitignore` 中忽略。

## 环境要求

- Windows（使用 Win32 API：`CreateProcessA`、资源 API、PowerShell）
- CMake 3.20 及以上
- 支持 C++17 的编译器，推荐 MinGW-w64 GCC（工程使用 `-static-libgcc` / `-static-libstdc++` 链接选项）
- 构建阶段可用的 `powershell.exe`（用于读取版本信息）

## 构建

1. 修改 `CMakeLists.txt` 中的目标程序路径：

```cmake
set(EXE_FILE "C:/test.exe")
```

2. 配置并编译：

```powershell
cmake -S . -B build -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=MinSizeRel
cmake --build build
```

产物为 `build/LauncherProxy.exe`。

构建流程说明：`extract` 是 `LauncherProxy` 的构建依赖（`add_dependencies`），其 `POST_BUILD` 阶段会执行自身，读取 `EXE_FILE` 指向的程序并生成 `win/` 下的三个资源文件；随后 `LauncherProxy` 通过 `win/winRC.rc` 把这些资源编译进最终 exe。

> 注意：`EXE_FILE` 必须真实存在，否则提取失败，生成的版本信息为空、图标缺失。

## 使用与配置

启动行为全部集中在 [src/info.hpp](src/info.hpp) 顶部的宏：

```cpp
// 目标程序命令（可写相对路径，基于代理程序所在目录解析）
#define PROGRAM_COMMAND "1.exe"

// 工作目录（"." 表示代理程序所在目录）
#define PROGRAM_WORKING_DIR "."

// 是否继承当前进程环境变量
#define PROGRAM_INHERIT_ENV true

// 追加 / 覆盖的环境变量，格式为 { 名称, 值 }
#define PROGRAM_ENV_VARS \
    {  {"PATH", "D:\\test;"}  }
```

启动流程（见 [info.hpp](src/info.hpp#L96-L134)）：

1. 以 `argv[0]` 解析代理程序所在目录，作为相对路径的基准
2. 拼接 `argv[1..n]` 为附加参数，附加到 `PROGRAM_COMMAND` 之后
3. 相对工作目录基于代理程序目录解析为绝对路径
4. 构造环境块（可选继承 + 追加自定义变量）
5. 以 `CREATE_NEW_CONSOLE` 方式创建目标进程

## 资源提取原理

- 版本信息：通过 PowerShell 调用 `(Get-Item '<EXE_FILE>').VersionInfo` 读取字段，转换编码后写成 `#define` 宏
- 图标：以 `LOAD_LIBRARY_AS_DATAFILE` 方式加载 exe，枚举 `RT_GROUP_ICON` / `RT_ICON` 资源，识别 PNG 与 DIB（`BITMAPINFOHEADER`），按宽高去重后写出标准 ICO
- 清单：固定模板 + 目标程序的名称、版本、描述，包含 ComCtl32 v6 视觉样式、`asInvoker` UAC 级别、`PerMonitorV2` DPI 感知与 Win7~Win11 兼容声明

## 许可证

未指定。