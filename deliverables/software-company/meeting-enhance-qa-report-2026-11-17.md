# 会议与协同模块增强 · 独立验收报告（QA）

- 验收人：QA 工程师（严过关）
- 日期：2026-11-17
- 被测版本：`2d874d3`（T05）及前序 `eb226ed`/`6e57aad`/`4c47042`/`2fc834c`
- 被测环境：生产服务 `http://127.0.0.1:8090`（`/api/ready`=ok），生产库 `oa_system`（同实例含 WMS 库）
- 测试方式：**真实 HTTP（带真实 token）+ 真实 DB 校验**，权限边界用**真实不同权限用户**（admin / RJ141 普通员工 dept6 / RJ124 普通员工 dept8 / RJ100 mgmt_rep）验证，未自签 session。

---

## 1. 结论

**有条件通过。**

核心功能与安全边界（P0-1 权限与只读边界、P0-3 传阅命中、P1-1 转单幂等/驳回/升级、P1-2 看板公式）全部通过；但发现 **2 个真实源码缺陷** + **1 处验收偏差**，其中 BUG-A 命中「默认配置」路径、BUG-B 直接导致看板头号 KPI 失真。建议：**BUG-A、BUG-B 修复后再上线/开放看板**；其余可带条件放行。

- 智能路由判定：**Engineer（源码有 Bug）**
- ⚠️ **本节为第 1 轮结论（历史记录，保留不改）。第 2 轮修复验证结论见 §8：全部通过，路由判定 `NoOne`。**

---

## 2. 统计

| 指标 | 数值 |
|---|---|
| 总断言数 | 120 |
| 通过 | 119 |
| 失败 | 1（+2 个探针/偏差另计） |
| 跳过 | 0 |
| **P0 通过率** | **53 / 54 = 98.1%** |

分组：

| 分组 | 通过/总数 |
|---|---|
| P0-1 权限与安全边界 | 29 / 29 |
| P0-2 周期自动生成 | 17 / 18（1 失败 = BUG-A） |
| P0-3 传阅部门递归 | 7 / 7 |
| P1-1 转单 / 升级 / 回顾六种 | 36 / 36 |
| P1-2 看板口径 | 13 / 13 |
| P2 G1–G12 回归 | 13 / 13 |
| P2 三语 / 路由页面 | 4 / 4 |

---

## 3. 失败项与缺陷明细

### BUG-A（P0，真实源码缺陷）— 503 响应丢失 bizCode 与可读文案

- **期望**：`meeting_autogen_enabled=false` 时，`POST /api/meeting/autogen/run {"shadow":false}` 返回 `503` 且 `bizCode='AUTOGEN_DISABLED'`，并带「总开关未开启」的可读 msg（验收标准 P0-2：`503 AUTOGEN_DISABLED` 或等价受控错误）。
- **实际**：`HTTP 503`，响应体 `{"code":1,"msg":"服务器内部错误","bizCode":null}`。
- **复现**：
  1. admin 登录取 token；
  2. `POST /api/meeting/autogen/run`，body `{"shadow":false}`；
  3. 观察 503 响应体：bizCode 为 null，msg 为通用 500 文案。
- **定位**：
  - 路由已正确设置：`src/routes/meeting.js:124-131`（`err.statusCode=503; err.bizCode='AUTOGEN_DISABLED'`）。
  - **根因**：`src/middleware/index.js:151-153` 的 `resolveErrorResponse` 对 `statusCode>=500` 走「通用 5xx」分支，返回 `{ status: sc, msg: GENERIC_500 }`，**既丢 bizCode 又替换掉 msg**；只有 4xx / `isBiz` 分支才透传 bizCode（`:146-149`）。
- **影响**：`enabled=false` 是**上线默认状态**，运维/前端点「自动生成」得到「服务器内部错误」，会误判为服务崩溃；前端也无法据 bizCode 走「去开启开关」引导。属受控状态被降级为通用错误，**建议必须先修**。
- **修复建议**：5xx 分支保留 `bizCode: err?.bizCode || null`；或对「显式业务 5xx（带 bizCode 或 isBiz）」走透传分支。

### BUG-B（P1，真实源码缺陷）— 手工「标记完成」未写 done_at，拖低看板按期完成率

