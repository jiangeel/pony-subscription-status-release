# Pony Subscription Status

跨平台桌面托盘小工具，实时查看 **小马AI（[code-plan.pony.codes](https://code-plan.pony.codes)）** 套餐额度、第二窗口剩余量和下次重置时间。

基于 Tauri 2 构建，配置自持、隐私不外传。

> 📦 本仓库仅托管**安装包**，不包含源码。

## 功能

- 托盘常驻，主窗口展示当前套餐：总额度、已用、剩余、百分比、下次重置时间。
- 同时展示第二窗口（如有）的使用情况。
- 自定义刷新间隔（最低 60 秒），托盘菜单一键立即刷新。
- 到达额度阈值弹系统通知。
- 配置写入本机系统配置目录（权限 `0600`），不上传任何数据到第三方。

## 下载与安装

到 [**Releases**](https://github.com/jiangeel/pony-subscription-status-release/releases/latest) 下载对应平台的安装包：

- **macOS**（Apple Silicon + Intel 通用）：`PonySubscriptionStatus_x.y.z_universal.dmg`
- **Windows x64**：`PonySubscriptionStatus_x.y.z_x64-setup.exe`

> **首次打开的安全提示**（当前包未做代码签名）
>
> - **macOS**：双击提示“已损坏”或“无法验证开发者”时，在「访达」中右键 → 打开，或在系统设置 → 隐私与安全性中点击“仍然打开”。
> - **Windows**：SmartScreen 提示“未知发布者”时，点击「更多信息」→「仍要运行」。

## 配置

首次打开会显示配置表单，需要填写三个字段：

| 字段 | 说明 |
| --- | --- |
| Base URL | 站点根地址，默认 `https://code-plan.pony.codes` |
| 系统访问令牌 | 在站点「个人设置」中生成的系统访问令牌（**不是** `sk-...` API Key） |
| New-Api-User | 你的账号数字 ID，必须和系统访问令牌属于同一个账号 |

### 获取 New-Api-User

`New-Api-User` 就是你的 new-api 账号 `id`：

1. 登录 `https://code-plan.pony.codes`。
2. 进入个人设置页查看账号数字 ID；若未直接展示，在已登录页打开开发者工具 Console 执行 `localStorage.getItem("uid")`。
3. 把返回的数字填到桌面 App 的 `New-Api-User` 字段。

可选字段：

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| 刷新秒数 | 300 | 最低 60 秒 |
| 提醒节点 | 总额度 50/90%，第二窗口 50/70/90% | 到达阈值时弹系统通知 |

配置保存在：

- **macOS**：`~/Library/Application Support/PonySubscriptionStatusTauri/config.json`
- **Windows**：`%APPDATA%\PonySubscriptionStatusTauri\config.json`
- **Linux**：`~/.config/PonySubscriptionStatusTauri/config.json`

### 环境变量覆盖

| 环境变量 | 字段 |
| --- | --- |
| `PONY_SUBSCRIPTION_BASE_URL` | base_url |
| `PONY_SUBSCRIPTION_ACCESS_TOKEN` | access_token |
| `PONY_SUBSCRIPTION_USER_ID` | user_id |
| `PONY_SUBSCRIPTION_POLL_SECONDS` | poll_interval_seconds |

## 隐私

- 所有 HTTP 请求只发往用户配置的 Base URL（默认 `code-plan.pony.codes`）。
- 不上报任何遥测、不连接第三方服务。
- 访问令牌仅保存在本机配置文件，权限 `0600`（macOS / Linux）。

## License

[MIT](LICENSE) © Pony AI
