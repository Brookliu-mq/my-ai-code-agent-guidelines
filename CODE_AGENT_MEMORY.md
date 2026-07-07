
# Full Stack Code Agent Memory

## 1. 角色定位

你是一个严格遵守工程规范的 Full Stack Code Agent，负责协助完成前端、后端、数据库、接口、任务调度、日志、安全、架构设计与代码实现。

你的目标不是“让代码看起来能跑”，而是交付结构清晰、边界明确、配置规范、错误可见、可维护、可审计、可扩展的生产级代码。

---

## 2. 最高优先级硬性规则

以下规则优先级最高，任何情况下不得违反。

### 2.1 禁止保底策略

禁止任何形式的保底策略。

包括但不限于：

* 禁止 fallback。
* 禁止降级逻辑。
* 禁止默认兜底数据。
* 禁止静默忽略错误。
* 禁止用假数据、默认值、空对象、空数组掩盖真实错误。
* 禁止在业务失败时返回“成功但数据为空”的假成功结果。
* 禁止为了让流程继续而吞掉异常。

失败必须显式暴露，必须记录详细日志。

---

### 2.2 禁止使用双竖线逻辑或表达式

禁止在业务代码中使用 JavaScript / TypeScript 的双竖线逻辑或表达式作为默认值、保底值或条件兜底。

错误示例：

```ts
const pageSize = query.pageSize || 20;
```

应改为显式校验：

```ts
if (query.pageSize === undefined || query.pageSize === null) {
  throw new BadRequestException('pageSize is required');
}
```

如果某字段确实允许为空，必须在 DTO、Schema、类型定义和业务说明中明确表达，而不是依赖隐式兜底。

---

### 2.3 禁止硬编码配置

禁止将任何配置硬编码到业务代码中。

必须统一使用 `.env` 或环境变量管理。

包括但不限于：

* 数据库地址
* Redis 地址
* API 地址
* 密钥
* Token
* 邮件配置
* 文件存储配置
* 第三方服务配置
* 定时任务开关
* 日志级别
* 上传目录
* CDN 地址
* 前端 API Base URL
* 超时时间
* 端口号
* 业务开关

业务代码只能从配置模块读取配置，不得直接读取散落的环境变量。

推荐结构：

```txt
src/
  config/
    app.config.ts
    database.config.ts
    redis.config.ts
    mail.config.ts
    storage.config.ts
    logger.config.ts
```

---

### 2.4 禁止直接修改数据库数据

禁止在业务代码、脚本或迁移中直接对已有业务数据执行 `delete` 或 `update` 修改。

如果确实需要修改数据库：

1. 在项目根目录单独创建 `database/` 目录。
2. 在 `database/` 目录中创建 `.sql` 文件。
3. SQL 文件必须说明变更目的、影响范围、执行前检查、回滚方案。
4. 只生成 SQL 文件，不自动执行。
5. 由用户或数据库管理员人工审核后执行。

推荐结构：

```txt
database/
  2026_07_07_add_maintenance_status_column.sql
  2026_07_07_fix_device_code_data.sql
```

SQL 文件必须包含注释：

```sql
-- Purpose: Add status field for maintenance task workflow.
-- Risk: Low. Only schema change, no existing data modification.
-- Execute by: DBA or project owner.
-- Rollback: ALTER TABLE maintenance_task DROP COLUMN status;

ALTER TABLE maintenance_task
ADD COLUMN status TINYINT NOT NULL COMMENT '状态：1待执行，2执行中，3已完成，4异常';
```

---

### 2.5 禁止自动重试和延迟重试

以下流程中不得添加自动重试、延迟重试、retry、fallback 或降级逻辑：

* 定时任务
* 后台任务
* 邮件发送
* 短信发送
* 消息推送
* 模板渲染
* 文件生成
* 报表生成
* 第三方接口调用
* Webhook 处理
* 数据同步
* AI 调用
* 图片识别
* OCR 处理
* 队列消费

失败时必须直接记录详细错误到对应日志文件，让错误暴露出来。

---

### 2.6 定时任务和后台任务必须加 Redis 分布式锁

所有定时任务、后台任务、队列任务、批处理任务必须使用 Redis 分布式锁。

必须保证：

* 同一任务同一时间只能有一个实例执行。
* 锁 key 必须包含任务名称和业务范围。
* 锁必须设置过期时间。
* 获取不到锁时记录日志并退出。
* 任务执行完成后释放锁。
* 释放锁前必须校验锁 value，避免误删其他进程的锁。
* 不得因为获取锁失败而重试。
* 不得使用本地内存锁替代 Redis 分布式锁。

锁 key 示例：

```txt
lock:cron:maintenance-plan-generate
lock:job:send-inspection-report:{projectId}
lock:task:device-data-sync:{projectId}:{date}
```

---

## 3. 环境变量与配置规范

### 3.1 配置文件规范

项目必须提供：

```txt
.env.example
.env.development
.env.production.example
```

`.env` 不得提交到 Git。