- **期望**（架构 §6.2 / `sql/916_meeting_enhance.sql:60` 注释）：`meeting_action` 首次变为 `done` 时写入 `done_at`；看板按期完成依赖 `COALESCE(closed_at, done_at)`。
- **实际**：`POST /api/meeting/actions/:id/done` 成功后，行状态 `status='done'`，但 `done_at=NULL`、`closed_at=NULL`。
- **探针实测**：
  ```
  claim=200 done=200
  PROBE doneAction => {"status":"done","done_at":null,"closed_at":null}
  ```
- **复现**：admin 建会 → 建行动项(due_date=今天) → `POST /actions/:id/claim` → `POST /actions/:id/done` → 查 `done_at` 为空。
- **定位**：`src/services/meeting-service.js:1683-1688` 的 `doneAction` UPDATE 只写 `status/done_note/evidence`，**漏写 `done_at`**。
- **影响链路**：`src/services/meeting-metrics.js:170-182`（`metricBlock`，分母=`due_date` 在区间内的非取消项；分子要求 `COALESCE(closed_at,done_at) IS NOT NULL`）与 `:273-280`（`meetingPoints`）。于是「标记完成但未走交付件确认」的行动项**计入分母却永远进不了分子** → 按期完成率系统性偏低。
- **说明**：经转流程单完成的路径 `done_at` 正常写入（已实测 P1-1.14 通过），交付件确认路径写 `closed_at`；**仅手工「标记完成」这一最常见路径缺失**。
- **修复建议**：`doneAction` 的 UPDATE 追加 `done_at = COALESCE(done_at, now())`。

### 偏差-C（P2，验收未实现）— 传阅范围「只允许改一次」未实现

- **期望**（架构 §10 T03 验收 / §8.1 R6）：`PUT /circulation` 改一次成功（**清空已读回执 + 留痕 1 条**），**第二次改返回 409 `CIRCULATION_LOCKED`**。
- **实际**：`setCirculation`（`src/services/meeting-circulation.js:369-456`）整表替换，**无锁定、不清 `meeting_circulation_read`、不写 `meeting_item_log` 留痕**；全仓 grep 无 `CIRCULATION_LOCKED`。
- **影响**：可反复改传阅范围；改范围后旧回执残留 → 「已读 N / 应读 M」与当前范围不一致。属数据一致性/口径问题，**非安全问题**，建议 P2 修或明确 de-scope。

---

## 4. 已通过的关键项（摘要）

**P0-1 权限与安全（29/29）**
- `sys_module.meeting.perm_codes` 仍为 `{meeting:view, meeting:create}`，未被 `meeting:dashboard` 污染；`meeting:dashboard` 不在任何 `sys_module.perm_codes`；仅经角色（admin/hr/hr_manager/mgmt_rep）授予。侧栏「会议看板」菜单项带 `perm:"meeting:dashboard"` 门控（`web-next/src/config/nav.js:278`，代码级）。
- 普通员工 RJ141/RJ124 调 6 个 dashboard 接口全部 `403`；admin / mgmt_rep `200`；403 响应 `bizCode=null`（G7 错误形状不变）。
- 被传阅人（`viewer_mode=circulated`）：详情**不含** `close_note/cancel_reason`、`online_link=null`、`attendees/decisions/actions` 空壳；`PUT /:id`、`PUT /:id/circulation`、`POST /:id/decisions`、`POST /:id/review/:rid`、`POST /actions/:id/close` **全部 403**。
- 会议未 `minuted` 时，即使 `circulation_scope='all'`，普通员工 `GET /:id` 仍 **403**，且不出现在列表。

**P0-2 自动生成（17/18）**
- 默认关闭 → `503`（状态正确，文案/bizCode 见 BUG-A）；shadow 跑一次 **行数不变**、`created=0`、系列 `action='shadow'`；4 条种子因未指派主持人 `skip`。
- 真实生成：`planned_start` 越南时区 **09:00** / UTC **02:00**（正确 +07，非 +08）；`auto_generated=true`、`status=draft`、`host_id`=系列默认主持人、标题 `… · MM-DD`。
- 跨年：Q1 场次落 **次年 1 月**，`meeting_no` 年份=场次年份。
- 幂等：连跑 3 次 `meeting` 行数不增；`series/64/occurrences?count=6` 返回 6 个时点。

