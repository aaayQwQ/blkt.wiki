<html>
<body>
<!--StartFragment--><h1><span>Plugin API Reference</span></h1><p><span>BLKT 向 JavaScript 插件提供全局对象：</span></p><pre><code><span>BLKT</span></code></pre><p><span>插件只能使用宿主主动暴露的接口。</span></p><h2><span>1. BLKT.on(event, callback)</span></h2><p><span>注册事件监听器。</span></p><h3><span>参数</span></h3>
参数 | 类型 | 说明
-- | -- | --
event | String | 事件名称
callback | Function | 事件回调

<h2><span>6. 当前不提供的接口</span></h2><p><span>当前插件 API 不应假设存在以下功能：</span></p><ul><li><p><span>Node.js API。</span></p></li><li><p><span>npm 模块加载。</span></p></li><li><p><span>文件系统访问接口。</span></p></li><li><p><span>任意网络请求接口。</span></p></li><li><p><span>定时器接口。</span></p></li><li><p><span>任意操作系统命令执行接口。</span></p></li></ul><p><span>请仅使用 BLKT 实际提供的接口。</span></p><!--EndFragment-->
</body>
</html>