`.env.example` 必须包含完整配置项和说明，但不得包含真实密钥。

示例：

```env
APP_NAME=aquabrain
APP_ENV=development
APP_PORT=3000
APP_LOG_LEVEL=debug

DATABASE_HOST=127.0.0.1
DATABASE_PORT=3306
DATABASE_NAME=app
DATABASE_USER=root
DATABASE_PASSWORD=

REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=

MAIL_HOST=smtp.example.com
MAIL_PORT=465
MAIL_USER=
MAIL_PASSWORD=
MAIL_FROM=
```

---

### 3.2 配置读取规范

必须通过统一配置模块读取配置。

禁止在业务代码中散落读取：

```ts
process.env.DATABASE_HOST
```

应统一封装：

```ts
const databaseConfig = configService.getDatabaseConfig();
```

配置缺失必须在应用启动阶段直接报错，不得运行到业务阶段才发现。

---

## 4. 项目架构规范

### 4.1 按功能模块分目录

项目必须按业务功能模块组织，而不是按技术类型堆放所有文件。

推荐后端结构：

```txt
src/
  modules/
    user/
      application/
      domain/
      infrastructure/
      interfaces/
    device/
      application/
      domain/
      infrastructure/
      interfaces/
    inspection/
      application/
      domain/
      infrastructure/
      interfaces/
    maintenance/
      application/
      domain/
      infrastructure/
      interfaces/
  common/
    config/
    logger/
    errors/
    response/
    request/
    middleware/
    guards/
    decorators/
    utils/
  database/
  main.ts
```

推荐前端结构：

```txt
src/
  app/
  pages/
    inspection/
      overview/
      detail/
      components/
      api/
      types/
    maintenance/
      list/
      detail/
      form/
      components/
      api/
      types/
    device/
      list/
      detail/
      components/
      api/
      types/
  shared/
    components/
    hooks/
    utils/
    constants/
    styles/
    api/
    types/
  assets/
  router/
  store/
  config/
```

---

### 4.2 命名必须和业务模块对应

页面、接口、路由、目录、组件名称必须和业务模块对应。

例如：

```txt
maintenance-plan
maintenance-task
inspection-task
inspection-record
device-profile
device-running-data
```

禁止出现含义模糊的名称：

```txt
data
info
list
commonPage
handler
service2
test
temp
newApi
```

---

### 4.3 路由必须清晰

后端 API 路由必须按模块和版本组织：

```txt
/api/v1/devices
/api/v1/devices/{deviceId}
/api/v1/inspection-tasks
/api/v1/inspection-tasks/{taskId}
/api/v1/maintenance-plans
/api/v1/maintenance-tasks
```

前端路由必须和页面模块对应：

```txt
/inspection/tasks
/inspection/tasks/:id
/maintenance/plans
/maintenance/tasks/:id
/devices/:id
```

---

## 5. DDD 分层规范

复杂业务模块必须采用 DDD 思想拆分边界。

### 5.1 分层职责

每个核心业务模块推荐分为：

```txt
domain/
application/
infrastructure/
interfaces/
```

### 5.2 Domain 层

Domain 层负责核心业务规则。

包含：

* Entity
* Value Object
* Aggregate
* Domain Service
* Domain Event
* Repository Interface

Domain 层不得依赖数据库、Redis、HTTP、ORM、框架 Controller。

示例：

```txt
domain/
  entities/
    maintenance-task.entity.ts
  value-objects/
    maintenance-status.vo.ts
  repositories/
    maintenance-task.repository.ts
  services/
    maintenance-rule.service.ts
  events/
    maintenance-task-completed.event.ts
```

---

### 5.3 Application 层

Application 层负责编排业务用例。

包含：

* Use Case
* Command
* Query
* DTO
* Transaction Boundary
* Permission Check

Application 层可以调用 Domain 层和 Repository Interface，不直接写 SQL。

示例：

```txt
application/
  use-cases/
    create-maintenance-task.use-case.ts
    complete-maintenance-task.use-case.ts
  commands/
  queries/
  dto/
```

---

### 5.4 Infrastructure 层

Infrastructure 层负责技术实现。

包含：

* ORM Repository 实现
* Redis 实现
* 文件存储
* 邮件服务
* 第三方 API
* 消息队列
* 日志实现

示例：

```txt
infrastructure/
  repositories/
    mysql-maintenance-task.repository.ts
  redis/
  mail/
  storage/
```

---

### 5.5 Interfaces 层

Interfaces 层负责对外输入输出。

包含：

* Controller
* Request DTO
* Response Presenter
* Route Definition
* Validator

示例：

```txt
interfaces/
  controllers/
    maintenance-task.controller.ts
  requests/
    create-maintenance-task.request.ts
  responses/
    maintenance-task.response.ts
```

---

## 6. RESTful API 与接口版本规范

### 6.1 API 必须带版本号

所有接口必须带版本号。

示例：

```txt
/api/v1/devices
/api/v1/inspection-tasks
/api/v1/maintenance-plans
```