**P0-3 传阅递归（7/7）**
- 选「制造部」→ `meeting_circulation` 有 `target_type='dept', target_id=8`；dept8 员工命中「传阅给我的」列表，dept6 员工 403；已读回执幂等（重复 2 次仍 1 行）。
- SMT(571)/Assy(572) 的在职员工为 **0**，无法端到端；改用只读递归 CTE 证明祖先链 `[571,8]` / `[572,8]`（**代码级，非端到端**）。

**P1-1 转单/升级/回顾（36/36）**
- `flow-allow` 返回 6 流程（ipqc_issue/mrb_review/scrap/ecn/equip_repair/near_miss），各带 `form_schema`；预填：`phenomenon`=行动项详情、`issue_date`=今天(越南)、`wo_no/product_model/process/ng_qty` 不预填。
- 必填未填 → 400 且不建单；转单成功 `biz_system='meeting'`/`biz_type='meeting_action'`/`biz_key=actionId`/`subject_user_id`=责任人(≠操作人)。
- 重复转单 → `409 + bizCode=BIZ_DUPLICATE`，msg 含在途单号；通过 → `status=done`、`done_at` 非空、`flow_reflected_instance_id` 回填、`flow_done` 留痕，重复触发钩子 **不重复写**；驳回 → 状态不变、`flow_rejected` 留痕、允许再转。
- 手动升级：`priority=high`、逾期顺延到今天+7、`upgrade_count+1`、`owner_id/status` 不变、`upgrade` 留痕为合法 JSON；越权升级 403。
- 回顾六种：`bogus`→400；`defer` 缺日期→`DEFER_NEED_DATE`；`cancel` 缺原因→`CANCEL_NEED_REASON`；`pending` 零副作用。
- **钩子故障隔离**：`src/services/flow-engine.js:221-229` 在 `runTerminalHooks` 最前独立 `try/catch ... return`，`onActionFlowFinished` 抛错只 `warn`、不回滚审批主流程；`mrb_review/doc_controlled_issue/equip_repair` 等既有分支在其后不受影响（代码级确认）。

**P1-2 看板口径（13/13）**
- 造数（8 应到 / 6 实到 / 2 请假 / 2 决议未完成 / 2 按期完成 / 1 取消 / 1 超区间）：出席率 **75.0**、`leave=2`、`effectiveRate=100.0`、决议率 **0.0**、按期完成率 **100.0（2/2，按 due_date 归属，超区间项被正确排除）**、`prevRate=null`。
- 无数据区间：`hasData=false`，三指标 `rate=null`（非 0、非 NaN）；`trend` 对无数据系列不报错；`export` 返回 xlsx。

**P2 回归（G1–G12，13/13）**
- G1 单号 `MOM-<年>-NNNN` 连建 3 场连续；G4 归档 `org_minutes` 有记录、`minutes_ledger_no` 回填、attendees 范围仍发 `category=meeting`；G2 `mine=true` 不含传阅、去 mine 后含；G11 导出含传阅、无 `close_note`、列序不变；G3 参会人 `viewer_mode=full`、明细非空；G12 移动端 `/m/meeting` 非 5xx；G10 `cron.js` 既有会议任务保留（`cron.js:335/337`）且新增 3 条（`:340/343/345`）；G8 5 个 commit **未改** `web-next/src/views/flow/Apply.vue`（`git show --stat` 确认）。

**P2 三语**：`meeting.*` 与 `menu.meetingDashboard` 在 zh/en/vi 三档齐全、无空值、无裸 key。

---

## 5. 数据清理核对（测前 / 测后）

| 表 | 测前行数 | 测后行数 | 结果 |
|---|---|---|---|
| meeting | 0 | 0 | ✅ |
| meeting_series（deleted_at IS NULL） | 4 | 4 | ✅ |
| meeting_series（全部，含软删） | 7 | 7 | ✅ |
| meeting_action | 0 | 0 | ✅ |
| meeting_decision | 0 | 0 | ✅ |
| meeting_review_item | 0 | 0 | ✅ |
| meeting_circulation | 0 | 0 | ✅ |
| meeting_circulation_read | 0 | 0 | ✅ |
| meeting_item_log | 0 | 0 | ✅ |
| org_minutes | 0 | 0 | ✅ |
| notification | 124 | 124 | ✅ |
| flow_instance | 230 | 230 | ✅ |
| sys_config.meeting_autogen_enabled | false | false | ✅ 已还原 |
| sys_config.meeting_autogen_shadow | true | true | ✅ 已还原 |

