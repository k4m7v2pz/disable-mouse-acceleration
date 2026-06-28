# disable-mouse-acceleration

在网吧 Windows 10 电脑上禁用鼠标加速度（增强指针精度）。

## 概述

我不喜欢各种操作系统中内置的光标加速度算法。Windows、Mac、GNU/Linux……装好系统后我总是第一时间关掉各种加速度功能，让鼠标移动距离和屏幕光标移动距离是等比的。网吧的电脑默认都是启用加速度算法，我不想每次都去点点点，所以弄了这个程序。

## 实现语言

| 语言 | 路径 | 说明 |
|---|---|---|
| C++ | `src/cpp/` | 编译后 < 1 MB，无需额外运行库，双击即用 |
| C# | `src/csharp/` | .NET 实现 |
| Python | `src/python/` | Python 实现，依赖 `ctypes` |

## 原理

通过 Windows API `SystemParametersInfo` 读取/设置鼠标参数，将加速度值（`mouseParams[2]`）设为 0，禁用 `SPI_SETMOUSE` 中的增强指针精度。

## 许可证

The Unlicense — 见 [LICENSE](./LICENSE) 文件。
