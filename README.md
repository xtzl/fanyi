# 🌐 中英翻译官

DeepSeek 驱动的中英文互译单文件网页。浏览器直连 DeepSeek 官方接口，无需自建服务器，电脑关机、换网络都不影响使用。

**在线使用：https://xtzl.github.io/fanyi/**

## 使用方法
1. 打开网页，填入 DeepSeek API Key（sk- 开头），点「测试」确认可用
2. 输入内容，点「翻译」（或 Ctrl + Enter），自动检测中英文方向，也可手动指定
3. 可选模型：deepseek-chat（快速）/ deepseek-reasoner（深度思考）

## 隐私说明
- API Key 只保存在本设备浏览器中（localStorage），不会上传到任何服务器
- 翻译请求由你的设备直接发送到 DeepSeek 官方接口（api.deepseek.com）

## 本地使用
下载 index.html，用浏览器打开即可，完全不需要服务器。