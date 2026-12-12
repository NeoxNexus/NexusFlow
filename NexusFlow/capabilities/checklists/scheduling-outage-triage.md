# 调度断档排查清单（Scheduling Outage Triage）

> 来源：`cron-health-triage` 候选（W46 归因 → W50 验证通过后沉淀）
> 适用场景：cron 未按计划触发、或周报/周总结疑似"该来没来"。

## 0. 判定"是否断档"
- [ ] 查 cron `runs`（`openclaw cron runs <jobId>`）：对比 **最后一次成功执行时间** 与 schedule 预期
- [ ] 断档时长 > 2h 视为异常；> 24h 视为重大事件，直接进 §3 根因定位

## 1. 是"机器没开"还是"Gateway 没起"
- [ ] `last reboot` → 最近一次重启时间
- [ ] `last` → **重启后首次 GUI 登录时间**
  - 若"重启时间"远早于"首次登录时间"，且期间无 cron 执行 → **用户域 LaunchAgent 故障（本次即此类）**
- [ ] `uptime` → 当前连续在线时长，交叉验证

## 2. 是"进程没跑"还是"任务配置错"
- [ ] `launchctl list | grep openclaw` → 确认 `ai.openclaw.gateway` 是否在跑、PID
- [ ] `ls /Library/LaunchDaemons/ | grep openclaw` → 确认**有无系统级守护**
- [ ] `ls ~/Library/LaunchAgents/ | grep openclaw` → 确认部署层级（用户域 = 无 GUI 登录不自启）
- [ ] `~/.openclaw/logs/gateway.log` 按日期取序列 → 确认日志断点是否与断档时间吻合
  - 吻合 → 进程未运行（继续 §3）
  - 不吻合 → 任务本身有问题，转 §4

## 3. 根因定位（用户域 LaunchAgent）
- [ ] 确认 `NexusFlow/docs/gateway-launchdaemon.plist` 存在
- [ ] 执行 4 条 sudo 命令安装到 `/Library/LaunchDaemons/` + `launchctl bootstrap system`
- [ ] `launchctl bootout gui/$(id -u)/ai.openclaw.gateway` 停用户域实例（避免端口冲突）
- [ ] 验证标准：**重启后不登录 GUI**，`openclaw gateway status` 仍显示 running

## 4. 任务自身问题
- [ ] `cron list` 看 job 是否 `enabled`
- [ ] 看 `consecutiveErrors` / `lastRunStatus` 是否 error
- [ ] 用 `cron run <jobId>` 手动补跑一次，观察失败原因
- [ ] 补跑后确认交付物是否需要**合并补记**（例如本周一次性补记 W46~W50）

## 5. 收口
- [ ] 在周报/周总结中标注：断档区间、影响范围、已执行的补救动作
- [ ] 更新 `docs/experiment-tracker.md` 与 `docs/decision-log.md`
- [ ] 归档缺口同步更新（缺档周数）

## 已知盲区
- [ ] 承载能力的运行时（Gateway）本身可能长期不可用——**验证动作跑在会挂的宿主机上**，需独立的外部看门狗兜底