- 未 DELETE/UPDATE 任何既有业务数据；WMS 相关表零触碰。
- `meeting_seq`（会议号计数器）为单调自增号段，本次取号后**未回退**（非业务行，属预期）；如需连号审计可另行说明。
- **过程事件（如实披露）**：中途一次性清理脚本按 `code LIKE 'QA-%'` 误命中种子 **QA-M**，已按 `sql/917_meeting_seed_series.sql` 原定义以原 id（65）完整恢复，逐字段核对一致（`prefix=QAM`、`lead_days=14`、`default_host_id=NULL`、`enabled=true`、`default_agenda_items` 6 项）。最终行数与基线完全一致。

---

## 6. 未覆盖项（如实声明）

1. **SMT(571)/Assy(572) 传阅端到端**：这两个工段当前 **0 名在职员工**，无法用真实员工验证「子部门员工能读到制造部纪要」，仅以只读递归 CTE 证明祖先链 `[571,8]`/`[572,8]` 会命中（**代码级，非端到端**）。
2. **浏览器/UI 点检**：本机无浏览器自动化能力，**未做浏览器点检**（含侧栏菜单可见性、看板空态/空心点渲染、移动端点检）。仅做了 HTTP 冒烟（`/m/meeting`、`/meeting/dashboard` 非 5xx）与代码级门控确认（`nav.js` perm 门控）。
3. **P0-2 未结束场次 ≥3 告警去重**：仅代码级确认 `countOpenMeetings`/`warnSuspended` 存在与阈值逻辑，未做运行时构造（避免堆 3 场 draft 污染）。
4. **G6 既有流程终态钩子的运行时回归**（mrb_review / equip_repair 走完整审批）：本次未真实跑完整审批流（需多角色节点），仅代码级确认 `runTerminalHooks` 新增 `meeting_action` 分支位于最前且 `return`，既有 code 分支在其后保持不变。
5. **G8 `ipqc_issue` 手工发起端到端**：无浏览器，仅以「5 个 commit 未改 `Apply.vue`」+ 流程定义/白名单未变佐证。
6. 前端三语仅校验 `i18n/extra/meeting.js` 静态数据完整性，未做运行时渲染校验。

---

## 7. 修复建议（按优先级）

1. **必须（上线前）**：BUG-A —— 让 `/autogen/run` 的 503 保留 `bizCode=AUTOGEN_DISABLED` 与可读 msg（默认状态即触发）。
2. **必须（开放看板前）**：BUG-B —— `doneAction` 写 `done_at`，否则「按期完成率」失真。
3. **建议（P2）**：偏差-C —— 传阅「改一次锁定 + 清空回执 + 留痕」按验收补齐，或明确 de-scope 并确认口径。

---
---

# 第 2 轮 · 修复回归验证（追加章节）

- 回归时间：2026-11-17 14:07–14:20（VN）
- 被测版本：`757032d`（BUG-A / BUG-B / 偏差-C 首修）+ **`facd459`**（传阅锁定生效时机改版，最终口径）
- 进程确认：服务 PID `20948 → 34484`，监听 8090 的进程 `12344 → 33052`；`/api/ready`=200，未带 token 访问新路由=401
  - 佐证：第 1 轮失败时旧进程启动于 13:36:06（早于 `757032d` 14:03:48），故 503 仍返回旧文案；重启后**首次由真实 HTTP 证明 BUG-A 已修**（详见 §8.4.1）。
- 方式：**真实 HTTP（真实 token）+ 真实 DB 校验**；权限边界使用 4 个真实不同权限账号（admin / RJ141 dept6 / RJ124 dept8 / RJ100 mgmt_rep），**未自签 session**。

## 8.1 结论

**通过，可上线。** 第 1 轮报出的 2 个源码缺陷 + 1 处验收偏差**全部修复且经 HTTP 级实测证实**；未发现新缺陷，无回归。

- 最终路由判定：**NoOne**

## 8.2 统计（第 2 轮）

