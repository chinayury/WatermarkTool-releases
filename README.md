# 水印通 WatermarkTool · 程序包发布仓库

Windows 桌面屏幕水印工具，面向内网防泄密与数据溯源场景：在屏幕最上层叠加半透明水印，支持动态变量实时刷新、多显示器适配、条件显示策略、系统托盘常驻与授权管理。

> **本仓库仅提供构建产物（可执行程序包），源码不公开。**

## 下载

| 版本 | 程序包 | 说明 |
|---|---|---|
| 最新 | 见 [Releases](https://github.com/chinayury/WatermarkTool-releases/releases) | 正式版（全功能）与免费版（基础水印功能） |

## 安装与启动

程序为 Windows x64 单文件绿色形态：

1. 从 Releases 下载对应程序包与 `.sha256` 校验文件；
2. 正式版文件名为 `Syt_Setup_<version>_Windows-x64.exe`，免费版为 `Syt_Free_<version>_Windows-x64.exe`；
3. 核对 SHA-256 后双击运行，无需解压或安装 Python；
4. 首次运行会在用户数据目录自动生成配置、试用与日志文件，不写入程序目录。

## 系统要求

- Windows 10 / 11
- 64 位系统
- 无需预装 Python 或运行库
- 程序当前未做数字签名，运行前请核对发布页中的 SHA-256 校验值

## 功能概览

- 文字/图片水印：字体、字号、颜色、角度、间距、描边、平铺行数全可调
- 动态变量：用户名、主机名、IP、MAC、日期时间，秒级刷新，支持自定义变量
- 在线/离线双模板：断网自动切换水印文案
- 条件显示策略：进程策略（仅受控软件前台时显示）、网段策略（仅白名单内网显示），异常时 fail-safe 显示
- 多显示器逐屏覆盖，热插拔与分辨率变化即时重排
- 点击穿透、自由拖动定位、全局热键、托盘常驻、开机自启
- 截图工具审计、暂停定时恢复、安全锁（PBKDF2 + 重置令牌）
- 二维码工坊：八类内容模板，PNG/JPG/PDF 输出

## 许可协议

GNU Affero General Public License v3.0 or later（AGPL-3.0-or-later），详见 [LICENSE](LICENSE)。

开发者：智维ITMSKY ｜ 版权：Copyright (C) 2026 智维ITMSKY ｜ 官网：http://www.itmsky.com

## 问题反馈

请在本仓库提交 [Issue](https://github.com/chinayury/WatermarkTool-releases/issues)，或使用程序内「问题反馈」功能。
