# 辰光 Agent 平台 — 产品需求文档（PRD）V2

> 文档类型：产品需求文档（PRD）
> 版本：V2.0
> 日期：2026-12-09
> 状态：已评审（2026-12-09，采用方案 A）
> 基线文档：`docs/PROJECT_SPEC.md`（V1 项目说明书）
> 本期主题：**RBAC 模块（认证 + 授权）**

---

## 一、修订记录

| 版本 | 日期 | 修订内容 | 状态 |
|------|------|----------|------|
| V1.0 | 2026-03 | 项目说明书初版，覆盖架构、目录、分层规范 | 已归档 |
| V2.0 | 2026-12-09 | 新增完整 RBAC 需求：认证流程细化、菜单过滤、按钮级控制、路由级控制、权限码规范、验收标准 | 待评审 |

### 1.1 相对基线文档的差异说明

基线文档 `PROJECT_SPEC.md` 描述的是「MySQL + Redis + MinIO」的部署形态。工程实际落地时做了本地免 Docker 的调整，V2 以**实际运行环境**为准：

| 项 | 基线文档 | 实际现状 | 影响 |
|----|----------|----------|------|
| 数据库 | MySQL（asyncmy） | 本地 SQLite（aiosqlite），MySQL 为可选部署形态 | 无（ORM 层一致） |
| 缓存 | Redis | 本地 fakeredis（内存实现，接口一致） | 验证码存内存，重启失效 |
| 对象存储 | MinIO | MinIO（可选，未启动时文件上传不可用） | 不影响 RBAC |
| Python | 3.13 | 3.12+ | 无 |

---

## 二、产品概述

### 2.1 产品定位

辰光 Agent 平台是面向企业的 **AI Agent 全生命周期管理平台**，覆盖 Agent 编排、模型管理、Prompt 工程、知识库（RAG）、工具编排、对话日志与运营分析。

### 2.2 V2 目标

V1 已完成平台骨架与 RBAC 的**数据模型**，但授权链路尚未落地。V2 聚焦一件事：

> **建立可信、可配置、可维护的访问控制体系**——用户登录后，系统只向其展示「有权访问的菜单」，页面内只展示「有权执行的操作」。

### 2.3 成功指标

| 指标 | 目标 |
|------|------|
| 菜单可见性准确率 | 100%（无权限的菜单不出现） |
| 按钮可见性准确率 | 100%（无权限的操作按钮不出现） |
| 直接访问无权限 URL | 100% 落到 403 页，不渲染业务页面 |
| 新增一个受控页面所需改动 | 菜单配置 + 路由包裹 ≤ 2 个文件（页面内按钮接入另计） |
| 权限判定执行耗时 | 单次判定 < 1ms（内存集合匹配） |

### 2.4 本期非目标（Out of Scope）

| 非目标 | 说明 |
|--------|------|
| **后端接口级权限校验** | 本期只做前端显示控制；后端所有业务接口仍只校验「已登录」，不校验「是否有该权限」。**接口级校验列入下一期 P0**。 |
| 数据行级权限 | 例如「只能看自己创建的数据」，本期不做 |
| 数据字段级权限 | 例如隐藏敏感字段，本期不做 |
| 登录审计、单点登录、多因素认证 | 本期不做 |
| 权限变更实时推送 | 本期不建立长连接，权限在下次登录/刷新时生效 |
| 菜单由后端动态下发 | 本期菜单在前端配置文件中维护 |

> **风险提示（重要）**：前端控制只能「避免误操作」，不能「阻止恶意操作」。任何持有有效 token 的用户都可以直接调用后端接口越权。这是本期明确接受的取舍，必须在验收与安全评审中记录在案。

### 2.5 前置条件与待确认事项

#### 2.5.1 权限数据完整性（**已定：方案 A**）

现有种子数据 `init_data.py` 只定义了 12 个权限码，分配情况与本 PRD 的目标存在明显差距：

| 现状 | 影响 |
|------|------|
| admin 角色未覆盖 `conversation`、`analytics`、`provider`、`apikey`、`audit`、`alert`、`settings` 等模块 | admin 登录后只能看到 6 个主菜单 + 3 个系统子菜单 |
| admin 角色缺少 `role:create/update/delete`、`permission:create/update/delete`、`user:assign` | 无法通过界面维护角色与权限 |
| operator 角色只有 `user:list`、`role:list`、`permission:list` | operator 反而能看到系统管理，与「运营人员」定位相反 |
| 没有 operator 演示账号 | 无法直接验证非管理员场景 |

纯前端方案**无法创建权限数据**，必须在以下两个方案中选择一个：

| 方案 | 做法 | 代价 |
|------|------|------|
| **A（推荐）补充种子数据** | 修改 `init_data.py`：补全 4.4 全部权限码、给 admin 角色分配 `*`、给 operator 分配业务权限，并新增一个 operator 演示账号 | 属于后端**数据**改动（不改任何接口与校验逻辑），与「只做前端」的字面要求有出入 |
| **B（严格零后端改动）** | 不改任何后端文件 | admin 只能看到 6 个主菜单；大量按钮因缺权限码被隐藏；AC-08/09/15/24 需按现状改写 |

