# 增量 PRD · 越南工厂 OA「会议与协同」模块增强

> 本文只描述**本次变更**，不重写模块全貌。未提及的能力（会议状态机、参会人快照、交付件审核、会前回顾、纪要双语、逾期扫描）按现状保留，不改造。

---

## 一、项目信息

| 项 | 内容 |
|---|---|
| Language | 中文（界面文案三语：zh / en / vi） |
| 技术栈（现状，不新增框架） | 后端 Fastify + PostgreSQL；前端 Vue3 + Element Plus；定时任务为 `cron.js` 自调度 |
| 迁移文件 | `server/sql/` 续号新增 `70_meeting_enhance.sql`（DDL）、`71_meeting_seed_series.sql`（种子）、一次性治理脚本 `tools/_meeting_cleanup_qa.mjs` |
| Project Name | `meeting_enhance_2026_11_17` |
| 环境约束 | 生产库；同实例内有 WMS 生产库，**禁止**跨库写入、禁止改既有字段类型、禁止大批量 DELETE |

### 原始需求复述

模块功能已完整（系列模板 / 状态机 / 参会人快照 / 会前回顾 / 决议与行动项 / 双语纪要 / 归档台账 / 两个定时任务 / 关系级权限），但 `meeting` 表 0 行，仅存 3 条自动化测试残留系列（`临时会议·QA隔离会-*`）。本次要让它**真正能被业务用起来**，并补齐 7 个缺口：

| # | 阶段 | 问题 | 现状证据 |
|---|---|---|---|
| 1 | 0 | 测试残留系列污染下拉框 | `meeting_series` 3 行，`enabled=TRUE`、`deleted_at IS NULL`，为 `createMeeting` 自动建"临时系列"逻辑残留 |
| 2 | 0 | 无真实业务系列模板 | 系列表无一条可用的例会模板 |
| 3 | 1 | 周期会议不自动生成 | `cycle_type` / `cycle_param` 已建模，全代码库无消费方（仅 `pickEnum` 校验） |
| 4 | 1 | 纪要只能参会人看 | `confirmMinutes` 只调 `notifyAttendees`；`isMeetingVisible` 无传阅分支 |
| 5 | 2 | 行动项无法转流程单 | `flow_instance` 已具备 `biz_system/biz_type/biz_key` 与在途唯一索引，无会议侧调用 |
| 6 | 2 | `upgrade` 空壳 | `handleReview` 仅 `UPDATE handle_type`，无任何副作用 |
| 7 | 3 | 无度量 | 无聚合查询、无 `meeting.done_at`，按"按期"无法计算 |

---

## 二、产品目标

**一句话**：在不改动既有会议流程的前提下，让 4 个真实例会系列从"系统自动预生成→排期→开会→纪要传阅→整改落地→升级催办→管理层看有效性"跑通一个完整闭环，上线 4 周内产生首批真实会议数据。

### 可量化成功指标（上线后按周复核）

| # | 指标 | 目标值 | 口径 |
|---|---|---|---|
| M1 | 例会真实启用率 | 上线 4 周内：生产周例会系列 ≥ 4 场、部门例会（制造部）≥ 4 场、月度质量分析会 ≥ 1 场、季度管理评审 ≥ 1 场，且这些会议的 `status` 进入 `minuted` 或 `closed` | 以 `meeting.status` 与 `planned_start` 计，排除 `auto_generated=FALSE` 的手工会与 `canceled` |
| M2 | 行动项按期完成率 | 上线 8 周后 ≥ 80% | 见 §7.6 精确定义 |
| M3 | 纪要传阅覆盖率 | 上线 8 周后，`minuted/closed` 且 `circulation_scope <> 'attendees'` 的纪要占比 ≥ 60% | 分母为全部已确认纪要 |

> 说明：不设"会议数量增长"类指标——本次的核心矛盾是"0 使用"，不是"用得不够多"。指标必须能证明「闭环真的转起来了」。

---

## 三、角色与权限

### 3.1 角色定义

| 角色 | 判定依据（现有代码） | 说明 |
|---|---|---|
| 系统管理员 | `user.isAdmin` | 全量 |
| 会议管理者 | 权限码 `meeting:manage`（现授予 admin / HR 系） | 可改期/取消/结束/关闭任意会议 |
| 系列维护者 | 权限码 `meeting:series` | 可增删改会议系列 |
| 主持人 | `meeting.host_id` | 单场会议负责人 |
| 记录人 | `meeting.recorder_id` | 纪要执笔 |
| 参会人 | `meeting_attendee.user_id` | 含 `observer`（列席，`required=FALSE`） |
| 被传阅部门成员 | 本次新增：`meeting_circulation` 命中其 `department_id`（含子部门） | 只读 |
| 管理层 | 建议新增权限码 `meeting:dashboard` | 度量看板；v1 为全厂视角 |

### 3.2 功能 × 角色矩阵

| 功能 | 管理员 | 会议管理者 | 系列维护 | 主持人 | 记录人 | 参会人 | 被传阅部门 | 管理层 |
|---|---|---|---|---|---|---|---|---|
| 查看本场会议（全量） | ✅ | ✅ | — | ✅ | ✅ | ✅ | ❌ | ❌ |
| 查看传阅纪要（只读） | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| 维护系列 / 周期参数 | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 确认/改期/取消/结束会议 | ✅ | ✅ | — | ✅（本人场次） | ❌ | ❌ | ❌ | ❌ |
| 填写/确认纪要 | ✅ | ✅ | — | ✅ | ✅ | ❌ | ❌ | ❌ |
| 设置纪要传阅范围 | ✅ | ✅ | — | ✅ | ✅ | ❌ | ❌ | ❌ |
| 查看传阅已读回执 | ✅ | ✅ | — | ✅ | ✅ | ❌ | ❌ | ❌ |
| 处理会前回顾（含"升级"） | ✅ | ✅ | — | ✅ | ❌ | ❌ | ❌ | ❌ |
| 行动项转流程单 | ✅ | ✅ | — | ✅ | ✅ | 仅本人负责/协办 | ❌ | ❌ |
| 查看度量看板 | ✅ | ✅ | — | ❌ | ❌ | ❌ | ❌ | ✅ |

> 被传阅部门成员的能力是**只读**：能看纪要、决议、行动项现状，不能录入、不能确认交付件、不能关闭事项、看不到交付件审核意见与关闭备注（`close_note`）。

---

## 四、用户故事与验收标准

### 阶段 0 · 数据治理与种子模板

**S0-1｜清理测试残留**
作为系统管理员，我希望新建会议的系列下拉里只出现真实业务系列，以便不会在"临时会议·QA隔离会-772528"上建第一场真实周例会。
- [ ] Given 执行治理脚本，When `meeting_series` 中 `name LIKE '临时会议·QA隔离会-%' AND deleted_at IS NULL`，Then 这些系列 `deleted_at` 非空且 `enabled=FALSE`，新建会议下拉不再出现（总数 0）。
- [ ] Given 治理前 dry-run，When 输出清单，Then 每行含 `id/name/关联会议数/关联事项数`，且**关联会议数 > 0 时脚本拒绝执行**并打印明细。
- [ ] Given 治理后自检，Then `SELECT count(*) FROM meeting WHERE deleted_at IS NULL` 与治理前一致（本场景应为 0）。

**S0-2｜QA 脚本自我清理**
作为测试工程师，我跑完 `tools/qa-meeting.mjs` 后库应恢复原样，以便我的测试不再污染生产库。
- [ ] Given 脚本正常结束或中途抛错或 Ctrl+C，When 退出，Then `finally` 中删除本次创建的 series/meeting/action/decision/review/submission/notification（按本次运行产生的 id 集合），并打印"已清理 N 项"。
- [ ] Given 脚本连续跑 3 次，Then `meeting_series` 行数与跑之前一致。
- [ ] Given 脚本运行前，Then 打印目标库 `host/dbname` 并要求非生产库（`sys_config.env <> 'prod'`）才继续，否则 `--force` 才执行。

