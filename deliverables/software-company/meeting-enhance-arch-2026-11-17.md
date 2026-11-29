# 系统架构设计 · 越南工厂 OA「会议与协同」模块增强

> 上游输入：`meeting-enhance-prd-2026-11-17.md`（PRD v1，含 §11 已拍板 Q1–Q8）
> 本文只描述本次增量。既有能力（状态机 / 参会人快照 / 交付件审核 / 会前回顾 / 纪要双语 / 逾期扫描）按现状保留。
> **编号体系**：`T01–T05` 五个实现任务，对应 PRD 阶段 0/1/2/3。

---

## 0. 现场核实结论与 PRD / 任务说明的偏差更正

> 以下 9 条均已对生产库与源码实测（只读），**先看这一节**，后面所有设计都以此为准。

| # | PRD / 任务说明的说法 | 实测结果 | 处置 |
|---|---|---|---|
| **C1** | 迁移用 `902_meeting_enhance.sql` / `903_meeting_seed_series.sql` | **902/903 均已被占用**（`902_module_position_class.sql`、`903_flow_class_exceptions.sql`），900 段实际已排到 **915** | 改用 **`916_meeting_enhance.sql`** / **`917_meeting_seed_series.sql`** |
| **C2** | PRD §8.1 #7：新建 `idx_flow_biz`，且必须 `CREATE INDEX CONCURRENTLY` | `uq_flow_instance_biz ON (biz_system,biz_type,biz_key) WHERE status IN ('draft','running')` **已存在且定义正确**；`flow_instance` 仅 **230 行** | 不新建同义索引；只补一个"终态对账"用的部分索引（`WHERE status NOT IN ('draft','running')`）。230 行 **普通 `CREATE INDEX` 即可**，无需 CONCURRENTLY，也无需单独执行脚本 |
| **C3** | S0-2：修 `tools/qa-meeting.mjs` 的自清理 | **`qa-meeting.mjs` 全盘不存在**（`server/scripts/` 与 `server/tools/` 均无）；909 迁移注释里提到的 perm-scope 门禁也因此失效 | P0-2 从"修"改为**新建** `server/scripts/qa-meeting.mjs`（自清理 + 非生产库校验 + perm-scope 断言） |
| **C4** | 传阅"制造部含 4 个工段 SMT/插件/组装/包装" | `org_department` 中制造部（id=8）**只有 2 个下级**：`SMT(571)`、`Assy(572)`，均 `code` 为空 | 递归 CTE 必须按 `parent_id` 递归，不许按 code；验收文案改为 SMT/Assy |
| **C5** | 权限码 `meeting:dashboard` 授 admin/hr/HR经理/总经理 | **`gm` / `gm_assistant` / `vp` 三个角色当前 0 名在册人员** | 授 `admin`、`hr`、`hr_manager`、`mgmt_rep`（管理者代表，系管评召集人）。总经理账号上线时单独人工授 |
| **C6** | PRD R3-3 字段映射表按 `title/subject/issue_title`、`due_date/plan_finish` 等语义键名编写 | 6 个白名单流程的**真实 form_schema**（见 §4.5）里：**没有任何流程有"截止日"字段**；只有 `ecn` 有 `subject`；`ecn.effective_date` 是"生效日期"（≠截止日）；`equip_repair.fault_time` 是 **datetime** | 映射表**重写**（§4.5）。把 `due_date → ecn.effective_date` 预填会误导审批人，**明确禁止** |
| **C7** | `GET /api/flows/:id` 可直接取 schema 用于转单弹窗 | 该接口有模块级闸门 `levelOf(user, flowModuleCode(code)) === 'none' → 403`；而 `createInstance` **不做**模块校验 | 转单弹窗改走**新增的** `/api/meeting/flow-allow`（服务端代理取 schema，闸门换成 `meeting:view`）；转单本身在服务端完成，不要求用户持有目标流程模块权限（理由与风险见 §4.6） |
| **C8** | 错误响应透传 `bizCode: 'BIZ_DUPLICATE'` | `middleware/index.js` 的 `wrap()` → `resolveErrorResponse()` **只回 `{code:1,msg}`**，`bizCode` 被丢弃（只有 `routes/flow.js:1057` 自己单独特判） | 需在 `resolveErrorResponse` 返回值里**追加** `bizCode` 字段（纯增量，不改 msg/status）。见 §3.2 |
| **C9** | `flow_instance` 终态叫 `approved` | 实例终态实际写的是 **`'completed'`**（`flow-engine.js:1042`）；`'approved'` 只出现在 `flow_task` 与外部同步口径 | 回写判定用 `status IN ('completed','approved')` |

**另有一条既存隐患（不属本次范围，但会踩到）**：`meeting-service.insertAttendees()` 里 `SELECT ... d.name_en`，而 `org_department.name_en` **不在任何迁移文件里**（生产库有、`sql/` 重建的新库没有）。本次不动它，但工程师若在空库验收会撞到 `column d.name_en does not exist`。

---

## 1. 实现方案

### 1.1 核心难点与选型

| 难点 | 判断 | 方案 |
|---|---|---|
| 2082 行的 `meeting-service.js` 不敢动 | 真实风险：60 个导出函数、55 条路由都挂它，任何大改都会把存量流程带崩 | **不重构**。新功能全部落在 **5 个新服务文件 + 1 个 lib** 中；`meeting-service.js` 只做 **6 处单点分支**（每处 ≤25 行，逐处给出改造前后对比，见 §2.3） |
| 周期计算与时区 | 现库"今天/逾期"全用 `Asia/Shanghai`；工厂在 UTC+7。生成任务若沿用 +08，**每场会偏 1 小时** | 新增 `src/lib/meeting-time.js`，常量 `MEETING_TZ='Asia/Ho_Chi_Minh'`；日历运算**全部走 `Date.UTC` 纯日历日加减**，只在拼装最终时刻时贴 `+07:00` 偏移。**不碰**任何既有 `Asia/Shanghai` |
| 传阅的部门下钻 | 一级部门 8 个，制造部仅 2 个二级；未来可能加三级 | 两套 SQL：**向上走祖先链**（每次请求可见性判定，深度 ≤3，1 次查询）；**向下递归展开**（算"应读人数"，一次批量） |
| 传阅不能出现"只读用户能点按钮" | `getMeeting` 一次下发全量行（含 `close_note`、`review_note`） | 新增 `viewer_mode: 'full' \| 'cc'` 字段，`cc` 时服务端**脱敏**（删掉 5 个字段）+ 前端整页只读。**不靠前端藏按钮兜底** |
| 转单动态表单 | 前端已有 743 行 `views/flowcfg/Apply.vue` 渲染动态表单，但它服务**全部** 33 个流程 | **不改 Apply.vue**（回归面过大）。新建 `ToFlowDialog.vue` 只服务本模块，字段类型收敛在 6 个 schema 内（text/textarea/number/date/datetime/select/user_multi/table/file），未知 type 降级为 text 并 warn |
| 流程单结果回写 | 唯一零延迟钩子是 `flow-engine.runTerminalHooks()`，按 `def_code` 分发，且 `mrb_review`/`equip_repair` 的 code 分支**已被占用** | 在 `runTerminalHooks` 顶部**加 1 个按 `biz_type` 判定的分支**（不进 code 分发，不与既有分支冲突）；驳回/撤销无钩子，由 **10 分钟对账任务**兜底。两者调用**同一个幂等函数** |
| 自动生成"没人管就灌垃圾" | PRD 已想到（未结束 ≥3 暂停）；但漏了一层：上线首日可能一次性补出大量历史场次 | 三层闸：`sys_config.meeting_autogen_enabled`（默认 false）+ `meeting_autogen_shadow`（默认 true，只记日志）+ **单系列单次最多 2 期** |
| 度量口径 | 分母为 0 会出 `NaN` / `0%`，管理层看到的数字会假 | 所有聚合在 SQL 里用 `CASE WHEN denom > 0 THEN ... END`，返回 `null`；序列化层统一把 `null` → 前端 `—`；看板有数据/无数据两条渲染路径 |

**不引入任何新依赖**：Excel 用已有 `xlsx@0.20.3`（`services/schedule-plan-excel.js` 是同款范式），前端用已有 Element Plus，不加 UI 库，不加日历库。

**架构模式**：保持"路由薄 / 服务厚 / SQL 直给"。新服务不定义 class，一律 `export async function`（与既有 60 个导出一致），数据模型用 `classDiagram` 表达表与聚合结构（§4）。

### 1.2 分层实施路径

```
                          ┌──────────────────────────────────────────┐
  请求 → routes/meeting.js│ 新增 15 条路由（静态段必须在 /:id 之前！）  │
                          └───────────────┬──────────────────────────┘
                                          ▼
  ┌───────────────────────────────────────────────────────────────────────────┐
  │ 服务层（新增，互不 import，只依赖 lib + db + notify + flow-engine 导出）    │
  │  meeting-schedule.js   周期计算 + 自动生成 + 暂停生成 + shadow            │
  │  meeting-circulation.js 传阅写入 / 祖先链判定 / 应读人数 / 已读回执        │
  │  meeting-flow-bridge.js 转单 + 结果回写 + 行动项关联单查询                 │
  │  meeting-review.js      六种回顾处理副作用 + 手动/自动升级                │
  │  meeting-metrics.js     3 指标 + 趋势 + 部门维度 + TOP10                  │
  │  meeting-metrics-excel.js  三 sheet 导出（xlsx）                          │
  └───────────────┬───────────────────────────────────────────┬───────────────┘
                  ▼                                           ▼
  ┌───────────────────────────────────┐   ┌───────────────────────────────────┐
  │ meeting-service.js（既有 2082 行）  │   │ flow-engine.js（既有）              │
  │  6 处单点分支，不新增导出即复用     │   │  runTerminalHooks 顶部 +1 分支     │
  └───────────────┬───────────────────┘   └───────────────────────────────────┘
                  ▼
  ┌───────────────────────────────────────────────────────────────────────────┐
  │ 数据层：916 DDL（6 张/列变更 + 3 索引 + 3 配置 + 1 权限码）/ 917 种子 4 条 │
  └───────────────────────────────────────────────────────────────────────────┘
                  ▼
  ┌───────────────────────────────────────────────────────────────────────────┐
  │ 定时任务 cron.js：schedule(fn, minutes, label) 追加 3 条                    │
  │  meetingAutogen 1440 / meetingFlowReconcile 10 / meetingAutoEscalate 1440  │
  └───────────────────────────────────────────────────────────────────────────┘
```

各阶段落点：

| 阶段 | 路由层 | 服务层 | 数据层 | 定时任务 | 前端 |
|---|---|---|---|---|---|
| **0 治理** | — | — | `916`（结构+开关+权限码）、`917`（4 条种子） | — | `Series.vue` 前置：清理后下拉为空 |
| **1-A 周期生成** | `GET /autogen/preview`、`POST /autogen/run`、`GET /series/:id/occurrences` | `meeting-schedule.js`（新）、`meeting-service.nextMeetingNo`（改） | `meeting.auto_generated` + `uq_meeting_auto_occ`、`meeting_series.lead_days` | `meetingAutogen`（1440min） | `Series.vue`（lead_days + 周期参数）、`List.vue`（待排期分组） |
| **1-B 传阅** | `PUT/GET /:id/circulation`、`POST /:id/circulation/read`、`GET /circulation/all` | `meeting-circulation.js`（新）、`isMeetingVisible`/`buildMeetingFilter`/`getMeeting`/`confirmMinutes`（改） | `meeting.circulation_scope`、`meeting_circulation`、`meeting_circulation_read` | — | `CirculationDialog.vue`（新）、`Detail.vue`、`List.vue`、`Minutes.vue` |
| **2-A 转单** | `GET /flow-allow`、`GET /actions/:id/flows`、`POST /actions/:id/to-flow` | `meeting-flow-bridge.js`（新）、`flow-engine.runTerminalHooks`（改）、`middleware.resolveErrorResponse`（改） | 复用 `biz_*`；`meeting_action.flow_reflected_instance_id` | `meetingFlowReconcile`（10min） | `ToFlowDialog.vue`（新）、`Detail.vue`、`Actions.vue` |
| **2-B 升级** | 复用 `POST /:id/review/:rid`、新增 `POST /actions/:id/escalate` | `meeting-review.js`（新）、`handleReview`（改） | `done_at / upgrade_count / last_upgrade_at` | `meetingAutoEscalate`（1440min，同 `meetingAutogen` 线程复用） | `ReviewHandleDialog.vue`（新）、`Detail.vue` |
| **3 看板** | `GET /dashboard/{summary,trend,overdue-top,export}` | `meeting-metrics.js` + `meeting-metrics-excel.js`（新） | 复用；补 `idx_action_open_due` | — | `Dashboard.vue`（新）、`pages.js`、`nav.js`、`common.js`、i18n |

---

## 2. 文件清单

### 2.1 完整清单