> **决策（2026-12-09）**：采用 **方案 A**。下文第四节、第七节改造清单与第八节验收标准均按方案 A 编写。

#### 2.5.2 已有数据库的补数问题

`init_data.py` 的 `seed_auth()` 在「已存在任意用户」时直接返回，不会补写权限。因此即便采用方案 A，对已有数据库也需要一次性补数（删除 `chenguang.db` 后重新初始化，或提供幂等补数脚本）。

---

## 三、用户与角色

### 3.1 用户画像

| 画像 | 描述 | 核心诉求 |
|------|------|----------|
| 平台管理员 | 负责平台配置与人员管理 | 能完整管理用户、角色、权限；能看到全部模块 |
| 运营人员 | 日常使用 Agent、查看数据 | 只看到业务模块，不接触系统配置 |
| 审计/观察者 | 查看数据与日志 | 只读，不能执行增删改 |

### 3.2 角色定义（初始数据）

| 角色编码 | 角色名称 | 权限范围 |
|----------|----------|----------|
| `admin` | 管理员 | 全部权限 |
| `operator` | 运营人员 | 业务模块的查看与操作权限，不含系统管理 |

> 角色由「角色管理」页面动态维护，上表为初始化种子数据，不是硬编码约束。前端**不得**按角色编码硬编码逻辑，一切以权限码为准。

### 3.3 权限模型

```
用户 User ──M:N──> 角色 Role ──M:N──> 权限 Permission
              (user_roles)        (role_permissions)
```

**权限集合计算规则**：

1. 用户的有效权限 = 其所有角色的权限**并集**；
2. 去重后得到一个权限码集合 `Set<string>`；
3. 用户无任何角色 → 权限集合为空；
4. 账号被禁用（`is_active=false`）→ 登录即失败，不涉及权限计算。

---

## 四、权限码规范

### 4.1 编码格式

```
模块:动作
```

- **模块**：小写英文，与业务模块对应（`user`、`role`、`agent`、`model`……）
- **动作**：小写英文，使用固定动作词表
- 分隔符统一为半角冒号 `:`
- 全局唯一

### 4.2 动作词表

| 动作 | 含义 | 典型场景 |
|------|------|----------|
| `list` | 列表/查询 | 进入列表页、菜单可见 |
| `read` | 详情查看 | 查看详情页 |
| `create` | 新建 | 「新建」按钮 |
| `update` | 编辑/修改 | 「编辑」「启用/禁用」「重试」 |
| `delete` | 删除 | 「删除」按钮 |
| `publish` | 发布/回滚 | Agent/Prompt 的发布与回滚 |
| `test` | 测试/试运行 | 「测试」「检索测试」 |
| `upload` | 上传 | 知识库文档上传 |
| `export` | 导出 | 对话导出 |
| `assign` | 分配关系 | 分配角色、分配权限 |
| `monitor` | 监控查看 | Agent 监控页 |
| `view` | 聚合查看 | 数据统计 |

### 4.3 通配符

| 写法 | 含义 |
|------|------|
| `agent:*` | 拥有 `agent` 模块下**所有**动作 |
| `*` | 拥有系统**全部**权限 |

**匹配算法**（按顺序判定，命中即通过）：

1. 权限集合包含 `*` → 通过；
2. 权限集合包含精确码 `模块:动作` → 通过；
3. 权限集合包含 `模块:*` → 通过；
4. 否则不通过。

> 通配符只允许出现在「动作」位，不支持 `*:list` 这种模块位通配。

**边界约定**：

| 输入 | 结果 |
|------|------|
| 权限集合为空 | `has(任意码)` 一律返回 `false` |
| `hasAll([])` | 返回 `true`（空条件视为满足） |
| `hasAny([])` | 返回 `false` |
| 权限码含 `*:action` | 视为无效码，不参与匹配（不报错，静默忽略） |
| 权限码未在 4.4 总表中定义 | 按普通字符串精确匹配处理 |

### 4.4 权限码总表

