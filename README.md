# DeepSeek 纯聊天客户端（非官方）

一个极简的 DeepSeek 纯聊天桌面客户端，套壳网页版 https://chat.deepseek.com ，打开即聊。

**非官方声明**：本项目与 DeepSeek 官方无关，只是把网页版装进一个独立窗口。DeepSeek 名称与鲸鱼图标归其权利方所有。

## 特点

- 纯聊天：没有智能体、不读写本地文件、不跑命令
- 不用填密钥、不用另外付费，用自己的 DeepSeek 账号登录即可
- 登录状态保存在本机，关掉重开不用重复登录
- 聊天记录在 DeepSeek 服务器端，本机只存登录状态和缓存

## 下载

到 Releases 页下载对应版本：

- Mac 版：`DeepSeek-Chat-macOS.zip`，解压后把应用拖到「应用程序」或任意位置
- Windows 版：`DeepSeek-Chat-Windows.exe`，双击安装

## 首次打开说明

- Mac 版为自签名：首次打开请右键点应用选「打开」，或在「系统设置 - 隐私与安全性」里点「仍要打开」
- Windows 版未签名：SmartScreen 弹窗时点「更多信息」，再点「仍要运行」

## 源码

- `macos/`：Swift + WKWebView
- `windows/`：C# + WebView2

源码压缩包 `deepseek-chat-client-source.zip` 在仓库根目录。

## 作者

Qiulin
