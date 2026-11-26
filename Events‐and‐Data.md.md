<html>
<body>
<!--StartFragment--><h1><span>Events and Data Structures</span></h1><p><span>本页面介绍 BLKT 插件能够接收到的事件及其数据结构。</span></p><h2><span>1. Message Event</span></h2><p><span>事件名称：</span></p><pre><code><span>message</span></code></pre><p><span>注册方式：</span></p><pre><code><span>BLKT.on("message", function(event) {
    // Handle message
});</span></code></pre><h3><span>数据结构</span></h3><pre><code><span>{
    roomId: "123456",
    user: "ExampleUser",
    text: "Hello BLKT!",
    timestamp: 1760000000
}</span></code></pre><p><span>字段说明：</span></p>
字段 | 类型 | 说明
-- | -- | --
roomId | String | 直播间 ID
user | String | 用户名
text | String | 消息内容
timestamp | Number | 事件时间戳

<p><span>其中：</span></p><ul><li><p><code><span>giftId</span></code><span> 使用字符串。</span></p></li><li><p><code><span>totalCoin</span></code><span> 使用字符串。</span></p></li><li><p><code><span>count</span></code><span> 使用数值。</span></p></li><li><p><code><span>coinType</span></code><span> 表示礼物使用的货币类型。</span></p></li></ul><h3><span>示例</span></h3><pre><code><span>BLKT.on("gift", function(event) {
    BLKT.log(
        "[Gift] " +
        event.user +
        " -&gt; " +
        event.giftName +
        " x" +
        event.count
    );
});</span></code></pre><h2><span>3. 查询礼物信息</span></h2><p><span>可以通过 </span><code><span>BLKT.giftInfo()</span></code><span> 查询礼物目录。</span></p><pre><code><span>BLKT.on("gift", function(event) {
    var gift = BLKT.giftInfo(event.giftId);

    if (gift &amp;&amp; gift.name) {
        BLKT.log(
            "Gift catalog name: " +
            gift.name
        );
    }
});</span></code></pre><h2><span>4. 事件处理建议</span></h2><p><span>建议：</span></p><ol start="1"><li><p><span>尽量缩短事件回调的执行时间。</span></p></li><li><p><span>避免在回调中执行复杂计算。</span></p></li><li><p><span>不要无限递归。</span></p></li><li><p><span>避免大量日志输出。</span></p></li><li><p><span>对外部事件数据进行必要的验证。</span></p></li><li><p><span>不要假设所有字段始终具有预期内容。</span></p></li></ol><h2><span>5. 事件执行限制</span></h2><p><span>当前版本：</span></p><ul><li><p><span>每个插件每种事件最多注册 8 个回调。</span></p></li><li><p><span>单次事件分发最多执行 64 个回调。</span></p></li><li><p><span>事件分发共享执行预算为 250 ms。</span></p></li><li><p><span>连续三次回调异常会导致插件被禁用。</span></p></li><li><p><span>回调成功后，连续失败计数会重置。</span></p></li></ul><p><span>事件执行预算属于宿主的运行保护机制，并不意味着插件具备独立进程隔离。</span></p><!--EndFragment-->
</body>
</html>