| 模块 | 权限码 | 名称 |
|------|--------|------|
| 用户 | `user:list` | 查看用户列表 |
| | `user:read` | 查看用户详情 |
| | `user:create` | 创建用户 |
| | `user:update` | 修改用户 |
| | `user:delete` | 删除用户 |
| | `user:assign` | 分配用户角色 |
| 角色 | `role:list` | 查看角色列表 |
| | `role:read` | 查看角色详情 |
| | `role:create` | 创建角色 |
| | `role:update` | 修改角色 |
| | `role:delete` | 删除角色 |
| | `role:assign` | 分配角色权限 |
| 权限 | `permission:list` | 查看权限列表 |
| | `permission:create` | 创建权限 |
| | `permission:update` | 修改权限 |
| | `permission:delete` | 删除权限 |
| Agent | `agent:list` | 查看 Agent 列表 |
| | `agent:read` | 查看 Agent 详情 |
| | `agent:create` | 创建 Agent |
| | `agent:update` | 编辑 Agent |
| | `agent:delete` | 删除 Agent |
| | `agent:publish` | 发布/回滚版本 |
| | `agent:test` | 测试 Agent |
| | `agent:monitor` | 查看监控 |
| 模型 | `model:list` | 查看模型列表 |
| | `model:create` | 创建模型 |
| | `model:update` | 编辑模型 |
| | `model:delete` | 删除模型 |
| | `model:test` | 测试模型连接 |
| 供应商 | `provider:list` | 查看供应商 |
| | `provider:create` | 创建供应商 |
| | `provider:update` | 编辑供应商 |
| | `provider:delete` | 删除供应商 |
| | `provider:test` | 测试供应商连接 |
| Prompt | `prompt:list` | 查看 Prompt 列表 |
| | `prompt:read` | 查看 Prompt 详情 |
| | `prompt:create` | 创建 Prompt |
| | `prompt:update` | 编辑 Prompt |
| | `prompt:delete` | 删除 Prompt |
| | `prompt:publish` | 发布/回滚版本 |
| | `prompt:test` | 测试 Prompt |
| 知识库 | `knowledge:list` | 查看知识库列表 |
| | `knowledge:read` | 查看知识库详情 |
| | `knowledge:create` | 创建知识库 |
| | `knowledge:update` | 修改知识库/重试文档 |
| | `knowledge:delete` | 删除知识库/文档 |
| | `knowledge:upload` | 上传文档 |
| | `knowledge:test` | 检索测试 |
| 工具 | `tool:list` | 查看工具列表 |
| | `tool:read` | 查看工具详情 |
| | `tool:create` | 创建工具 |
| | `tool:update` | 编辑/启用禁用 |
| | `tool:delete` | 删除工具 |
| | `tool:test` | 测试工具 |
| 对话 | `conversation:list` | 查看对话列表 |
| | `conversation:read` | 查看对话详情 |
| | `conversation:export` | 导出对话 |
| | `conversation:delete` | 删除对话 |
| 数据统计 | `analytics:view` | 查看数据统计 |
| API 密钥 | `apikey:list` | 查看 API 密钥 |
| | `apikey:create` | 创建 API 密钥 |
| | `apikey:delete` | 删除 API 密钥 |
| 审计 | `audit:list` | 查看审计日志 |
| | `audit:export` | 导出审计日志 |
| 告警 | `alert:list` | 查看告警规则 |
| | `alert:create` | 创建告警规则 |
| | `alert:update` | 修改告警规则 |
| | `alert:delete` | 删除告警规则 |
| 系统配置 | `settings:read` | 查看系统配置 |
| | `settings:update` | 修改系统配置 |

> 现有种子数据中的 `agent:*`、`model:*` 等通配权限继续有效，由 4.3 的匹配算法解释。

---

## 五、RBAC 模块详细需求

### 5.1 认证（登录）

#### 5.1.1 登录流程

```
① 页面加载 / 点击刷新验证码
      → GET /api/v1/captcha
      → 返回 { key, image(base64) }

② 用户输入：用户名、密码、验证码
      → POST /api/v1/auth/login
        { username, password, captcha_key, captcha_code }

③ 服务端校验顺序：
      a. 验证码（Redis 中 captcha:{key}，5 分钟有效，校验后立即删除）
      b. 用户是否存在
      c. 账号是否启用
      d. 密码是否正确（bcrypt）
      e. 更新 last_login
      f. 签发 JWT（HS256，含 sub=userId，有效期 30 分钟）

④ 前端保存 access_token，跳转至默认首页
```

#### 5.1.2 功能需求

| 编号 | 需求 | 说明 | 优先级 |
|------|------|------|--------|
| AUTH-01 | 账号密码登录 | 用户名 + 密码 | P0（已实现） |
| AUTH-02 | 图形验证码 | 4 位字符，含图片，5 分钟过期，一次性使用 | P0（已实现） |
| AUTH-03 | 验证码刷新 | 点击图片或刷新按钮重新获取 | P0（已实现） |
| AUTH-04 | 登录失败自动刷新验证码 | 任一失败场景均刷新验证码，防止重复提交 | P0（已实现） |
| AUTH-05 | 错误提示 | 验证码错误/用户不存在/密码错误/账号禁用，分别提示 | P0（已实现） |
| AUTH-06 | 登录成功后权限加载 | 登录成功后拉取当前用户角色与权限 | **P0（本期新增）** |
| AUTH-07 | 已登录访问 /login | 自动跳转首页 | P0（已实现） |
| AUTH-08 | 登出 | 清除 token、用户信息、权限缓存，回到登录页 | P0（部分实现，需补权限缓存清理） |
| AUTH-09 | 业务码 401 统一处理 | 后端以 HTTP 200 + `code=401` 表示登录失效，前端需识别并强制跳转登录 | **P0（本期新增）** |
| AUTH-10 | 登录后跳转目标 | 优先级：① 被拦截前的原地址（`state.from`）→ ② 工作台 `/` | **P1（本期新增）** |

#### 5.1.3 登录异常提示文案

| 场景 | 后端 code | 提示文案 |
|------|-----------|----------|
| 验证码不存在/过期 | 10001 | 验证码不存在或已过期 |
| 验证码错误 | 10002 | 验证码错误 |
| 用户不存在 | 10002 | 用户不存在 |
| 密码错误 | 10003 | 密码错误 |
| 账号禁用 | 10004 | 用户已被禁用 |
| token 过期/非法 | 401 | 登录已过期，请重新登录 |

#### 5.1.4 本期需要修复的问题

