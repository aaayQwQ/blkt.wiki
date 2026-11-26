<html>
<body>
<!--StartFragment--><h1><span>Permissions and Security</span></h1><p><span>BLKT 使用显式插件白名单与独立的弹幕发送授权机制。</span></p><h2><span>1. 插件白名单</span></h2><p><span>BLKT 不会自动加载 </span><code><span>plugins/</span></code><span> 目录下的所有脚本。</span></p><p><span>必须使用：</span></p><pre><code><span>--allow-plugin</span></code></pre><p><span>例如：</span></p><pre><code><span>.\blkt.exe --room 123456 --allow-plugin welcome</span></code></pre><p><span>只允许加载 ID 为 </span><code><span>welcome</span></code><span> 的插件。</span></p><h2><span>2. 默认权限</span></h2><p><span>允许加载的插件默认可以：</span></p><ul><li><p><span>接收聊天消息。</span></p></li><li><p><span>接收礼物事件。</span></p></li><li><p><span>查询礼物信息。</span></p></li><li><p><span>输出宿主日志。</span></p></li></ul><p><span>默认不能发送弹幕。</span></p><h2><span>3. 弹幕发送权限</span></h2><p><span>使用：</span></p><pre><code><span>--plugin-send-message</span></code></pre><p><span>授予指定插件发送弹幕的能力。</span></p><p><span>例如：</span></p><pre><code><span>.\blkt.exe --room 123456 --allow-plugin welcome --plugin-send-message welcome</span></code></pre><p><span>注意：</span></p><ul><li><p><span>发送权限必须对应已允许加载的插件 ID。</span></p></li><li><p><span>未列入发送权限列表的插件不能调用有效的发送操作。</span></p></li><li><p><span>不建议对不可信插件授予发送权限。</span></p></li></ul><h2><span>4. 插件资源限制</span></h2>
安全项目 | 限制
-- | --
最大插件数量 | 16
单个脚本最大大小 | 512 KiB
单插件每种事件最大回调数 | 8
单次事件最大回调数 | 64
事件执行预算 | 250 ms
日志最大长度 | 512 字符
弹幕最大长度 | 500 字符

<h2><span>5. 插件加载安全检查</span></h2><p><span>宿主在加载插件时执行多项检查：</span></p><ul><li><p><span>插件 ID 格式验证。</span></p></li><li><p><span>插件数量限制。</span></p></li><li><p><span>文件大小限制。</span></p></li><li><p><span>UTF-8 编码验证。</span></p></li><li><p><span>拒绝包含 NUL 字节的脚本。</span></p></li><li><p><span>规范化文件路径。</span></p></li><li><p><span>路径必须位于插件目录内。</span></p></li><li><p><span>拒绝符号链接。</span></p></li></ul><h2><span>6. 异常处理</span></h2><p><span>当插件回调发生异常时，宿主会记录错误。</span></p><p><span>如果某个插件连续三次回调失败，宿主将禁用该插件。</span></p><p><span>回调成功后，连续失败计数会重置。</span></p><h2><span>7. JavaScript 执行保护</span></h2><p><span>BLKT 使用 Qt 的 QJSEngine 执行插件脚本。</span></p><p><span>宿主提供执行时间预算，并使用 QJSEngine 的中断机制处理超时。</span></p><p><span>但是必须明确：</span></p><p><strong><span>QJSEngine 插件不是操作系统级安全沙箱。</span></strong></p><p><span>插件运行在 BLKT 宿主进程内部，因此不能保证完全隔离恶意脚本，也不能保证阻止所有可能影响宿主线程的行为。</span></p><h2><span>8. 插件开发者安全建议</span></h2><ul><li><p><span>不要执行来源不明的插件。</span></p></li><li><p><span>不要向不可信插件授予发送弹幕权限。</span></p></li><li><p><span>不要将账号 Cookie 写入插件。</span></p></li><li><p><span>不要在日志中输出敏感认证信息。</span></p></li><li><p><span>不要假设事件数据一定可信。</span></p></li><li><p><span>避免长时间运行的计算。</span></p></li><li><p><span>避免大量创建事件回调。</span></p></li><li><p><span>对插件代码进行审查后再部署。</span></p></li></ul><h2><span>9. 最小权限原则</span></h2><p><span>建议根据实际需求授予权限。</span></p><p><span>例如，一个只统计礼物的插件：</span></p><pre><code><span>.\blkt.exe --room 123456 --allow-plugin gift_counter</span></code></pre><p><span>它不需要弹幕发送权限。</span></p><p><span>只有确实需要自动回复的插件才应该使用：</span></p><pre><code><span>--plugin-send-message</span></code></pre><!--EndFragment-->
</body>
</html>