**S0-3｜种子系列模板**
作为会议管理者，我希望系统预置 4 个例会模板，以便上线当天直接选模板建第一场会，而不是从空白表单开始配置周期、议程、参会范围。
- [ ] Given 迁移执行完毕，Then `meeting_series` 中存在 `code` 为 `OPS-WK / QA-M / MGMT-Q / DEPT-W` 的 4 条记录，`enabled=TRUE`，`cycle_type` 与 §7.1 表格一致。
- [ ] Given 打开某条种子系列，Then 默认议程条目 ≥ 4 条且带中文与越南语；预计时长、默认地点已填。
- [ ] Given 种子系列（`default_host_id` 为空），Then 列表页显示"未指派主持人"提示，且自动生成任务**不为它生成会议**（见 §7.2 前置条件），避免生成无人认领的会议。

### 阶段 1 · 周期生成与纪要传阅

**S1-1｜周期会议自动预生成**
作为会议管理者，我希望周例会按周期自动出现在"待排期"里，以便不用每周一手工建会、也不会因为忙而漏掉一周。
- [ ] Given `OPS-WK` 系列 `enabled=TRUE`、`cycle_param={weekday:1,time:'09:00'}`、`lead_days=14`，When 定时任务在周四 02:00 运行，Then 生成下周一 09:00 的 `draft` 会议，`auto_generated=TRUE`，标题含日期，主持/记录/参会人/议程从系列默认值**复制快照**。
- [ ] Given 同一任务当日重复运行 3 次，Then 该系列会议数不增加（幂等）。
- [ ] Given 已存在同系列同 `planned_start` 的未删除会议（无论手工或自动），Then 跳过不重复生成。
- [ ] Given 生成成功，Then 主持人收到站内信「例会待排期」，含"去排期"链接；`meeting_attendee.notify_status` 仍为 `pending`（未排期不惊动参会人）。

**S1-2｜排期后自动通知**
作为主持人，我希望点"确认排期"后系统按现有逻辑群发通知，以便我不必再逐个打电话。
- [ ] Given 一场 `draft` 且 `auto_generated=TRUE` 的会议，When 主持人点"确认排期"→ `scheduled`，Then 触发既有 `notifyAttendees` 群发，`reviewAdded` 会前回顾清单同时生成（复用现有逻辑，不新增路径）。

**S1-3｜纪要传阅范围**
作为质量经理，我希望把月度质量分析会纪要传阅给制造部、工程部，以便没参会的主管也能读到决议和整改要求。
- [ ] Given 纪要确认对话框，Then 出现"传阅范围"三选一：仅参会人（默认）/ 指定部门 / 全厂；选"指定部门"时出现部门多选（8 个一级部门，含子部门联动）。
- [ ] Given 选择"制造部"，When 确认纪要，Then `meeting.circulation_scope='departments'`，`meeting_circulation` 写入 `target_type='dept', target_id=制造部id`，制造部及其 4 个工段（SMT/插件/组装/包装）的 active 用户均可在会议列表看到该纪要。
- [ ] Given 制造部某员工未参会，When 打开该纪要，Then 可读纪要正文（中/越）、决议、行动项（状态/责任人/截止日/最新进展），但无"确认/驳回/关闭/编辑"任何按钮。
- [ ] Given 会议 `status='scheduled'`（未出纪要），When 该员工访问，Then 仍 403（传阅只在 `minuted/closed` 生效）。
- [ ] Given 传阅范围为 `all`，Then 不向全员推送站内信（避免轰炸），仅在会议列表置顶一个「全厂纪要」入口。

**S1-4｜传阅已读回执**
作为主持人，我希望看到谁还没读，以便决定要不要在会上再强调一次。
- [ ] Given 我是主持人，When 打开纪要页，Then 显示「已读 12 / 应读 18」，可展开未读名单（部门人数 > 50 时仅显示计数）。
- [ ] Given 被传阅人首次打开详情页，Then 写入 `meeting_circulation_read`（幂等，只记首次时间）。

### 阶段 2 · 决议落地与升级

**S2-1｜行动项一键转流程单**
作为行动项责任人，我希望从行动项直接发起品质异常单，以便不用把同样的内容在两个地方各录一遍。
- [ ] Given 行动项 `status='open'`，When 点"转流程单"，Then 弹出流程类型选择（白名单 6 个：品质异常单 / MRB 物料评审 / 全品类报废申请 / ECN 工程变更 / 设备维修申请 / Near Miss 隐患提报）。
- [ ] Given 选择"品质异常单"，Then 表单按该流程 `form_schema` 动态渲染，`phenomenon` 已预填行动项详情、`issue_date` 预填今天（越南时间），`wo_no/product_model/ng_qty` 为空且标必填。
- [ ] Given 必填未填，When 提交，Then 前端逐项报错，不产生任何单据。
- [ ] Given 提交成功，Then 生成 `flow_instance` 且 `biz_system='meeting' / biz_type='meeting_action' / biz_key=<action_id>`，行动项行显示 `IPQC-20261117-003 · 审批中` 徽章，可点击跳转。
- [ ] Given 该行动项已有在途单（`draft/running`），When 再次转单，Then 返回 409，提示"该行动项已有在途流程单：IPQC-20261117-003"。
- [ ] Given 前一张单被驳回或撤销，When 再次转单，Then 允许，新单成为"在途"，旧单保留在历史里。

**S2-2｜流程单结果回写**
作为主持人，我希望流程单审批通过后行动项自动变成"已完成"，以便会上看到的状态和审批系统一致。
- [ ] Given 关联流程单 `status='approved'`，Then 行动项 `status` → `done`，写入 `done_at`、`done_note='流程单 IPQC-xxx 审批通过（自动）'`，并追加一条 `meeting_item_log`（`log_type='flow_done'`）。
- [ ] Given 流程单 `rejected/canceled/withdrawn`，Then 行动项状态不变，只追加 `meeting_item_log`（`log_type='flow_rejected'`）说明结果。
- [ ] Given 流程单回写失败，Then 审批流程不受影响（只记 error 日志 + 一条给主持人的站内信），次日对账任务补写。

**S2-3｜行动项升级**
作为主持人，我希望对反复无进展的行动项点"升级"，以便系统自动抬高优先级、给新期限、并把事捅到责任人上级。
- [ ] Given 会前回顾里某待办，When 选"升级（Chuyển cấp trên xử lý）"并填原因，Then 该行动项 `priority` → `high`、`due_date` → 今天+7（原期限已过或为空时）、`upgrade_count` +1、`last_upgrade_at=now()`。
- [ ] Given 升级完成，Then 以下角色收到站内信：责任人、协办人、本场主持人、责任人直属上级（`org_user.manager_id`）、系列默认主持人；`upgrade_count >= 2` 时追加工人行部门负责人。
- [ ] Given 升级完成，Then 事项留痕有一条 `log_type='upgrade'`，内容含升级原因、原/新期限、原优先级。
- [ ] Given 升级操作，Then **不**改责任人、**不**关闭事项、**不**删原期限记录。
- [ ] Given 非主持人且无 `meeting:action` 权限的用户，Then 看不到"升级"按钮，直接调接口返回 403。

### 阶段 3 · 度量看板

