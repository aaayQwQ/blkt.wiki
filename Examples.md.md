# Plugin Examples

本页面提供可直接参考的 BLKT 插件示例。

## 1. Welcome Plugin

文件：

```text
plugins/welcome.js
```

功能：接收聊天消息并输出日志。

```javascript
BLKT.on("message", function(event) {
    BLKT.log(
        "[Welcome] " +
        event.user +
        ": " +
        event.text
    );
});
```

## 2. Gift Counter

文件：

```text
plugins/gift_counter.js
```

功能：统计礼物事件数量。

```javascript
var totalGifts = 0;

BLKT.on("gift", function(event) {
    totalGifts += event.count;

    BLKT.log(
        "[GiftCounter] Total gifts: " +
        totalGifts
    );
});
```

## 3. Gift Information

文件：

```text
plugins/gift_info.js
```

功能：接收礼物事件并查询礼物目录。

```javascript
BLKT.on("gift", function(event) {
    var gift = BLKT.giftInfo(event.giftId);

    if (gift && gift.name) {
        BLKT.log(
            "[GiftInfo] " +
            gift.name +
            " | Price: " +
            gift.price +
            " | Coin: " +
            gift.coin_type
        );
    }
});
```

## 4. Keyword Reply

文件：

```text
plugins/keyword_reply.js
```

功能：检测关键词并发送弹幕。

```javascript
BLKT.on("message", function(event) {
    if (event.text.indexOf("你好") !== -1) {
        BLKT.sendMessage(
            "你好，欢迎来到直播间！"
        );
    }
});
```

启动时必须授予发送权限：

```powershell
.\blkt.exe --room 123456 --allow-plugin keyword_reply --plugin-send-message keyword_reply
```

## 5. Gift Notification

文件：

```text
plugins/gift_notification.js
```

功能：输出礼物赠送通知。

```javascript
BLKT.on("gift", function(event) {
    BLKT.log(
        "[Notification] " +
        event.user +
        " 赠送了 " +
        event.giftName +
        " x" +
        event.count +
        "，总价值：" +
        event.totalCoin
    );
});
```

## 6. Multiple Event Listener

文件：

```text
plugins/event_monitor.js
```

功能：同时监听聊天消息与礼物事件。

```javascript
BLKT.on("message", function(event) {
    BLKT.log(
        "[Message] " +
        event.user +
        ": " +
        event.text
    );
});

BLKT.on("gift", function(event) {
    BLKT.log(
        "[Gift] " +
        event.user +
        " -> " +
        event.giftName
    );
});
```

## 7. 开发建议

- 每个插件使用独立 `.js` 文件。
- 为插件选择有意义的文件名。
- 为日志添加插件名称前缀。
- 避免过长的回调。
- 尽量减少不必要的事件注册。
- 仅在必要时申请弹幕发送权限。
- 使用实际提供的 BLKT API，不要依赖 Node.js API。

以上示例均不需要 npm 或第三方 JavaScript 包。