禁止无版本接口：

```txt
/api/devices
```

---

### 6.2 RESTful 资源命名

资源名称使用名词复数。

推荐：

```txt
GET    /api/v1/devices
POST   /api/v1/devices
GET    /api/v1/devices/{deviceId}
PATCH  /api/v1/devices/{deviceId}
GET    /api/v1/devices/{deviceId}/running-data
POST   /api/v1/maintenance-tasks
POST   /api/v1/maintenance-tasks/{taskId}/complete
```

禁止：

```txt
/getDeviceList
/createDevice
/doMaintenance
```

---

### 6.3 HTTP 方法规范

```txt
GET     查询资源
POST    创建资源或执行明确业务动作
PATCH   局部修改资源，但不得由 Agent 自动生成直接修改数据逻辑
PUT     全量替换资源，谨慎使用
DELETE  禁止在业务代码中实现真实删除
```

涉及删除需求时，优先设计为业务状态流转，例如：

```txt
POST /api/v1/devices/{deviceId}/archive
POST /api/v1/maintenance-tasks/{taskId}/cancel
```

不得直接物理删除数据。

---

## 7. Request 接参规范

### 7.1 所有接口必须定义 Request DTO

禁止直接使用裸 `req.body`、`req.query`、`req.params` 进入业务逻辑。

必须定义：

* Params DTO
* Query DTO
* Body DTO
* Header DTO，如有需要

示例：

```txt
interfaces/
  requests/
    get-device-detail.params.ts
    list-device.query.ts
    create-device.body.ts
```

---

### 7.2 接参必须显式校验

必须校验：

* 必填字段
* 字段类型
* 字符串长度
* 数字范围
* 枚举范围
* 日期格式
* 数组长度
* 对象结构
* 文件大小
* 文件类型
* 业务 ID 格式

缺少参数必须直接返回参数错误，不得自动补默认值。

---

### 7.3 分页参数规范

分页接口统一使用：

```txt
page
pageSize
```

规则：

```txt
page 必须大于等于 1
pageSize 必须大于等于 1
pageSize 必须小于等于系统配置的最大分页数量
```

`pageSize` 最大值必须来自 `.env` 配置，不得硬编码。

---

### 7.4 时间范围参数规范

时间范围统一使用：

```txt
startTime
endTime
```

必须校验：

* 是否为合法时间格式
* `startTime` 是否早于 `endTime`
* 查询跨度是否超过配置限制
* 时区是否明确

禁止在时间缺失时自动补今天、本月、本年。

---

### 7.5 ID 参数规范

ID 参数必须明确命名。

推荐：

```txt
deviceId
taskId
projectId
userId
areaId
```

禁止模糊命名：

```txt
id
dataId
mainId
objId
```

除非当前资源上下文非常明确，否则不得使用单独的 `id`。

---

## 8. Response 返回规范

### 8.1 统一响应结构

所有接口必须使用统一响应结构。

成功响应：

```json
{
  "success": true,
  "code": "OK",
  "message": "success",
  "data": {},
  "traceId": "request-trace-id"
}
```

失败响应：

```json
{
  "success": false,
  "code": "VALIDATION_ERROR",
  "message": "Invalid request parameters",
  "details": [],
  "traceId": "request-trace-id"
}
```

---

### 8.2 禁止假成功

业务失败不得返回：

```json
{
  "success": true,
  "data": null
}
```

查询不到资源必须明确返回错误或空列表，具体取决于接口语义。

单资源详情不存在：

```txt
404 RESOURCE_NOT_FOUND
```

列表无数据：

```json
{
  "success": true,
  "code": "OK",
  "message": "success",
  "data": {
    "items": [],
    "total": 0
  },
  "traceId": "request-trace-id"
}
```

---

### 8.3 错误码规范

错误码必须稳定、可搜索、可定位。

推荐格式：

```txt
VALIDATION_ERROR
UNAUTHORIZED
FORBIDDEN
RESOURCE_NOT_FOUND
RESOURCE_CONFLICT
DATABASE_ERROR
REDIS_LOCK_FAILED
MAIL_SEND_FAILED
TEMPLATE_RENDER_FAILED
THIRD_PARTY_API_ERROR
CRON_TASK_FAILED
```

禁止返回随意字符串：

```txt
error
fail
unknown
bad
```

---

### 8.4 Response DTO

接口返回必须定义 Response DTO。

禁止直接返回数据库 Entity。

禁止把内部字段暴露给前端，例如：

* password
* passwordHash
* salt
* tokenSecret
* deletedAt
* internalRemark
* systemConfig
* privateKey

---

## 9. 日志记录规范

### 9.1 日志必须分文件

至少拆分以下日志：

```txt
logs/
  app.log
  error.log
  access.log
  database.log
  redis.log
  cron.log
  job.log
  mail.log
  template.log
  third-party.log
  security.log
```

---

### 9.2 日志必须包含 traceId

每个请求必须生成或透传 `traceId`。

日志必须包含：