**S3-1｜管理层有效性视图**
作为总经理，我希望在季度管理评审前 5 分钟看到本季度各系列的出席率、决议执行率、行动项按期完成率，以便会上直接指出问题，而不是靠感觉。
- [ ] Given 打开看板，When 选择"本季度"，Then 显示 3 个核心指标卡片 + 按系列的趋势折线 + 逾期未关闭 TOP10。
- [ ] Given 区间内无任何已开会议（当前真实情况），Then 显示引导文案「本季度暂无已结束会议，先去排期第一场例会」+ 跳转按钮，不显示空白图表或 `NaN`。
- [ ] Given 分母为 0 的指标，Then 显示 `—`，且不进入合计（禁止出现除零或 0/0=0% 的失真结论）。

**S3-2｜识别执行力薄弱环节**
作为质量经理，我希望看到月度质量分析会近 6 期的按期完成率趋势，以便判断"整改要求"是真的在关闭，还是每次开会都在重复念同一批问题。
- [ ] Given 选择 `QA-M` 系列与"近 6 期"，Then 折线每期一个点，`x` 轴为会议日期（`MM-DD`），`y` 轴为按期完成率。
- [ ] Given 某期分母为 0，Then 该期显示为空心点并标注"无到期事项"，不与相邻期连线（避免视觉上把 0 当成 100%）。
- [ ] Given 点击某期数据点，Then 下钻到该场会议的决议与行动项清单。

**S3-3｜评审材料一键取数**
作为会议管理者，我希望把看板当前筛选结果导出 Excel，以便直接贴进季度管理评审材料，不用手工抄数。
- [ ] Given 已设筛选条件，When 点"导出"，Then 生成含"指标卡当期值 / 分期趋势 / 逾期明细"三个 sheet 的文件，文件名含区间。
- [ ] Given 导出，Then 表头三语（`label` / `label_en` / `label_vi`），与现有 `exportFollow` / `exportMinutes` 的双语表头口径一致。

---

## 五、需求池

### P0（上线阻断 / 本次必须）

| # | 需求 | 说明 | 优先级理由（不做会怎样） |
|---|---|---|---|
| P0-1 | 清理 3 条测试残留系列 | 软删 + 一次性脚本 + 执行前 dry-run | 不清理，新建会议下拉里 3 个假系列排在最前，第一场真实会议极可能挂到假系列上，数据一出生就是脏的 |
| P0-2 | `qa-meeting.mjs` 自清理 | `finally` 块 + 非生产库校验 | 不修，下次跑测试又多 3 条，治理成果 1 周内归零 |
| P0-3 | 4 个种子系列模板 | 真实周期/时长/主持人角色/参会范围/双语议程 | 不给模板，HR 要手填 5 个 JSON 字段（含 `cycle_param`），上线必然卡在"没人会配" |
| P0-4 | 周期会议自动生成 + 待排期提醒 | `cron` 每日一次，`draft` + 通知主持人 | 不做，周例会仍靠人记，第 2 周就开始漏；模块继续 0 使用 |
| P0-5 | 纪要传阅范围（三档） | 字段 + 明细表 + 可见性扩展 + 只读边界 | 不做，纪要只服务开会那 8 个人，质量会整改要求传不到车间 |
| P0-6 | 行动项转流程单（6 个白名单） | 动态表单 + 字段映射 + `biz_*` 关联 + 回显 | 不做，会上定的事到流程系统要重录一遍，两套数据必然对不上，会议决议落不了地 |
| P0-7 | `upgrade` 语义实现（手动） | 提优先级 + 新期限 + 通知上级 + 留痕 + 计数 | 不做，六种处理方式里有一个是"点了没反应"，主持人会认为整个会前回顾不可信 |

### P1（本次做，允许稍后于 P0 一周内交付）

| # | 需求 | 说明 | 优先级理由 |
|---|---|---|---|
| P1-1 | 度量看板（3 指标） | 需先加 `done_at`，否则"按期"无法算 | 无数据时看板价值低，但必须在第一批真实数据产生前上线，否则前 4 周数据白丢；因此排在 P0 之后、不晚于第 2 周 |
| P1-2 | 流程单结果自动回写 | `approved` → 行动项 `done` | 不回写，主持人要在两个系统手动对齐状态，3 周后必然放弃 |
| P1-3 | 系统自动升级 | 超期 7 天无进展 / 连续 2 场 `no_progress` | 手动升级依赖主持人自觉；自动升级才是"决议不烂尾"的兜底 |
| P1-4 | 传阅已读回执统计 | `meeting_circulation_read` + 主持人视图 | 没回执，传阅等于"发出去了"的自欺欺人 |
| P1-5 | 未结束场次堆积告警 | 同系列未结束 ≥ 3 场 → 暂停生成并通知 | 防"无人管时堆 50 场垃圾"，是自动生成的安全阀 |

### P2（明确延后，本次不做）

| # | 需求 | 不做的影响 | 为什么可以延后 |
|---|---|---|---|
| P2-1 | 系列复制 / 批量种 8 个部门例会 | 其余 7 个部门要手工建一次系列 | 一次性成本低（10 分钟/部门），且部门例会形态差异大，模板未必适用 |
| P2-2 | 同主持人时间冲突检测 | 可能撞会，靠人工发现 | 4 个系列 × 每周 2 场，冲突概率低 |
| P2-3 | 纪要导出双语 PDF | 仍可用现有导出/打印 | 现有台账已满足归档要求 |
| P2-4 | 部门负责人只看本部门看板 | 部门负责人看到全厂数据（当前仅给管理层开权限） | 权限已限制在 `meeting:dashboard`，不构成数据泄露 |

---

## 六、关键业务规则（工程师直接照此实现）

### 6.1 阶段 0：数据治理

**R0-1 清理口径**
```
目标：name LIKE '临时会议·QA隔离会-%' AND deleted_at IS NULL
动作：deleted_at = now(), enabled = FALSE, remark 追加 '2026-11-17 清理测试残留'
前置：目标系列的关联 meeting 数必须为 0；>0 则中止并打印
禁止：物理 DELETE meeting_series（保留审计痕迹；且 FK 已 ON DELETE SET NULL，物理删会让历史事项失了系列归属）
脚本：先 --dry-run 打印清单，再 --apply；apply 前自动 pg_dump 该表到 backups/
```
> 软删后 `code/prefix` 唯一索引是 partial（`WHERE deleted_at IS NULL`），前缀可复用，不影响后续建同名系列。

**R0-2 种子系列规格**（`default_host_id=NULL`、`default_attendees='[]'`，上线时由管理者指派一次）

| code | 名称 / 越文 | 周期 | `cycle_param` | 时长 | 主持人角色口径 | 参会范围 | 议程条目（中 / 越） |
|---|---|---|---|---|---|---|---|
| `OPS-WK` | 生产周例会 / Họp giao ban tuần | weekly | `{"weekday":1,"time":"09:00"}` | 60 | 制造部经理（`position_code=dept_mgr`，部门=制造部） | 制造部班组长及以上（含 4 工段）；计划部/工程部/质量管理部/供应链管理部各 1 名代表 | ①上周产量与达成率 / Sản lượng và tỷ lệ hoàn thành tuần trước ②异常停线与品质问题 / Dừng chuyền bất thường và vấn đề chất lượng ③本周生产计划与人力 / Kế hoạch sản xuất và nhân lực tuần này ④物料齐套与来料异常 / Vật tư đủ và bất thường nhập liệu ⑤上周待办回顾 / Xem lại việc cần làm tuần trước |
| `QA-M` | 月度质量分析会 / Họp phân tích chất lượng tháng | monthly | `{"day":5,"time":"10:00"}` | 90 | 质量管理部经理 | 质量管理部全体工程师；制造部/工程部/供应链管理部/计划部负责人 | ①来料·制程·出货质量数据 / Dữ liệu chất lượng IQC·IPQC·OQC ②客诉与退货 / Khiếu nại khách hàng và hàng trả về ③不良 TOP3 与整改 / Top 3 lỗi và khắc phục ④MRB 与报废 / MRB và phế phẩm ⑤上月行动项闭环 / Đóng vòng việc cần làm tháng trước ⑥体系与审核发现 / Phát hiện từ hệ thống và đánh giá |
| `MGMT-Q` | 季度管理评审 / Họp xem xét của lãnh đạo quý | quarterly | `{"month_of_quarter":1,"day":10,"time":"14:00"}` | 180 | 总经理（总经办） | 8 个一级部门负责人 | ①经营目标与 KPI / Mục tiêu kinh doanh và KPI ②质量成本与损失 / Chi phí chất lượng và tổn thất ③客户满意度与客诉 / Hài lòng khách hàng và khiếu nại ④体系运行与内外部审核 / Vận hành hệ thống, đánh giá nội bộ và bên ngoài ⑤资源与风险 / Nguồn lực và rủi ro ⑥上季度决议闭环 / Đóng vòng kết luận quý trước ⑦下季度重点 / Trọng tâm quý sau |
| `DEPT-W` | 部门例会（制造部示例）/ Họp giao ban bộ phận | weekly | `{"weekday":5,"time":"16:00"}` | 45 | 部门负责人（本系列首版=制造部经理） | 本部门全体 | ①本周工作完成情况 / Kết quả công việc tuần này ②问题与协调 / Vấn đề và phối hợp ③下周计划 / Kế hoạch tuần sau ④上级要求传达 / Truyền đạt yêu cầu cấp trên ⑤待办回顾 / Xem lại việc cần làm |