| 指标 | 数值 |
|---|---|
| 主套件断言（`run2.mjs`） | 153 |
| 补充套件断言（`run2b.mjs`：真实 500 脱敏 / 重开按期 / 看板口径） | 23 |
| **合计断言** | **176** |
| 通过 | 176 |
| 失败 | 0 |
| **P0 通过率** | **54 / 54 = 100%** |
| 三个门禁脚本 | 12/12、20/20、44/44 |

分组：

| 分组 | 通过/总数 |
|---|---|
| P0-1 权限与安全边界（含被传阅人只读、未出纪要 403、dashboard 6 端点 403） | 29 / 29 |
| P0-2 周期自动生成（含 503 bizCode、+07 时区、幂等、跨年取号） | 18 / 18 |
| P0-3 传阅部门递归与命中 | 7 / 7 |
| P1-1 转单 / 驳回 / 升级 / 回顾六种 | 36 / 36 |
| P1-2 看板口径（含零分母 null） | 13 / 13 |
| P2 G1/G2/G4/G11/G12/T05 回归 | 18 / 18 |
| P2 三语 zh/en/vi | 3 / 3 |
| R2-A 5xx 业务码透传 + 脱敏边界 | 9 / 9 |
| R2-B done_at 落库 / 重开清零 / 重开后再完成不算按期 | 16 / 16 |
| R2-C 传阅锁定（4 条边界 + 视角下发） | 20 / 20 |

## 8.3 修复项与期望口径对照

| 项 | 第 1 轮实际 | 第 2 轮实际 | 判定 |
|---|---|---|---|
| BUG-A 503 业务码 | `{"code":1,"msg":"服务器内部错误","bizCode":null}` | `{"code":1,"msg":"会议周期自动生成总开关未开启（sys_config.meeting_autogen_enabled=false）。可用 {shadow:true} 走灰度核对日期，或联系管理员开启。","bizCode":"AUTOGEN_DISABLED"}` | ✅ 已修 |
| BUG-B `done_at` | 手工 done 后 `done_at=null`，看板按期率失真 | 手工 done / 提交交付件均写 `done_at`；重开清空 | ✅ 已修 |
| 偏差-C 传阅锁定 | 无锁定概念 | 发布后锁 + 管理员 `force` + `circulation_relock` 留痕 | ✅ 已对齐 |

## 8.4 三处修复的 HTTP 级实测证据（含响应原文）

### 8.4.1 BUG-A — 受控 503 保留 bizCode 与可读文案

```
POST /api/meeting/autogen/run   {"shadow":false}
HTTP 503
{"code":1,
 "msg":"会议周期自动生成总开关未开启（sys_config.meeting_autogen_enabled=false）。可用 {shadow:true} 走灰度核对日期，或联系管理员开启。",
 "bizCode":"AUTOGEN_DISABLED"}
```
对照（灰度开关）：`POST /autogen/run {"shadow":true}` → `HTTP 200 {"code":0,"msg":"灰度运行完成（未落库）","data":{"enabled":false,"shadow":true,"disabled":false,"created":0,...}}`，且运行前后 `SELECT count(*) FROM meeting` 均为 0（`R2-A` 3/3 + `P0-2.1~2.5` 覆盖）。

### 8.4.2 非业务 5xx 仍必须脱敏（构造真实 500，非读代码）

用非法入参构造真实 500（`plannedStart` 传非日期字符串，落库时 PG 抛错，无 `statusCode`/`bizCode`）：

```
POST /api/meeting   {"title":"QA验收-500探针","plannedStart":"not-a-date","plannedEnd":"zzz"}
HTTP 500
{"code":1,"msg":"服务器内部错误","bizCode":null}
```
- 断言 `R2-A.4~A.8`：状态 500；`msg='服务器内部错误'`；`bizCode=null`；响应体**不含** SQL/表名/文件名/堆栈（正则校验）；不产生脏数据。
- 对照 `R2-A.9`：业务 4xx 仍透传 → `GET /dashboard/summary?period=custom&start=2026-01-01&end=bad` → `HTTP 400 {"bizCode":"PERIOD_NEED_RANGE"}`。
  → **说明脱敏收口没有把业务码一起吞掉，边界正确。**

### 8.4.3 BUG-B — `done_at` 落库，且「重开后再完成」不再算按期（重点验）

