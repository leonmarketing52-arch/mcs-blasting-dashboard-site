# MCS Blasting Dashboard

给前台客服与营销团队使用的 Blasting 计划及成效 Dashboard，固定追踪：

- WA ManyChat
- Facebook
- Shopee—MY

## 直接使用

团队网址：

https://leonmarketing52-arch.github.io/mcs-blasting-dashboard-site/

网站可以公开访问，但使用者填写的数据只保存在自己的浏览器。请勿在 GitHub 代码或 CSV 文件中提交顾客个人资料。

## 主要功能

- 根据目标销售额、预计 AOV、转化率与目标 ROAS，倒推所需订单、Blasting 人数和最高预算。
- 记录每场活动的发送、送达、回复、订单、销售额与广告费。
- 自动计算 ROAS、AOV、CPA、转化率和目标达成率。
- 按日期及渠道筛选。
- CSV 导入、导出与备份。
- 适配电脑和手机。

## 团队使用方式

1. 打开 Dashboard，进入 **Blasting Planner**。
2. 输入活动目标和预计表现。
3. 点击 **加入执行记录**。
4. Blasting 完成后，在 **执行记录** 补上实际数据。
5. 回到 Dashboard 查看渠道表现。
6. 每周导出一次 CSV 作为备份。

## 计算口径

| 指标 | 公式 |
| --- | --- |
| ROAS | 实际销售额 ÷ 实际广告费 |
| AOV | 实际销售额 ÷ 实际订单 |
| 转化率 | 实际订单 ÷ Blast 发送人数 |
| CPA | 实际广告费 ÷ 实际订单 |
| 所需订单 | 向上取整（目标销售额 ÷ 预计 AOV） |
| 所需人数 | 向上取整（所需订单 ÷ 预计转化率） |
| 最高预算 | 目标销售额 ÷ 目标 ROAS |

## 渠道归因提醒

如果同一批 Meta 广告同时带来 WA ManyChat 与 Facebook 订单，管理层应合并两者查看整体 Meta ROAS，避免重复计算广告费。

## DEMO 数据

首次打开会显示 10 条模拟活动，用来展示 Dashboard 效果。它们不代表真实业绩。

- 在 **执行记录** 点击 **清空全部**，开始输入真实数据。
- 点击 **恢复 DEMO** 可以重新载入示例。

## 数据保存与团队协作

这是一个无后台数据库的静态网页：

- 数据保存在每位使用者自己的浏览器 localStorage。
- 不同电脑或浏览器之间不会自动同步。
- 清除浏览器数据可能会删除记录。
- 如需跨设备转移，请先导出 CSV，再在另一台设备导入。

如果团队需要多人共用同一份实时数据，下一阶段需要连接数据库和登录权限系统。

## 隐私与安全

即使 GitHub 仓库是 private，也不要提交：

- 顾客姓名、电话号码、地址或聊天记录
- WhatsApp / ManyChat 顾客名单
- GitHub Token、API Key、密码或验证码
- Meta、Shopee 或广告账户密钥
- 未脱敏的销售与医疗相关个人资料

本项目只应保存网页代码、空白模板、模拟数据和已脱敏的汇总数据。

## 维护

- 主分支：`main`
- 入口文件：`index.html`
- 维护者：`leonmarketing52-arch`