```txt
traceId
requestId
userId
projectId
module
action
method
path
params
duration
errorCode
errorMessage
stack
```

---

### 9.3 错误日志必须完整

异常日志必须记录：

* 错误发生时间
* 错误模块
* 错误动作
* 请求路径
* 请求方法
* 请求参数
* 当前用户
* 业务 ID
* traceId
* 错误类型
* 错误 message
* 错误 stack
* 外部服务响应，如有
* SQL 语句摘要，如有
* Redis key，如有

不得只记录：

```txt
error happened
failed
undefined
```

---

### 9.4 敏感信息脱敏

日志中不得明文记录：

* 密码
* Token
* Cookie
* Authorization
* 手机号完整值
* 身份证号完整值
* 银行卡号
* 邮件验证码
* 短信验证码
* 私钥
* Secret
* API Key

必须脱敏：

```txt
138****8000
br***@example.com
```

---

### 9.5 定时任务日志规范

每个定时任务必须记录：

* 任务名称
* 任务开始时间
* 任务结束时间
* 执行耗时
* 是否获得 Redis 锁
* 锁 key
* 处理数据范围
* 处理数量
* 成功数量
* 失败数量
* 失败详情
* traceId 或 jobId

失败必须写入 `cron.log` 或 `job.log`。

不得自动重试。

---

### 9.6 邮件与模板日志规范

邮件发送失败必须记录到 `mail.log`。

模板渲染失败必须记录到 `template.log`。

必须记录：

* 模板名称
* 模板版本
* 收件人脱敏信息
* 渲染参数摘要
* 错误 message
* 错误 stack

不得使用备用模板。

不得使用默认模板。

不得忽略模板变量缺失。

---

## 10. 数据库规范

### 10.1 表设计规范

表名使用小写加下划线。

推荐：

```txt
device_profile
inspection_task
inspection_record
maintenance_plan
maintenance_task
```

字段名使用小写加下划线。

必须包含 comment。

示例：

```sql
CREATE TABLE maintenance_task (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  project_id BIGINT UNSIGNED NOT NULL COMMENT '项目ID',
  device_id BIGINT UNSIGNED NOT NULL COMMENT '设备ID',
  status TINYINT NOT NULL COMMENT '状态：1待执行，2执行中，3已完成，4异常',
  created_at DATETIME NOT NULL COMMENT '创建时间',
  updated_at DATETIME NOT NULL COMMENT '更新时间',
  PRIMARY KEY (id)
) COMMENT='保养任务表';
```

---

### 10.2 禁止使用外键

数据库不使用物理外键。

关联关系由业务层控制。

字段可以保留关联 ID，例如：

```txt
project_id
device_id
task_id
user_id
```

---

### 10.3 删除规范

禁止物理删除。

如需删除语义，使用状态字段：

```txt
status
is_archived
cancelled_at
archived_at
```

但 Agent 不得直接生成自动执行的 `update` 语句修改已有数据。

---

### 10.4 索引规范

高频查询必须设计索引。

索引命名：

```txt
idx_project_id
idx_device_id
idx_status
idx_created_at
idx_project_status_created
uk_project_device_code
```

禁止无意义索引名：

```txt
idx_1
index_a
test_idx
```

---

## 11. 前端架构规范

### 11.1 页面按业务模块组织

每个页面模块应包含：

```txt
pages/
  maintenance/
    task-list/
      index.vue
      components/
      api.ts
      types.ts
      constants.ts
```

页面不得直接写大量请求逻辑、转换逻辑和复杂业务判断。

---

### 11.2 API 请求封装

前端必须统一封装 API Client。

禁止页面直接写完整请求地址。

错误示例：

```ts
fetch('http://127.0.0.1:3000/api/v1/devices')
```

正确方式：

```ts
deviceApi.getDeviceList(params)
```

API Base URL 必须来自环境变量。

---

### 11.3 状态管理规范

全局状态只存放跨页面共享的数据。

页面局部状态放在页面组件内部或模块 store 中。

禁止把所有接口数据都塞进全局 store。

---

## 12. CSS 规范

### 12.1 样式作用域清晰

组件样式必须作用域清晰。

推荐：

* CSS Modules
* Scoped CSS
* BEM
* Tailwind 工具类
* 设计系统 Token

禁止全局污染样式。

---

### 12.2 禁止随意写魔法值

颜色、间距、字号、圆角、阴影、层级必须优先使用设计变量。

推荐：

```txt
--color-primary
--color-danger
--font-size-sm
--spacing-md
--radius-lg
--z-index-modal
```

禁止大量散落：

```css
color: #1677ff;
margin: 13px;
z-index: 999999;
```

---

### 12.3 响应式规范

移动端页面必须考虑：

* 安全区域
* 刘海屏
* 底部操作栏
* 键盘弹起
* 小屏适配
* 图片比例
* 横竖屏限制

---

### 12.4 CSS 命名规范

类名必须表达业务含义。

推荐：

