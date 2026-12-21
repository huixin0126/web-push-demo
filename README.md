# WebPush 集成 Demo

EngageLab MTPush Web SDK 3.4.0 的网页集成示例。

## 文件

| 文件 | 作用 | 怎么接入 |
| --- | --- | --- |
| `webSdk.produce.min.3.4.0.js` | Web SDK，提供全局对象 `MTpushInterface` | 页面里用 `<script>` 引入 |
| `sw.produce.min.3.4.0.js` | Service Worker，在后台接收推送并弹出系统通知 | **不用引入**，和 index.html 放同一目录，SDK 初始化时按 `swUrl`（`./sw.produce.min.3.4.0.js`）自动注册 |
| `index.html` | Demo 页面（Lucky 7 风格） | — |
| `img/` | 活动海报 | 页面里引用，也可以做通知大图片 |
| `icon.png` | Lucky 7 图标，页面和标签页图标用 | 和 index.html 放同一目录 |
| `manifest.json` | PWA 配置（名称、图标、独立窗口），让浏览器可以安装 | `index.html` 里用 `<link rel="manifest">` 引入 |
| `icon-192.png` `icon-512.png` `icon-maskable-512.png` | PWA 图标 | `manifest.json` 里引用 |

## 整体流程

1. 页面加载 `webSdk`，先注册监听：`onMsgReceive`、`mtPush.onDisconnect` 等。
2. 调用 `MTpushInterface.init({ appkey, user_str, swUrl, ... })`。
3. SDK 用 AppKey 查询所属数据中心，再向服务器认证；服务器会检查**当前页面域名**是否等于控制台「网站集成」填写的域名。
4. 认证通过后建立 WebSocket 长连接（EngageLab 通道），得到 **RegistrationID**（`success` / `canGetInfo` 回调）。
5. SDK 注册 `sw.produce.min.3.4.0.js`，申请通知权限，订阅浏览器推送（浏览器通道），结果在 `webPushcallback` 回调。
6. 控制台按 RegistrationID / tags / alias / 全部用户推送：
   - 默认（`first_ospush`）：优先走浏览器系统通道，无效才走 EngageLab 通道。Service Worker 弹系统通知；页面开着时 `onMsgReceive` 也会收到（type 1）。
   - 走 EngageLab 通道（`mtpush` 等）：页面需要开着，`onMsgReceive` 收到（type 0）。
   - 页面关闭、浏览器开着：靠浏览器系统通道，Service Worker 弹系统通知。

## 演示场景

| 场景 | 推送方式 | 效果 |
| --- | --- | --- |
| 1 召回流失玩家 | 通知消息，按标签 `hx_inactive_7d`，跳转 `?page=gift` | 网页关着也能收到，点击领取回归礼包 |
| 2 圣诞活动 | 通知消息 + 大图片，跳转 `?page=event` | 点击打开活动页 |
| 3 限时活动 | 自定义消息 `[{"action":"live_event","name":"双倍奖金 · 30 分钟"},{"action":"set_jackpot","amount":8888888}]` | 没有通知，页面横幅和奖池马上变 |
| 4 圣诞宝箱 | 应用内消息，按钮跳转 `?page=box` | 页面内弹窗，点击后开宝箱 |
| 5 付款后发订单 | 先在商城购买，再按别名 `hx_player_1001` 推通知，跳转 `?page=order&id=订单号` | 点击打开这笔订单 |

跳转链接要写完整网址，例如 `https://huixin0126.github.io/web-push-demo/?page=gift`。
自定义消息还支持 `add_coins`、`add_gems`、`add_spins`（加 `amount`）和 `{"action":"set_vip","value":true}`。

点右上角 ⚙ 打开测试面板：RegistrationID、标签 / 别名、收到的消息、日志、重置游戏数据。

`setTagsAlias` 每次会覆盖设备原来的标签和别名，别名不能为空。
页面已开着时，默认点击策略只切回页面、不跳转，所以页面监听 Service Worker 的点击消息，自己打开对应内容。

## 运行

```powershell
python -m http.server 8080 --directory web-demo
```

先把 `index.html` 里的 `APPKEY` 改成你的 AppKey，再打开 `http://localhost:8080`。页面会自动初始化，RegistrationID 在测试面板里。

注意：控制台「网站集成」的域名必须和页面域名一致，否则初始化返回 **1007**。
官方文档要求使用 https 域名测试（离线推送不支持本地 / http 调试），所以完整测试需要把这个文件夹部署到一个 https 网站，并在控制台填写该域名。