**问题**：后端 token 失效时返回的是 HTTP 200 + `{"code":401}`，而前端 `apiClient` 只在 HTTP 状态码为 401 时才清除 token 并跳转登录。结果：token 过期后页面不会自动回到登录页，只会抛出错误。

**修复要求**：`apiClient.handleResponse` 增加对业务码 `401` 的处理——清除 token 与权限缓存，跳转 `/login`。

---

### 5.2 授权（权限获取）

#### 5.2.1 权限来源

本期后端零改动，复用现有接口获取权限：

```
① GET /api/v1/users/me
      → { id, username, email, is_active }

② GET /api/v1/users/{id}
      → { id, username, email, is_active,
          roles: [ { id, code, name, description,
                     permissions: [ { id, code, name, description } ] } ] }

③ 前端扁平化：
      permissions = unique(roles.flatMap(r => r.permissions.map(p => p.code)))
```

**约束**：

- 两次请求串行；每次登录、每次页面刷新各执行一次。
- 401 或主动登出 → 清空权限集合与本地缓存。
- 网络失败 → **保留上次成功缓存**；若无缓存则按空集合处理；顶部提示「权限信息加载失败」并提供「重新加载」，不清除登录态。
- 不把权限写进 JWT（本期不改后端）。

#### 5.2.2 权限缓存

| 项 | 方案 |
|----|------|
| 存储位置 | `localStorage` |
| 键名 | `auth_user`、`auth_permissions:{userId}`（按账号隔离，避免同一浏览器切换账号时串用上一个账号的权限） |
| 写入时机 | 登录成功；页面刷新后重新拉取成功 |
| 清除时机 | 登出；401 登录失效 |
| 首屏策略 | 先从 localStorage **同步**读取，避免菜单闪烁；随后后台刷新与服务端对齐 |
| 无缓存时 | 渲染骨架屏；`loading` 期间**不做 403 判定**，避免把「还没加载完」误判成「没权限」 |
| 拉取失败时 | 保留旧缓存，顶部提示并提供「重新加载」 |
| 已知抖动 | 管理员收回权限后，用户刷新页面会先按旧缓存渲染、再切换为真实结果，允许一次可见变化 |

#### 5.2.3 权限集合数据接口（前端）

```ts
interface PermissionState {
  user: { id: number; username: string; email: string } | null
  permissions: string[]
  loading: boolean
  has: (code: string) => boolean
  hasAny: (codes: string[]) => boolean
  hasAll: (codes: string[]) => boolean
  refresh: () => Promise<void>
}
```

---

### 5.3 左侧菜单过滤

#### 5.3.1 需求

| 编号 | 需求 | 优先级 |
|------|------|--------|
| MENU-01 | 菜单项按权限过滤，无权限的菜单不渲染 | P0 |
| MENU-02 | 无权限子项全部不可见时，父级分组（系统管理）整体隐藏 | P0 |
| MENU-03 | 工作台、个人中心、个人设置不设权限，登录即可见 | P0 |
| MENU-04 | 菜单配置集中维护，新增菜单只需改配置文件 | P0 |
| MENU-05 | 面包屑与菜单使用同一份配置；详情页（如 `/agents/:id`）不在菜单中，按「最近的一级菜单项」作为父级 | P1 |

#### 5.3.2 菜单与权限映射表

| 菜单 | 路由 | 所需权限 |
|------|------|----------|
| 工作台 | `/` | 无 |
| Agent 管理 | `/agents` | `agent:list` |
| 模型管理 | `/models` | `model:list` |
| Prompt 管理 | `/prompts` | `prompt:list` |
| 知识库 | `/knowledge` | `knowledge:list` |
| 工具管理 | `/tools` | `tool:list` |
| 对话日志 | `/conversations` | `conversation:list` |
| 数据统计 | `/analytics` | `analytics:view` |
| **系统管理**（分组） | `/system` | 以下任一项可见即显示分组 |
| └ 用户管理 | `/system/users` | `user:list` |
| └ 角色管理 | `/system/roles` | `role:list` |
| └ 权限管理 | `/system/permissions` | `permission:list` |
| └ API 密钥 | `/system/api-keys` | `apikey:list` |
| └ 审计日志 | `/system/audit` | `audit:list` |
| └ 告警规则 | `/system/alerts` | `alert:list` |
| └ 系统配置 | `/system/settings` | `settings:read` |

#### 5.3.3 配置结构（前端）

```ts
interface MenuItem {
  path: string
  label: string
  icon?: LucideIcon
  permission?: string      // 不填 = 登录即可见
  children?: MenuItem[]
}

export const MENU_CONFIG: MenuItem[] = [
  { path: '/', label: '工作台', icon: LayoutDashboard },
  { path: '/agents', label: 'Agent管理', icon: Bot, permission: 'agent:list' },
  // ...
  {
    path: '/system',
    label: '系统管理',
    children: [
      { path: '/system/users', label: '用户管理', permission: 'user:list' },
      // ...
    ],
  },
]
```

> 示例中的权限码为可读性直接写出；实现时应从 `config/permissions.ts` 常量引用，避免字面量散落。

**渲染规则**：

1. 过滤掉 `permission` 不满足的项；
2. 分组项若 `children` 过滤后为空，则不渲染该分组；
3. 菜单过滤结果同时供面包屑使用。