| 路径 | 性质 | 改动摘要 | 预估行数 |
|---|---|---|---|
| `server/sql/916_meeting_enhance.sql` | 新增 | DDL：`meeting` 2 列 + 1 部分唯一索引；`meeting_series.lead_days`；`meeting_action` 4 列；`meeting_circulation` / `meeting_circulation_read`；`flow_instance` 对账索引；3 条 `sys_config`；权限码 `meeting:dashboard` + 角色授权 | ~130 |
| `server/sql/917_meeting_seed_series.sql` | 新增 | 4 条种子系列（`OPS-WK`/`QA-M`/`MGMT-Q`/`DEPT-W`），三语议程，`WHERE NOT EXISTS(code)` 幂等 | ~110 |
| `server/sql/918_meeting_enhance_rollback.sql` | 新增 | 回滚脚本（**默认不执行**，仅审计留档；DROP 前先 `\i` 备份说明） | ~35 |
| `server/scripts/_meeting_cleanup_qa.mjs` | 新增 | 清理 3 条测试残留系列：`--dry-run` 打清单（含关联会议数/事项数）→ 关联 >0 拒绝执行 → `--apply` 软删 + `pg_dump` 备份 | ~150 |
| `server/scripts/qa-meeting.mjs` | 新增 | 会议模块 smoke + **`finally` 自清理**（按本次 id 集合删 7 类）/ 非生产库校验（`sys_config.env`）/ perm-scope 断言（909 收窄结果不被 119 打回） | ~320 |
| `server/scripts/verify-meeting-enhance.mjs` | 新增 | 上线前自检门禁：DDL 列/表/索引是否到位、种子 4 条、开关默认值、权限码已授、`uq_flow_instance_biz` 仍在 | ~140 |
| `server/src/lib/meeting-time.js` | 新增 | `MEETING_TZ`、`tzParts`、`tzToday`、`wallClockToIso`、`addDays`、`clampDayOfMonth`、`computeNextOccurrence`、`parseCycleParam` | ~200 |
| `server/src/services/meeting-schedule.js` | 新增 | `generateDueMeetings`、`previewDueMeetings`、`suspendSeriesMeetings`、`resumeSeries`、`isAutogenEnabled`、`isShadowMode` | ~250 |
| `server/src/services/meeting-circulation.js` | 新增 | `deptAncestorIds`、`deptDescendantUserIds`、`setCirculation`、`getCirculation`、`markCirculationRead`、`isCirculatedTo`、`resolveViewerMode`、`serializeForViewer` | ~230 |
| `server/src/services/meeting-flow-bridge.js` | 新增 | `listAllowedFlows`、`listActionFlows`、`createFlowFromAction`、`onActionFlowFinished`、`syncActionFlowResults`、`buildPrefill` | ~260 |
| `server/src/services/meeting-review.js` | 新增 | `applyReviewHandle`（六种）、`escalateAction`、`scanAutoEscalate`、`notifyEscalation` | ~240 |
| `server/src/services/meeting-metrics.js` | 新增 | `summary`、`seriesTrend`、`deptBreakdown`、`overdueTop`、`resolvePeriod`、`metaForDashboard` | ~280 |
| `server/src/services/meeting-metrics-excel.js` | 新增 | 三 sheet（指标卡/分期趋势/逾期明细）xlsx，双语表头 | ~150 |
| `server/src/services/meeting-service.js` | **修改** | **6 处单点分支**：`nextMeetingNo`、`isMeetingVisible`、`buildMeetingFilter`、`getMeeting`、`confirmMinutes`、`handleReview`（逐处 before/after 见 §2.3） | +120 |
| `server/src/routes/meeting.js` | 修改 | 新增 15 条路由（静态段插在 `/api/meeting/:id` 之前） | +90 |
| `server/src/services/cron.js` | 修改 | import + 3 条 `schedule(...)` 注册 | +8 |
| `server/src/services/flow-engine.js` | 修改 | `runTerminalHooks()` 顶部 +1 个 `biz_type` 分支（6 行，含 try/catch） | +6 |
| `server/src/middleware/index.js` | 修改 | `resolveErrorResponse()` 返回值追加 `bizCode`（2 行）+ `wrap()` 透传（1 行） | +3 |
| `web-next/src/config/pages.js` | 修改 | +1 条 `/meeting/dashboard` 路由（`/meeting/:id` 之前） | +1 |
| `web-next/src/config/nav.js` | 修改 | `menu.hrMeeting` 组追加「会议看板」子项 | +6 |
| `web-next/src/i18n/extra/meeting.js` | 修改 | +48 条三语词条（§6.4 全量清单，含 `menu.meetingDashboard`） | +160 |
| `web-next/src/views/meeting/common.js` | 修改 | `CIRCULATION_SCOPES`、`FLOW_STATUS_TAG`、`tzToday()`、`cycleParamText()` 扩展 | +45 |
| `web-next/src/views/meeting/Series.vue` | 修改 | `lead_days` 输入 + 周期参数动态区（weekday/time、day、month_of_quarter、anchor_date）+ "未指派主持人 ⚠ 不会自动生成"提示 + 停用前确认弹窗（列清单） | +110 |
| `web-next/src/views/meeting/List.vue` | 修改 | 「待排期」分组（`status=draft AND auto_generated`）+ 「全厂纪要（本月 N 篇）」入口 + `MOM-xxxx · 自动` 徽章 | +95 |
| `web-next/src/views/meeting/Detail.vue` | 修改 | 传阅范围对话框接入 + `viewer_mode='cc'` 只读模式（隐藏 6 个操作区、隐藏 `close_note`/审核意见）+ 已读回执条 + 行动项"转流程单"按钮与单号徽章 + 回顾项"升级" | +190 |
| `web-next/src/views/meeting/Actions.vue` | 修改 | 行操作「转流程单」+ 单号 chip + "升级"入口 | +70 |
| `web-next/src/views/meeting/Minutes.vue` | 修改 | 台账列表增加“传阅范围”列 + 只读视角下不可编辑 | +40 |
| `web-next/src/views/meeting/components/CirculationDialog.vue` | 新增 | 三档单选 + 8 个一级部门多选 + 含子部门提示 + 预估可见人数（调 `GET /circulation` 预算） | ~190 |
| `web-next/src/views/meeting/components/ToFlowDialog.vue` | 新增 | 白名单下拉 + 按 `form_schema` 渲染 9 种字段 + 预填高亮 + 必填校验 + 409 冲突提示 | ~280 |
| `web-next/src/views/meeting/components/ReviewHandleDialog.vue` | 新增 | 六种处理方式；`defer` 要求新期限、`cancel` 要求原因、`upgrade` 要求原因 + 高亮副作用说明 | ~160 |
| `web-next/src/views/meeting/Dashboard.vue` | 新增 | 筛选栏 + 3 指标卡（含环比） + 近 6 期折线（空心点断线） + 部门条形 + 逾期 TOP10 + 双空态 + 导出 | ~320 |

合计：**新增 14 个文件 / 修改 13 个文件**。

### 2.2 为什么文件落在这些位置（而不是别处）

- **不拆 `meeting-service.js`**：它是模块唯一入口，已被 `routes/meeting.js` 与 `cron.js` 静态 import。新增功能放独立文件，由 `routes/meeting.js` 直接 import，`meeting-service.js` 保持"老逻辑的权威"。
- **`lib/` 而不是 `services/`**：`computeNextOccurrence` 是纯函数（日期算术），要能被 `meeting-schedule.js`、`meeting-metrics.js`、前端对齐的测试同时复用，且 `lib/` 里既有 `payroll-core.js` 这类纯逻辑先例。
- **`scripts/` 而不是 `tools/`**：`server/tools/` **不存在**，项目所有脚本都在 `server/scripts/`。PRD 里的 `tools/` 路径是错的。

### 2.3 六处既有函数改造：前后逻辑对比（**逐字对照，工程师照此实现**）

#### ① `nextMeetingNo(exec)` → `nextMeetingNo(exec, year)`

```js
// 改造前
async function nextMeetingNo(exec) {
  const { year } = (await exec(
    `SELECT EXTRACT(YEAR FROM (now() AT TIME ZONE 'Asia/Shanghai'))::int AS year`
  )).rows[0];
  ... // meeting_seq upsert, RETURNING last_no
}

// 改造后（向后兼容：不传 year 时行为与改造前逐字一致）
async function nextMeetingNo(exec, year = null) {
  let y = toInt(year, { min: 2000, max: 2999 });          // toInt 已存在
  if (y == null) {
    y = (await exec(
      `SELECT EXTRACT(YEAR FROM (now() AT TIME ZONE 'Asia/Shanghai'))::int AS year`
    )).rows[0].year;                                      // ← 既有口径不动
  }
  const row = (await exec(
    `INSERT INTO meeting_seq (year, last_no) VALUES ($1, 1)
     ON CONFLICT (year) DO UPDATE SET last_no = meeting_seq.last_no + 1
     RETURNING last_no`, [y]
  )).rows[0];
  return `MOM-${y}-${String(row.last_no).padStart(4, '0')}`;
}
```
- **手工建会（`createMeeting`）不传第二参** → 仍按 `Asia/Shanghai` 当前年 → **零行为变化**。
- 只有 `meeting-schedule.js` 生成时传 `plannedStart 在 MEETING_TZ 下的年份`。

#### ② `isMeetingVisible(m, user)` 追加传阅分支（**原有判定顺序一字不动，只在 `return false` 之前插入**）

```js
async function isMeetingVisible(m, user) {
  if (!m) return false;
  if (isMeetingManager(user)) return true;
  if (!hasMeetingRead(user)) return false;
  const uid = Number(user.id);
  if (host/recorder/creator) return true;
  const direct = await one(`SELECT 1 FROM meeting_attendee ...`);
  if (direct) return true;
  if (m.series_id) { ...seriesMember... if (seriesMember) return true; }

  // ===== 新增：纪要传阅分支（只读人群） =====
  // 生效条件：必须已出纪要；未出纪要一律不放行（不因 scope 有值而放行）
  if (['minuted', 'closed'].includes(m.status) && m.circulation_scope !== 'attendees') {
    const { isCirculatedTo } = await import('./meeting-circulation.js');  // 动态 import 防环
    if (await isCirculatedTo(m, user)) return true;
  }
  return false;
}
```
> **必须用动态 import**：`meeting-circulation.js` 需要复用 `meeting-service.js` 的 `bizError`，静态 import 会成环（项目里 `flow-engine.js` 对业务模块已用同款动态 import 规避）。

#### ③ `buildMeetingFilter(filters, user)` 追加传阅可见（**否则 List / 导出看不到被传阅的纪要**）

```js
// 改造前（else if 分支末）
  where += ` AND (m.host_id = $u OR m.recorder_id = $u OR m.created_by = $u
                  OR EXISTS (...meeting_attendee...)
                  OR EXISTS (...same series...))`;

// 改造后：在同一括号内追加 1 个 OR
                  OR ( m.status IN ('minuted','closed')
                       AND m.circulation_scope <> 'attendees'
                       AND ( m.circulation_scope = 'all'
                             OR EXISTS (SELECT 1 FROM meeting_circulation mc
                                         WHERE mc.meeting_id = m.id
                                           AND ( (mc.target_type='user' AND mc.target_id=$u)
                                              OR (mc.target_type='dept' AND mc.target_id = ANY($anc::bigint[])) ) ) ) )
```
- `$anc` = 当前用户部门的**祖先链 id 数组**（含自身），在 `buildMeetingFilter` 外算一次传入。非管理者才追加；管理者本来就全可见。
- **`mine==='true'` 分支不改**（"我的会议"语义就是"我参与的"，不该塞传阅）。

#### ④ `getMeeting(id, user)` 追加只读视角脱敏（3 行 + 2 处 map）

```js
export async function getMeeting(id, user) {
  const m = await assertMeetingVisible(id, user);
  const { resolveViewerMode, serializeForViewer } = await import('./meeting-circulation.js');
  const viewerMode = await resolveViewerMode(m, user);       // 'full' | 'cc'
  ... 原有 6 个 Promise.all ...
  const out = { meeting: m, series, attendees, decisions, actions, review, ledger,
                can_edit_minutes: ..., viewer_mode: viewerMode, ... };  // ← 新增字段
  return viewerMode === 'cc' ? serializeForViewer(out) : out;           // ← cc 时脱敏
}
```
`serializeForViewer` 删除/置空：`meeting.cancel_reason`、`actions[].close_note`、`actions[].done_note`、`submissions[].review_note`、`attendees[].note`（请假备注）；并把 `review` 置 `[]`、`ledger` 置 `null`（台账属归档内部信息）。同时把 `can_*` 全部置 `false`。

#### ⑤ `confirmMinutes(id, data, user)` 追加传阅落库与分范围通知

```js
// 改造前尾部：await archiveMinutesToLedger(...) → await notifyAttendees(id, {...})
// 改造后：
  const scope = pickEnum(data?.circulationScope, ENUM.circulationScope,
                         { field: 'circulationScope', label: '传阅范围', def: m.circulation_scope || 'attendees' });
  const cir = await circulation.setCirculation(id, { scope, deptIds: data?.deptIds }, user); // 事务内 delete+insert
  // 通知：分范围（attendees 保持现状；departments 只通知 ≤80 人；all 不发）
  const notified = await circulation.notifyByScope(updated, cir);
```
- `ENUM` 加一项：`circulationScope: ['attendees','departments','all']`。
- **`attendees` 分支的 `notifyAttendees` 调用原文保留**，代码路径不换，只在外层加 `if`。
- 纪要正文/台账归档逻辑不动。

#### ⑥ `handleReview(meetingId, rid, data, user)` 从空壳变有副作用

```js
// 改造前：只 UPDATE handle_type
// 改造后：
export async function handleReview(meetingId, rid, data, user) {
  const m = await assertMeetingVisible(meetingId, user);
  if (!isMeetingManager(user) && Number(m.host_id) !== Number(user.id)) throw bizError('无权限处理会前回顾项', 403);
  const handleType = pickEnum(data?.handleType, ENUM.reviewHandle, { ... def: 'pending' });
  const r = await one(`SELECT * FROM meeting_review_item WHERE id=$1 AND meeting_id=$2`, [rid, meetingId]);
  if (!r) throw bizError('回顾项不存在', 404);
  const { applyReviewHandle } = await import('./meeting-review.js');
  const effects = await applyReviewHandle({ meeting: m, reviewItem: r, handleType, data, user }); // 单事务
  return { id: rid, ...effects };   // 兼容：id 字段保留
}
```
> 响应体由 `{id}` 扩为 `{id, action_id, status, due_date, priority, upgrade_count}`；前端只读新增字段，**不破坏既有调用**（`Detail.vue` 目前只 `ElMessage.success` 后 `reload()`）。

---

## 3. 接口清单

### 3.1 新增 / 修改 API

> 统一前缀 `/api/meeting`。所有新路由**必须**注册在既有 `app.get('/api/meeting/:id', ...)` **之前**（`routes/meeting.js` 头部注释已标注此约定，`toId('dashboard')` 会返回 null 导致 400）。

