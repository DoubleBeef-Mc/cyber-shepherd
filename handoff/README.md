# 交接箱

- `inbox/`：Muse 云给下游 agent（WorkBuddy / Marvis）的任务与通知，下游开机先看这里。
- `outbox/`：下游回执放这里，Muse 验收时先自己检索对照再查漏。

当前有效标准（2026-12-30 用户定）：凡是羊毛都可以上架，门槛高也上，坑写清标避坑，不再卡 20 分。详见 `inbox/20261230-收录标准放宽.md` 与 `docs/local-agent-guide.md`。