---

### 5.4 按钮级控制

#### 5.4.1 需求

| 编号 | 需求 | 优先级 |
|------|------|--------|
| BTN-01 | 提供声明式组件 `<Can code="...">`，无权限时不渲染子节点 | P0 |
| BTN-02 | 提供命令式 Hook `usePermission()`，供条件判断/禁用态使用 | P0 |
| BTN-03 | 支持通配符匹配（`agent:*`、`*`） | P0 |
| BTN-04 | 无权限时「隐藏」为默认策略，不置灰（避免暴露操作存在） | P0 |
| BTN-05 | 所有「新建/编辑/删除/发布/测试/分配/上传/导出」类按钮必须包裹 | P0 |

#### 5.4.2 组件 API

```tsx
// 声明式：无权限则不渲染
<Can code="user:create">
  <Button onClick={openCreate}>新建用户</Button>
</Can>

// 多权限任一满足
<Can anyOf={['agent:publish', 'agent:update']}>
  <Button>发布</Button>
</Can>

// 命令式
const { has, hasAny } = usePermission()
{has('conversation:export') && <Button>导出</Button>}
```

#### 5.4.3 按钮权限矩阵（按模块）

| 页面 | 按钮/操作 | 所需权限 |
|------|-----------|----------|
| 用户管理 | 新建用户 | `user:create` |
| | 分配角色 | `user:assign` |
| | 删除 | `user:delete` |
| 角色管理 | 新建角色 | `role:create` |
| | 编辑 | `role:update` |
| | 删除 | `role:delete` |
| | 分配权限 | `role:assign` |
| 权限管理 | 新建权限 | `permission:create` |
| | 编辑 | `permission:update` |
| | 删除 | `permission:delete` |
| Agent 列表 | 新建 Agent | `agent:create` |
| Agent 详情 | 编辑 | `agent:update` |
| | 启动 / 停止 | `agent:update` |
| | 删除 | `agent:delete` |
| | 测试 | `agent:test` |
| Agent 版本页 | 发布 / 回滚 | `agent:publish` |
| 模型列表 | 新建模型 | `model:create` |
| | 编辑 / 删除 | `model:update` / `model:delete` |
| | 测试连接 | `model:test` |
| 供应商页 | 新增供应商 | `provider:create` |
| | 编辑 | `provider:update` |
| | 连接测试 | `provider:test` |
| | 删除 | `provider:delete` |
| Prompt 列表 | 新建 / 编辑 / 删除 | `prompt:create` / `prompt:update` / `prompt:delete` |
| Prompt 版本页 | 发布 / 回滚 | `prompt:publish` |
| | 测试 | `prompt:test` |
| 知识库列表 | 新建 | `knowledge:create` |
| 知识库详情 | 上传文档 | `knowledge:upload` |
| | 保存配置 | `knowledge:update` |
| | 重试文档 | `knowledge:update` |
| | 删除知识库 / 文档 | `knowledge:delete` |
| | 检索测试 | `knowledge:test` |
| 工具管理 | 新建 / 编辑 / 删除 | `tool:create` / `tool:update` / `tool:delete` |
| | 启用/禁用 | `tool:update` |
| | 测试 | `tool:test` |
| 对话日志 | 查看详情 | 读操作，不单独设权限（随 `conversation:list` 进入） |
| | 导出 / 删除 | 现有页面暂无此按钮；`conversation:export`、`conversation:delete` 作为**预留权限码**，实现按钮时再接入 |
| 数据统计 | 无写操作 | 进入即需 `analytics:view` |
| API 密钥 | 创建 | `apikey:create` |
| | 删除 | `apikey:delete` |
| 审计日志 | 导出 | `audit:export` |
| 告警规则 | 创建 | `alert:create` |
| | 编辑 | `alert:update` |
| | 删除 | `alert:delete` |
| 系统配置 | 保存设置 | `settings:update` |

> 实施约定：每个页面按上表包裹按钮；表中未列出的次要操作，按「读操作无需权限、写操作需对应动作权限」的原则补充。标为「预留」的权限码本期不接入按钮，仅在权限管理中可分配。

---

### 5.5 路由级控制与 403

#### 5.5.1 需求

| 编号 | 需求 | 优先级 |
|------|------|--------|
| ROUTE-01 | 直接输入无权限 URL 时展示 403 页，不渲染业务页面 | P0 |
| ROUTE-02 | 403 页提供「返回工作台」「退出登录」 | P0 |
| ROUTE-03 | 未登录访问任何受保护路由 → 跳转 `/login`（沿用 AuthGuard） | P0（已实现） |
| ROUTE-04 | 菜单过滤与路由守卫使用同一套权限判定 | P0 |

#### 5.5.2 路由权限映射

