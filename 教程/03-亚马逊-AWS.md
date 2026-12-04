# 亚马逊 AWS：$200 抵扣金与 Lightsail（附区域锁解锁）

> 视频教程：https://youtu.be/tprhiXGYLho

## 能拿到什么

2025 年 7 月改版后的新版免费账户：

- **$100 注册抵扣金** + **$100 探索任务抵扣金**（5 个新手任务各 $20：Budgets、DynamoDB、Lambda、Aurora/RDS、Bedrock，半小时能做完）
- 抵扣金有效期 **12 个月**（从注册日起算）
- 账户结构是新版的 Organization 模式：一个**管理账户**（持有抵扣金）+ 项目账户。**在成员账户的账单页查不到抵扣金是正常结构**，要去管理账户看 Credits 页
- 推荐用法：Lightsail $7/月档（1 GB / 2 核 / 40 GB SSD / 2 TB 月流量）开两台（东京 + 俄勒冈），$168/年，正好被抵扣金覆盖

## 第一步：Free plan 的限制与升级

注册入口：**https://aws.amazon.com/free/**

- 注册资料提示：姓名、地址填真实信息；地址的街道、楼栋、房号用**拼音/英文**书写（美国厂商的地址校验器普遍不认中文字符，举例：`No. 123 Renmin Road, Yuzhong District`），邮编填真实邮编，持卡人信息与注册资料保持一致
- 免费套餐（Free plan）下，Lightsail 只能在**注册时分配的初始区域**（如悉尼 ap-southeast-2）建机，其他区域一律 403
- 要解锁：先升 **Paid plan**，再激活 **Advanced features（高级功能）**（在 AWS Settings / 项目页操作，过程中有邮箱验证码，本人完成）
- 注意代价：激活高级功能会**删除**注册时自带的 $20/月支出限额且不可恢复。激活后请确认有一道 AWS Budgets 预算告警兜底（建议 $10/月，三条阈值：实际 85%、预测 100%、实际 100%，发常用邮箱）

## 第二步：403 的真凶 —— SCP 区域锁（本篇重点）

升完 Paid、激活完高级功能后，东京/俄勒冈建机页**大概率仍然 403**，报错是 `Incomplete AWS registration`，页面暗示“等 24 小时激活”。**这是误导**，实测结论：

- 不是配额问题（Service Quotas 里 Lightsail 配额正常，实例配额是 4）
- 不是邮箱未验证（补验证后依旧 403）
- 不是等时间能解决（超过 24 小时依旧）
- 提客服工单可以，但没必要——**真因在账户的组织策略里**：

新版注册会给你的 Organization 出厂挂一条服务控制策略（SCP）：

> **AdvancedModeRegionRestrictionSecurityControlPolicy**（挂在组织 Root 上）

它的 JSON 里有三道锁：

1. **RegionFloor**：只放行初始区域 + us-east-1 + us-west-2，名单外区域（如东京 ap-northeast-1）的所有操作显式拒绝
2. **UsWest2Partitional**：us-west-2 内只放行少数服务的部分操作，Lightsail 只准 `Get*` 查看类，`CreateInstances` 被拒（表现：俄勒冈能看不能建）
3. **UsEast1Partitional**：us-east-1 也只放行一份白名单操作

**解法**（在管理账户操作，需账户主本人确认）：

1. 打开 AWS Organizations → Policies → Service control policies
2. 找到 `AdvancedModeRegionRestrictionSecurityControlPolicy`
3. 在它的 Targets 页把它从 Root **分离（Detach）** —— 策略本身不要删，随时可挂回；组织里的 `FullAWSAccess` 和几条 Budgets 熔断 SCP 不要动
4. 分离后几十秒生效，各区域立即解锁

还有第二道小锁：如果分离 SCP 后控制台里还是看不到东京，去控制台 **Unified Settings（统一设置）→ 区域**，把 ap-northeast-1 勾进“可见区域”（新账户默认只勾了 3 个区）。这是控制台显示层的限制，和 SCP 是两回事，两个都要处理。

## 第三步：Lightsail 建机要点

先说**为什么选东京和俄勒冈，而不是默认的悉尼和弗吉尼亚**：

- **悉尼（ap-southeast-2）**是新账户的初始区域，免费套餐只能在这儿开 — 但它在南半球，从中国过去路由绕、延迟高，只适合当注册的起点，不适合当主力
- **弗吉尼亚（us-east-1）**是另一个默认可见的美国区，在美国东海岸 — 从中国访问要横穿整个美国再跨太平洋，美区里离中国最远
- **东京（ap-northeast-1）**：离中国最近的大区，延迟最低，实测速度第一梯队 — 当主力
- **俄勒冈（us-west-2）**：美国西海岸，是美区里离亚洲最近的，线路质量好（实测 Netflix 可跑 130 Mbps）— 当美国落点和备份

原则和甲骨文一样：**亚洲近场优先，美西次之，美东和南半球别当主力。**

- 规格选 $7 档（1 GB / 2 vCPU / 40 GB / 2 TB），系统 Ubuntu 24.04 LTS，选双栈（Dual-stack）拿到公网 IPv4 + IPv6
- 每台绑一个**静态 IP**（绑定状态下免费）
- **防火墙坑**：Lightsail 默认只放行 80（HTTP）和 22（SSH），**443 默认不开**。要跑 HTTPS 或其他 443 服务，去实例的 Networking 页手动加 TCP 443（和需要时的 UDP 443）
- 流量口径：2 TB/月为进出合并额度，超量只对出站收费（$0.09/GB，多数区域）

## 账单防护与口径

- AWS Budgets 的成本口径默认**排除 Credit 和 Refund** — 也就是说预算按**抵扣前**的成本算。$14/月的两台机器会把 $10 预算顶爆、每月发告警邮件，这是口径问题不是真超支（钱由抵扣金付）。介意噪音就把预算抬到略高于固定月费（如 $15），让它只在真有异常消费时响
- 抵扣金到期（注册满 12 个月）前，记得决定机器去留：继续用就是 $14/月实付，或降到 $5 档（0.5 GB / 20 GB / 1 TB）续命