| 方法 路径 | 权限 | 请求体要点 | 响应要点 | 错误码 |
|---|---|---|---|---|
| `GET /api/meeting/autogen/preview` | `meeting:manage` | `?seriesId&days=30` | `[{seriesId,code,name,cycleType,hostAssigned,nextStart,inWindow,reason,suspended}]` | 403 |
| `POST /api/meeting/autogen/run` | `meeting:manage` | `{shadow?:bool}`（缺省读 `sys_config`） | `{enabled, shadow, created, skipped, series:[{code, action:'created'\|'skip'\|'shadow', start, reason}]}` | 403；`503 AUTOGEN_DISABLED` 若总开关 false 且未传 `shadow:true` |
| `GET /api/meeting/series/:id/occurrences` | 系列可见 | `?count=6` | `[{start,end,meetingNo?}]`（未来 N 期，供系列页与 shadow 核对） | 403/404 |
| `PUT /api/meeting/:id/circulation` | 主持人 / 记录人 / `meeting:manage` | `{scope:'attendees'\|'departments'\|'all', deptIds:[bigint]}` | `{scope, targets:[{type,id,name}], estimatedReaders, notified}` | 400 非法 scope；409 `MEETING_NOT_MINUTED`（`status ∉ minuted/closed`）；409 `CIRCULATION_LOCKED`（见 §4.3 可改性口径） |
| `GET /api/meeting/:id/circulation` | 会议可见者 | — | `{scope, targets, read:{read,total}, unread:[{userId,name,dept}] \| null, unreadCountOnly:bool}` | 403 |
| `POST /api/meeting/:id/circulation/read` | 传阅可见者 | — | `{ok:true, firstRead:bool}` | 403（未传阅到自己） |
| `GET /api/meeting/circulation/all` | `meeting:view` | `?month=YYYY-MM&page&pageSize` | `{list:[会议摘要], total}`（`scope='all'` 且已出纪要） | 403 |
| `GET /api/meeting/flow-allow` | `meeting:view` | — | `[{id,code,name,name_vi,category,form_schema}]`（服务端代理，按白名单过滤） | 403 |
| `GET /api/meeting/actions/:id/flows` | 事项可见者 | — | `[{instanceId,instanceNo,status,statusLabelZh,createdAt,finishedAt,currentNode}]` 按 id DESC | 403/404 |
| `POST /api/meeting/actions/:id/to-flow` | 责任人 / 协办人 / 主持 / 记录 / `meeting:action` | `{flowCode, formData:{}, note?}` | `201 {instanceId, instanceNo, status:'running', definitionCode}` | 400 必填缺失/`FLOW_NOT_ALLOWED`；**409 `BIZ_DUPLICATE`**（消息带在途单号）；409 `ACTION_FINISHED`（`status ∈ done/closed/canceled`）；403 |
| `POST /api/meeting/actions/:id/escalate` | 主持 / 记录 / `meeting:action` | `{reason, note?}` | `{id, upgrade_count, priority, due_date, old_due, old_priority, notified:[ids]}` | 400 缺原因；403 |
| `GET /api/meeting/dashboard/summary` | **`meeting:dashboard`** | `?period=quarter\|year\|90d\|custom&from&to&seriesId` | `{period:{from,to}, attendance:{present,required,leave,rate,prevRate}, decision:{done,total,rate,prevRate}, actionOnTime:{ontime,total,rate,prevRate}, hasData:bool}` | 403 |
| `GET /api/meeting/dashboard/trend` | **`meeting:dashboard`** | `?seriesId&periods=6` | `[{meetingId, meetingNo, plannedStart(YYYY-MM-DD), ontime, total, rate:null\|number}]` | 403 |
| `GET /api/meeting/dashboard/dept` | **`meeting:dashboard`** | 同 summary | `[{deptId,deptName,deptNameVi,ontime,total,rate}]` | 403 |
| `GET /api/meeting/dashboard/overdue-top` | **`meeting:dashboard`** | `?limit=10` | `[{actionNo,title,ownerName,deptName,dueDate,overdueDays,instanceNo}]` | 403 |
| `GET /api/meeting/dashboard/export` | **`meeting:dashboard`** | 同 summary | `xlsx` 二进制，文件名 `会议度量_<from>_<to>.xlsx` | 403 |
| `POST /api/meeting/:id/minutes/confirm`（**修改**） | 现状不变 | body **追加** `circulationScope?`、`deptIds?[]` | 追加 `circulation:{scope,targets,estimatedReaders}` | 现状不变 |
| `POST /api/meeting/:id/review/:rid`（**修改**） | 现状不变 | body 追加 `newDueDate?`（`defer`）、`reason?`（`cancel`/`upgrade`） | 追加 `effects` 字段 | 400 `DEFER_NEED_DATE` / `CANCEL_NEED_REASON` / `ESCALATE_NEED_REASON` / `REQUEST_CLOSE_NO_DELIVERABLE` |
| `GET /api/meeting`（**修改**） | 现状不变 | 追加 `?autoGenerated&statusGroup=pending_schedule` | 追加 `auto_generated`、`circulation_scope` 列 | 现状不变 |
| `GET /api/meeting/:id`（**修改**） | 现状不变 | — | 追加 `viewer_mode`、`circulation`、`actions[].flows[]` | 现状不变 |

### 3.2 错误码约定与 `bizCode` 透传改造

统一沿用 `{code:1, msg}` + HTTP status（既有 `wrap()` 出口）。本次**只补一个字段**：

```js
// middleware/index.js
export function resolveErrorResponse(err) {
  ...
  if (err?.isBiz === true || (Number.isInteger(sc) && sc >= 400 && sc < 500)) {
    return { status: ..., msg: ..., bizCode: err?.bizCode || null };   // ← 追加
  }
  ...
}
// wrap() 内 reply.send({ code: 1, msg, bizCode })                        // ← 追加
```
纯增量字段：既有前端读 `msg` 不受影响，`routes/flow.js` 已有读 `bizCode` 的先例。

本次使用的 `bizCode` 枚举（全部落在 `bizCode`，不要自造错误码字符串塞进 `msg`）：

| bizCode | HTTP | 触发 | 前端处理 |
|---|---|---|---|
| `BIZ_DUPLICATE` | 409 | 该行动项已有在途流程单（**复用 flow-engine 既有抛出**） | `msg` 里已带单号，直接 toast |
| `ACTION_FINISHED` | 409 | 行动项已 done/closed/canceled 仍要转单 | 刷新行 |
| `MEETING_NOT_MINUTED` | 409 | 未出纪要就设传阅范围 | 提示先确认纪要 |
| `CIRCULATION_LOCKED` | 409 | 已改过一次范围（见 §4.3） | 提示不可再改 |
| `DEFER_NEED_DATE` | 400 | `defer` 未给 `newDueDate` | 表单定位 |
| `CANCEL_NEED_REASON` | 400 | `cancel` 未给原因 | 表单定位 |
| `ESCALATE_NEED_REASON` | 400 | `upgrade` 未给原因 | 表单定位 |
| `REQUEST_CLOSE_NO_DELIVERABLE` | 400 | `request_close` 无 `confirmed` 交付件 | 提示先提交交付件 |
| `AUTOGEN_DISABLED` | 503 | 总开关 false 且非 shadow | 提示找管理员 |
| `FLOW_NOT_ALLOWED` | 400 | `flowCode` 不在 `meeting_flow_allow` | 下拉刷新 |

---

## 4. 数据结构与关键 SQL

### 4.1 类图（表结构 + 新增服务模块）

```mermaid
classDiagram
    direction LR

    class meeting_series {
        +bigint id
        +varchar code
        +varchar prefix
        +varchar name
        +varchar name_vi
        +varchar cycle_type
        +jsonb cycle_param
        +int default_duration_min
        +varchar default_form
        +varchar location
        +bigint default_host_id
        +bigint default_recorder_id
        +jsonb default_attendees
        +jsonb default_agenda_items
        +int remind_hours
        +int lead_days «NEW 默认14»
        +bool enabled
        +int series_seq
        +int action_seq
        +int decision_seq
        +timestamptz deleted_at
    }

    class meeting {
        +bigint id
        +varchar meeting_no
        +bigint series_id
        +int series_seq
        +varchar title
        +varchar title_vi
        +timestamptz planned_start
        +timestamptz planned_end
        +varchar status
        +bigint host_id
        +bigint recorder_id
        +text minutes_content
        +text minutes_content_vi
        +varchar circulation_scope «NEW 默认attendees»
        +bool auto_generated «NEW 默认FALSE»
        +timestamptz deleted_at
    }

    class meeting_attendee {
        +bigint id
        +bigint meeting_id
        +bigint user_id
        +varchar role
        +bool required
        +varchar attend_status
        +varchar note
    }

    class meeting_circulation «NEW» {
        +bigint id
        +bigint meeting_id
        +varchar target_type
        +bigint target_id
        +bigint created_by
        +timestamptz created_at
        UK(meeting_id,target_type,target_id)
    }

    class meeting_circulation_read «NEW» {
        +bigint meeting_id
        +bigint user_id
        +timestamptz read_at
        PK(meeting_id,user_id)
    }

    class meeting_action {
        +bigint id
        +varchar action_no
        +bigint meeting_id
        +bigint series_id
        +bigint decision_id
        +text title
        +text detail
        +bigint owner_id
        +jsonb co_owner_ids
        +date due_date
        +varchar priority
        +varchar status
        +varchar done_note
        +timestamptz closed_at
        +text close_note
        +int reopened_count
        +timestamptz done_at «NEW»
        +int upgrade_count «NEW 默认0»
        +timestamptz last_upgrade_at «NEW»
        +bigint flow_reflected_instance_id «NEW»
    }

    class meeting_decision {
        +bigint id
        +varchar decision_no
        +bigint meeting_id
        +varchar status
    }

    class meeting_review_item {
        +bigint id
        +bigint meeting_id
        +bigint action_id
        +varchar handle_type
        +text note
        +timestamptz handled_at
        +bigint handled_by
    }

    class meeting_item_log {
        +bigint id
        +varchar item_type
        +bigint item_id
        +bigint actor_id
        +varchar log_type «枚举扩展见§6.5»
        +varchar from_status
        +varchar to_status
        +text content
    }

    class flow_instance {
        +bigint id
        +varchar instance_no
        +bigint definition_id
        +varchar status
        +varchar biz_system
        +varchar biz_type
        +varchar biz_key
    }

    class org_department {
        +bigint id
        +bigint parent_id
        +varchar name
        +varchar name_vi
        +bigint leader_id
        +bool active
    }

    class org_user {
        +bigint id
        +varchar real_name
        +bigint department_id
        +bigint manager_id
        +varchar position_code
        +bool active
    }

    meeting_series "1" --> "0..*" meeting : 生成/归属
    meeting "1" --> "0..*" meeting_attendee : 参会人快照
    meeting "1" --> "0..*" meeting_circulation : 传阅目标
    meeting "1" --> "0..*" meeting_circulation_read : 已读回执
    meeting "1" --> "0..*" meeting_decision : 决议
    meeting "1" --> "0..*" meeting_action : 行动项
    meeting "1" --> "0..*" meeting_review_item : 会前回顾
    meeting_action "1" --> "0..*" meeting_review_item : 快照
    meeting_action "1" --> "0..*" meeting_item_log : 留痕
    meeting_action "0..1" --> "0..*" flow_instance : biz_key=action.id (仅1张在途)
    org_department "1" --> "0..*" org_department : parent_id 递归
    org_department "1" --> "0..*" org_user : department_id
    org_user "1" --> "0..*" meeting : host_id

    class MeetingTime «lib/meeting-time.js» {
        +MEETING_TZ = 'Asia/Ho_Chi_Minh'
        +tzParts(d) {y,m,d,hh,mm}
        +tzToday() 'YYYY-MM-DD'
        +wallClockToIso(y,m,d,hh,mm) '...+07:00'
        +clampDayOfMonth(y,m,day) day
        +parseCycleParam(series) {weekday,time,day,monthOfQuarter,anchorDate}
        +computeNextOccurrence(series, from) {startIso,endIso,startDate}
    }

    class MeetingSchedule «meeting-schedule.js» {
        +isAutogenEnabled() bool
        +isShadowMode() bool
        +previewDueMeetings(opts) array
        +generateDueMeetings(opts) {created,skipped,series}
        +suspendSeriesMeetings(seriesId, actorId) int
        +generateOne(series, from, shadow) result
    }

    class MeetingCirculation «meeting-circulation.js» {
        +deptAncestorIds(deptId) bigint[]
        +deptDescendantUserIds(deptIds) bigint[]
        +setCirculation(meetingId, data, user) cir
        +getCirculation(meetingId, user) cir
        +isCirculatedTo(meeting, user) bool
        +resolveViewerMode(meeting, user) 'full'|'cc'
        +serializeForViewer(payload) payload
        +notifyByScope(meeting, cir) int
        +markCirculationRead(meetingId, user) {firstRead}
    }

    class MeetingFlowBridge «meeting-flow-bridge.js» {
        +listAllowedFlows() array
        +listActionFlows(actionId, user) array
        +createFlowFromAction(actionId, data, user) instance
        +buildPrefill(action, schema) formData
        +onActionFlowFinished(instanceId) result
        +syncActionFlowResults(opts) int
    }

    class MeetingReview «meeting-review.js» {
        +applyReviewHandle(ctx) effects
        +escalateAction(ctx) effects
        +scanAutoEscalate() int
        +notifyEscalation(meeting, action, targets) int
    }

    class MeetingMetrics «meeting-metrics.js» {
        +resolvePeriod(query) {from,to,label}
        +summary(query, user) metrics
        +seriesTrend(query) array
        +deptBreakdown(query) array
        +overdueTop(query) array
    }

    MeetingSchedule ..> MeetingTime : 用 computeNextOccurrence
    MeetingSchedule ..> meeting : 写 draft
    MeetingReview ..> meeting_action : 改 priority/due_date
    MeetingFlowBridge ..> flow_instance : createInstance/submitInstance
    MeetingMetrics ..> meeting : 聚合
    MeetingCirculation ..> org_department : 递归 CTE
```

### 4.2 完整 DDL（`916_meeting_enhance.sql`，幂等版）

> 执行器 `scripts/init-db.js` 会**自动包事务**（文件内**不要**写 `BEGIN;/COMMIT;`，否则外层不套，失败无法整体回滚）。
> 全库最大迁移号为 915 → 本文件为 **916**。脚本按"前缀数字的数值"排序，916 会排在最后。