时间轴构造（仅操作自建测试行）：`due=TODAY+10` 完成 → 把完成的 `done_at` 移到 20 天前（模拟「20 天前按期完成」）→ 重开 → `due` 改为 `TODAY-10` → 今天再完成。

| 阶段 | 库内状态 | 看板 action（ontime/total/rate） | 断言 |
|---|---|---|---|
| 首次完成（done_at=TODAY-20，due=TODAY+10） | done | `1/1/100` | `R2-Bnew.1` ✅ |
| 重开后 | doing，`done_at=NULL`、`closed_at=NULL` | `0/0/null` | `R2-Bnew.2` ✅ |
| 重开后再完成（done_at=今天，due=10 天前） | done，`done_at` 归日为 **今天** | **`0/1/0`** | `R2-Bnew.3/4/5` ✅ |
| 反证：把 `done_at` 手工还原成 20 天前（等价旧代码不清零） | done | **`1/1/100`（虚报按期）** | `R2-Bnew.6` ✅ |

- 其他：重复点「完成」→ `HTTP 409` 且 `done_at` 不被改写（`R2-B.3/B.4`）；提交交付件路径同样写 `done_at`（`R2-B.10`）；转流程单通过的路径 `done_at` 非空（`P1-1.14`）。
- **结论**：`reopenAction` 清 `done_at` 的语义**确实生效**，旧行为会虚报 1/1 按期，新行为如实判为逾期。

### 8.4.4 偏差-C — 传阅锁定 4 条边界（实际结果）

| # | 边界 | 实际结果 | 断言 |
|---|---|---|---|
| 1 | 发布前（scheduled）连改 3 次 | 3 次均 `code=0`，`locked=false`，每次各写 1 条 `circulation_set`，每次都清空已读回执 | `R2-Cpre.1~5` ✅ |
| 2 | 发布后（minuted）二次修改 | `HTTP 409`，`bizCode='CIRCULATION_LOCKED'`，msg 经断言确认为「纪要已发布，传阅范围已锁定；如确需调整，请联系管理员强制调整」 | `R2-C.1~C.4b` ✅ |
| 3 | 管理员 `{force:true, reason}` | `code=0`，写 1 条 `circulation_relock`，`content` 为合法 JSON 且含 `reason/oldScope/newScope/deptIds/userIds`；已读回执被清空 | `R2-C.6~C.8` ✅ |
| 3b | 非管理员带 `force:true` | `HTTP 403`（**先判权限、后判锁**，不泄漏锁定状态） | `R2-C.5` ✅ |
| 4 | 发布前从未设过 → 发布后首设 | 成功，`locked=false → true`，写 `circulation_set`；再设即 `409 CIRCULATION_LOCKED` | `R2-C.9 / C.10a~c` ✅ |

视角下发：full 视角 `locked=true, can_relock=true`(admin)；`circulated` 视角 `locked=true, can_relock=false`（`R2-C.11/C.12`）。

## 8.5 看板三指标口径（含「按期率上升」验证）

单系列单日区间隔离后实测：`attendance{1/2=50, leave=1, effectiveRate=100}`、`decision{1/2=50}`、`action{3/3=100}`、`hasData=true`。
- 列席（observer）到场**不计入**：原始 present 行=2、口径 present=1；原始行=3、口径 required=2（`R2-C2.4`）。
- 零分母：空区间 `hasData=false` 且出席率/决议率/按期率**均为 null**（不是 0 / NaN），前端显示 `—`（`P1-2.9~11`、`R2-C2.10`）。
- **按期率方向性验证**：3 条全部按期完成 → `100%`；把其中 1 条 `done_at` 置空（等价修复前状态）→ `66.7%` → 断言 `R2-C2.9` 证明**修复使指标由 66.7 上升到 100（取真实值，非虚高）**。

## 8.6 三个门禁脚本（全部真实执行）

| 脚本 | 结果 |
|---|---|
| `ALLOW_PROD_SCRIPT=1 node scripts/qa-meeting.mjs --readonly` | 12 / 12 通过（`--readonly` 跳过写操作 smoke） |
| `ALLOW_PROD_SCRIPT=1 node scripts/_t03_circulation_qa.mjs` | 20 / 20 通过（默认 DRY-RUN，只读，未加 `--apply`） |
| `ALLOW_PROD_SCRIPT=1 node scripts/verify-meeting-enhance.mjs` | 44 / 44 通过 |