- 迁移必须 `INSERT ... WHERE NOT EXISTS(code)` 幂等；重复执行不产生重复行。
- `DEPT-W` 只种制造部 1 条示例；其余部门由管理者用「新建系列」复制参数（P2 才做复制按钮）。**注意**：后续建同名部门系列时 `prefix` 必须不同（`DEPT-W-HR` 等），否则撞 `uq_meeting_series_prefix`。
- 种子行 `created_by=NULL`：`listSeries` 对非管理者按 `created_by/default_host_id/参与过` 过滤，HR 有 `meeting:manage` 属管理者，可见；指派主持人后其他人才可见。

### 6.2 阶段 1-A：周期会议自动生成

**R1-1 前置条件（全部满足才生成）**
1. `series.enabled = TRUE AND series.deleted_at IS NULL`
2. `series.cycle_type <> 'adhoc'`
3. `series.default_host_id IS NOT NULL`（无人认领的会议不生成，避免制造垃圾）
4. `series.cycle_param` 能解析出下一个合法时点
5. 同系列"未结束场次"（`status IN ('draft','scheduled','ongoing')` 且 `deleted_at IS NULL`）**< 3**

**R1-2 时区（硬性）**
所有"下一个周一 09:00"计算一律在 **`Asia/Ho_Chi_Minh`（UTC+7）** 下进行，不许用 `toISOString()`、不许沿用现有 `Asia/Shanghai` 口径。现有代码的 `Asia/Shanghai` 只用于既有模块的"当天/逾期"判断，本次**不修改**它（避免波及生产中的其它模块），仅在会议生成与提醒链路使用新常量。

**R1-3 提前量与生成状态**

| 项 | 规则 |
|---|---|
| 生成窗口 `lead_days` | 系列级字段，默认 14 天；`MGMT-Q` 设 30 天 |
| 生成状态 | `draft`（待排期）。**不直接 `scheduled`** —— 未经人确认就群发通知，改期会造成二次通知噪音 |
| 生成内容 | 标题 `"<系列名> · MM-DD"`；`planned_start/end` 已算好；`form/location/host_id/recorder_id/agenda_items` 从系列默认值**深拷贝快照**（之后改系列不影响已生成场次）；`meeting_attendee` 按 `default_attendees` 批量插入并写姓名/部门快照 |
| 通知 | 给 `default_host_id` 发站内信「例会待排期」，链接指向该会议详情（带"确认排期"按钮） |
| 单号 | 生成即取号，但**按 `planned_start` 的年份取号**（12 月生成次年 1 月的会必须落在次年的号段）。需把 `nextMeetingNo(exec)` 改为 `nextMeetingNo(exec, year)`，手工建会保持"按当前年"不变 |

**R1-4 下一个时点计算（`computeNext`）**

| 周期 | 参数 | 规则 |
|---|---|---|
| `weekly` | `weekday`(1=周一..7), `time` | 从基准日**之后**的下一个该 weekday；`time` 缺省 `09:00` |
| `biweekly` | `weekday`, `time`, `anchor_date` | 必须以 `anchor_date` 为锚点按 14 天推进；`anchor_date` 缺失时以"本周该 weekday"折为锚点并在系列页提示补齐 |
| `monthly` | `day`(1..31), `time` | 当月无该日则**钳到当月最后一天**（如 `day=31` 遇 2 月 → 2-28/29） |
| `quarterly` | `month_of_quarter`(1..3), `day`, `time` | 落在 1/4/7/10 月内；同样钳日 |
| `adhoc` | — | 不生成 |

**R1-5 跨月/跨年**
- 日期推进只按绝对日历推进，不按"第几周"重置。
- 一次任务可连续补齐多期（如首次上线 `lead_days=14` 且已有 3 周未生成）——**但单次最多生成 2 期/系列**，防止首次上线一次性灌入大量历史场次。超出部分下次任务继续。

**R1-6 幂等防重（双保险）**
1. 应用层：生成前 `SELECT 1 FROM meeting WHERE series_id=$1 AND planned_start=$2 AND deleted_at IS NULL`，命中即跳过。
2. 数据库层：新增 `meeting.auto_generated BOOLEAN NOT NULL DEFAULT FALSE` + 唯一索引
   ```sql
   CREATE UNIQUE INDEX IF NOT EXISTS uq_meeting_auto_occ
     ON meeting(series_id, planned_start)
     WHERE auto_generated AND deleted_at IS NULL;
   ```
   只约束自动生成行，**不影响**人工在同一系列同一时刻建会（业务上允许临时加会）。冲突走 `ON CONFLICT DO NOTHING`。

**R1-7 上一场未开完怎么处理**
- **不跳过**生成：周例会每周都应有记录，跳过会造成连续性断裂。
- 但同一系列未结束场次 ≥ 3 时**暂停生成**并给 `meeting:manage` 持有者 + 系列默认主持人发一条「该系列有 3 场会议未结束，已暂停自动生成」的告警（每周最多发 1 次）。
- 单场超期未结束（`planned_start < now() - 1天` 且 `status IN ('draft','scheduled')`）由现有"会前提醒"任务旁路提醒主持人，连续 3 天无动作不再提醒（避免骚扰），转为周汇总。

**R1-8 系列停用 / 删除**
| 场景 | 已生成场次怎么办 |
|---|---|
| `enabled` 改 `FALSE` | 停止生成；**只自动取消**"`draft` 且 `planned_start > now()`"的场次（`cancel_reason='系列已停用（自动）'`）。`scheduled` 及已过去的场次**不动**——已通知参会人的会议不能静默消失，需管理者手工处理，界面在停用前给出确认弹窗并列出清单 |
| 系列软删 | 同上；已生成会议的 `series_id` 保留（FK `ON DELETE SET NULL` 仅对物理删生效） |
| 系列重新启用 | 从"当前日期"重新起算，不补历史空档 |

**R1-9 开关与灰度**
`sys_config` 增 `meeting_autogen_enabled`（默认 `false`）。上线流程：先以 `shadow` 模式运行 2 天（只把"本应生成什么"写日志，不落库），人工核对日期正确后再置 `true`。

### 6.3 阶段 1-B：纪要传阅范围

