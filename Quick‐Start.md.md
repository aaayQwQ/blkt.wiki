<html>
<body>
<!--StartFragment--><h1><span>Quick Start</span></h1><p><span>本页面介绍如何创建、配置和运行第一个 BLKT 插件。</span></p><h2><span>1. 环境要求</span></h2><ul><li><p><span>BLKT 可执行程序。</span></p></li><li><p><span>Qt 6 / C++17 版本的 BLKT 构建。</span></p></li><li><p><span>任意文本编辑器。</span></p></li><li><p><span>不需要安装 Node.js。</span></p></li><li><p><span>不需要安装 npm。</span></p></li><li><p><span>不需要额外的 JavaScript 依赖。</span></p></li></ul><h2><span>2. 创建插件目录</span></h2><p><span>在 BLKT 程序所在目录创建：</span></p><pre><code><span>plugins/</span></code></pre><h2><span>3. 创建第一个插件</span></h2><p><span>创建文件：</span></p><pre><code><span>plugins/welcome.js</span></code></pre><p><span>输入以下代码：</span></p><pre><code><span>BLKT.on("message", function(event) {
    BLKT.log(
        "[Welcome] " +
        event.user +
        ": " +
        event.text
    );
});</span></code></pre><p><span>该插件会监听直播间聊天消息，并将用户名和消息内容输出到 BLKT 日志。</span></p><h2><span>4. 启动插件</span></h2><p><span>在 Windows 命令行执行：</span></p><pre><code><span>.\blkt.exe --room 123456 --allow-plugin welcome</span></code></pre><p><span>其中：</span></p><ul><li><p><code><span>123456</span></code><span> 是直播间 ID。</span></p></li><li><p><code><span>welcome</span></code><span> 是插件 ID。</span></p></li><li><p><span>插件 ID 对应文件名 </span><code><span>welcome.js</span></code><span>。</span></p></li></ul><p><span>注意：不要在 </span><code><span>--allow-plugin</span></code><span> 参数中添加 </span><code><span>.js</span></code><span> 后缀。</span></p><h2><span>5. 启用弹幕发送权限</span></h2><p><span>默认情况下，插件不能发送弹幕。</span></p><p><span>如果确实需要发送弹幕，必须显式授权：</span></p><pre><code><span>.\blkt.exe --room 123456 --allow-plugin welcome --plugin-send-message welcome</span></code></pre><p><span>不要随意向插件授予发送权限。</span></p><h2><span>6. 插件命名规则</span></h2><p><span>插件文件名必须满足以下规则：</span></p><ul><li><p><span>仅允许英文字母。</span></p></li><li><p><span>允许数字。</span></p></li><li><p><span>允许下划线 </span><code><span>_</span></code><span>。</span></p></li><li><p><span>允许连字符 </span><code><span>-</span></code><span>。</span></p></li><li><p><span>长度为 1 至 48 个字符。</span></p></li></ul><p><span>正则表达式：</span></p><pre><code><span>^[A-Za-z0-9_-]{1,48}$</span></code></pre><p><span>合法示例：</span></p><pre><code><span>welcome.js
gift_counter.js
keyword-reply.js
plugin123.js</span></code></pre><p><span>不合法示例：</span></p><pre><code><span>我的插件.js
my.plugin.js
hello world.js</span></code></pre><h2><span>7. 插件限制</span></h2><p><span>当前版本限制：</span></p>
项目 | 限制
-- | --
最大插件数量 | 16
单个插件最大文件大小 | 512 KiB
每个插件每种事件最大回调数 | 8
单次事件最大回调数 | 64
事件分发执行预算 | 250 ms

<h2><span>8. 下一步</span></h2><p><span>建议继续阅读：</span></p><ul><li><p><span>Plugin API：了解所有可用接口。</span></p></li><li><p><span>Events and Data：了解消息和礼物数据结构。</span></p></li><li><p><span>Permissions and Security：了解权限控制。</span></p></li><li><p><span>Examples：查看完整插件示例。</span></p></li></ul><!--EndFragment-->
</body>
</html>