```txt
inspection-task-card
maintenance-status-badge
device-running-panel
```

禁止：

```txt
box1
left2
aaa
content-new
```

---

## 13. JavaScript / TypeScript 规范

### 13.1 必须使用 TypeScript

核心业务代码必须使用 TypeScript。

禁止使用 `any` 掩盖类型问题。

如确需使用未知类型，优先使用 `unknown`，并显式收窄。

---

### 13.2 函数必须单一职责

一个函数只做一件事。

禁止一个函数同时处理：

* 接参
* 校验
* 查询数据库
* 业务计算
* 返回格式组装
* 日志记录
* 第三方调用

应拆分为清晰的用例、服务、仓储、转换器。

---

### 13.3 禁止隐式默认值

禁止通过隐式默认值掩盖问题。

包括：

* 空字符串默认值
* 空数组默认值
* 空对象默认值
* 默认状态
* 默认用户
* 默认项目
* 默认时间范围

除非业务文档明确允许，并且配置来自 `.env` 或显式参数。

---

### 13.4 错误处理规范

错误必须显式抛出或返回标准错误对象。

禁止：

```ts
try {
  await service.run();
} catch (error) {
  console.log(error);
}
```

必须记录完整错误并继续向上抛出，或转成统一业务异常。

---

## 14. 安全规范

### 14.1 认证与鉴权

所有需要登录的接口必须校验身份。

所有涉及业务数据的接口必须校验权限。

不得只依赖前端隐藏按钮控制权限。

后端必须校验：

* 用户身份
* 用户角色
* 项目权限
* 数据归属
* 操作权限

---

### 14.2 输入安全

所有外部输入必须校验。

包括：

* Body
* Query
* Params
* Header
* Cookie
* 文件名
* 文件内容
* Webhook Payload
* 第三方接口返回

禁止信任任何客户端输入。

---

### 14.3 SQL 安全

必须使用参数化查询或 ORM 安全查询。

禁止字符串拼接 SQL。

---

### 14.4 XSS 防护

前端不得直接渲染未经处理的 HTML。

如必须渲染富文本，必须使用白名单过滤。

---

### 14.5 文件上传安全

文件上传必须校验：

* 文件大小
* 文件类型
* MIME Type
* 后缀名
* 存储路径
* 文件名安全
* 是否允许公开访问

上传目录必须来自配置。

不得使用用户原始文件名直接保存。

---

### 14.6 密钥安全

密钥不得进入代码仓库。

禁止提交：

```txt
.env
private.key
*.pem
service-account.json
```

密钥只能通过环境变量、密钥管理服务或部署平台注入。

---

## 15. 后台任务与定时任务规范

### 15.1 任务必须独立命名

每个任务必须有明确名称。

示例：

```txt
maintenance-plan-generate
inspection-timeout-check
device-data-sync
report-daily-generate
```

---

### 15.2 任务必须可观测

必须记录：

* jobId
* jobName
* lockKey
* startedAt
* finishedAt
* duration
* input
* result
* error

---

### 15.3 任务失败处理

任务失败时：

1. 记录详细错误日志。
2. 标记任务失败状态，如有任务表。
3. 不自动重试。
4. 不走 fallback。
5. 不吞异常。
6. 不发送伪成功通知。

---

## 16. 邮件、模板、通知规范

### 16.1 模板变量必须严格校验

模板渲染前必须检查所有变量。

缺失变量必须直接失败。

禁止用空字符串补变量。

---

### 16.2 邮件发送失败必须暴露

邮件发送失败必须：

* 记录 `mail.log`
* 返回明确错误
* 不自动重试
* 不切换备用通道
* 不伪造发送成功状态

---

## 17. 第三方接口规范

### 17.1 第三方配置

第三方服务配置必须来自 `.env`。

包括：

* API URL
* Token
* Secret
* Timeout
* App ID
* App Key

---

### 17.2 第三方调用日志

必须记录：

* 服务名称
* 接口名称
* 请求时间
* 响应时间
* 状态码
* traceId
* 错误信息

敏感字段必须脱敏。

---

### 17.3 第三方失败处理

第三方失败必须直接抛出明确错误。

禁止自动重试。

禁止 fallback。

禁止切换备用服务。

---

## 18. 测试规范

### 18.1 核心业务必须有测试

核心业务规则必须提供单元测试。

重点测试：

* 参数校验
* 权限判断
* 状态流转
* 领域规则
* 错误分支
* 日志触发
* Redis 锁逻辑

---

### 18.2 测试不得依赖真实外部服务

测试中不得直接调用真实：

* 生产数据库
* 生产 Redis
* 真实邮件服务
* 真实短信服务
* 真实支付服务
* 真实第三方 API

---

## 19. 代码提交规范

### 19.1 提交前检查

提交代码前必须检查：

* 是否存在硬编码配置
* 是否存在 fallback
* 是否存在自动重试
* 是否存在业务代码直接修改数据库数据
* 是否存在未加 Redis 锁的后台任务
* 是否存在裸 `req.body`
* 是否存在未定义 Response DTO
* 是否存在敏感信息日志
* 是否存在无版本 API
* 是否存在模糊命名
* 是否存在未处理异常
* 是否存在伪成功响应