**R2-1 字段与表**
```sql
ALTER TABLE meeting ADD COLUMN IF NOT EXISTS circulation_scope VARCHAR(20) NOT NULL DEFAULT 'attendees';
-- attendees | departments | all

CREATE TABLE IF NOT EXISTS meeting_circulation (
  id BIGSERIAL PRIMARY KEY,
  meeting_id BIGINT NOT NULL REFERENCES meeting(id) ON DELETE CASCADE,
  target_type VARCHAR(20) NOT NULL,             -- dept | user
  target_id BIGINT NOT NULL,
  created_by BIGINT REFERENCES org_user(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (meeting_id, target_type, target_id)
);

CREATE TABLE IF NOT EXISTS meeting_circulation_read (
  meeting_id BIGINT NOT NULL REFERENCES meeting(id) ON DELETE CASCADE,
  user_id BIGINT NOT NULL REFERENCES org_user(id),
  read_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (meeting_id, user_id)
);
```

**R2-2 可见性边界（写进 `isMeetingVisible`，必须是新分支，不改原有判定）**

| `circulation_scope` | 额外可见人群 | 生效条件 | 可见内容 | 可操作 |
|---|---|---|---|---|
| `attendees` | 无（保持现状） | — | 现状 | 现状 |
| `departments` | `meeting_circulation` 中所选部门**及其全部子部门**的 `active=TRUE` 用户 | 会议 `status IN ('minuted','closed')` | 标题/时间/地点/主持人/纪要正文(中·越)/附件/决议/行动项(编号·标题·责任人·截止·状态·最新进展) | **只读** |
| `all` | 全厂 `active=TRUE` 用户 | 同上 | 同上 | **只读** |

- 部门匹配必须**递归包含子部门**（如"制造部"含 SMT/插件/组装/包装）。实现用递归 CTE 或 `org_department.parent_id` 逐层展开，禁止只比 `department_id = target_id`。
- 未出纪要（`draft/scheduled/ongoing/ended`）时，非原可见性人群一律 403，**不因 scope 字段有值而放行**。
- 被传阅人**看不到**：`close_note`、交付件审核意见（`review_note`）、事项内部留痕全文（只给"最新进展"一句）、参会人的请假备注。

**R2-3 设置时机与可改性**
- 主入口：`confirmMinutes` 的确认对话框（三选一 + 部门多选）。
- 确认后由主持人/管理者可修改一次（改范围即重发通知/收回可见性），记 `meeting_item_log` 留痕（`item_type='action'` 不适用 → 记 `notification` 一条给相关人即可）。P0 允许改，逻辑简单且有价值。

**R2-4 通知策略（防轰炸）**

| scope | 站内信 |
|---|---|
| `attendees` | 保持现状：通知全体参会人 |
| `departments` | 通知所选部门全部 `active` 成员（单次 ≤ 80 人；超 80 人时只通知部门负责人 + 提示"超员，仅通知负责人"），`category='meeting_cc'` |
| `all` | **不发**站内信。仅在会议列表顶部出现「全厂纪要（本月 N 篇）」入口 |

**R2-5 已读回执**
- 被传阅人打开详情页 → `INSERT ... ON CONFLICT DO NOTHING`；
- 主持人视图：「已读 12 / 应读 18」+ 未读名单；应读 = `meeting_circulation` 展开去重后的用户数；
- 统计不阻塞任何流程，无"必须已读"的强制。

### 6.4 阶段 2-A：行动项转流程单

**R3-1 可转流程白名单（P0 六个，配置化）**
`ipqc_issue` 品质异常单 / `mrb_review` MRB 物料评审 / `scrap` 全品类报废申请 / `ecn` ECN 工程变更 / `equip_repair` 设备维修申请 / `near_miss` Near Miss 隐患提报。
白名单存 `sys_config.meeting_flow_allow`（CSV），新增流程无需改代码。

**R3-2 入口与前置**
- 入口：行动项行操作列「转流程单」。
- 允许条件：`status IN ('open','doing')` 且 当前用户 ∈ {责任人, 协办人, 本场主持人, 本场记录人, `meeting:action` 持有者}。
- 已 `done/closed/canceled` 的行动项不显示入口（已完成的事不需要再开单）。

**R3-3 字段映射（只预填"语义等价"的，其余现场填）**

| 流程表单 key（语义分组） | 预填来源 |
|---|---|
| `title / subject / issue_title` | 行动项 `title`（超 60 字截断） |
| `phenomenon / description / detail / content / issue_desc` | 行动项 `detail`（为空回退 `title`） |
| `issue_date / occur_date / found_date` | 今天（`Asia/Ho_Chi_Minh`） |
| `due_date / require_date / plan_finish` | 行动项 `due_date`（为空则不填，不猜） |
| `attachment / photos` | 行动项 `evidence` 附件 + 该行动项最新一条 `confirmed` 交付件的附件 |
| 业务强字段（`wo_no/product_model/process/ng_qty` 等） | **不预填、不猜**，标必填由提交人现场填 |

> 关键决策：**转单不是"零输入提交"**。`ipqc_issue` 的 `wo_no/product_model/process/ng_qty` 在行动项里根本不存在，硬凑只会产生垃圾单据。产品口径是"带出能带出的，剩下的现场填 10 秒"。

**R3-4 关联与幂等**
- 复用既有 `flow_instance.biz_system / biz_type / biz_key`：
  `biz_system='meeting'`、`biz_type='meeting_action'`、`biz_key=<action_id>`
- **一对一（在途）**：依赖既有部分唯一索引 `uq_flow_instance_biz ... WHERE status IN ('draft','running')` → 同一行动项同时只能有 1 张在途单，冲突返回既有错误码 `BIZ_DUPLICATE`，前端翻译为"该行动项已有在途流程单：<单号>"。
- **可多次转**：前一张 `rejected/canceled/withdrawn` 后允许再转，历史单永久保留，列表按创建时间倒序全部展示。
- 不新建关联表（避免双写不一致）。

**R3-5 状态联动**
| 流程单状态 | 行动项动作 |
|---|---|
| `approved` | `status='done'`、`done_at=now()`、`done_note='流程单 <no> 审批通过（自动）'`、`meeting_item_log(log_type='flow_done')` |
| `rejected` | 状态不变；`meeting_item_log(log_type='flow_rejected', content='<no> 被驳回')`；通知责任人 |
| `canceled / withdrawn` | 状态不变；留痕 `flow_canceled`；通知责任人 |
| 回写失败 | 不影响审批；记 error + 给主持人一条站内信；次日对账任务（P1）补写 |

**R3-6 回显**
行动项行尾 chip：`<单号> · <状态>`（状态三语：审批中/Đang duyệt/In review；通过/Đã duyệt/Approved；驳回/Bị từ chối/Rejected；撤销/Đã hủy/Canceled）。点击新窗口打开 `/flow/instance/:id`。钉住"最新一张"为主 chip，历史在折叠区。

**R3-7 提交即启动**
`createInstance` 后立即 `submitInstance`（不让单据停在草稿），失败则回滚并提示。申请人 = 操作人；`subjectUserId` = 行动项责任人（≠ 操作人时），使审批链按责任人的部门上溯——"谁整改谁部门审批"。

### 6.5 阶段 2-B：`upgrade` 升级语义

**R4-1 触发条件**

| 方式 | 条件 |
|---|---|
| 手动（P0） | 主持人/记录人/`meeting:action` 在会前回顾或行动项详情点「升级」，必填原因（无进展 / 资源不足 / 跨部门推诿 / 其他+备注） |
| 自动（P1） | 每日扫描，满足任一：① `due_date < 今天 - 7` 且 `status IN ('open','doing')` 且近 7 天无 `meeting_item_log` 进展记录；② 同一行动项在**连续 2 场**同系列会议中被标记 `no_progress` |

