# Troubleshooting

本页面汇总 BLKT 插件开发与运行过程中常见的问题。

## 1. 插件没有加载

### 可能原因

- 没有使用 `--allow-plugin`。
- 插件 ID 与文件名不匹配。
- 插件文件不在 `plugins/` 目录中。
- 文件名不符合命名规则。
- 插件数量超过限制。
- 文件大小超过 512 KiB。
- 文件编码不是有效 UTF-8。
- 插件文件路径检查失败。

### 解决方法

确认目录结构：

```text
BLKT/
├── blkt.exe
└── plugins/
    └── welcome.js
```

确认启动参数：

```powershell
.\blkt.exe --room 123456 --allow-plugin welcome
```

## 2. sendMessage 返回 false

### 可能原因

- 没有授予发送权限。
- 插件 ID 未加入 `--plugin-send-message`。
- 尚未登录。
- 直播间尚未连接。
- 当前房间与目标房间不匹配。
- 发送频率受到限制。
- 消息内容为空或无效。

### 解决方法

使用：

```powershell
.\blkt.exe --room 123456 --allow-plugin welcome --plugin-send-message welcome
```

检查插件 ID 是否完全一致。

## 3. giftInfo 返回空数据

### 可能原因

- 礼物 ID 不存在。
- 礼物目录尚未加载。
- 当前礼物目录中没有该礼物。
- 尚未完成登录或直播间连接。

### 解决方法

```javascript
var gift = BLKT.giftInfo("31036");

if (gift && gift.name) {
    BLKT.log(gift.name);
} else {
    BLKT.log("Gift information unavailable.");
}
```

## 4. 插件运行后自动禁用

### 可能原因

- JavaScript 回调连续发生异常。
- 回调执行超出时间预算。
- 插件存在无限循环。
- 插件执行了过于复杂的计算。

### 解决方法

检查 JavaScript 语法。

为事件回调增加必要的数据验证。

避免无限循环和递归。

减少不必要的计算。

## 5. 事件没有触发

### 检查事项

- 事件名称是否正确。
- 是否使用 `message` 或 `gift`。
- 插件是否成功加载。
- 是否已经连接直播间。
- 是否已经收到对应类型的 Bilibili 事件。

正确示例：

```javascript
BLKT.on("message", function(event) {
    BLKT.log("Message received.");
});
```

错误示例：

```javascript
BLKT.on("chat", function(event) {
    BLKT.log("Message received.");
});
```

当前 API 不支持 `chat` 事件名称。

## 6. 插件提示注册失败

### 可能原因

- 事件名称不受支持。
- 单个插件该事件的回调数量超过 8 个。
- 当前事件注册操作失败。

建议每种事件只注册必要数量的回调。

## 7. 为什么不能使用 require()？

BLKT 使用 Qt QJSEngine 执行插件。

它不是 Node.js 运行环境。

因此不能默认使用：

```javascript
require("some-package");
```

也不能直接使用 npm 安装的第三方模块。

## 8. 为什么不能直接读取文件？

当前 BLKT 插件 API 没有向插件公开通用文件系统访问接口。

插件应通过 BLKT 已公开的 API 与宿主交互。

## 9. 为什么插件不能直接发送网络请求？

当前公开插件 API 没有提供通用网络请求接口。

不要假设存在 `fetch()`、Node.js 网络模块或其他未公开接口。

## 10. 获取帮助

提交问题时建议附带：

- BLKT 版本。
- 操作系统。
- 插件文件名。
- 启动命令。
- 相关日志。
- 最小可复现代码。

请勿公开 Cookie、Access Token 或其他账号认证信息。