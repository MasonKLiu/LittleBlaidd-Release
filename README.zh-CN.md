<p align="center"><img src="images/blaidd-avatar.png" width="128" alt="Blaidd"></p>

# LittleBlaidd（小布莱泽）— AI 桌面宠物使用说明

> **语言 / Languages**：[繁體中文](./README.md) ｜ **简体中文** ｜ [English](./README.en.md) ｜ [日本語](./README.ja.md) ｜ [한국어](./README.ko.md)  
> 平台：Windows 10 / 11 (x64)　｜　本仓库只提供安装包与使用说明，不含源代码。

## 下载

前往 **[Releases](https://github.com/MasonKLiu/LittleBlaidd-Release/releases/latest)** 下载：

| 文件 | 说明 |
| :--- | :--- |
| `LittleBlaidd_x.x.x_x64-setup.exe` | Windows 安装程序（已内置布莱泽角色） |
| `blaidd.lbchar` | 布莱泽角色模组包（重新安装或更新角色用） |
| `blaidd-onnx-cpu-en.lbvoice` | 布莱泽英文声音模型（可选，纯 CPU 即可）。GPT-SoVITS 高还原声音模型不公开发布。 |

## 快速上手

1. 运行安装程序，启动 **LittleBlaidd**，布莱泽会出现在屏幕右下角。
2. **左键点击**头／身体／巨剑会有反应；在头上**左右来回滑动**就是摸头（耳朵垂下、闭眼享受）。
3. **按住拖动**可移动位置；**右键**打开环形快捷菜单（聊天、衣柜、音乐律动、小睡、设置中心、退出）。
4. 鼠标停在角色附近会出现聊天输入栏；按 `Alt + Space` 或麦克风按钮可语音输入。
5. 设置中心左上角可把界面切换为简体中文。

## 安装声音模型与角色模组

- **`.lbvoice` 声音模型**：直接把文件**拖到桌面上的布莱泽身上**，或在「设置中心 → AI 与语音引擎」手动选择文件，安装后立即生效。
- **`.lbchar` 角色模组**：拖到布莱泽身上，或在「设置中心 → 角色与配件衣柜」点「选择角色模组包 (.lbchar)」。

## 连接 AI 聊天

在「设置中心 → AI 与语音引擎」：
- **Claude 订阅（推荐，免 API Key）**：安装 Claude Code 并在终端运行一次 `claude` 登录，然后点「一键连接我的 Claude 订阅」。
- 也支持 Google Antigravity（Gemini 订阅）、Gemini / OpenAI / Claude API Key、本机 Ollama / LM Studio。
- 用页面顶部的「AI 聊天测试」面板确认连接是否正常；所有 API Key 都加密保存在 Windows 凭据管理器。

## 常见问题

- **点不到布莱泽？** 可能开启了「完全穿透锁定」：点击系统托盘的小布莱泽图标取消勾选即可。
- **关闭视线追踪** 只会让他看向正前方，点击、摸头、右键与拖动仍可使用。
- 设置文件：`%APPDATA%\com.littleblaidd.desktop\app-settings.json`