**R4-2 升级动作（单事务）**
1. `priority = 'high'`
2. `due_date = (GREATEST(COALESCE(due_date, 今天), 今天) + 7 天)` —— 已逾期的从今天重新给 7 天，未到期的从原期限顺延 7 天
3. `upgrade_count = upgrade_count + 1`、`last_upgrade_at = now()`
4. 写 `meeting_item_log(log_type='upgrade', content=JSON{reason, old_due, new_due, old_priority, count})`
5. 通知：责任人、协办人、本场主持人、责任人直属上级 `manager_id`、系列默认主持人；`upgrade_count >= 2` 时追加责任人部门 `leader_id`
6. **不改** `status`、**不改** `owner_id`

**R4-3 防轰炸**
同一行动项自动升级间隔 ≥ 7 天（`last_upgrade_at`）；手动升级不受限但二次确认弹窗「本项已升级 2 次，仍要继续？」

**R4-4 六种处理方式的语义（补齐，避免其它选项也是空壳）**
| `handle_type` | 语义 | 副作用 |
|---|---|---|
| `pending` 继续跟进 | 保持 | 无 |
| `defer` 延期 | 会上同意延期 | 需填新期限 → 更新 `due_date` + 留痕 |
| `request_close` 申请关闭 | 责任人已完成，提请关闭 | 需有 `confirmed` 交付件 → 置 `closed`；否则提示"缺少已确认交付件" |
| `cancel` 取消 | 事项不再需要 | 置 `canceled` + 必须填原因 |
| `no_progress` 无进展 | 只是标记 | 留痕；累计 2 次触发自动升级 |
| `upgrade` 升级 | 见 R4-2 | 见 R4-2 |

> 本次只强制实现 `upgrade`（用户点名的空壳）；其余四种若当前也是空壳，按上表补齐（工作量小，且不补齐的话"升级"单独能跑也没意义）。

### 6.6 阶段 3：度量口径（精确定义）

**R5-1 新增字段**
```sql
ALTER TABLE meeting_action ADD COLUMN IF NOT EXISTS done_at TIMESTAMPTZ;
-- status 首次变为 'done' 时写入；『按期』判定依赖它，缺了就只能用 closed_at，会把
-- 「责任人已完成但主持人未确认」的项目误判为逾期，指标失真
ALTER TABLE meeting_action ADD COLUMN IF NOT EXISTS upgrade_count INTEGER NOT NULL DEFAULT 0;
ALTER TABLE meeting_action ADD COLUMN IF NOT EXISTS last_upgrade_at TIMESTAMPTZ;
```

**R5-2 统一统计口径**

| 项 | 规则 |
|---|---|
| 统计区间 | 默认最近 90 天，可选「本季度/本年/自定义」；**一律按 `meeting.planned_start`（越南时区）归属区间**，不按创建时间 |
| 纳入会议 | `status IN ('ended','minuted','closed')` 且 `deleted_at IS NULL`；排除 `canceled` |
| 手工会是否纳入 | 纳入（只要是真实会议）；`auto_generated` 只用于区分来源，不用于过滤 |
| 分母为 0 | 显示 `—`，不进入合计、不画点 |

**R5-3 指标定义**

| 指标 | 公式 | 分子 | 分母 | 备注 |
|---|---|---|---|---|
| 出席率 | 实到 / 应到 | `attend_status='present'` 的参会人数 | `required=TRUE AND role <> 'observer'` 的应到人数 | 请假（`leave`）计入分母、不计入分子；另单列"请假 N 人次"。汇总值 = Σ实到 / Σ应到（不取平均） |
| 决议执行率 | 已完成决议 / 应完成决议 | `status IN ('done','closed')` | 该区间会议产生的全部决议（排除 `canceled`） | 按决议**产生**的会议日期归属，不按完成时间 |
| 行动项按期完成率 | 按期完成 / 应完成 | `status IN ('done','closed')` 且 `COALESCE(closed_at, done_at)::date <= due_date` | `due_date IS NOT NULL AND due_date BETWEEN 区间起 AND 区间止` 且排除 `canceled` | "按期"只看最终关闭/完成时点，`reopened` 后仍按期完成的算按期 |
| 逾期未关闭数（辅助） | 计数 | `status IN ('open','doing')` 且 `due_date < 今天` | — | 表格明细，非比率 |

**R5-4 看板内容**
1. 三个指标卡（含环比箭头）
2. 按系列的趋势折线（近 6 期）
3. 按部门的热力/条形（责任人部门维度的按期完成率）
4. 逾期未关闭 TOP10 明细（事项号/系列/责任人/逾期天数/关联流程单）
5. 时间区间与系列筛选器

**R5-5 权限与合规**
- 权限码新增 `meeting:dashboard`（授 `admin`、`hr`、HR 经理；总经理账号单独授）。
- 逾期排行涉及绩效敏感信息，v1 只对 `meeting:dashboard` 开放，不出现在任何员工自助页。

---

## 七、UI 设计稿

### 7.1 系列表单 — 周期与自动生成区块

```
┌─ 编辑会议系列 · 生产周例会 ────────────────────────────────┐
│ 名称        [生产周例会            ]  越文 [Họp giao ban tuần]│
│ 编码/前缀   [OPS-WK ]  [OPS-WK]                             │
│ 周期类型    ( )单次  (•)每周  ( )双周  ( )每月  ( )每季度     │
│ 周期参数    ┌──────────────────────────────────────────┐    │
│             │ 星期 [周一 ▾]   时间 [09:00]              │    │
│             └──────────────────────────────────────────┘    │
│ 预计时长    [60] 分钟     会议形式 [现场 ▾]  地点 [制造部会议室]│
│ 默认主持人  [ 未指派 ⚠ ]  ← 未指派时不会自动生成会议          │
│ 默认记录人  [ 张… ▾ ]                                        │
│ 提前生成    [14] 天前  ⓘ 系统在该窗口内预生成下一场（草稿态）  │
│ 默认参会人  [制造部班组长及以上 ×] [计划部 ×1] [+]           │
│ 默认议程    ┌ ① 上周产量与达成率                        ✎ ✕┐│
│             │ ② 异常停线与品质问题                       ✎ ✕││
│             │ ...                                        [+]││
│             └──────────────────────────────────────────────┘│
│ 会前提醒    [24] 小时前（0=关闭）                            │
│ ☑ 启用     ☐ 允许责任人自行关闭待办                          │
│                                    [取消]  [保存]            │
└──────────────────────────────────────────────────────────────┘
```
交互要点：切到 `adhoc` 时周期参数区整体隐藏；`biweekly` 追加「锚点日期」；`monthly` 显示"每月第 N 日（无此日取当月最后一天）"灰字提示；`quarterly` 显示"季度内第 N 月 + 第 N 日"。

### 7.2 会议列表 — 待排期分组

```
┌─ 会议 ──────────────────────────────────────────────────────┐
│ [全部 ▾] [系列 ▾] [状态 ▾]              🔍搜索        [+ 新建]│
├─────────────────────────────────────────────────────────────┤
│ ▼ 待排期 (2)   ⓘ 系统按周期自动生成，请主持人确认时间         │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ MOM-2026-0041  生产周例会 · 11-24     周一 09:00 60min │  │
│  │ 主持人：李…  参会 12 人  议程 5 项       [确认排期][改期]│  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ MOM-2026-0042  部门例会（制造部）· 11-28  周五16:00    │  │
│  │ 主持人：未指派 ⚠                        [指派并排期]   │  │
│  └───────────────────────────────────────────────────────┘  │
│ ▼ 已排期 (3)                                                 │
│  ...                                                        │
│ ▼ 全厂纪要（本月 4 篇）  ← circulation_scope='all' 的入口      │
└─────────────────────────────────────────────────────────────┘
```

### 7.3 纪要确认 — 传阅范围

