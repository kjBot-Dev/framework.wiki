# 🗯 简介
kjBot 框架 —— 对接 CoolQ HTTP API 帮助 PHP 开发者快速构建命令响应式 QQ 机器人。  
为开始开发，请先安装 [酷Q](https://cqp.me/) 及其插件 [CoolQ HTTP API](https://github.com/richardchien/coolq-http-api)。

# ⚙️ 准备环境
1. 克隆/下载本项目到你的工作区
2. 将所有 `*.example` 文件去掉 `.example` 后缀。
3. 运行 `composer update` 生成自动载入文件。

# ⬇️ 框架处理流程
1. 接收事件上报
2. 插件处理事件
3. 模块处理消息事件
4. 插件捕获消息队列
5. 调用 API 发送消息队列中的消息

# 🚀 开始运行
将 CoolQ HTTP API 的上报地址对接你的 PHP 服务器地址（根路径设置为框架的 `public/index.php`），即可开始运行。

# 🛠 [开始编写模块包](../开始编写模块包)