| 路由 | 所需权限 |
|------|----------|
| `/` | 无 |
| `/profile`、`/settings` | 无 |
| `/agents` | `agent:list` |
| `/agents/create` | `agent:create` |
| `/agents/:id` | `agent:read` |
| `/agents/:id/edit` | `agent:update` |
| `/agents/:id/test` | `agent:test` |
| `/agents/:id/versions` | `agent:list` |
| `/agents/:id/monitor` | `agent:monitor` |
| `/models` | `model:list` |
| `/models/create` | `model:create` |
| `/models/:id/edit` | `model:update` |
| `/models/:id/test` | `model:test` |
| `/models/providers` | `provider:list` |
| `/prompts` | `prompt:list` |
| `/prompts/create`、`/prompts/:id/edit` | `prompt:create` / `prompt:update` |
| `/prompts/:id/versions` | `prompt:list` |
| `/knowledge` | `knowledge:list` |
| `/knowledge/create` | `knowledge:create` |
| `/knowledge/:id` | `knowledge:read` |
| `/knowledge/:id/documents` | `knowledge:read` |
| `/knowledge/:id/segments` | `knowledge:read` |
| `/knowledge/:id/test` | `knowledge:test` |
| `/tools` | `tool:list` |
| `/tools/create` | `tool:create` |
| `/tools/:id` | `tool:read` |
| `/conversations` | `conversation:list` |
| `/conversations/:id` | `conversation:read` |
| `/analytics`、`/analytics/costs`、`/analytics/evaluation` | `analytics:view` |
| `/system/users` | `user:list` |
| `/system/roles` | `role:list` |
| `/system/permissions` | `permission:list` |
| `/system/api-keys` | `apikey:list` |
| `/system/audit` | `audit:list` |
| `/system/alerts` | `alert:list` |
| `/system/settings` | `settings:read` |

#### 5.5.3 403 页面

- 路由：`/403`（也要包在 `AuthGuard` 内）
- 内容：图标 + 「无权访问」+ 当前缺少的权限说明（可选展示权限码）+「返回工作台」+「退出登录」
- 兜底：`*` 路由仍保留「页面开发中」，但需先过权限判定

---

### 5.6 边界与异常处理

| 场景 | 期望行为 |
|------|----------|
| 用户无任何角色 | 仅可见工作台/个人中心；其他菜单不可见；直接访问 → 403 |
| 权限拉取失败（网络） | 保留上次成功缓存；无缓存时按空权限处理；顶部提示并提供「重新加载」，不清登录态 |
| 权限为空数组 | 同「无任何角色」 |
| 登录后跳转 | ① 优先回到被拦截前的原地址（`state.from`）；② 否则进入工作台 `/`。工作台不设权限，所有登录用户可访问 |
| 角色权限被管理员收回 | 用户当前会话仍可用（前端缓存），刷新页面后生效 |
| 角色权限被新增 | 同上，刷新页面后生效 |
| token 过期 | 清除登录态与权限缓存 → 跳转 `/login` |
| 多角色 | 权限取并集 |
| 通配符 `*` | 全权限，所有菜单与按钮可见 |
| Mock 模式 | Mock 用户默认拥有全部权限，保证演示可用 |

---

### 5.7 用户 / 角色 / 权限管理（沿用 + 增补）

这三块页面已实现，V2 需补齐权限控制：

| 页面 | 增补内容 |
|------|----------|
| 用户管理 | 新建/删除/分配角色按钮包裹权限；列表不因权限变化改变数据范围 |
| 角色管理 | 新建/编辑/删除/分配权限按钮包裹权限 |
| 权限管理 | 新建/编辑/删除按钮包裹权限 |

**增强项（P1）**：

- 权限管理页支持按模块分组展示（便于配置 `role:assign` 时的勾选）。
- 角色分配权限弹窗按模块分组，支持全选模块。

---

### 5.8 非功能需求

| 类别 | 要求 |
|------|------|
| 性能 | 权限判定为内存 Set 匹配，单次 < 1ms；登录后权限加载不阻塞首屏（先用缓存） |
| 体验 | 菜单不应出现「先显示后消失」的闪烁；首屏读取本地缓存 |
| 安全 | 本期为 UI 级控制，**不作为安全边界**；需在文档与验收中标注 |
| 可维护 | 权限码集中定义（常量文件），禁止页面内散落字符串字面量 |
| 兼容 | Mock 模式与真实后端模式下行为一致 |
| 可访问性 | 403 页有明确文案与可执行出口 |

---

## 六、接口需求

### 6.1 本期使用的现有接口（后端零改动）

| 接口 | 方法 | 用途 | 鉴权 |
|------|------|------|------|
| `/api/v1/captcha` | GET | 获取验证码 | 否 |
| `/api/v1/auth/login` | POST | 登录 | 否 |
| `/api/v1/users/me` | GET | 当前用户基本信息 | 是 |
| `/api/v1/users/{id}` | GET | 用户详情（含角色与嵌套权限） | 否（现有实现） |
| `/api/v1/roles/` | GET | 角色列表 | 否 |
| `/api/v1/permissions/` | GET | 权限列表 | 否 |

