# BLKT Plugin Developer Documentation

欢迎使用 **BLKT** 插件开发文档。

BLKT 是基于 Qt 6 和 C++17 开发的轻量级 Bilibili 直播机器人内核。它采用 Headless 运行模式，提供消息接收、礼物事件处理、礼物信息查询和受权限控制的弹幕发送能力。

本项目支持使用原生 JavaScript 编写插件，无需安装 Node.js、npm 或其他第三方运行环境。

## 文档导航

- [[快速开始](https://github.com/aaayQwQ/blkt/wiki/Quick-Start)](Quick-Start)
- [[插件 API 参考](https://github.com/aaayQwQ/blkt/wiki/Plugin-API)](Plugin-API)
- [[事件与数据结构](https://github.com/aaayQwQ/blkt/wiki/Events-and-Data)](Events-and-Data)
- [[权限与安全模型](https://github.com/aaayQwQ/blkt/wiki/Permissions-and-Security)](Permissions-and-Security)
- [[示例插件](https://github.com/aaayQwQ/blkt/wiki/Examples)](Examples)
- [[故障排查](https://github.com/aaayQwQ/blkt/wiki/Troubleshooting)](Troubleshooting)

## 核心特性

- Qt 6 + C++17。
- 原生 JavaScript 插件引擎（QJSEngine）。
- 消息与礼物事件监听。
- 礼物信息查询。
- 可选的弹幕发送权限。
- 插件白名单加载机制。
- 插件回调数量限制。
- 插件执行时间预算。
- 插件异常自动禁用。
- 不依赖 Node.js、npm 或外部 JavaScript 包管理器。

## 插件运行方式

插件以 `.js` 文件形式放置在程序运行目录下的 `plugins/` 目录中。

例如：

```text
BLKT/
├── blkt.exe
├── config.ini
└── plugins/
    ├── welcome.js
    ├── gift_counter.js
    └── keyword_reply.js
```

插件不会自动加载。必须通过启动参数显式授权。

## 重要说明

BLKT 插件运行在宿主进程内部。执行时间限制和 API 权限控制可以降低风险，但不构成操作系统级安全沙箱。

请仅加载你信任的插件。