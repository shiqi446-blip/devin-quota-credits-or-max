> 📚 网页版和其他 AI 订阅付款教程在合集站 [AI 订阅海外付款教程](https://shiqi446-blip.github.io/)（本篇：[网页版](https://shiqi446-blip.github.io/devin-quota-credits-or-max/)）

# Devin 额度用完了：等刷新、买 credits，还是升 Max？

> **先看用完的是哪一层。** Pro 只撞到日额度，等下一次刷新就行；周额度也空了，要么等下周，要么付费：偶尔超一点买 credits，天天超才值得升 Max。

任务跑到一半，Devin 会话停了，编辑器里的 Agent 也不接活。Settings 里同时摆着「Purchase on-demand usage」和「Upgrade」两个按钮，一个补几美元，一个每月 $200，选错了要么白花钱，要么明天又停。

## 第一步：分清日额度和周额度

打开 app.devin.ai 的 Settings → Usage & limits，看剩余额度和 credits 余额；用编辑器的，Devin Desktop 的用量表上还能看到什么时候刷新。

![Devin 额度用完怎么选：先看日额度还是周额度，再看超出的频率](./images/quota-decision.png)

- **Pro**：日、周两层额度。日额度比周额度的七分之一多，所以连着几天用满，周额度会提前见底。
- **Max**：只有周额度，没有每日上限。
- **Teams**：每个人没有单独的额度，$80 月费整笔变成团队共用的 credits，用完由管理员充值。

云端会话、命令行和 Devin Desktop 用的是同一份额度，在编辑器里跑多了，云端那边也会跟着停。

## 第二步：算一下补差价划不划算

credits 用多少扣多少，买了不过期：模型用量按 API 标价算，云端会话另计机器时间，通常只占一小部分。升 Max 则是马上补一笔差价：两档月费相差 $180，按本期剩余天数折算。以 30 天为一期估算，大约每剩一天 $6：

| 本期还剩 | 升 Max 约补 |
| --- | --- |
| 25 天 | $150 |
| 15 天 | $90 |
| 5 天 | $30 |

所以分界线很好记：看这几天 credits 平均每天扣多少，稳定高于 $6 才考虑升。官方只说 Max 的周额度「明显更大」，没有公布倍数，用完同样要再买 credits；刚过 $6 的，先用 credits 再看几天。

## 只忙这一个月：升上去，再预约降回来

![只忙一个月的做法：升级当天补差价，随后点降级，本期结束自动回到 Pro](./images/upgrade-then-downgrade.png)

升级在付款成功后立刻生效，降级要等本期结束。项目在本期内能收尾的话，升完 Max 就可以在 Settings → Plans 点 Pro 卡片上的 Downgrade，Max 仍能用到期末，下一期回到 Pro 的价格。忘了这一步，下期会按 $200 续费；项目要跨到下一期的先别点降级，不过下一期会整月收费，只多用几天不如改买 credits。

## 不花钱也能多撑一会儿

- 日常小改动换成 SWE 系列等低价模型，前沿模型留给难题；标着免费的模型在 Desktop 和命令行里不占额度。
- 一个会话只交代一件事，去掉用不上的上下文。速度更快的 fast、Ultrafast 版本扣得更多。
- 有 ChatGPT Go、Plus、Pro 或 Business 的，在 Settings → Connections 连上账号并打开「Use your ChatGPT plan」，GPT 模型的用量就算在 ChatGPT 套餐里（Business 要管理员先放行）。这招要趁额度没用完时开：云端会话的机器时间仍扣 Devin，Devin 的额度和 credits 都空了就启动不了。

## 用 Pink Card 付款

Pink Card 是 PinkWallet 旗下专为 AI 订阅设计的海外礼品卡（美元预付虚拟卡），运营方 Pink Wallet Technology Inc.。在 [pinkcard.cc](https://pinkcard.cc/?s=github&c=gh11) 选面值，支付宝扫码付款，不用注册，约 1–2 分钟卡号、有效期和 CVV 发到邮箱。费用：开卡 $10 + 3% 服务费（面值 $50 起，支付宝付人民币另加 3%），月费 $2.50，每笔扣款 $1；续充 $5 + 5%、最低 $25、5–10 分钟到卡，卡号不变。确定要长期用 credits 的，一次买够几天的量，比每天补几美元少付几次扣款费。

## 常见问题

**自动充值（auto-reload）要不要开？**
长任务不能中断的可以开，余额低于你设的门槛就会自动扣卡。预算卡得紧的先别开，手动买更容易控制总数。

**会话停了，之前的进度会丢吗？**
官方的说法是会话「暂停」，等额度刷新或买了 credits 再继续。暂停往往来得突然，平时让它勤提交到分支更稳妥。

**Devin 收预付卡吗？**
官方文档写的是接受主流信用卡和借记卡，其他方式因地区而异，没有单独说明预付卡。另外，自助订阅并非所有地区都开放，官方没有列出名单，下单前先确认自己的账户能打开付款页。

**订了 Max 又不想用，能退钱吗？**
条款写明付款一般不退；帮助文档说，订阅后还没开始使用的，可以申请退款。

规则按 2026-12-29 的 docs.devin.ai（Self-Serve Plans、Usage Quotas、Usage、Plans and Usage、Use Your ChatGPT Plan in Devin）、devin.ai/pricing 和 Cognition 服务条款；之后可能调整，以结账页为准。Pink Card 和 Devin、Cognition 没有官方关系。

---
<sub>维护：PinkWallet 旗下 Pink Card 团队。发现写错或过期，欢迎提 issue。</sub>