```
┌─ 确认并发布纪要 ────────────────────────────────────────────┐
│ 会议  月度质量分析会 · 2026-11-05                           │
│ 纪要正文（中）  ┌────────────────────────────────────────┐  │
│                 │ 一、上月遗留事项                      │  │
│                 │ 二、本月质量数据 ...                  │  │
│                 └────────────────────────────────────────┘  │
│ 纪要正文（越）  [ 同上，可留空复用模板 ]                      │
│                                                             │
│ 传阅范围                                                    │
│  ( ) 仅参会人      Chỉ thành viên dự họp                    │
│  (•) 指定部门      Bộ phận chỉ định                          │
│      ┌ 总经办 ☐  人力资源部 ☐  财务 ☐  质量管理部 ☑        │┐│
│      │ 工程部 ☑  计划部 ☐  供应链管理部 ☐  制造部 ☑        │││
│      └ ⓘ 含所选部门的下级工段（SMT / 插件 / 组装 / 包装）  ┘││
│       预计可见 68 人，将发送站内信                            │
│  ( ) 全厂          Toàn bộ nhân viên                          │
│      ⓘ 不发站内信，仅在会议列表「全厂纪要」中展示              │
│                                                             │
│ ⚠ 确认后参会人与被传阅人将收到通知，纪要不可再编辑正文        │
│                                      [取消]  [确认并发布]    │
└─────────────────────────────────────────────────────────────┘
```

### 7.4 行动项转流程单

```
┌─ 转流程单 · OPS-WK-A0012 ──────────────────────────────────┐
│ 行动项  组装线治具定位销松动导致错装（责任人：阮… 截止11-20）│
│                                                             │
│ 流程类型  [品质异常单 ipqc_issue        ▾]                   │
│           (可选：MRB 物料评审 / 报废申请 / ECN / 设备维修 /  │
│            Near Miss 提报)                                   │
│ ─────────────────────────────────────────────────────────── │
│ 异常日期*   [2026-11-17]        ← 已预填今天                 │
│ 工单编号*   [            ]      ← 行动项无此信息，请填写      │
│ 产品型号*   [            ]                                   │
│ 异常工序*   [            ]                                   │
│ 不良数量*   [      ]                                         │
│ 异常现象*   ┌──────────────────────────────────────────┐     │
│             │ 组装线治具定位销松动导致错装（已预填）    │     │
│             └──────────────────────────────────────────┘     │
│ 现场照片    [ + 关联 2 个附件（行动项证据 1 / 交付件 1）]      │
│                                                             │
│ ⓘ 提交后立即进入审批；本行动项在流程单结束前不可再转单        │
│                                     [取消]  [提交并启动审批] │
└─────────────────────────────────────────────────────────────┘
```
行动项行回显：
```
OPS-WK-A0012  组装线治具定位销松动…  阮…  11-20  [高] [进行中]
              └ 🔗 IPQC-20261117-003 · 审批中   （点击打开流程单）
```

### 7.5 度量看板（Mermaid 结构）

```mermaid
flowchart TB
    A[筛选栏<br/>区间 / 系列 / 部门] --> B[指标卡 ×3<br/>出席率 · 决议执行率 · 按期完成率]
    B --> C[趋势折线<br/>近 6 期 · 按系列]
    B --> D[部门条形<br/>按期完成率]
    B --> E[逾期未关闭 TOP10<br/>事项号/责任人/逾期天数/流程单]
    C --> F{数据为空?}
    D --> F
    E --> F
    F -- 是 --> G[空态引导<br/>「本季度暂无已结束会议，去排期第一场例会」]
    F -- 否 --> H[导出 Excel]
```

---

## 八、数据模型增量（迁移清单）

### 8.1 DDL（`70_meeting_enhance.sql`，全部幂等、只加不删）

| # | 变更 | 语句要点 | 风险 |
|---|---|---|---|
| 1 | `meeting.circulation_scope` | `ADD COLUMN IF NOT EXISTS ... NOT NULL DEFAULT 'attendees'` | PG11+ 不重写表；0 行数据无影响 |
| 2 | `meeting.auto_generated` | `ADD COLUMN IF NOT EXISTS ... NOT NULL DEFAULT FALSE` | 同上 |
| 3 | `uq_meeting_auto_occ` | 部分唯一索引（见 R1-6） | 建索引前确认无重复自动行（本就 0 行） |
| 4 | `meeting_series.lead_days` | `ADD COLUMN IF NOT EXISTS INTEGER NOT NULL DEFAULT 14` | 无 |
| 5 | `meeting_action.done_at / upgrade_count / last_upgrade_at` | `ADD COLUMN IF NOT EXISTS` | 无 |
| 6 | `meeting_circulation` / `meeting_circulation_read` | `CREATE TABLE IF NOT EXISTS` | 新表 |
| 7 | `idx_flow_biz` | `CREATE INDEX CONCURRENTLY IF NOT EXISTS`（**须在事务外单独执行**） | `flow_instance` 有生产数据，必须并发建 |
| 8 | 权限码 `meeting:dashboard` | `INSERT ... ON CONFLICT DO NOTHING` + 授 admin/hr | 无 |

### 8.2 种子（`71_meeting_seed_series.sql`）
4 条系列，`WHERE NOT EXISTS(code)` 幂等；`default_host_id/default_attendees` 留空；`enabled=TRUE`。

### 8.3 回滚
```sql
-- 仅回滚结构，不动数据
DROP INDEX IF EXISTS uq_meeting_auto_occ; DROP INDEX IF EXISTS idx_flow_biz;
DROP TABLE IF EXISTS meeting_circulation_read; DROP TABLE IF EXISTS meeting_circulation;
ALTER TABLE meeting DROP COLUMN IF EXISTS auto_generated, DROP COLUMN IF EXISTS circulation_scope;
ALTER TABLE meeting_series DROP COLUMN IF EXISTS lead_days;
ALTER TABLE meeting_action DROP COLUMN IF EXISTS done_at, DROP COLUMN IF EXISTS upgrade_count,
                            DROP COLUMN IF EXISTS last_upgrade_at;
DELETE FROM sys_permission WHERE code = 'meeting:dashboard';  -- 先删关联再删权限
```
种子系列回滚用软删（`enabled=FALSE`），不物理删。

### 8.4 生产安全约束（硬性）
1. 只允许 `ADD COLUMN / CREATE TABLE / CREATE INDEX`，**禁止** `ALTER COLUMN TYPE`、`DROP COLUMN`（回滚脚本除外、且需审批）。
2. 不触碰 WMS 库任何对象；不做跨库 JOIN。
3. 治理脚本 `DELETE` 一律改软删；必须物理操作时先 `pg_dump` 到 `backups/`。
4. 迁移在单一事务中执行（除 `CREATE INDEX CONCURRENTLY`），失败自动回滚。
5. 生成任务按系列 try/catch 隔离，单系列异常不影响其它系列与主服务。

---

## 九、三语文案（新增键，供前端直接取值）

