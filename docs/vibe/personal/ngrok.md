在没有服务器的情况下，可以使用以下免费方案来测试飞书机器人应用的交互功能：

## ngrok（推荐）
ngrok 是最简单、最常用的内网穿透工具，可以将本地服务暴露到公网。

**使用步骤：**

1. **注册 ngrok 账号**
   - 访问 https://ngrok.com/
   - 注册免费账号
   - 获取 Authtoken

2. **安装 ngrok**
   ```bash
   # Windows (使用 PowerShell)
   choco install ngrok
   
   # 或手动下载
   # 访问 https://ngrok.com/download 下载 Windows 版本
   ```

3. **配置 ngrok**
   ```bash
   ngrok config add-authtoken your_authtoken_here
   ```

4. **启动 ngrok**
   ```bash
   ngrok http 8100
   ```
   
   运行后会显示类似：
   ```
   Forwarding: https://1234-567-890-123.ngrok-free.app -> http://localhost:8100
   ```

5. **配置飞书回调地址**
   - 将 `https://1234-567-890-123.ngrok-free.app/callback` 填入飞书机器人的回调地址

6. **启动项目**
   ```bash
   python run.py
   ```

优点：

- 完全免费
- 使用简单
- 支持 HTTPS
- 无需域名

缺点：

- 免费版每次重启 ngrok 会更换域名（需要重新配置飞书）
- 有连接数限制

## 飞书机器人配置

1. 创建企业应用机器人，设置权限，主要包括收发群/私聊消息
2. 设置事件配置，包括请求回调地址、接收消息的事件
3. 设置回调配置，包括请求回调地址、交互方式如卡片
4. 可选，设置加密策略，主要是`Verification Token`

20260320：回调消息需要有challenge字段，如下

```python
   # 处理飞书 Challenge 验证（配置回调URL时使用）
   if 'challenge' in data:
       return {"challenge": data['challenge']}
```

## 企微消息推送

配置前须知

- 5.0 后原「群机器人」→「消息推送」
- 消息推送支持的格式: 文本、markdown(富文本)、图片（走势图）、图文卡片 / 文件 / 模板卡片
- 企微[智能机器人](https://open.work.weixin.qq.com/help2/pc/21703)(llm + rag, 或 API模式机器人，可对接自有模型), 与消息推送是两码事

配置步骤

1. 企业群设置 -> 消息推送 -> 添加并获取webhook
2. http请求(如urllib)往webhook发送调试文本

??? note "补充: 配置推个人微信" 

      调通后配置推个人微信

      1. 登录管理后台，电脑浏览器打开 https://work.weixin.qq.com/wework_admin/frame
      2. 左侧菜单最底部 → 我的企业 → 页面上方标签 微信插件
      3. 同一页面「邀请关注」区域有二维码，用个人微信「扫一扫」→ 关注。
      4. 确认生效: 个人微信 → 通讯录 → 出现「我的企业及企业联系人」（或直接出现企业名）→ 点进去能看到「全员群」和那个机器人。消息会以「企业微信」这个会话出现在微信聊天列表。