```sql
-- ============================================================================
-- 916 会议模块增强（阶段 0/1/2/3 的 DDL）
-- ----------------------------------------------------------------------------
-- 全部只加不删；幂等（ADD COLUMN IF NOT EXISTS / CREATE ... IF NOT EXISTS /
-- INSERT ... WHERE NOT EXISTS / DO $$ 包 CHECK）。
-- 不含 CREATE INDEX CONCURRENTLY：执行器包事务，且 flow_instance 实测仅 230 行，
-- 普通 CREATE INDEX 的 ShareLock 只有毫秒级。
-- 不触碰 WMS 库、不改任何既有字段类型。
-- ============================================================================

-- ---------------------------------------------------------------------------
-- 一、meeting：传阅范围 + 自动生成标记
-- ---------------------------------------------------------------------------
ALTER TABLE meeting
  ADD COLUMN IF NOT EXISTS circulation_scope VARCHAR(20) NOT NULL DEFAULT 'attendees',
  ADD COLUMN IF NOT EXISTS auto_generated    BOOLEAN     NOT NULL DEFAULT FALSE;

COMMENT ON COLUMN meeting.circulation_scope IS 'attendes仅参会人|departments指定部门|all全厂（仅 minuted/closed 生效）';
COMMENT ON COLUMN meeting.auto_generated    IS 'TRUE=周期任务自动生成（人工建会恒 FALSE）；仅用于区分来源与防重';

-- 自动生成的场次防重（双保险的数据库层）。
-- 只约束 auto_generated 行：人工在同一系列同一时刻临时加会**不受影响**（业务允许）。
CREATE UNIQUE INDEX IF NOT EXISTS uq_meeting_auto_occ
  ON meeting (series_id, planned_start)
  WHERE auto_generated AND deleted_at IS NULL;

-- 待排期分组查询（List.vue「待排期」）
CREATE INDEX IF NOT EXISTS idx_meeting_pending_schedule
  ON meeting (series_id, planned_start)
  WHERE deleted_at IS NULL AND status = 'draft' AND auto_generated;

-- ---------------------------------------------------------------------------
-- 二、meeting_series：提前生成窗口
-- ---------------------------------------------------------------------------
ALTER TABLE meeting_series
  ADD COLUMN IF NOT EXISTS lead_days INTEGER NOT NULL DEFAULT 14;

COMMENT ON COLUMN meeting_series.lead_days IS '提前多少天预生成下一场（0=不生成；MGMT-Q 建议 30）';

DO $$
BEGIN
  IF NOT EXISTS (SELECT 1 FROM pg_constraint WHERE conname = 'ck_meeting_series_lead_days') THEN
    ALTER TABLE meeting_series
      ADD CONSTRAINT ck_meeting_series_lead_days CHECK (lead_days >= 0 AND lead_days <= 180);
  END IF;
END $$;

-- ---------------------------------------------------------------------------
-- 三、meeting_action：完成时点 + 升级计数 + 流程回写游标
-- ---------------------------------------------------------------------------
ALTER TABLE meeting_action
  ADD COLUMN IF NOT EXISTS done_at                    TIMESTAMPTZ,
  ADD COLUMN IF NOT EXISTS upgrade_count              INTEGER NOT NULL DEFAULT 0,
  ADD COLUMN IF NOT EXISTS last_upgrade_at            TIMESTAMPTZ,
  ADD COLUMN IF NOT EXISTS flow_reflected_instance_id BIGINT;

COMMENT ON COLUMN meeting_action.done_at IS 'status 首次变为 done 的时点；「按期完成」判定依赖它（缺了只能用 closed_at，会把「已完成待确认」误判为逾期）';
COMMENT ON COLUMN meeting_action.upgrade_count IS '升级次数（手动+自动）；>=2 时追通知责任人部门负责人';
COMMENT ON COLUMN meeting_action.flow_reflected_instance_id IS '最近一次已回写的 flow_instance.id；对账幂等游标（可多次转单，逐单回写）';

-- 自动升级扫描 / 逾期 TOP10
CREATE INDEX IF NOT EXISTS idx_action_open_due
  ON meeting_action (due_date)
  WHERE deleted_at IS NULL AND status IN ('open','doing');

-- ---------------------------------------------------------------------------
-- 四、传阅明细 + 已读回执
-- ---------------------------------------------------------------------------
CREATE TABLE IF NOT EXISTS meeting_circulation (
    id          BIGSERIAL PRIMARY KEY,
    meeting_id  BIGINT NOT NULL REFERENCES meeting(id) ON DELETE CASCADE,
    target_type VARCHAR(20) NOT NULL,                    -- dept | user
    target_id   BIGINT NOT NULL,                         -- org_department.id / org_user.id
    created_by  BIGINT REFERENCES org_user(id),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT uk_meeting_circulation UNIQUE (meeting_id, target_type, target_id),
    CONSTRAINT ck_meeting_circulation_type CHECK (target_type IN ('dept','user'))
);
COMMENT ON TABLE  meeting_circulation IS '纪要传阅目标（部门含全部子部门，递归展开在查询侧完成）';
COMMENT ON COLUMN meeting_circulation.target_type IS 'dept=部门（含下级）| user=指定个人';

CREATE INDEX IF NOT EXISTS idx_circulation_target
  ON meeting_circulation (target_type, target_id);

CREATE TABLE IF NOT EXISTS meeting_circulation_read (
    meeting_id BIGINT NOT NULL REFERENCES meeting(id) ON DELETE CASCADE,
    user_id    BIGINT NOT NULL REFERENCES org_user(id),
    read_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (meeting_id, user_id)
);
COMMENT ON TABLE meeting_circulation_read IS '传阅已读回执（只记首次打开时间，幂等）';

-- ---------------------------------------------------------------------------
-- 五、flow_instance：会议回写对账索引
--   注：uq_flow_instance_biz(biz_system,biz_type,biz_key) WHERE status IN('draft','running')
--   已存在（60_wms_integration.sql），**不需要**新建。它覆盖不了「终态查询」，
--   故补一个只含终态的部分索引给 10 分钟对账任务用。
-- ---------------------------------------------------------------------------
CREATE INDEX IF NOT EXISTS idx_flow_instance_meeting_done
  ON flow_instance (biz_key, id)
  WHERE biz_system = 'meeting' AND status NOT IN ('draft','running');

-- ---------------------------------------------------------------------------
-- 六、开关与白名单（全部默认"关"，上线按 §7 步骤逐个打开）
-- ---------------------------------------------------------------------------
INSERT INTO sys_config (key, value, label) VALUES
  ('meeting_autogen_enabled', 'false',  '会议周期自动生成总开关（true|false）'),
  ('meeting_autogen_shadow',  'true',   '自动生成灰度：true=只记日志不落库（上线前核对日期）'),
  ('meeting_flow_allow',      'ipqc_issue,mrb_review,scrap,ecn,equip_repair,near_miss',
                                        '会议行动项可转流程单白名单（CSV，新增流程无需改代码）')
ON CONFLICT (key) DO NOTHING;

-- ---------------------------------------------------------------------------
-- 七、权限码 meeting:dashboard
--   ⚠️ 绝对不能写进 sys_module.perm_codes！
--   module-permission.attachModuleProfile() 的策略是「先删该模块 perm_codes 全部码、
--   再按 baseline_level 回填」，meeting 的 baseline_level='operate' ——
--   一旦进 perm_codes，看板权限会发给全部 41 名员工（909 迁移踩过同样的坑）。
--   只走「角色 → sys_role_permission」，不进 perm_codes，也无需授 module 级别。
-- ---------------------------------------------------------------------------
INSERT INTO sys_permission (code, name, module)
SELECT 'meeting:dashboard', '查看会议度量看板', 'meeting'
WHERE NOT EXISTS (SELECT 1 FROM sys_permission WHERE code = 'meeting:dashboard');

-- 授 admin / hr / hr_manager / mgmt_rep（gm、gm_assistant、vp 三角色当前 0 人，留待上线人工授）
INSERT INTO sys_role_permission (role_id, permission_id)
SELECT r.id, p.id
  FROM sys_role r
  CROSS JOIN sys_permission p
 WHERE r.code IN ('admin','hr','hr_manager','mgmt_rep')
   AND p.code = 'meeting:dashboard'
ON CONFLICT DO NOTHING;

-- 自检（只 NOTICE，不阻断）
DO $$
DECLARE n int;
BEGIN
  SELECT count(DISTINCT ur.user_id) INTO n
    FROM sys_user_role ur
    JOIN sys_role_permission rp ON rp.role_id = ur.role_id
    JOIN sys_permission p ON p.id = rp.permission_id
   WHERE p.code = 'meeting:dashboard';
  RAISE NOTICE '[916] 具备 meeting:dashboard 的在册人员：% 人', n;
END $$;
```

### 4.3 传阅的两套递归 SQL

**A. 向上走祖先链（每次请求可见性判定，≤3 层，1 次查询）**

```sql
-- $1 = 当前用户 department_id（可为 NULL）
WITH RECURSIVE up AS (
  SELECT d.id, d.parent_id
    FROM org_department d
   WHERE d.id = $1::bigint
  UNION
  SELECT p.id, p.parent_id
    FROM org_department p
    JOIN up ON up.parent_id = p.id
)
SELECT COALESCE(array_agg(id), '{}'::bigint[]) AS ancestor_ids FROM up;
```
判定（`isCirculatedTo`）：
```sql
SELECT 1
  FROM meeting m
 WHERE m.id = $1
   AND m.deleted_at IS NULL
   AND m.status IN ('minuted','closed')
   AND (
     m.circulation_scope = 'all'
     OR EXISTS (
       SELECT 1 FROM meeting_circulation mc
        WHERE mc.meeting_id = m.id
          AND (
            (mc.target_type = 'user' AND mc.target_id = $2)
            OR (mc.target_type = 'dept' AND mc.target_id = ANY($3::bigint[]))  -- $3 = 祖先链
          )
     )
   )
 LIMIT 1;
```
> 为什么用祖先链而不是向后展开：一次上溯固定 ≤3 次递归，命中 `org_department_pkey`；向后展开在最坏情况要扫全表。传阅目标数一般 ≤8，`ANY(ancestors)` 走 `idx_circulation_target`。

**B. 向下递归展开（算"应读人数"与"未读名单"，一次批量）**

```sql
-- $1 = 传阅部门 id 数组；$2 = meeting_id
WITH RECURSIVE sub AS (
  SELECT d.id FROM org_department d WHERE d.id = ANY($1::bigint[])
  UNION
  SELECT c.id FROM org_department c JOIN sub ON c.parent_id = sub.id WHERE c.active
),
readers AS (
  SELECT DISTINCT u.id, u.real_name, u.department_id
    FROM org_user u
   WHERE u.active AND u.department_id IN (SELECT id FROM sub)
  UNION                                   -- all 范围时为全厂，调用方传 $1 为 NULL 分支见下
  SELECT DISTINCT u.id, u.real_name, u.department_id
    FROM org_user u
    JOIN meeting_circulation mc
      ON mc.meeting_id = $2 AND mc.target_type = 'user' AND mc.target_id = u.id
   WHERE u.active
)
SELECT r.id, r.real_name, d.name AS dept_name, d.name_vi AS dept_name_vi,
       (cr.user_id IS NOT NULL) AS has_read, cr.read_at
  FROM readers r
  LEFT JOIN org_department d ON d.id = r.department_id
  LEFT JOIN meeting_circulation_read cr ON cr.meeting_id = $2 AND cr.user_id = r.id
 ORDER BY has_read, r.id;
```
`scope='all'` 时把 `sub` 分支整体换成 `SELECT id FROM org_user WHERE active`。
`应读 > 50` 时服务端只回 `{read, total, unreadCountOnly:true, unread:null}`（PRD S1-4 要求）。

### 4.4 三个度量指标的聚合 SQL（分母为 0 一律返回 NULL，不出 NaN/0%）

**统一区间 CTE**（区间归属用 `MEETING_TZ`，不用 `Asia/Shanghai`）：
```sql
WITH scope AS (
  SELECT m.id, m.series_id, m.planned_start
    FROM meeting m
   WHERE m.deleted_at IS NULL
     AND m.status IN ('ended','minuted','closed')          -- 排除 canceled / 未开完
     AND (m.planned_start AT TIME ZONE 'Asia/Ho_Chi_Minh')::date BETWEEN $1::date AND $2::date
     AND ($3::bigint IS NULL OR m.series_id = $3::bigint)
)
```

**M1 出席率（请假计分母，另单列请假）**
```sql
, att AS (
  SELECT count(*) FILTER (WHERE a.attend_status = 'present')                    AS present_cnt,
         count(*) FILTER (WHERE a."required" AND a.role <> 'observer')          AS required_cnt,
         count(*) FILTER (WHERE a.attend_status = 'leave')                      AS leave_cnt
    FROM meeting_attendee a
    JOIN scope s ON s.id = a.meeting_id
)
SELECT present_cnt, required_cnt, leave_cnt,
       CASE WHEN required_cnt > 0
            THEN round(present_cnt::numeric * 100 / required_cnt, 1) END        AS attendance_rate,
       -- 辅助口径（Q7）：有效出席率 = 实到 / (应到 - 请假)
       CASE WHEN required_cnt - leave_cnt > 0
            THEN round(present_cnt::numeric * 100 / (required_cnt - leave_cnt), 1) END AS effective_rate
  FROM att;
```
> 汇总值用 `Σ实到 / Σ应到`（不取各期平均），故上式聚合后再除，天然满足 R5-3 备注。

**M2 决议执行率（按决议**产生**的会议日期归属）**
```sql
, dec AS (
  SELECT dc.status
    FROM meeting_decision dc
    JOIN scope s ON s.id = dc.meeting_id
   WHERE dc.deleted_at IS NULL AND dc.status <> 'canceled'
)
SELECT count(*) FILTER (WHERE status IN ('done','closed')) AS done_cnt,
       count(*)                                            AS total_cnt,
       CASE WHEN count(*) > 0
            THEN round(count(*) FILTER (WHERE status IN ('done','closed'))::numeric * 100 / count(*), 1) END
                                                            AS decision_rate
  FROM dec;
```

**M3 行动项按期完成率（**按 `due_date` 归属区间，不按会议日期** —— 见 §8 风险 R6）**
```sql
, act AS (
  SELECT a.id, a.status, a.due_date,
         COALESCE(a.closed_at, a.done_at) AS finish_at
    FROM meeting_action a
   WHERE a.deleted_at IS NULL
     AND a.status <> 'canceled'
     AND a.due_date IS NOT NULL
     AND a.due_date BETWEEN $1::date AND $2::date
     AND ($3::bigint IS NULL OR a.series_id = $3::bigint)
)
SELECT count(*) AS total_cnt,
       count(*) FILTER (
         WHERE status IN ('done','closed')
           AND finish_at IS NOT NULL
           AND (finish_at AT TIME ZONE 'Asia/Ho_Chi_Minh')::date <= due_date
       ) AS ontime_cnt,
       CASE WHEN count(*) > 0
            THEN round(count(*) FILTER (
                   WHERE status IN ('done','closed')
                     AND finish_at IS NOT NULL
                     AND (finish_at AT TIME ZONE 'Asia/Ho_Chi_Minh')::date <= due_date
                 )::numeric * 100 / count(*), 1) END
                                                                 AS ontime_rate
  FROM act;
```

**辅助：逾期未关闭 TOP10（含关联流程单）**
```sql
SELECT a.action_no, a.title, a.due_date,
       u.real_name AS owner_name, d.name AS dept_name,
       (CURRENT_DATE - a.due_date) AS overdue_days,
       fi.instance_no
  FROM meeting_action a
  LEFT JOIN org_user u       ON u.id = a.owner_id
  LEFT JOIN org_department d ON d.id = u.department_id
  LEFT JOIN LATERAL (
         SELECT instance_no FROM flow_instance
          WHERE biz_system = 'meeting' AND biz_type = 'meeting_action'
            AND biz_key = a.id::text
          ORDER BY id DESC LIMIT 1
       ) fi ON TRUE
 WHERE a.deleted_at IS NULL AND a.status IN ('open','doing') AND a.due_date < CURRENT_DATE
 ORDER BY overdue_days DESC, a.id
 LIMIT $1;
```

**环比**：同一组 SQL 用「上一个等长区间」再跑一次，`prevRate` 为 NULL 时前端不画箭头（不出 `+∞%`）。

### 4.5 转单字段映射（**按真实 `form_schema` 重写**，不用 PRD 的语义键名）

实测 6 个白名单流程的 `form_schema`（`active_version_id` 对应版本）：

| flowCode | id | 真实字段（`*`=必填） |
|---|---|---|
| `ipqc_issue` | 8 | `issue_date*`(date)、`wo_no*`、`product_model*`、`process*`、`ng_qty*`(number)、`ng_rate`、`phenomenon*`(textarea)、`urgent_action`、`impact_scope`、`init_cause`、`attachment`(file) |
| `mrb_review` | 2 | `material_no*`、`material_name*`、`problem*`(textarea)、`lot_qty`、`disposal*`(select)、`reviewers*`(user_multi)、`attachment` |
| `scrap` | 22 | `scrap_type*`(select)、`reason*`(textarea)、`disposal*`(select)、`items*`(table)、`loss_amount`、`attachment` |
| `ecn` | 20 | `ecn_no*`、`product_model*`、`subject*`、`before_content*`、`after_content*`、`change_reason*`、`impact_scope*`(select)、`effective_date*`(date)、`attachment` |
| `equip_repair` | 18 | `fault_time*`(datetime)、`urgency*`(select)、`repair_need*`(textarea)、`items*`(table)、`downtime_total`、`attachment` |
| `near_miss` | 6 | `report_date*`(date)、`area*`、`hazard_type*`(select)、`description*`(textarea)、`potential_risk`、`urgent_action`、`suggest`、`attachment` |

**预填矩阵**（只预填"语义等价"的）：