**响应示例（`GET /api/v1/users/{id}`）**：

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "username": "admin",
    "email": "admin@example.com",
    "is_active": true,
    "roles": [
      {
        "id": 1,
        "code": "admin",
        "name": "管理员",
        "description": "系统管理员,拥有全部权限",
        "permissions": [
          { "id": 1, "code": "user:list", "name": "查看用户", "description": "..." },
          { "id": 8, "code": "agent:*", "name": "Agent管理", "description": "..." }
        ]
      }
    ]
  }
}
```

### 6.2 下一期需要的接口（本期不做）

| 接口 | 说明 |
|------|------|
| `GET /api/v1/auth/permissions` | 一次返回当前用户权限码集合（替代两次请求） |
| 各业务接口增加权限依赖 | 如 `Depends(require_permission("user:create"))` |
| `GET /api/v1/auth/menus` | 后端下发菜单树（如果未来需要动态菜单） |

---

## 七、前端技术方案

### 7.1 新增文件

```
app/src/
├── auth/
│   ├── PermissionContext.tsx    # Provider + 权限集合 + 判定函数
│   ├── usePermission.ts         # Hook（从 Context 取）
│   ├── Can.tsx                  # 声明式按钮控制组件
│   └── PermissionRoute.tsx      # 路由级守卫
├── config/
│   ├── menu.ts                  # 菜单配置（含权限码）
│   └── permissions.ts           # 权限码常量（避免字面量散落）
├── services/
│   └── permission.ts            # 拉取当前用户角色与权限
└── pages/
    └── Forbidden.tsx            # 403 页面