| key | 中文 | English | Tiếng Việt |
|---|---|---|---|
| `meeting.circulation` | 传阅范围 | Distribution | Phạm vi gửi biên bản |
| `meeting.circulation.attendees` | 仅参会人 | Attendees only | Chỉ thành viên dự họp |
| `meeting.circulation.departments` | 指定部门 | Selected departments | Bộ phận chỉ định |
| `meeting.circulation.all` | 全厂 | All employees | Toàn bộ nhân viên |
| `meeting.circulation.includeChildren` | 含下级部门/工段 | Includes sub-departments | Bao gồm bộ phận cấp dưới |
| `meeting.circulation.readStat` | 已读 {read} / 应读 {total} | Read {read} of {total} | Đã đọc {read}/{total} |
| `meeting.autogen.pending` | 待排期 | Pending scheduling | Chờ xếp lịch |
| `meeting.autogen.hint` | 系统按周期自动生成，请确认时间 | Auto-generated by schedule — please confirm the time | Hệ thống tự tạo theo lịch định kỳ, vui lòng xác nhận thời gian |
| `meeting.autogen.notifyTitle` | 【例会待排期】{name} | [Recurring meeting] {name} needs scheduling | [Họp định kỳ] {name} chờ xếp lịch |
| `meeting.autogen.suspended` | 该系列有 {n} 场会议未结束，已暂停自动生成 | Paused: {n} meetings in this series are not closed yet | Tạm dừng: chuỗi họp còn {n} cuộc chưa kết thúc |
| `meeting.review.upgrade` | 升级 | Escalate | Chuyển cấp trên xử lý |
| `meeting.review.upgradeHint` | 提高优先级、顺延期限并通知上级 | Raises priority, extends due date and notifies the manager | Nâng mức ưu tiên, dời hạn và báo cáo cấp trên |
| `meeting.review.defer` | 延期 | Postpone | Dời hạn |
| `meeting.review.requestClose` | 申请关闭 | Request closure | Đề nghị đóng |
| `meeting.review.noProgress` | 无进展 | No progress | Không tiến triển |
| `meeting.action.toFlow` | 转流程单 | Create workflow form | Tạo phiếu xử lý |
| `meeting.action.flowLinked` | 已关联流程单 {no} | Linked to {no} | Đã liên kết phiếu {no} |
| `meeting.action.flowInFlight` | 该行动项已有在途流程单：{no} | An open workflow form already exists: {no} | Đã có phiếu đang xử lý: {no} |
| `meeting.dashboard.attendance` | 出席率 | Attendance rate | Tỷ lệ tham dự |
| `meeting.dashboard.decisionRate` | 决议执行率 | Decision completion rate | Tỷ lệ hoàn thành kết luận họp |
| `meeting.dashboard.actionOnTime` | 行动项按期完成率 | On-time action completion | Tỷ lệ hoàn thành việc đúng hạn |
| `meeting.dashboard.empty` | 本季度暂无已结束会议，先去排期第一场例会 | No finished meetings yet — schedule the first one | Chưa có cuộc họp nào kết thúc — hãy xếp lịch cuộc họp đầu tiên |

> 越南语用工厂口语：`Họp giao ban` 是越南工厂对"例会/班前会"的通用说法；`Biên bản` 是"纪要"的标准词；`phiếu` 是"单据"的车间常用词；`đúng hạn` 是"按期"。避免 `nghị quyết`（政治语感）与 `nâng cấp`（IT 语感）。

---

## 十、上线与验收

| 步骤 | 内容 | 回滚 |
|---|---|---|
| 1 | 备份：`pg_dump` 相关表（meeting 系 8 张 + meeting_series） | — |
| 2 | 执行 `70` DDL（事务内，`idx_flow_biz` 单独并发建） | §8.3 |
| 3 | 执行 `71` 种子；核对 4 条系列 | 软删种子 |
| 4 | 治理脚本 dry-run → 人工确认 → apply；自检下拉框为空 | 恢复 `deleted_at` |
| 5 | 部署代码，`meeting_autogen_enabled=false` 上线 | 回退版本 |
| 6 | 开 `shadow` 模式 2 天，人工核对"本应生成的日期"日志 | 关开关 |
| 7 | 管理者指派 4 个系列的默认主持人与参会人 | — |
| 8 | 置 `meeting_autogen_enabled=true`，观察首日生成结果 | 关开关 + 取消 draft |
| 9 | 第 2 周上线度量看板（P1） | 隐藏入口 |

**验收清单（Definition of Done）**
- [ ] 系列下拉 0 条测试残留；新建会议不会产生新的 `临时会议·QA隔离会-*`
- [ ] 4 条种子系列可被选中建会，议程/时长/地点已带出
- [ ] 自动生成 7 天内可观察到 ≥ 1 场 `draft`，重复运行不重复生成
- [ ] 传阅：制造部未参会员工可见质量会纪要，且无操作按钮；`scheduled` 阶段不可见
- [ ] 转单：一次成功、二次 409、审批通过后行动项 `done` 且回写留痕
- [ ] 升级：优先级→high、期限顺延、通知到达直属上级、留痕可查
- [ ] 看板：有数据出数、无数据出引导、分母 0 显示 `—`
- [ ] WMS 库无任何变更（`git diff` 与 SQL 审计复核）

---

## 十一、待确认问题（已给出建议默认值）

| # | 问题 | 建议默认值 | 影响面 |
|---|---|---|---|
| **Q1** | **时区口径**：工厂在越南（UTC+7），但现有会议代码的"今天/逾期"一律用 `Asia/Shanghai`（UTC+8）。若自动生成沿用上海时区，每场会会偏 1 小时，且 23:00 后的操作会串日。 | 新增常量 `MEETING_TZ='Asia/Ho_Chi_Minh'`，**只用于**周期生成、`issue_date` 预填、度量区间归属；既有模块的 `Asia/Shanghai` **本次不动**（避免波及 WMS/IQC 等在用模块） | 高：错了每周例会都错点 |
| **Q2** | 自动生成的提前量与状态：提前 14 天生成 `draft` + 只提醒主持人，还是直接 `scheduled` 群发？ | 提前 14 天、`draft`、只通知主持人（季度评审 30 天）。理由：未确认时间就群发，改期等于二次骚扰 | 高：决定通知噪音与采用率 |
| **Q3** | 部门例会是否一次种 8 条（8 个一级部门各一条）？ | 只种制造部 1 条示例，其余部门由管理者复制参数自建（约 10 分钟/部门）。理由：各部门议程差异大，8 条模板里 7 条大概率被改废 | 中：影响上线当天工作量 |
| **Q4** | 传阅「全厂」是否包含越南籍一线员工（部分可能无 OA 账号或极少登录）？ | 只发给 `active=TRUE` 的账号；`all` 不发站内信，仅提供列表入口。若后续要给车间纸质传达，另开"纪要打印"需求（P2） | 中：影响传阅实际到达率 |
| **Q5** | 自动升级阈值：超期 7 天无进展 / 连续 2 场 `no_progress` 是否合适？ | 采用。理由：周例会 2 场 = 2 周，跨 2 周无进展在制造业已属异常；7 天与月度质量会节奏也匹配 | 中：太松无意义，太紧变骚扰 |
| **Q6** | 流程单审批通过后，行动项是 `done` 还是 `closed`？ | `done`（责任人完成），保留主持人在下次会前回顾确认后 `closed`。理由：审批通过 ≠ 整改效果已验证，需人工把关一次 | 中：影响 M2 指标口径与主持人工作量 |
| **Q7** | 出席率是否把"请假"算进分母？ | 算进分母，同时单列"请假 N 人次"；另给"有效出席率 = 实到/(应到-请假)"作为辅助。理由：请假是真实缺席，但不应与"无故不到"同责 | 低：口径选择 |
| **Q8** | 试运行环境：能否先给 1 个部门（制造部）灰度 2 周再全厂推开？ | 建议能。若不能，则用 `meeting_autogen_enabled` 全厂一次开，但先 shadow 2 天核对日期 | 低：风险偏好 |

---

## 十二、明确不做（本次范围外）

1. 不改会议状态机、不改参会人快照机制、不改纪要模板与归档逻辑。
2. 不引入新的日历/日程库，不做飞书/钉钉日历同步。
3. 不做会议录音转写、AI 纪要生成。
4. 不做跨系列的主题聚合分析、不做人员绩效评分。
5. 不做移动端（越南方一线员工若无终端，走打印/口头传达，另议）。
6. 不重构 `meeting-service.js`（1908 行），只做**增量函数 + 单点分支**，降低回归风险。