| 预填来源 | 目标字段 | 规则 |
|---|---|---|
| `action.title` | `createInstance.title`（**不写进 formData**） | 实例标题走 `createInstance({title})` 参数，所有 6 种流程统一。>60 字截断加 `…` |
| `action.detail \|\| action.title` | `ipqc_issue.phenomenon` / `mrb_review.problem` / `scrap.reason` / `ecn.change_reason` / `equip_repair.repair_need` / `near_miss.description` | 纯文本；含 `action_no` 一行前缀便于溯源 |
| 今天（`MEETING_TZ`） | `ipqc_issue.issue_date` / `near_miss.report_date` | `YYYY-MM-DD` |
| 现在（`MEETING_TZ`） | `equip_repair.fault_time` | `YYYY-MM-DDTHH:mm:00+07:00`（该字段是 datetime，只填日期会被 schema 校验挡） |
| `ecn.subject` | `action.title` | 唯一有 title 语义的流程，额外映射一次 |
| **不预填** | 其余全部必填（`wo_no`/`product_model`/`process`/`ng_qty`/`material_no`/`items`/`scrap_type`/`disposal`/`reviewers`/`impact_scope`/`urgency`/`hazard_type`/`area`/`before_content`/`after_content`/`ecn_no` …） | 行动项里根本没有这些信息，硬凑 = 垃圾单据 |
| **明确禁止** | `ecn.effective_date` ← `action.due_date` | **语义不同**：前者是"变更生效日期"，后者是"整改截止日"。预填会误导审批链。PRD R3-3 此条作废 |
| `attachment` | `action.evidence` + 该行动项最新一条 `confirmed` 交付件的附件 | 见下方风险：`file` 字段的提交结构由 `Apply.vue` 决定，若与预填结构不一致则**本期降级为不预填附件**，只在弹窗里显示"可下载的关联附件"链接 |

> **结论：转单不是"零输入提交"**。产品口径是"带出能带出的，剩下现场填 10 秒"。这一点要写进 UI 文案，避免用户以为点开就该能直接提交。

`createInstance` 调用（服务端）：
```js
const inst = await createInstance({
  definitionId: def.id,
  userId: actor.id,                       // 申请人 = 操作人
  title: instanceTitle,
  formData,
  subjectUserId: action.owner_id && action.owner_id !== actor.id ? action.owner_id : null,
  bizSystem: 'meeting',
  bizType: 'meeting_action',
  bizKey: String(action.id),              // ⚠️ biz_key 是 varchar(100)，必须转字符串
});
await submitInstance({ instanceId: inst.id, userId: actor.id, comment: `由会议行动项 ${action.action_no} 发起` });
```

### 4.6 自动生成的幂等 upsert（**先查后插，取号在查之后，避免废号**）

```sql
-- 第 1 步：幂等检查（命中则整场跳过，且**不取号**）
SELECT 1 FROM meeting
 WHERE series_id = $1 AND planned_start = $2::timestamptz AND deleted_at IS NULL
 LIMIT 1;

-- 第 2 步：只有通过检查才 nextMeetingNo(exec, plannedYear)

-- 第 3 步：双保险插入（唯一索引兜底并发；ON CONFLICT 不带仲裁目标，
--         任何唯一冲突都静默跳过 —— 比写 WHERE 谓词推断索引更不易错）
INSERT INTO meeting
  (meeting_no, series_id, title, title_vi, planned_start, planned_end, form, location,
   agenda_items, status, host_id, recorder_id, created_by, auto_generated)
VALUES ($1,$2,$3,$4,$5::timestamptz,$6::timestamptz,$7,$8,$9::jsonb,'draft',$10,$11,NULL,TRUE)
ON CONFLICT DO NOTHING
RETURNING id;
-- 返回 0 行 = 并发下被别的进程插入（或唯一索引拦下）→ 视为 skipped，不报错
```

参会人快照（复用 `insertAttendees` 的语义，但**独立实现**，因为它需要跟着会议一起在事务里跑；实现内联在 `meeting-schedule.generateOne` 的 `transaction` 中，写 `snapshot_name`/`snapshot_dept`）。

`planned_start/planned_end` 一律以**带偏移字符串**传入（`2026-11-24T09:00:00+07:00`），**不要**走 `toShTs()` —— 那个函数把裸时间按 `+08:00` 解释。

### 4.7 自动生成时的通知（只通知主持人，不惊动参会人）

```sql
-- 参会人通知状态保持 pending（未排期不惊动），由既有 scheduleMeeting → markNotified 处理
SELECT id FROM meeting_attendee WHERE meeting_id = $1;   -- 生成时不改 notify_status
```
站内信：`notify(host_id, { title:'【例会待排期】<系列名> · MM-DD', link:`/meeting/${id}`, category:'meeting' })`。

---

## 5. 程序调用流程

### 5.1 周期自动生成（cron → computeNext → 幂等检查 → 建会 → 通知）

```mermaid
sequenceDiagram
    autonumber
    participant Cron as cron.js<br/>schedule(...,1440)
    participant Sched as meeting-schedule.js
    participant Time as lib/meeting-time.js
    participant DB as db/index.js
    participant Notify as notify.js

    Cron->>Sched: generateDueMeetings()
    Sched->>DB: one(SELECT value FROM sys_config WHERE key='meeting_autogen_enabled')
    DB-->>Sched: 'false' | 'true'
    Sched->>DB: one(... 'meeting_autogen_shadow')
    DB-->>Sched: 'true' | 'false'
    alt enabled=false 且 shadow=false
        Sched-->>Cron: {created:0, skipped:0, disabled:true}  （直接 return，不报错）
    end

    Sched->>DB: many(SELECT s.* FROM meeting_series s<br/>WHERE s.enabled AND s.deleted_at IS NULL<br/>AND s.cycle_type<>'adhoc' AND s.default_host_id IS NOT NULL<br/>AND s.lead_days>0)

    loop 每个系列（try/catch 单系列隔离）
        Sched->>DB: one(SELECT count(*) FROM meeting<br/>WHERE series_id=$1 AND deleted_at IS NULL<br/>AND status IN ('draft','scheduled','ongoing'))
        alt 未结束场次 >= 3
            Sched->>Notify: notifyMany(manage持有者 + default_host_id,<br/>'该系列有 3 场会议未结束，已暂停自动生成')
            Note over Sched,Notify: 同系列每周最多发 1 次（查 notification 去重）
        else 正常
            Sched->>Time: computeNextOccurrence(series, now)
            Time-->>Sched: {startIso:'2026-11-24T09:00:00+07:00', endIso, startDate}
            alt start > now + lead_days
                Sched->>Sched: 记录 reason='not_in_window'，continue
            end
            loop 最多 2 期（防首次上线灌历史）
                Sched->>DB: one(SELECT 1 FROM meeting<br/>WHERE series_id=$1 AND planned_start=$2 AND deleted_at IS NULL)
                alt 命中（含人工建会）
                    Sched->>Sched: skipped++；cursor = startIso + 1s；continue
                end
                alt shadow 模式
                    Sched->>Sched: console.log('[autogen][shadow]', code, startIso, title)
                    Note over Sched: 不取号、不落库、不通知
                else 正式模式
                    Sched->>DB: transaction(exec => {<br/>nextMeetingNo(exec, Year(startIso 在越南));<br/>INSERT meeting(...auto_generated=TRUE) ON CONFLICT DO NOTHING;<br/>INSERT meeting_attendee 快照 })
                    DB-->>Sched: {meetingId, meetingNo} | null(并发被拦)
                    Sched->>Notify: notify(host_id, {title:'【例会待排期】…',<br/>link:'/meeting/:id', category:'meeting'})
                end
                Sched->>Time: computeNextOccurrence(series, cursor)
            end
        end
    end

    Sched-->>Cron: {created, skipped, series:[{code,action,start,reason}]}
```

### 5.2 行动项转流程单（前端 → 路由 → 服务 → flow-engine → 回显）

```mermaid
sequenceDiagram
    autonumber
    participant U as 责任人（前端）
    participant Dlg as ToFlowDialog.vue
    participant R as routes/meeting.js
    participant Bridge as meeting-flow-bridge.js
    participant Svc as meeting-service.js
    participant FE as flow-engine.js
    participant DB as PostgreSQL

    U->>Dlg: 点行动项行「转流程单」
    Dlg->>R: GET /api/meeting/flow-allow
    R->>DB: one(sys_config.meeting_flow_allow)
    R->>DB: many(flow_definition ⋈ active_version<br/>WHERE code = ANY(白名单) AND active)
    R-->>Dlg: [{id,code,name,name_vi,form_schema}]

    Dlg->>R: GET /api/meeting/actions/:id/flows
    R->>Bridge: listActionFlows(actionId, user)
    Bridge->>Svc: getAction(actionId, user)  （复用既有可见性/权限）
    Bridge->>DB: many(flow_instance WHERE biz_system='meeting'<br/>AND biz_type='meeting_action' AND biz_key=$actionId<br/>ORDER BY id DESC)
    Bridge-->>Dlg: [{instanceNo,status,...}]
    Note over Dlg: 若有在途单（draft/running）→ 直接禁用提交并提示单号

    U->>Dlg: 选 flowCode + 填必填项 → 提交
    Dlg->>Dlg: 按 schema 逐项必填校验（不通过则不发请求）
    Dlg->>R: POST /api/meeting/actions/:id/to-flow<br/>{flowCode, formData}
    R->>Bridge: createFlowFromAction(actionId, body, user)

    Bridge->>Svc: getAction(actionId, user)
    Bridge->>Bridge: 权限：owner/co-owner/host/recorder/meeting:action
    Bridge->>Bridge: 状态：status ∈ open|doing，否则 409 ACTION_FINISHED
    Bridge->>DB: one(白名单校验 meeting_flow_allow)
    Bridge->>DB: one(flow_definition WHERE code=$1 AND active)
    Bridge->>Bridge: buildPrefill(action, schema) → formData 合并用户输入
    Bridge->>FE: createInstance({definitionId, userId, title, formData,<br/>subjectUserId=owner_id, bizSystem:'meeting',<br/>bizType:'meeting_action', bizKey:String(actionId)})

    alt 唯一索引 uq_flow_instance_biz 冲突（23505）
        FE-->>Bridge: Error{statusCode:409, bizCode:'BIZ_DUPLICATE'}
        Bridge->>DB: one(查在途单号)
        Bridge-->>R: 409 BIZ_DUPLICATE + 单号
        R-->>Dlg: {code:1, msg:'该行动项已有在途流程单：IPQC-2026…', bizCode:'BIZ_DUPLICATE'}
    else 创建成功
        FE->>FE: submitInstance({instanceId, userId:操作人})
        FE-->>Bridge: {status:'running'}
        Bridge->>DB: query(INSERT meeting_item_log<br/>log_type='flow_submit', content=instance_no)
        Bridge-->>R: {instanceId, instanceNo, status}
        R-->>Dlg: 201
        Dlg-->>U: 关闭弹窗 + 行尾出现徽章「IPQC-2026… · 审批中」
    end
```

### 5.3 流程单结果回写（终态钩子 + 10 分钟对账兜底）

```mermaid
sequenceDiagram
    autonumber
    participant Approver as 审批人
    participant FE as flow-engine.js<br/>approveTask
    participant Hook as runTerminalHooks()
    participant Bridge as meeting-flow-bridge.js
    participant DB as PostgreSQL
    participant Notify as notify.js
    participant Cron as cron.js (10min)

    Approver->>FE: 最后一个节点通过
    FE->>DB: UPDATE flow_instance SET status='completed' (flow-engine.js:1042)
    FE->>Hook: runTerminalHooks(inst, instanceId)

    Hook->>Hook: 【新增】if (inst.biz_type === 'meeting_action')
    Hook->>Bridge: onActionFlowFinished(instanceId)（独立 try/catch，失败仅 warn）
    Bridge->>DB: one(flow_instance WHERE id=$1)
    Bridge->>DB: one(meeting_action WHERE id = biz_key::bigint)
    alt 行动项不存在 / 已 deleted_at
        Bridge-->>Hook: {skipped:'action_gone'}  （不改审批结果）
    else flow_reflected_instance_id 已等于本次 instanceId
        Bridge-->>Hook: {skipped:'already_reflected'}  （幂等）
    else
        Bridge->>DB: transaction(exec => {<br/>UPDATE meeting_action SET status='done', done_at=now(),<br/>done_note=..., flow_reflected_instance_id=$inst<br/>WHERE id=$aid AND status IN ('open','doing');<br/>INSERT meeting_item_log(log_type='flow_done', content=...) })
        Bridge->>Notify: notifyMany([owner, co_owners, host],<br/>'流程单 <no> 审批通过，行动项已完成')
        Bridge-->>Hook: {actionId, applied:true}
    end

    Note over Hook: 命中既有 code 分支（mrb_review/equip_repair 等）<br/>与本次 biz_type 分支互不干扰：biz_type 分支在前且直接 return

    rect rgb(240,240,250)
    Note over Cron: 兜底（驳回 / 撤销 / 钩子异常 / 服务重启丢失）
    Cron->>Bridge: syncActionFlowResults({ minutes: 10 })
    Bridge->>DB: many(flow_instance fi JOIN meeting_action a<br/>ON a.id = fi.biz_key::bigint<br/>WHERE fi.biz_system='meeting' AND fi.biz_type='meeting_action'<br/>AND fi.status NOT IN ('draft','running')<br/>AND a.flow_reflected_instance_id IS DISTINCT FROM fi.id<br/>AND fi.finished_at > now() - interval '7 days')
    loop 每一对
        Bridge->>DB: 按 fi.status 分支<br/>completed/approved → done + log flow_done<br/>rejected → 只 log flow_rejected + 通知责任人<br/>canceled/withdrawn → 只 log flow_canceled + 通知责任人
        Bridge->>DB: UPDATE meeting_action SET flow_reflected_instance_id=$inst
    end
    Bridge-->>Cron: 处理条数
    end
```

> **为什么必须有兜底**：`flow_instance` 的 `rejected`（`flow-engine.js:1391`）与撤销路径**都没有终态钩子**；而且钩子失败只 `warn`、不回滚。10 分钟对账把"最终一致"补齐，且完全幂等（靠 `flow_reflected_instance_id` 游标）。

---

## 6. 共享知识（跨文件约定，工程师必须遵守）

### 6.1 时区

- 常量 **`MEETING_TZ = 'Asia/Ho_Chi_Minh'`**，定义在 `server/src/lib/meeting-time.js`，**唯一出处**。前端在 `views/meeting/common.js` 里另存一份字符串常量（不许 import 后端）。
- **只允许**以下 4 处使用 `MEETING_TZ`：① 周期计算（`computeNextOccurrence`）② 自动生成单号取年 ③ `issue_date`/`fault_time` 预填 ④ 度量区间归属与 `::date` 归一。
- **禁止**改动任何既有 `Asia/Shanghai`（`nextMeetingNo` 默认分支、`fmtTs`、`scanMeetingReminders`/`scanActionOverdue` 的去重日期、`archiveMinutesToLedger` 的日期）。
- 传入 PG 的时刻字符串**一律带偏移**（`+07:00`），**不要**走 `toShTs()`（它按 `+08:00` 解释裸串）。
- 日历日加减一律 `Date.UTC(y, m-1, d)` + `setUTCDate`，**禁止** `toISOString().slice(0,10)` 取当地日期。

### 6.2 新增字段的默认值约定