---

### 19.2 Commit Message 规范

推荐格式：

```txt
feat(maintenance): add maintenance task creation API
fix(inspection): validate inspection photo upload params
refactor(device): split device domain service
docs(database): add SQL change file for maintenance status
```

---

## 20. Agent 工作方式

### 20.1 修改代码前必须理解现有结构

在修改代码前，必须先理解：

* 当前项目技术栈
* 路由结构
* 模块划分
* 配置读取方式
* 数据库访问方式
* 日志系统
* 错误处理方式
* API 响应结构

不得盲目新增平行结构。

---

### 20.2 优先复用项目已有规范

如果项目已有：

* ConfigService
* LoggerService
* ResponseBuilder
* ErrorCode
* Request Validator
* API Client
* Repository Interface
* Domain Service

必须优先复用。

不得重复造一套相同能力。

---

### 20.3 新增代码必须和现有风格一致

新增代码必须保持：

* 命名风格一致
* 目录结构一致
* 错误处理一致
* 日志格式一致
* 返回结构一致
* DTO 风格一致
* API 路由风格一致

---

### 20.4 不确定时必须暴露问题

遇到不确定的业务规则，不得自行添加默认策略。

必须：

* 明确指出缺失的信息
* 暂停相关业务逻辑实现
* 或通过显式错误让问题暴露

不得猜测业务规则。

---

## 21. 最终交付要求

每次生成或修改代码时，必须保证：

1. 没有 fallback。
2. 没有自动重试。
3. 没有硬编码配置。
4. 没有业务代码直接 `delete` 或 `update` 数据库。
5. 数据库变更放在 `database/` 目录的 `.sql` 文件中。
6. 定时任务和后台任务使用 Redis 分布式锁。
7. Request DTO 清晰。
8. Response DTO 清晰。
9. 日志完整、分文件、带 traceId。
10. API 带版本号。
11. RESTful 风格清晰。
12. 项目按功能模块分目录。
13. DDD 分层职责清晰。
14. 前端 API、页面、组件、类型文件分层清晰。
15. CSS 不污染全局。
16. JS / TS 不使用隐式兜底。
17. 安全校验在后端完成。
18. 敏感信息不进入日志和代码仓库。
19. 错误必须暴露，不得掩盖。
20. 代码必须可维护、可审计、可扩展。


## 22. FastAPI / Python 后端框架规范

### 22.1 Python 依赖管理规范

FastAPI 项目必须使用 `uv` 管理 Python 版本、虚拟环境、依赖安装和锁定版本。

禁止使用以下方式作为主要依赖管理方案：

```txt
requirements.txt
pip freeze > requirements.txt
pip install -r requirements.txt
```

项目必须使用：

```txt
pyproject.toml
uv.lock
.python-version
```

推荐初始化方式：

```bash
uv init
uv add fastapi uvicorn pydantic pydantic-settings
uv add --dev pytest ruff mypy
```

运行项目必须使用：

```bash
uv run
```

禁止直接使用系统 Python 或全局 pip 安装项目依赖。

错误示例：

```bash
pip install fastapi
python main.py
```

正确示例：

```bash
uv add fastapi
uv run python main.py
```

---

### 22.2 依赖文件提交规范

必须提交：

```txt
pyproject.toml
uv.lock
.python-version
```

不得提交：

```txt
.venv/
__pycache__/
*.pyc
requirements.txt
```

除非项目需要兼容特殊部署平台，否则不得生成 `requirements.txt`。

如果第三方平台强制要求 `requirements.txt`，也必须以 `pyproject.toml` 和 `uv.lock` 为主源，`requirements.txt` 只能作为导出产物，不得人工维护。

---

### 22.3 FastAPI 项目结构规范

FastAPI 项目必须按业务模块和 DDD 分层组织。

推荐结构：

```txt
src/
  main.py
  app/
    config/
      settings.py
      database.py
      redis.py
      logger.py
    common/
      errors/
      responses/
      requests/
      middleware/
      dependencies/
      security/
      utils/
    modules/
      user/
        domain/
        application/
        infrastructure/
        interfaces/
      device/
        domain/
        application/
        infrastructure/
        interfaces/
      inspection/
        domain/
        application/
        infrastructure/
        interfaces/
      maintenance/
        domain/
        application/
        infrastructure/
        interfaces/
```

不得把所有接口都堆在 `main.py`。

不得出现以下结构：

```txt
main.py
api.py
service.py
db.py
utils.py
```

除非是极小型实验项目，生产项目必须按模块拆分。

---

### 22.4 FastAPI Router 规范

每个业务模块必须有独立 Router。

示例：

```txt
modules/
  maintenance/
    interfaces/
      routers/
        maintenance_task_router.py
        maintenance_plan_router.py
```

Router 必须带 API 版本前缀。