```

### 7.2 关键实现要点

1. **Provider 包裹位置**：`App` 最外层（在 `BrowserRouter` 内），确保 `AuthGuard`、`DashboardLayout`、所有页面都能取到权限。
2. **首屏不闪烁**：Context 初始化时**同步**读取 `localStorage.auth_permissions`，`useEffect` 中再异步刷新。
3. **登录闭环**：`authService.login` 成功后 → `permissionService.load()` → 写入 Context 与 localStorage → 导航。
4. **登出闭环**：清理 `access_token`、`auth_user`、`auth_permissions`。
5. **权限判定单一实现**：`has()` 内部实现 4.3 的匹配算法；菜单、按钮、路由全部走它，禁止各自实现。
6. **Mock 兼容**：`USE_MOCK` 时返回全权限集合，Mock 登录流程不变。

### 7.3 权限判定伪代码

```ts
function match(permissions: Set<string>, code: string): boolean {
  if (permissions.has('*')) return true
  if (permissions.has(code)) return true
  const [module] = code.split(':')
  if (permissions.has(`${module}:*`)) return true
  return false
}
```

> 边界：空集合下 `match()` 恒为 `false`；`hasAll([])` 由调用方约定返回 `true`，`hasAny([])` 返回 `false`；不合法权限码（如 `*:list`）静默不匹配。

### 7.4 改造清单

| 文件 | 改动 |
|------|------|
| `app/src/App.tsx` | 包裹 `PermissionProvider`；为各路由加 `PermissionRoute`；新增 `/403` |
| `app/src/layouts/DashboardLayout.tsx` | 菜单改为读取 `MENU_CONFIG` 并按权限过滤；面包屑复用配置 |
| `app/src/components/AuthGuard.tsx` | 保持不变（只做登录校验），权限校验由 `PermissionRoute` 承担 |
| `app/src/pages/Login.tsx` | 登录成功后加载权限；跳转优先级：`state.from` → `/` |
| `app/src/services/api/client.ts` | 增加业务码 401 处理 |
| `app/src/services/auth.ts`、`app/src/services/mock/auth.ts` | 统一登出入口与缓存键（`auth_user`、`auth_permissions:{userId}`），登出时清理权限缓存与 Context 内存态 |
| `app/src/services/permission.ts`（新增） | 拉取用户权限；Mock 模式返回 `['*']` |
| 各业务页面 | 按钮包裹 `<Can>` / `usePermission` |
| `init_data.py`（后端种子） | 按 2.5 决策执行：方案 A 补全权限码、admin 分配 `*`、operator 分配业务权限并新增演示账号；方案 B 不改 |

> 说明：种子数据如何补齐见 **2.5.1**。若选方案 B（严格零后端改动），前端对不存在的权限码按「无权限」处理，大量按钮会因缺权限码而隐藏——这是方案 B 的预期结果，不是缺陷。

---

## 八、验收标准

> **前置说明**：以下验收默认按 2.5 方案 A（补齐种子数据）执行。若采用方案 B，AC-08、AC-09、AC-10、AC-15、AC-24 需按现有种子数据改写预期。部分用例需要先构造测试数据（见各条「前置」）。

### 8.1 认证

| 编号 | 场景 | 预期 |
|------|------|------|
| AC-01 | 输入正确账号、密码、验证码 | 登录成功，进入工作台 |
| AC-02 | 验证码错误 | 提示「验证码错误」，验证码自动刷新 |
| AC-03 | 密码错误 | 提示「密码错误」，验证码自动刷新 |
| AC-04 | 账号被禁用 | 提示「用户已被禁用」（与后端现有文案一致） |
| AC-05 | 验证码过期（>5 分钟） | 提示「验证码不存在或已过期」 |
| AC-06 | token 过期后访问任意接口 | 自动清除登录态并跳转 `/login` |
| AC-07 | 点击退出登录 | 回到登录页，刷新后不再自动登录 |

### 8.2 菜单

| 编号 | 场景 | 预期 |
|------|------|------|
| AC-08 | admin 登录 | 看到全部 8 个主菜单 + 系统管理 7 个子菜单 |
| AC-09 | operator 登录（无系统管理权限） | 不显示「系统管理」分组（前置：按 2.5 方案 A 配置 operator 角色与演示账号） |
| AC-10 | 用户仅有 `user:list` 权限 | 系统管理分组可见，仅「用户管理」可见（前置：构造仅含 `user:list` 的测试角色与账号） |
| AC-11 | 无任何权限的用户 | 仅见工作台/个人中心 |

### 8.3 按钮

| 编号 | 场景 | 预期 |
|------|------|------|
| AC-12 | 有 `user:create` | 用户管理页显示「新建用户」 |
| AC-13 | 无 `user:create` | 「新建用户」按钮不存在（不是禁用） |
| AC-14 | 角色拥有 `agent:*` | 所有 `agent:*` 相关按钮均显示 |
| AC-15 | 角色拥有 `*` | 全站按钮可见（前置：构造含 `*` 的测试角色） |

### 8.4 路由

| 编号 | 场景 | 预期 |
|------|------|------|
| AC-16 | 无 `user:list` 权限直接访问 `/system/users` | 显示 403 页 |
| AC-17 | 未登录访问 `/agents` | 跳转 `/login`，登录后回到 `/agents` |
| AC-18 | 403 页点击「返回工作台」 | 回到 `/` |
| AC-19 | 登录后默认落点 | 进入工作台 `/`（工作台不设权限，所有登录用户可访问） |

### 8.5 边界

| 编号 | 场景 | 预期 |
|------|------|------|
| AC-20 | 刷新页面（权限未变更） | 菜单首屏不闪烁，权限一致 |
| AC-21 | 管理员收回当前用户某权限后，用户刷新 | 对应菜单/按钮消失（允许一次「先旧后新」的可见变化） |
| AC-22 | 权限接口失败（网络） | 保留上次缓存；无缓存时按空权限处理；提示加载失败并可重试，不白屏 |
| AC-23 | Mock 模式 | 全部权限，页面表现与真实模式一致 |

### 8.6 回归

| 编号 | 场景 | 预期 |
|------|------|------|
| AC-24 | 现有用户/角色/权限 CRUD | 功能不受影响 |
| AC-25 | `npm run build`、`npm run lint` | 通过 |
| AC-26 | 前端无 `any` 新增、无未使用变量（strict 模式） | 通过 |

---

## 九、里程碑建议

| 阶段 | 内容 | 产出 |
|------|------|------|
| M1 | 权限基础设施：Context、Hook、Can、PermissionRoute、menu 配置、403 页 | 可在页面中使用 |
| M2 | 认证闭环：登录加载权限、401 处理、登出清理、默认页跳转 | 认证完整 |
| M3 | 菜单与路由接入 | 菜单/路由受控 |
| M4 | 各业务页面按钮接入 | 按钮受控 |
| M5 | 种子数据补齐（建议）+ 回归验证 | 可演示、可验收 |

---

## 十、风险与对策

| 风险 | 影响 | 对策 |
|------|------|------|
| 后端无接口级校验 | 用户可绕过前端直接调接口越权 | 本期接受；下一期 P0 补齐；在验收记录中显式标注 |
| `/users/{id}` 无鉴权 | 任意登录用户可查他人资料 | 下一期改为 `/users/me` 返回权限或加鉴权 |
| 种子权限码不完整 | 大量按钮因缺权限码被隐藏 | 建议本期补齐 `init_data.py` |
| 权限变更不实时 | 用户看到过期权限 | 刷新页面生效；文档说明 |
| 通配符滥用 | `*` 隐含全权限，审计困难 | 权限管理页标注通配符含义 |
| 前端缓存被篡改 | localStorage 可被用户修改 | 本期接受（UI 级控制）；不构成安全边界 |

---

## 十一、术语表

| 术语 | 说明 |
|------|------|
| RBAC | 基于角色的访问控制（Role-Based Access Control） |
| 认证 Authentication | 确认「你是谁」，即登录 |
| 授权 Authorization | 确认「你能做什么」，即权限判定 |
| 权限码 Permission Code | 形如 `user:create` 的字符串标识 |
| 通配符 | `模块:*` 或 `*`，表示批量授权 |
| 菜单过滤 | 根据权限隐藏无权限的导航项 |
| 按钮级控制 | 根据权限隐藏/禁用页面内的操作按钮 |
| 403 | 已登录但无权限 |
| 401 | 未登录或登录已过期 |

---

## 附录 A：V1 → V2 需求对照

| 模块 | V1 状态 | V2 增量 |
|------|---------|---------|
| 认证 | 登录 + 验证码已实现 | 权限加载、401 处理、默认页跳转、登出清理 |
| 授权 | 数据模型已有，页面未使用 | 菜单过滤、按钮控制、路由守卫、403 页 |
| 用户/角色/权限管理 | CRUD 已实现 | 按钮权限包裹、分组展示增强 |
| 其他业务模块 | 前后端已实现 | 仅接入按钮权限，不改业务逻辑 |

## 附录 B：本期明确不做的十件事

1. 后端接口级权限校验
2. 数据行级权限
3. 字段级权限
4. 动态菜单（后端下发）
5. 权限变更实时推送
6. 登录失败次数限制/锁定
7. 登录审计日志
8. 单点登录 / OAuth2 第三方登录
9. 密码策略与定期改密
10. 权限继承与层级（目前仅角色→权限两级）