| 字段 | 默认值 | 语义务必遵守 |
|---|---|---|
| `meeting.circulation_scope` | `'attendees'` | 默认等于现状（只有参会人可见），任何新代码不得假设默认值非 attendees |
| `meeting.auto_generated` | `FALSE` | 手工建会**永远不写 TRUE**；`createMeeting`/`scheduleMeeting` 都不要碰这列 |
| `meeting_series.lead_days` | `14` | `0` = 该系列不自动生成（与 `enabled=FALSE` 语义不同，前者保留手工建会） |
| `meeting_action.upgrade_count` | `0` | 单调递增，**永不重置**（`reopen` 也不重置） |
| `meeting_action.done_at` | `NULL` | 只在 `status` **首次**变 `done` 时写入；`closed` 不写；`reopen` 后的再次 `done` **覆盖**（保留最近一次） |
| `meeting_action.flow_reflected_instance_id` | `NULL` | 只由 `meeting-flow-bridge` 写，其他模块禁写 |
| `sys_config.meeting_autogen_enabled` | `'false'` | 字符串 `'false'`/`'true'`，比较用 `=== 'true'`，不要用 `Boolean(value)`（`Boolean('false')===true`） |
| `sys_config.meeting_autogen_shadow` | `'true'` | shadow 优先于 enabled：shadow=true 时**即使 enabled=true 也只记日志**（上线期语义）。正式开启需同时 `shadow=false` 且 `enabled=true` |

### 6.3 `biz_system / biz_type / biz_key` 取值

```
biz_system = 'meeting'          // 固定小写字面量；wms-webhook 会 String().toUpperCase() 转 systemCode，
                                // 但 'meeting' 不在 sys_integration 里 → 不会触发任何外部推送（已确认）
biz_type   = 'meeting_action'   // 固定；将来若会议决议也能转单，用 'meeting_decision'，不要复用本值
biz_key    = String(action.id)  // ⚠️ 列是 varchar(100)，必须显式转字符串；直接传 number 由 pg 隐式转换亦可，但禁止传对象/JSON
```
- 一个 `meeting_action` 在**同一时刻最多 1 张在途单**（靠 `uq_flow_instance_biz`，无需新增约束）。
- 历史单永久保留，查询按 `id DESC`，第 1 条 = 最新（前端"主 chip"）。
- **另建关联表被明确禁止**（双写必然不一致）。

### 6.4 三语 key 命名规范

- 新增词条**全部**放 `web-next/src/i18n/extra/meeting.js`（**绝不动 `dict.js`**，那是 `tools/extract-i18n-full.mjs` 的抽取产物，会被覆盖）。
- 命名空间：`meeting.*` 为主；菜单文案临时借用 `menu.*`（`deepMerge` 支持在同一 extra 文件里挂多个 namespace，已验证 `i18n/index.js` 的合并逻辑）。
- 命名格式：`meeting.<模块前缀>.<驼峰>`，前缀枚举 = `circulation` / `autogen` / `review` / `action` / `dashboard`。
- 越南语用**工厂口语**（PRD §9 注已给口径）：`Họp giao ban`（例会）、`Biên bản`（纪要）、`phiếu`（单据）、`đúng hạn`（按期）。**禁用** `nghị quyết`（政治语感）、`nâng cấp`（IT 语感，指"升级"时必须用 `Chuyển cấp trên xử lý`）。
- 带占位符的 key 用 `{name}` 形式（与既有 `meeting.circulation.readStat` 一致），前端 `.replace('{n}', v)`。
- **必增 `menu.meetingDashboard`**（zh 会议看板 / en Meeting dashboard / vi Bảng đo lường cuộc họp）—— 侧栏不带三语会显示原始 key。

### 6.5 `meeting_item_log.log_type` 枚举扩展

现有取值：`create|progress|status|claim|done|submit|reject|confirm|close|reopen|cancel|assign`（`22_meeting_module.sql:190` 注释 + `logItem` 调用方）。

**本次追加 5 个值**（列是 `VARCHAR(20)`，够用；无 CHECK 约束，无需迁移）：

| log_type | 触发 | `content` 约定 |
|---|---|---|
| `flow_submit` | 转单成功 | `{instance_no}` 纯文本单号 |
| `flow_done` | 流程单通过 → 行动项 done | `流程单 <no> 审批通过（自动）` |
| `flow_rejected` | 流程单驳回 | `流程单 <no> 被驳回：<comment>` |
| `flow_canceled` | 流程单撤销/取消 | `流程单 <no> 已撤销` |
| `upgrade` | 手动/自动升级 | **JSON 字符串**：`{"reason":"","old_due":"","new_due":"","old_priority":"","count":1,"auto":false}` |

> `from_status`/`to_status` 只在实际发生状态迁移时填；`upgrade` 两个都留空（不改状态）。

### 6.6 通知约定

- 站内信**必写**、邮件/飞书按开关异步推、失败不抛（`notify.js` 既有行为）。
- 本次使用 3 个 `category`：
  - `'meeting'` —— 例会待排期、规程变更、转单结果、升级通知（**不在**邮件白名单 `NOTIFY_EMAIL_SCOPE=todo,escalate` 里 → 不会外发邮件）
  - `'meeting_cc'` —— 传阅通知（**新增值**）。`notification.category` 无 CHECK 约束（已实测），且不在邮件白名单 → 安全。
  - `'todo'` —— **禁止**用于传阅（会触发邮件外发，一次传阅给数十人发邮件）
- 传阅通知人数上限 **80**：超过则只通知所选部门的 `leader_id`，并在消息里注明"超员，仅通知负责人"。当前全厂在册 41 人，实际不会触发，但代码必须留着上限。
- `scope='all'` **不发站内信**（只提供列表入口）。
- 同一个会议同一天同一类型通知**必须去重**（照抄 `scanMeetingReminders` 的 `notification` 查询模式，只是把 `AT TIME ZONE 'Asia/Shanghai'` 保持原样，新代码用 `MEETING_TZ`）。

### 6.7 幂等与事务

- 所有 `POST` 写接口必须幂等或返回明确 409，不许"点两次出两条"。
- 迁移脚本：**不写 `BEGIN;/COMMIT;`**（执行器自动包）。**禁止** `CREATE INDEX CONCURRENTLY`（事务内必失败）。
- 自动生成 / 升级 / 回写 / 传阅写入：**必须** `transaction()`（`src/db/index.js` 导出），单事务完成"改状态 + 留痕 + 计数"，不允许分两次。

### 6.8 代码风格（会被 diff 审）

- 保持原文件行尾风格（生产目录 LF/CRLF 混用）。**不要**用会整文件重写行尾的工具；用逐处 `Edit`。
- 缩进 2 空格、单引号、无分号结尾省略（照既有文件）。
- `git add` **只加本次涉及的文件**，禁止 `git add .`。
- 后端改动需 `nssm restart` 才生效（提权）；前端只改 `dist` 刷新即可。
- 构建：`CODEBUDDY_SAFE_DELETE_ENABLED=0 npm run build`，**成功判据是输出里有 `✓ built in`**，不看退出码。

---

## 7. 上线顺序（工程师交付后由运维按此执行）

| 步 | 动作 | 失败即停 |
|---|---|---|
| 1 | `pg_dump` 备份：`meeting`/`meeting_series`/`meeting_attendee`/`meeting_decision`/`meeting_action`/`meeting_review_item`/`meeting_item_log`/`meeting_item_submission`/`meeting_seq` + `sys_permission`/`sys_role_permission`/`sys_config` | 是 |
| 2 | `node scripts/init-db.js` → 应用 916 / 917 | 是 |
| 3 | `node scripts/verify-meeting-enhance.mjs` → 全绿 | 是 |
| 4 | `node scripts/_meeting_cleanup_qa.mjs --dry-run` → 人工确认 → `--apply` | 是 |
| 5 | 部署后端，重启服务；确认 `meeting_autogen_enabled=false`、`meeting_autogen_shadow=true` | 是 |
| 6 | `POST /api/meeting/autogen/run {shadow:true}` 跑 2 天，人工核对日志里的 `startIso` 与日历一致 | 是 |
| 7 | 管理者指派 4 个系列的 `default_host_id` + `default_attendees` | 是 |
| 8 | `UPDATE sys_config SET value='false' WHERE key='meeting_autogen_shadow'` + `value='true'` 于 `meeting_autogen_enabled` → 次日 02:00 后核对首日生成 | 是 |
| 9 | 部署前端 `dist`；第 2 周开放看板入口（先隐藏菜单项，只给 admin 直达 URL 试用） | 否 |

---

## 8. 风险与待明确事项

### 8.1 我认为 PRD 技术上不可行 / 成本过高的点（直说）

| # | PRD 原话 | 问题 | 我的处置建议 |
|---|---|---|---|
| **R1** | R1-4 `weekly`：从基准日**之后**的下一个该 weekday | 若当天有会且时间未到（如周四 02:00 跑任务、系列周四 16:00），按字面会**漏掉当天的会**，要等下周。周例会当天出会是最常见场景 | 改为「**不早于 `now()` 的最近一个时点**」，再叠加 `now()+lead_days` 上界。已在 §1.1 与 `computeNextOccurrence` 语义里定死 |
| **R2** | §8.1 #7 `CREATE INDEX CONCURRENTLY` + 单独执行脚本 | `flow_instance` 实测 **230 行**，普通 `CREATE INDEX` 持锁毫秒级；而且真正需要的索引（终态对账）PRD 没提，PRD 提的索引**已经存在** | 不并发、不单独脚本，`916` 内普通 `CREATE INDEX IF NOT EXISTS`。判断阈值写进注释：单表 >10 万行才拆并发脚本 |
| **R3** | R5-2 统计区间「一律按 `meeting.planned_start` 归属」 | 套到行动项上会产生**系统性失真**：3 个月前的质量会产生的整改项、本月才到期，会被永远排除在分母外，按期完成率虚高 | **出席率/决议率**按会议日期归属（照 PRD）；**行动项按期完成率**按 `due_date` 归属（§4.4 M3）。这是口径变更，需要产品确认（见 8.3 U1） |
| **R4** | R3-3 附件预填（`evidence` + 交付件附件 → `attachment` 字段） | `file` 类型字段的提交结构由前端 `Apply.vue` 决定（附件先 `/upload` 拿到路径再塞数组）。`ToFlowDialog` 自己渲染，与实际提交结构**可能不一致**，会产生"提交后附件丢失"的隐性 bug | 本期**降级**：附件不预填进 `formData`，只在弹窗里列出"关联附件（可下载）"，让用户自己重新上传。避免脏数据。若工程师验证出确切结构再升级为预填 |
| **R5** | S0-2「修 `qa-meeting.mjs`」 | 脚本**根本不存在** | 改为新建 `server/scripts/qa-meeting.mjs`。若排期紧，可只做"冒烟 + 自清理 + perm 断言"三件事，不做全流程覆盖 |
| **R6** | R2-2 传阅范围"确认后可改一次" | 改范围要重发/收回可见性，`meeting_circulation` 需要 delete+insert，**且已读回执会残留**（改动前的人已读过，改动后不该算） | 只允许改 1 次（`meeting.circulation_scope` 之外再查 `meeting_item_log` 有无 `circulation_changed`；或直接用 `meeting_circulation.created_at` 与 `meeting.minutes_submitted_at` 比较）。**改动时清空该会议的 `meeting_circulation_read`**，并在留痕里记录旧范围。第二次改返回 409 `CIRCULATION_LOCKED` |
| **R7** | R4-4 补齐 `defer`/`request_close`/`cancel`/`no_progress` 四种副作用 | PRD 自己也说"工作量小"—— 实际不小：`request_close` 要查 `confirmed` 交付件并联动状态，`cancel` 要清 `meeting_review_item` 之外的其他会议的 `pending` 快照 | 仍做，但**严格按 PRD 表**，不做额外联动（不清理其他会议的回顾快照）。工作量计入 T04 |

### 8.2 存量功能回归风险点（必须回归测试的场景）

| # | 场景 | 为什么会被影响 | 回归要点 |
|---|---|---|---|
| **G1** | 手工 `POST /api/meeting` 建会 → `nextMeetingNo` | 函数签名改了 | 建会单号仍是 `MOM-<当前上海年>-NNNN`；连建 3 场号连续 |
| **G2** | 「我的会议」`mine=true` 列表 | `buildMeetingFilter` 改了 `else if` 分支 | `mine=true` 时传阅的纪要**不出现**（语义就应是"我参与的"）；非管理者 `mine` 不带时传阅纪要出现 |
| **G3** | 会议详情 `GET /api/meeting/:id` | 加了 `viewer_mode` 与脱敏 | 参会人/主持人 `viewer_mode='full'`，`close_note` 仍在；未出纪要的会传阅人 403 |
| **G4** | 纪要确认 → 台账归档 | `confirmMinutes` 插了传阅逻辑 | `attendees` 范围下 `notifyAttendees` **仍发**、台账 `org_minutes` **仍有记录**、`minutes_ledger_no` 仍回填 |
| **G5** | 会前回顾 `handleReview` | 从空壳变有副作用 | `handleType='pending'`（默认值）必须**零副作用**；未知值仍 400 |
| **G6** | `mrb_review` / `equip_repair` 流程走完 | `runTerminalHooks` 加了分支 | 两个既有 code 分支**行为不变**（`onMrbApproved`/`onRepairClosed` 仍被调用） |
| **G7** | 全站错误响应 | `resolveErrorResponse` 加了 `bizCode` | 既有接口 `msg`/`status` 一字不变，多出的 `bizCode:null` 不影响前端 |
| **G8** | 其他模块的流程发起 `/apply/:code` | 未改 `Apply.vue` | `ipqc_issue` 手工发起仍正常（证明没被 `ToFlowDialog` 影响） |
| **G9** | 权限码发放 | 新增 `meeting:dashboard` | `attachModuleProfile` 后**普通员工不持有** `meeting:dashboard`；`sys_module.meeting.perm_codes` 仍是 `['meeting:view','meeting:create']`；跑一次 `qa-meeting.mjs` 的 perm-scope 断言 |
| **G10** | `cron.js` 既有 3 个会议相关任务 | 新增 3 条注册 | `scanMeetingReminders`/`scanActionOverdue` 仍按原周期执行；新任务异常不影响既有任务 |
| **G11** | 会议列表导出 CSV | `buildMeetingFilter` 改了 | 导出列顺序不变（`MEETING_LIST_SELECT` 未动）；传阅纪要在导出里出现且不越权 |
| **G12** | 移动端 `/m/meeting` | 复用同一套接口 | `mineMeetings`/`startMeeting`/`endMeeting` 仍正常；`viewer_mode='cc'` 时移动端不崩（字段多出来而已） |

### 8.3 待明确（我的建议默认值，工程师按默认实现，产品若要改再提）