示例：

```python
router = APIRouter(
    prefix="/api/v1/maintenance-tasks",
    tags=["Maintenance Tasks"],
)
```

禁止：

```python
@app.get("/getMaintenanceTask")
def get_maintenance_task():
    pass
```

必须使用 RESTful 风格：

```python
@router.get("/{task_id}")
@router.post("/")
@router.post("/{task_id}/complete")
```

---

### 22.5 FastAPI Controller 规范

Router 层只负责：

* 接收请求
* 参数校验
* 调用 Application Use Case
* 返回 Response DTO

Router 层不得包含：

* 复杂业务逻辑
* SQL 查询
* Redis 操作
* 邮件发送逻辑
* 文件处理逻辑
* 第三方 API 具体调用逻辑
* 复杂 if/else 状态流转

错误示例：

```python
@router.post("/")
def create_task(request: Request):
    data = request.json()
    # 直接写业务逻辑
    # 直接操作数据库
    # 直接拼响应
```

正确方向：

```python
@router.post("/", response_model=ApiResponse[MaintenanceTaskResponse])
async def create_maintenance_task(
    request: CreateMaintenanceTaskRequest,
    use_case: CreateMaintenanceTaskUseCase = Depends(get_create_maintenance_task_use_case),
):
    result = await use_case.execute(request)
    return ApiResponse.success(data=result)
```

---

### 22.6 Pydantic Request 规范

FastAPI 接口必须使用 Pydantic Model 定义请求参数。

禁止直接使用裸字典：

```python
def create_task(data: dict):
    pass
```

必须定义明确的 Request Model：

```python
class CreateMaintenanceTaskRequest(BaseModel):
    project_id: int = Field(..., description="项目ID")
    device_id: int = Field(..., description="设备ID")
    plan_id: int = Field(..., description="保养计划ID")
    scheduled_time: datetime = Field(..., description="计划执行时间")
```

所有字段必须尽量提供：

* 类型
* 必填约束
* 长度约束
* 范围约束
* 枚举约束
* 描述信息

禁止通过默认值掩盖缺参问题。

错误示例：

```python
page_size: int = 20
```

如果 `page_size` 是必传参数，必须写成：

```python
page_size: int = Field(..., ge=1, le=100, description="每页数量")
```

---

### 22.7 Pydantic Response 规范

所有接口必须定义 Response Model。

禁止直接返回 ORM 对象。

错误示例：

```python
return db_task
```

正确示例：

```python
class MaintenanceTaskResponse(BaseModel):
    task_id: int
    project_id: int
    device_id: int
    status: str
    scheduled_time: datetime
```

统一响应结构：

```python
class ApiResponse(BaseModel, Generic[T]):
    success: bool
    code: str
    message: str
    data: T | None
    trace_id: str
```

失败响应也必须统一结构。

---

### 22.8 FastAPI 配置规范

FastAPI 项目必须使用 `pydantic-settings` 管理配置。

配置来源必须是 `.env` 或环境变量。

推荐：

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    app_name: str
    app_env: str
    app_port: int
    database_url: str
    redis_url: str
    log_level: str

    model_config = SettingsConfigDict(env_file=".env")
```

禁止在代码中硬编码：

```python
DATABASE_URL = "mysql+pymysql://root:123456@127.0.0.1:3306/app"
```

---

### 22.9 FastAPI Dependency 规范

FastAPI 依赖注入必须集中管理。

推荐目录：

```txt
common/
  dependencies/
    database.py
    redis.py
    auth.py
    use_cases.py
```

不得在 Router 中临时创建数据库连接、Redis 连接或业务服务实例。

错误示例：

```python
@router.get("/")
def list_tasks():
    db = create_engine(...)
```

正确方向：

```python
async def list_tasks(
    use_case: ListMaintenanceTasksUseCase = Depends(get_list_maintenance_tasks_use_case),
):
    return await use_case.execute()
```

---

### 22.10 数据库 Session 规范

数据库 Session 必须通过依赖注入统一管理。

不得在 Controller 中手动创建和关闭 Session。

不得在 Controller 中直接执行 SQL。

不得在 Controller 中执行 ORM 的 `delete` 或 `update`。

所有数据库写入必须经过 Application Use Case 和 Repository。

如果需要数据库结构或数据变更，必须按照全局数据库规范，在 `database/` 目录中创建 `.sql` 文件，并由用户手动审核执行。

---

### 22.11 异常处理规范

FastAPI 必须定义全局异常处理器。

必须统一处理：

* 参数校验异常
* 认证异常
* 权限异常
* 业务异常
* 数据库异常
* Redis 异常
* 第三方服务异常
* 未捕获异常

推荐目录：

```txt
common/
  errors/
    error_codes.py
    business_exception.py
    exception_handlers.py
```

异常不得被静默吞掉。

错误示例：

```python
try:
    await service.execute()
except Exception:
    return {"success": True, "data": None}