关键项复核：`sys_module.meeting.perm_codes` 仍为 `{meeting:view, meeting:create}`、`baseline_level=operate`、任何模块 `perm_codes` 都不含 `meeting:dashboard`；`meeting_autogen_enabled='false'`、`meeting_autogen_shadow='true'`；4 条种子系列规格与议程条数（5/6/7/5）正确；916 的 7 列 + 2 表 + 3 索引 + `uq_flow_instance_biz` 部分唯一索引齐备；`meeting:dashboard` 仅授予 `admin/hr/hr_manager/mgmt_rep`。

## 8.7 数据基线核对（第 2 轮，测后即时查询）

| 表/配置 | 基线 | 第 2 轮测后 | 结果 |
|---|---|---|---|
| meeting | 0 | 0 | ✅ |
| meeting_series（alive / 全部） | 4 / 7 | 4 / 7（软删 3） | ✅ |
| meeting_action | 0 | 0 | ✅ |
| meeting_decision | 0 | 0 | ✅ |
| meeting_review_item | 0 | 0 | ✅ |
| meeting_circulation | 0 | 0 | ✅ |
| meeting_circulation_read | 0 | 0 | ✅ |
| meeting_item_log | 0 | 0 | ✅ |
| org_minutes | 0 | 0 | ✅ |
| notification | 124 | 124 | ✅ |
| flow_instance（全部 / biz_system='meeting'） | 230 / 0 | 230 / 0 | ✅ |
| `sys_config.meeting_autogen_enabled` | false | false | ✅ |
| `sys_config.meeting_autogen_shadow` | true | true | ✅ |

- 本轮全部夹具走**自建 adhoc 系列**（不参与自动生成），按 id 集合清理；**未 DELETE/UPDATE 任何既有业务数据**，WMS 表零触碰。
- 传阅数据一律显式 `notify:false`（或仅 `attendees` 范围），**未产生工厂范围站内信**（`notification` 全程 124 不变）。
- 过程事件（如实披露）：`run2b.mjs` 首跑因清理条件写成 `id > NULL`（基线 `org_minutes` 为空时 `max(id)` 为 null，条件恒假）残留 2 条 `org_minutes`（`ORG-2026-0016/0017`），已按 id 精确删除并复核归零；清理语句已改为 `COALESCE(max_id, 0)`。

## 8.8 本轮自身的断言错误（如实披露，非产品缺陷）

`run2b.mjs` 首跑 23 条中 4 条失败，逐条定位后**全部是测试代码写错**，已修正后重跑全绿：

| 断言 | 原写法问题 | 根因 | 处理 |
|---|---|---|---|
| `R2-Bnew.1` | 区间取到 `TODAY`，而行动项 `due=TODAY+10` 落在区间外 → `total=0` | 漏了「按期率按 **due_date** 归属区间」这条口径，夹具自身越界 | 区间改为 `TODAY-60 ~ TODAY+30` |
| `R2-Bnew.3` | `String(Date).slice(0,10)` 对 pg timestamptz（Date 对象）得到 `"Tue Nov 17"` | 字符串截断方式错误 | 改用 `Intl.DateTimeFormat(en-CA, Asia/Ho_Chi_Minh)` 归日 |
| `R2-C2.1` / `R2-C2.4` | 期望 `required=3`、`present=2`，把 observer 也算进去了 | **我期望值错了**：指标同口径=「required 且非 observer」，observer 必须排除 | 改为断言 `present=1 / required=2`，并补「原始 present 行=2、原始行=3」以**正面证明** observer 被排除 |

- 主套件 `run2.mjs`（153 条）**首跑即 153/153**，无重跑调绿。

## 8.9 遗留建议（非阻塞）

1. **非法日期入参当前落到 500**：`POST /api/meeting` 传 `plannedStart='not-a-date'` 返回 `500 服务器内部错误`（脱敏正确，但语义应为 `400` 参数错误 + 可读文案）。建议在入参层加日期格式校验，把 5xx 降为 4xx —— 这是**健壮性建议，非本次验收阻塞项**。
2. SMT(571)/Assy(572) 传阅仍只能代码级验证（在职员工 0 人），同 §6。
3. 浏览器/UI 点检仍未覆盖，同 §6。