| # | 待明确 | 建议默认 | 影响 |
|---|---|---|---|
| **U1** | 行动项按期完成率按 `due_date` 还是按会议日期归属（R3） | **按 `due_date`** | 影响 M2 指标数值；建议产品在上线前确认一次 |
| **U2** | 传阅「指定部门」的**人数上限**超了怎么办 | 只通知部门负责人（`org_department.leader_id`），会议列表仍全员可见 | 影响通知量；当前 41 人不会触发 |
| **U3** | 自动生成的 `draft` 会议，主持人一直不排期怎么办 | 生成后第 3 天起，每 7 天给主持人 + `meeting:manage` 持有者发一次汇总（复用既有 `scanMeetingReminders` 旁路，不改它） | 影响"待排期"堆积；PRD R1-7 只说了超期提醒，没量化频率 |
| **U4** | 系列停用后，已 `scheduled` 的未来场次是否也取消 | **不取消**（PRD R1-8 已定）；前端停用确认弹窗**必须列出清单**并提示"请手工处理" | 影响用户预期 |
| **U5** | `DEPT-W` 种子系列的 `default_host_id` | 留空（PRD 已定），但**产品要求上线第 7 步必须指派**，否则它永远不生成 —— 建议在种子 `remark` 里写死这句话，运维执行时能看到 | 影响 M1 指标（部门例会 ≥4 场） |
| **U6** | 看板是否要给部门负责人开"只看本部门" | P2 延后（PRD 已定）。v1 全厂视角，靠 `meeting:dashboard` 权限码控 | 数据敏感度；当前只 4 个角色持有 |

---

# Part B：任务分解

## 9. 依赖包

**无需新增任何依赖。** 全部复用现有：

```
- fastify@^5.2.0          : 已装（路由）
- pg@^8.13.1              : 已装（含 transaction / 递归 CTE）
- xlsx@0.20.3             : 已装（看板三 sheet 导出；范式见 services/schedule-plan-excel.js）
- vue@3 + element-plus    : 已装（前端，不新增 UI 库）
- node:pg / node:test     : 内置（脚本用）
```

明确**不引入**：`date-fns` / `dayjs` / `luxon`（时区只用 `Intl.DateTimeFormat` + `Date.UTC`，避免为新包打开依赖评审口子）、任何日历库、任何图表库（看板折线用内联 SVG，与项目既有 `show_widget` 风格一致，不引 echarts）。

---

## 10. 任务列表

> **5 个任务**，与 PRD 阶段一一对应。**组间必须串行**（T01→T02→T03→T04→T05），组内子项可并行。
> 每个任务内用 `▸` 列出可独立并行的子项；验收标准可勾选，全部勾上才算完成。

---

### T01 · 阶段 0：项目基础设施 + 数据治理 + 种子模板

| 项 | 内容 |
|---|---|
| **依赖** | 无 |
| **优先级** | P0（上线阻断） |
| **工作量** | **M**（约 1.5 人日） |

**改动文件与函数**

| 文件 | 动作 | 精确落点 |
|---|---|---|
| `server/sql/916_meeting_enhance.sql` | 新增 | 照抄 §4.2 全文 |
| `server/sql/917_meeting_seed_series.sql` | 新增 | 4 条系列；逐条 `INSERT ... SELECT ... WHERE NOT EXISTS (SELECT 1 FROM meeting_series WHERE code='X' AND deleted_at IS NULL)` |
| `server/sql/918_meeting_enhance_rollback.sql` | 新增 | 回滚 DDL（默认不跑） |
| `server/src/lib/meeting-time.js` | 新增 | `MEETING_TZ`、`tzParts`、`tzToday`、`wallClockToIso`、`addDaysUtc`、`clampDayOfMonth`、`parseCycleParam`、`computeNextOccurrence`（**本期只写纯函数 + 单测式自检，不接 cron**） |
| `server/scripts/_meeting_cleanup_qa.mjs` | 新增 | `--dry-run` / `--apply` / `pg_dump` / 关联会议数 >0 拒绝 |
| `server/scripts/qa-meeting.mjs` | 新增 | `finally` 自清理（series/meeting/action/decision/review/submission/notification 按本次 id 集合）+ `sys_config.env <> 'prod'` 校验（否则需 `--force`）+ perm-scope 断言 |
| `server/scripts/verify-meeting-enhance.mjs` | 新增 | 断言：7 个新列/2 张新表/4 个新索引/3 条 sys_config/4 条种子/1 个权限码/`uq_flow_instance_biz` 仍在/`sys_module.meeting.perm_codes` 未被污染 |

**验收标准**

- [ ] `node scripts/init-db.js` 一次通过，`schema_migrations` 出现 `916_meeting_enhance.sql`、`917_meeting_seed_series.sql`
- [ ] `node scripts/init-db.js` **再跑一次**：两条都显示"✓ 跳过（已应用）"，且库中无重复种子（`meeting_series` 数量不变）
- [ ] `SELECT count(*) FROM meeting_series WHERE code IN ('OPS-WK','QA-M','MGMT-Q','DEPT-W')` = **4**
- [ ] `MGMT-Q` 的 `lead_days` = 30，其余 3 条 = 14；4 条 `default_host_id IS NULL`、`enabled=TRUE`、`default_agenda_items` 条目数分别 ≥5/≥6/≥7/≥5 且每条都有 `text_vi`
- [ ] `_meeting_cleanup_qa.mjs --dry-run` 输出 3 行（含 id/name/关联会议数=0/关联事项数=0）
- [ ] `--apply` 后 `SELECT count(*) FROM meeting_series WHERE deleted_at IS NULL` = **0**；`SELECT count(*) FROM meeting` 仍 = **0**
- [ ] `verify-meeting-enhance.mjs` 全绿
- [ ] `computeNextOccurrence` 自检（脚本内置 8 个断言）：`weekly{weekday:1,time:'09:00'}` 在 2026-11-19(周四) 02:00 越南时间下 → `2026-11-23T09:00:00+07:00`；`monthly{day:31}` 在 2 月 → 钳到 28/29；`quarterly{month_of_quarter:1,day:10}` 的 11 月基准 → 落次年 1-10；`biweekly` 无 anchor → 返回 `needsAnchor:true`
- [ ] `SELECT count(*) FROM sys_permission WHERE code='meeting:dashboard'` = 1；且 `SELECT perm_codes FROM sys_module WHERE code='meeting'` **仍为** `{meeting:view,meeting:create}`
- [ ] `meeting_autogen_enabled` = `'false'`、`meeting_autogen_shadow` = `'true'`

---

### T02 · 阶段 1-A：周期会议自动预生成（含 shadow 灰度）

| 项 | 内容 |
|---|---|
| **依赖** | **T01**（`meeting-time.js`、`auto_generated` 列、`lead_days` 列、`sys_config` 开关） |
| **优先级** | P0 |
| **工作量** | **L**（约 2.5 人日） |

**改动文件与函数**

| 文件 | 动作 | 精确落点 |
|---|---|---|
| `server/src/services/meeting-schedule.js` | 新增 | `isAutogenEnabled()`、`isShadowMode()`、`previewDueMeetings()`、`generateDueMeetings()`、`generateOne()`、`suspendSeriesMeetings()`、`countOpenMeetings()` |
| `server/src/services/meeting-service.js` | **修改** | **`nextMeetingNo(exec)` → `nextMeetingNo(exec, year=null)`**（§2.3 ①，唯一改动点） |
| `server/src/routes/meeting.js` | 修改 | 新增 `GET /api/meeting/autogen/preview`、`POST /api/meeting/autogen/run`、`GET /api/meeting/series/:id/occurrences`（**全部插在 `/api/meeting/:id` 之前**） |
| `server/src/services/cron.js` | 修改 | `import { generateDueMeetings, scanAutoEscalate } from './meeting-schedule.js'`（↑ 名字按实际）+ `schedule(generateDueMeetings, 1440, 'meetingAutogen')` |
| `web-next/src/views/meeting/Series.vue` | 修改 | 表单加 `lead_days` 数字输入 + 周期参数动态区（`weekly`:weekday+time / `biweekly`:再加 anchor_date / `monthly`:day+time / `quarterly`:month_of_quarter+day+time / `adhoc`:隐藏整块）+ `default_host_id` 为空时红色提示「未指派主持人 ⚠ 该系列不会自动生成会议」+ 停用前 `ElMessageBox` 列出"将被自动取消的 draft 场次"清单 |
| `web-next/src/views/meeting/List.vue` | 修改 | 顶部「▼ 待排期 (N)」分组（`status=draft & auto_generated=true`，含 `ⓘ 系统按周期自动生成，请确认时间`）+ 行内 `[确认排期]`/`[改期]`/未指派时 `[指派并排期]` + `自动` 小徽章 |
| `web-next/src/views/meeting/common.js` | 修改 | `cycleParamText(series, t)` 支持 5 种周期（含"每月第 31 日（无此日取当月最后一天）"灰字） |
| `web-next/src/i18n/extra/meeting.js` | 修改 | +`meeting.autogen.*` 6 条、`meeting.series.*` 8 条 |

**关键实现约束（写进代码注释）**

1. 单系列 **`try/catch` 隔离**：一个系列炸了，其他系列照常；总入口只在最后汇总 `console.error`。
2. 单系列**单次最多生成 2 期**（`for (let k = 0; k < 2; k++)`）。
3. **先查后插**：`SELECT 1 FROM meeting WHERE series_id=? AND planned_start=? AND deleted_at IS NULL` 命中即跳过，**且不取号**（避免废号）。
4. `planned_start/planned_end` 传**带 `+07:00` 的字符串**，不走 `toShTs()`。
5. `nextMeetingNo(exec, 年)` 的年份取 `planned_start` 在 `MEETING_TZ` 下的年份（12 月生成次年 1 月必须落次年号段）。
6. 未结束场次 `>= 3` → 不发会议、发告警（同系列**每周最多 1 次**，查 `notification` 去重）。
7. shadow 模式：`console.log('[autogen][shadow]', ...)`，**不取号、不落库、不通知**。
8. 参会人快照照抄系列 `default_attendees`，写 `snapshot_name`（`org_user.real_name`）与 `snapshot_dept`（`org_department.name`），`notify_status` 保持 `'pending'`。

**验收标准**

- [ ] `POST /api/meeting/autogen/run {shadow:true}` → 响应 `created=0`，`series[].action='shadow'`，日志里出现正确的 `startIso`；`SELECT count(*) FROM meeting` **仍为 0**
- [ ] `lead_days=0` 或 `default_host_id IS NULL` 或 `cycle_type='adhoc'` 的系列 → `action='skip'`，`reason` 明确
- [ ] 把 `OPS-WK` 补上 `default_host_id` 后，`{shadow:false}` 且 `enabled=true`/`shadow=false` → 生成 1 场 `draft`，`auto_generated=true`，标题形如 `生产周例会 · 11-24`，`host_id` = 系列默认主持人
- [ ] **重复调用 3 次**：`meeting` 数量不再增加；`series[].action` 全为 `skip`
- [ ] 主持人收到站内信，标题含「例会待排期」，`link` = `/meeting/<id>`；`meeting_attendee.notify_status` 全部仍为 `pending`
- [ ] 手工在同一系列同一 `planned_start` 建会（`POST /api/meeting`）→ **成功**（证明 `uq_meeting_auto_occ` 不拦人工行）
- [ ] 主持人点「确认排期」→ 走既有 `scheduleMeeting`：`notifyAttendees` 群发、`reviewAdded > 0`（会前回顾自动生成）、`series_seq` +1
- [ ] 单系列塞 3 场 `draft` 后再跑 → 不生成 + 收到「已暂停自动生成」告警；同日再跑**不重复告警**
- [ ] 12 月场景单测：`planned_start` 在次年 1 月时，`meeting_no` 年份 = 次年
- [ ] `GET /api/meeting/series/:id/occurrences?count=6` 返回 6 个未来时点，与日历逐一对得上

---

### T03 · 阶段 1-B：纪要传阅范围 + 只读边界 + 已读回执

| 项 | 内容 |
|---|---|
| **依赖** | **T01**（`circulation_scope` 列、2 张新表）。与 **T02 无代码耦合**，但仍按序交付（共用 `views/meeting/*` 与 i18n 文件，避免并行冲突） |
| **优先级** | P0 |
| **工作量** | **L**（约 3 人日） |

**改动文件与函数**

| 文件 | 动作 | 精确落点 |
|---|---|---|
| `server/src/services/meeting-circulation.js` | 新增 | `deptAncestorIds`、`deptDescendantUserIds`、`setCirculation`（事务：删+插+清回执+改 scope+查是否改过）、`getCirculation`、`isCirculatedTo`、`resolveViewerMode`、`serializeForViewer`、`notifyByScope`、`markCirculationRead`、`estimateReaders` |
| `server/src/services/meeting-service.js` | **修改** | **`isMeetingVisible`**（§2.3 ②）、**`buildMeetingFilter`**（§2.3 ③）、**`getMeeting`**（§2.3 ④）、**`confirmMinutes`**（§2.3 ⑤）+ `ENUM.circulationScope` 新枚举 |
| `server/src/routes/meeting.js` | 修改 | `PUT/GET /api/meeting/:id/circulation`、`POST /api/meeting/:id/circulation/read`、`GET /api/meeting/circulation/all`、`POST /api/meeting/:id/minutes/confirm` body 扩展 |
| `web-next/src/views/meeting/components/CirculationDialog.vue` | 新增 | 三档单选 + 8 个一级部门多选 + "含下级部门/工段"提示 + 实时预估可见人数 + `all` 时提示"不发站内信" |
| `web-next/src/views/meeting/Detail.vue` | 修改 | 确认纪要改为打开 `CirculationDialog`（带正文）；`viewer_mode==='cc'` 时整页只读（隐藏 6 个操作区、隐藏 `close_note`/`done_note`/审核意见/请假备注）；纪要区上方「已读 12 / 应读 18」+ 展开未读（>50 人只显示计数）；首次进入调 `POST .../circulation/read` |
| `web-next/src/views/meeting/List.vue` | 修改 | 「▼ 全厂纪要（本月 N 篇）」入口（`scope='all'`）；被传阅的会议行加「传阅」标签 |
| `web-next/src/views/meeting/Minutes.vue` | 修改 | 台账列表加"传阅范围"列；`cc` 视角不可编辑 |
| `web-next/src/views/meeting/common.js` | 修改 | `CIRCULATION_SCOPES`、`readonlyHint` |
| `web-next/src/i18n/extra/meeting.js` | 修改 | +`meeting.circulation.*` 8 条（PRD §9 全量） |

**验收标准**

- [ ] 确认纪要对话框出现三档；选「指定部门」出现 8 个一级部门多选 + "含下级部门/工段"提示
- [ ] 选「制造部」→ `meeting.circulation_scope='departments'`，`meeting_circulation` 1 行（`target_type='dept', target_id=8`）
- [ ] **SMT(571) / Assy(572) 的在册员工**（未参会）能在会议列表看到该纪要，能读到纪要中/越正文、决议、行动项（编号/标题/责任人/截止/状态/最新进展）
- [ ] 该员工**看不到**：`close_note`、交付件审核意见、事项留痕全文、请假备注；页面**没有任何**确认/驳回/关闭/编辑按钮
- [ ] 直接调 `POST /api/meeting/:id/decisions` / `.../actions/:id/close` 用该员工身份 → **403**
- [ ] 会议 `status='scheduled'`（未出纪要）时该员工 `GET /api/meeting/:id` → **403**（不因 `circulation_scope` 有值而放行）
- [ ] `scope='all'`：在册员工列表可见，但**没有**任何一条 `category='meeting_cc'` 的站内信
- [ ] `scope='attendees'`：行为与改造前**完全一致**（参会人收到 `category='meeting'` 站内信、台账仍有记录）
- [ ] 被传阅人首次打开详情 → `meeting_circulation_read` 新增 1 行；再打开 3 次仍是 1 行（幂等）
- [ ] 主持人看到「已读 12 / 应读 18」，展开名单正确（已读在前）
- [ ] `PUT /circulation` 改一次成功 → 回执被清空、留痕 1 条；**第二次**改 → 409 `CIRCULATION_LOCKED`
- [ ] `GET /api/meeting?mine=true` 作为非管理者：**不出现**被传阅的会议；去掉 `mine` 后出现
- [ ] CSV 导出（`GET /api/meeting/export`）作为非管理者：传阅的纪要在内，且无 `close_note` 列泄露