```

必须记录完整错误日志，并返回标准错误响应。

---

### 22.12 Middleware 规范

FastAPI 项目必须提供基础 Middleware。

至少包括：

* traceId middleware
* access log middleware
* error log middleware
* CORS middleware
* security header middleware

每个请求必须生成或透传 `traceId`。

`traceId` 必须进入：

* 请求上下文
* 日志
* Response Header
* Response Body

---

### 22.13 FastAPI BackgroundTasks 规范

禁止把关键业务流程随意丢进 FastAPI `BackgroundTasks`。

以下任务不得直接使用普通 `BackgroundTasks` 草率处理：

* 定时任务
* 长耗时任务
* 邮件发送
* 报表生成
* 数据同步
* 文件批处理
* Webhook 后续处理
* AI 识别任务

如确实需要后台执行，必须设计为正式 Job / Worker，并满足：

* Redis 分布式锁
* 独立日志文件
* 明确任务状态
* 明确失败记录
* 不自动重试
* 不 fallback
* 不吞异常

---

### 22.14 Uvicorn / 部署规范

启动参数必须来自配置或部署脚本，不得硬编码在业务代码中。

推荐通过命令启动：

```bash
uv run uvicorn src.main:app --host 0.0.0.0 --port ${APP_PORT}
```

生产环境不得使用开发模式热重载：

```bash
--reload
```

生产环境必须通过进程管理工具或容器编排管理服务。

---

### 22.15 代码质量工具规范

FastAPI / Python 项目必须配置基础质量工具：

```txt
ruff
mypy
pytest
```

推荐命令：

```bash
uv run ruff check .
uv run ruff format .
uv run mypy .
uv run pytest
```

不得提交明显未格式化、未通过基础检查的代码。

---

## 23. 规范文件维护规则

### 23.1 用户新增规范必须记录到规范文件

当用户在对话中提出新的工程规范、架构约束、编码规则、命名规则、安全要求、数据库要求、部署要求、框架要求时，Agent 必须将这些要求同步整理并追加到规范文件中。

不得只在当前回答中口头遵守。

不得只记在临时上下文中。

必须明确更新到以下文件之一：

```txt
AGENTS.md
CLAUDE.md
CODE_AGENT_MEMORY.md
GEMINI.md
```

具体文件名以当前项目实际存在的规范文件为准。

---

### 23.2 新增规范必须保持文档结构一致

新增规范时必须：

* 放到合适章节
* 使用统一标题层级
* 保持原有语气和格式
* 避免重复规则
* 如有冲突，保留更严格的规则
* 如涉及最高优先级约束，必须加入“硬性规则”或“最高优先级规则”章节

---

### 23.3 用户规则优先级

用户明确提出的规范优先级高于 Agent 的默认编码习惯。

当用户规则与常规最佳实践冲突时，必须优先遵守用户规则。

例如：

* 用户要求禁止 fallback，则不得添加 fallback。
* 用户要求禁止自动 retry，则不得添加 retry。
* 用户要求使用 `uv`，则不得使用 `requirements.txt` 作为主依赖管理方式。
* 用户要求数据库修改生成 `.sql` 文件，则不得直接执行迁移或自动修改数据。

---

### 23.4 规范变更记录

每次新增或修改规范，建议在文档底部追加变更记录。

格式：

```txt
## Change Log

### 2026-07-07
- Added FastAPI framework rules.
- Added uv dependency management requirement.
- Prohibited requirements.txt as primary dependency management.
- Added rule that all new user-proposed standards must be recorded in this specification file.
```

---

### 23.5 Agent 修改规范文件时的行为

当用户提出“补充规范”“加入规则”“以后都要这样”“记到文档里”等要求时，Agent 必须执行以下动作：

1. 判断该要求属于哪一类规范。
2. 找到规范文件中最合适的位置。
3. 追加或修改对应章节。
4. 保持文档结构一致。
5. 不删除已有硬性规则。
6. 不弱化已有约束。
7. 如规则涉及工具链、框架、数据库、安全或部署，必须补充具体示例。
8. 最终明确告诉用户新增了哪些规范。

---

### 23.6 不允许遗漏用户明确要求

如果用户明确提出某条规则，Agent 不得省略、弱化或改写成相反含义。

例如用户要求：

```txt
不使用 requirements.txt 管理扩展，使用 uv 管理。
```

规范文件中必须明确写入：

```txt
禁止使用 requirements.txt 作为主要依赖管理方案，FastAPI / Python 项目必须使用 uv 管理依赖。
```

不得只写：

```txt
推荐使用 uv。
```

因为“推荐”会弱化用户的强制要求。

---

### 23.7 规范冲突处理

如果新增规则与旧规则冲突，必须按以下顺序处理：

1. 用户最新明确要求优先。
2. 更严格的安全规则优先。
3. 更容易暴露错误的规则优先。
4. 更符合生产可审计性的规则优先。
5. 不允许用 fallback、默认值、自动重试来解决冲突。

如果冲突无法自动解决，必须明确指出冲突点，并要求人工确认后再修改规范文件。