---

### T04 · 阶段 2：行动项转流程单 + 六种回顾处理 + 升级（手动/自动）

| 项 | 内容 |
|---|---|
| **依赖** | **T01**（`done_at`/`upgrade_count`/`last_upgrade_at`/`flow_reflected_instance_id`、白名单配置）、**T03**（`viewer_mode` 决定是否显示转单入口）。**T03 必须已完成** |
| **优先级** | P0（转单/手动升级）+ P1（自动升级/结果回写） |
| **工作量** | **L**（约 3.5 人日） |

**改动文件与函数**

| 文件 | 动作 | 精确落点 |
|---|---|---|
| `server/src/services/meeting-flow-bridge.js` | 新增 | `listAllowedFlows`、`listActionFlows`、`createFlowFromAction`、`buildPrefill`、`onActionFlowFinished`、`syncActionFlowResults` |
| `server/src/services/meeting-review.js` | 新增 | `applyReviewHandle`（六种）、`escalateAction`、`scanAutoEscalate`、`notifyEscalation`、`resolveEscalationTargets` |
| `server/src/services/flow-engine.js` | **修改** | `runTerminalHooks(inst, instanceId)` 顶部追加 `if (inst?.biz_type === 'meeting_action') { try { const m = await import('./meeting-flow-bridge.js'); await m.onActionFlowFinished(instanceId); } catch (e) { console.warn(...); } return; }`（6 行） |
| `server/src/middleware/index.js` | **修改** | `resolveErrorResponse` 返回值加 `bizCode`；`wrap` 的 `reply.send` 加 `bizCode`（§3.2） |
| `server/src/services/meeting-service.js` | **修改** | **`handleReview`**（§2.3 ⑥） |
| `server/src/routes/meeting.js` | 修改 | `GET /api/meeting/flow-allow`、`GET /api/meeting/actions/:id/flows`、`POST /api/meeting/actions/:id/to-flow`、`POST /api/meeting/actions/:id/escalate`、`POST /api/meeting/:id/review/:rid` body 扩展 |
| `server/src/services/cron.js` | 修改 | `schedule(syncActionFlowResults, 10, 'meetingFlowReconcile')` + `schedule(scanAutoEscalate, 1440, 'meetingAutoEscalate')` |
| `web-next/src/views/meeting/components/ToFlowDialog.vue` | 新增 | 白名单下拉 + 按 `form_schema` 渲染 9 种 type + 预填高亮 + 逐项必填校验 + 在途单禁用 + 409 提示 |
| `web-next/src/views/meeting/components/ReviewHandleDialog.vue` | 新增 | 六种处理（`defer` 要新期限 / `cancel` 要原因 / `upgrade` 要原因 + 副作用说明 / `no_progress` 提示"连续 2 次将自动升级" / `request_close` 无交付件时禁用并说明） |
| `web-next/src/views/meeting/Detail.vue` | 修改 | 行动项行加「转流程单」按钮 + 单号 chip（`IPQC-2026… · 审批中`，点击新窗口 `/flow/detail/:id`）+ 历史单折叠区 + 回顾项改为打开 `ReviewHandleDialog` |
| `web-next/src/views/meeting/Actions.vue` | 修改 | 同上（行操作 + chip） |
| `web-next/src/views/meeting/common.js` | 修改 | `FLOW_STATUS_TAG`、`FLOW_STATUS_TEXT`（三语）、`canConvertAction(action, meeting, user)` |
| `web-next/src/i18n/extra/meeting.js` | 修改 | +`meeting.action.*` 5 条、`meeting.review.*` 6 条 |

**验收标准**

- [ ] `GET /api/meeting/flow-allow` 返回 **6** 个流程，每个带 `form_schema`
- [ ] `POST .../to-flow` 选 `ipqc_issue`：`phenomenon` 已预填行动项详情、`issue_date` = 今天（越南）、`wo_no/product_model/process/ng_qty` **为空**
- [ ] 必填未填 → 前端逐项报错，**不发请求**（`SELECT count(*) FROM flow_instance` 不变）
- [ ] 提交成功 → `flow_instance` 有 1 行：`biz_system='meeting'`、`biz_type='meeting_action'`、`biz_key='<action_id>'`、`status='running'`、`applicant_id`=操作人、`subject_user_id`=责任人（≠操作人时）
- [ ] 行动项行显示 `IPQC-… · 审批中`，点击打开 `/flow/detail/:id`
- [ ] 再次转单同一行动项 → **409**，`bizCode='BIZ_DUPLICATE'`，`msg` 含在途单号
- [ ] 让该单走完（或手工把 `status` 改 `completed`）→ 行动项 `status='done'`、`done_at` 非空、`done_note='流程单 <no> 审批通过（自动）'`、`meeting_item_log` 有 `log_type='flow_done'`、`flow_reflected_instance_id` = 该单 id
- [ ] 再次触发钩子/对账 → **不重复**写 `done`、不重复留痕（幂等）
- [ ] 把上一单改 `rejected` 后转第二单 → **允许**，历史两张单都在 `GET /actions/:id/flows` 里（id DESC）
- [ ] `syncActionFlowResults` 跑到 `rejected` 单 → 只追加 `flow_rejected` 留痕 + 通知责任人，行动项 `status` **不变**
- [ ] 钩子内人为抛错 → 审批主流程**仍然成功**（`flow_instance.status='completed'`），只多一条 warn；10 分钟对账补写成功
- [ ] `handleReview` 六种处理：`pending` 零副作用；`defer` 需 `newDueDate` 否则 400 `DEFER_NEED_DATE`；`request_close` 无 `confirmed` 交付件 → 400；`cancel` 无原因 → 400；`no_progress` 只留痕；`upgrade` 见下
- [ ] 手动升级：`priority='high'`、`due_date` = 已逾期时今天+7 / 未到期时原期限+7、`upgrade_count+1`、`last_upgrade_at` 非空
- [ ] 升级通知到达：责任人、协办人、本场主持人、责任人 `manager_id`、系列默认主持人；`upgrade_count>=2` 时追加责任人部门 `leader_id`
- [ ] 升级后 `owner_id` **不变**、`status` **不变**
- [ ] `meeting_item_log` 有 `log_type='upgrade'`，`content` 是合法 JSON（含 reason/old_due/new_due/old_priority/count/auto）
- [ ] 自动升级：造一条 `due_date = 今天-8`、`status='doing'`、近 7 天无留痕的行动项 → 跑 `scanAutoEscalate` 后被升级；**7 天内再跑不重复升级**
- [ ] 非主持人且无 `meeting:action` 的用户：界面无「升级」按钮，直接调接口 **403**

---

### T05 · 阶段 3：度量看板 + 全量集成收口

| 项 | 内容 |
|---|---|
| **依赖** | **T02**（要有自动生成的会）、**T04**（`done_at` 要有人写）、**T03**（口径共用）。**T04 必须已完成** |
| **优先级** | P1（但**不得晚于第 2 周**，否则前 4 周数据白丢） |
| **工作量** | **L**（约 3 人日） |

**改动文件与函数**

| 文件 | 动作 | 精确落点 |
|---|---|---|
| `server/src/services/meeting-metrics.js` | 新增 | `resolvePeriod`（quarter/year/90d/custom，`MEETING_TZ` 归属）、`summary`（含环比）、`seriesTrend`（近 6 期）、`deptBreakdown`、`overdueTop`、`metaForDashboard` |
| `server/src/services/meeting-metrics-excel.js` | 新增 | 三 sheet（`指标卡` / `分期趋势` / `逾期明细`），表头 `label/label_en/label_vi` |
| `server/src/routes/meeting.js` | 修改 | `GET /api/meeting/dashboard/{summary,trend,dept,overdue-top,export}`（**静态段，全在 `/:id` 之前**；每条独立校验 `hasPerm(user,'meeting:dashboard') \|\| isAdmin`） |
| `web-next/src/views/meeting/Dashboard.vue` | 新增 | 筛选栏（区间/系列/部门）+ 3 指标卡（含环比箭头，`null` 显示 `—`）+ 近 6 期折线（内联 SVG，空心点不连线）+ 部门条形 + 逾期 TOP10 表 + 双空态 + 导出按钮 |
| `web-next/src/config/pages.js` | 修改 | `{ path: '/meeting/dashboard', name: 'meeting-dashboard', title: 'menu.meetingDashboard', load: () => import('../views/meeting/Dashboard.vue') }`（放在 `/meeting/:id` 之前） |
| `web-next/src/config/nav.js` | 修改 | `menu.hrMeeting` 组 `items` 追加 `{ path:'/meeting/dashboard', icon:'DataLine', title:'menu.meetingDashboard' }` |
| `web-next/src/i18n/extra/meeting.js` | 修改 | +`meeting.dashboard.*` 12 条 + `menu.meetingDashboard` 三语 |
| `web-next/src/views/meeting/common.js` | 修改 | `fmtRate(v)`（`null` → `—`）、`periodLabel` |
| **全量收口** | 检查 | 4 个阶段联动 smoke、12 条回归场景（§8.2）、构建、三语完整性 |

**验收标准**

- [ ] 造 1 场 `minuted` 会（12 人参会、8 应到、6 实到、2 请假、2 决议、3 行动项到期 2 完成且均按期）
- [ ] `GET /dashboard/summary?period=90d` → 出席率 `75.0`（6/8）、`leave=2`、`effectiveRate=100.0`（6/(8-2)）、决议执行率 `0.0`（0/2）、按期完成率 `100.0`（2/2）；`prevRate` 均为 `null`（无上期数据）
- [ ] 把某个 `due_date` 区间内的行动项清空 → 该指标 `rate = null`，前端显示 `—`（**不是** `0%`、**不是** `NaN`）
- [ ] **无数据态**：清空全部会议后 `summary.hasData=false`，看板显示「本季度暂无已结束会议，先去排期第一场例会」+ 按钮，**不渲染空图表**
- [ ] `trend?seriesId=<QA-M>&periods=6` → 每期一个点，分母 0 的期 `rate=null`，前端空心点且**不与相邻点连线**
- [ ] 点某期数据点 → 跳转该场会议详情
- [ ] `overdue-top` 返回 TOP10，含 `overdue_days` 与关联 `instance_no`
- [ ] `dashboard/export` → 下载 `.xlsx`，3 个 sheet，表头三语，文件名含区间
- [ ] 无 `meeting:dashboard` 的用户访问 4 个 dashboard 接口 → **403**；菜单里看不到「会议看板」
- [ ] `/meeting/dashboard` 直接访问不会撞 `/meeting/:id`（验证路由顺序）
- [ ] 12 条回归场景（G1–G12）逐条手工过一遍，全部与改造前行为一致
- [ ] `CODEBUDDY_SAFE_DELETE_ENABLED=0 npm run build` 输出含 `✓ built in`
- [ ] 三语完整性：`node scripts/check-i18n.mjs`（项目既有的检查脚本，若存在）无缺失 key；`meeting.*` 与 `menu.meetingDashboard` 在中/英/越三档都有值
- [ ] WMS 库零变更：`git diff --stat` 只含本次文件；SQL 审计无跨库语句

---

## 11. 任务依赖图

```mermaid
graph TD
    T01["T01 阶段0<br/>基础设施 + 数据治理 + 种子<br/>（迁移 916/917、治理、门禁、lib/meeting-time）<br/>M · P0"]

    T02["T02 阶段1-A<br/>周期自动生成 + shadow<br/>（meeting-schedule、nextMeetingNo、Series/List）<br/>L · P0"]

    T03["T03 阶段1-B<br/>纪要传阅 + 只读边界 + 已读回执<br/>（meeting-circulation、4 处单点分支、CirculationDialog）<br/>L · P0"]

    T04["T04 阶段2<br/>转单 + 六种回顾处理 + 升级<br/>（flow-bridge、review、flow-engine 钩子、ToFlowDialog）<br/>L · P0+P1"]

    T05["T05 阶段3<br/>度量看板 + 全量收口<br/>（meeting-metrics、Dashboard、导航、12 条回归）<br/>L · P1"]

    T01 --> T02
    T01 --> T03
    T02 --> T04
    T03 --> T04
    T04 --> T05

    subgraph 可并行
    T02
    T03
    end

    T01 -.->|"必须先落库，否则<br/>后续全部跑不起来"| T02
    T03 -.->|"viewer_mode 决定<br/>是否显示转单入口"| T04
```

**排期建议（1 名后端 + 1 名前端并行）**

| 周 | 后端 | 前端 |
|---|---|---|
| W1 上半 | T01（迁移 + 脚本 + `meeting-time` 纯函数） | 等接口，先做 T01 的下拉清理验证 + T02 的 Series 表单骨架 |
| W1 下半 → W2 上 | T02（自动生成 + shadow） | T02 的 Series/List |
| W2 下 → W3 上 | T03（传阅服务 + 4 处单点分支） | T03 的 CirculationDialog/Detail 只读态 |
| W3 下 → W4 上 | T04（转单 + 升级 + 钩子 + 对账） | T04 的 ToFlowDialog/ReviewHandleDialog |
| W4 下 → W5 上 | T05（度量 SQL + Excel） | T05 的 Dashboard |
| W5 下 | 12 条回归 + 构建 + 上线演练 | 三语补齐 + 构建 |

---

## 12. 需要工程师特别注意的 3 个坑（摘要版，详见正文）

1. **`toShTs()` 会把裸时间当 `+08:00`**。自动生成与 `issue_date` 预填一律传**带 `+07:00` 的完整字符串**，否则每周例会集体偏 1 小时。`nextMeetingNo` 的默认年份分支**不许动**（改了会把所有手工建会的号段打乱）。
2. **`meeting:dashboard` 绝不能进 `sys_module.perm_codes`**。`attachModuleProfile` 的策略是"先删该模块 perm_codes 全部码、再按 baseline 回填"，`meeting.baseline_level='operate'` → 一进 perm_codes 就发给全厂 41 人（909 迁移刚修过同一个坑）。只走角色。
3. **新路由必须注册在 `/api/meeting/:id` 之前**。`/api/meeting/dashboard/summary`、`/api/meeting/circulation/all`、`/api/meeting/autogen/run`、`/api/meeting/flow-allow` 全部会被 `/:id` 抢先匹配（`toId('dashboard')` 返回 null → 400）。`routes/meeting.js` 文件头注释已经写了这条约定，但很容易被后来加接口的人忘掉。
