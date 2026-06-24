# 开放互联协议（Open Interconnect Protocol, OIP）

> **文档版本**：v4.2 | **最后更新**：2026-06-23 | **状态**：规范中立版
>
> **中立性声明**：本文档定义开放互联协议的规范要求，不规定实现语言、技术栈或部署架构。任何参与方按照本规范实现协议后，即可与其他符合规范的实现互操作，无需双方预先约定或相互依赖。协议不偏袒任何市场主体，不内置对特定平台、技术或供应商的依赖。

## 一、核心设计理念

### 1.1 问题洞察

当前数联网、数据互操作协议等方案的共同缺陷在于：**它们都在谈数据流动，却忽略了真正的主体——权利**。数据本身不会产生价值，是附着于数据之上的**使用权、操作权、收益权、委托权**等权利在创造价值。

利益已经可以在线流动——通过中心化的银行系统和去中心化的区块链，价值传递已基本解决。但**权利的流动**仍处于原始状态：权限以ACL、角色绑定等静态方式附着于系统，无法像数据或资金一样被独立地创建、转移、委托、撤销。

与此同时，**市场流通领域存在更深层的结构性问题**：

- **流量被中心化平台锁定**：商场、交易平台、共享平台等市场主体依赖中心化平台获取流量，用户与商家的关系被平台截留，市场流量数据被平台垄断，市场主体无法自主掌握流量主权
- **实物与虚拟物流通割裂**：实物商品、软件、数据、服务等不同形态的资产缺乏统一的流通协议，跨品类交易需要重复适配
- **超大组织内部流通受阻**：大型组织内部跨部门、跨子公司的资源流通缺乏标准化机制，依赖内部工单、审批等低效流程
- **供应商锁定严重**：各类应用和系统采用私有化的权限与交易模型，迁移成本高昂，市场主体难以自主选择技术方案
- **适配改造成本高**：现有应用接入新的流通体系需要进行大量改造，缺乏低成本的适配路径

**OIP的核心目标**：将权限作为一等公民（first-class citizen），使其能够像数据一样被标准化描述、在线传输、动态组合、可编程执行。并在此基础上，构建**去中心化的流通与交易市场协议**，让市场流量回归用户，客观中立地反映市场流量情况，不被任何中心化平台锁定。

### 1.2 协议目标与实现路径

#### 1.2.1 协议定位：全球数字治理的公共基础设施

OIP 的定位是**全球数字治理的公共基础设施**——类似 TCP/IP 之于互联网、HTTP 之于万维网。传统统一大市场依赖权力中心发布标准并依靠强制力执行（如书同文、车同轨、统一度量衡），而 OIP 采用**开放协议**路径：基于每个参与方的平等权利，借助智能体的能力，让全球各方自主协商沟通，逐步达成全网统一、人人遵守的协议。

OIP 的提出根植于中国传统文化中"**天下为公**"的理想——天下是天下人的天下，而非一人一姓之私产；"**己所不欲，勿施于人**"的平等协商伦理；"**和而不同**"的包容智慧——统一不是消灭差异，而是在尊重差异的基础上达成共识。这些思想与当今世界的开放、平等、透明、自决等主流价值观高度契合，共同指向一个方向：**用开放协议替代中心化权力，实现全球数字治理的公平与高效**。

开放协议不输出价值观，只提供互操作的协议基础——就像 TCP/IP 不关心你传输什么内容，OIP 不关心你如何治理，只确保权利流通的标准统一。这使得 OIP 能够跨越不同政治制度、经济模式和文化背景，成为全球各方都能接受的公共基础设施。

开放协议的深层逻辑与自然界和数学中"寻找最优解"的规律一致——无论东方哲学中的"道法自然"，还是西方科学中的"最小作用量原理"，底层都是同一套逻辑：

| 领域 | 规律 | 与开放协议的对应 |
| --- | --- | --- |
| 数学 | 最短路径定理 | 参与方自主协商，找到权利流通的最短路径 |
| 物理 | 最小作用量原理 | 系统自然演化到能量最低、效率最高的状态 |
| 生物学 | 进化演化 | 多样化参与方通过试错与选择，演化出最优协作模式 |
| 优化理论 | 高维空间梯度下降 | 全网参与方的局部调整，汇聚成全局最优解 |

在 OIP 网络中，人与人、人与智能体、智能体与智能体基于统一协议开放沟通，每一次协商、交易、委托都是一次"局部梯度更新"。无需中心调度，全网逐步收敛到权利流通的**最优平衡点**——成本最低、效率最高、覆盖最广。

#### 1.2.2 实现路径：分阶段演进

OIP 的实现不是一蹴而就的，而是分阶段演进，每一阶段都为下一阶段奠定基础：

| 阶段 | 目标 | 核心能力 | 标志 |
| --- | --- | --- | --- |
| **阶段一：协议奠基** | 实现核心层 | 身份、权利描述、令牌、传输 | 两个独立实现方可互操作 |
| **阶段二：市场连通** | 实现市场流通层 | 资产挂牌、发现、撮合、结算、流量度量 | 多个市场跨平台互通，流量归参与方 |
| **阶段三：智能体涌现** | 实现智能体适配层 | 智能体编程、协议桥接、自主编排 | 人与智能体开放沟通，涌现最优平衡点 |

```text
阶段一：协议奠基          阶段二：市场连通          阶段三：智能体涌现
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│ 核心协议实现  │ ──────> │ 市场流通层    │ ──────> │ 智能体自主协作 │
│ 身份/权利/令牌│         │ 挂牌/发现/结算│         │ 协商/交易/编排 │
└──────────────┘         └──────────────┘         └──────────────┘
   参与方互通              流量回归用户              全网最优平衡
```

### 1.3 设计原则

1. **权利即资产（Rights as Assets）**：每一项权限都是可独立存在的数字资产，有自己的标识符、生命周期和所有权。
2. **最小特权与最大可组合**：权限粒度足够细（原子化），同时支持灵活组合成复合权限。
3. **委托链可追溯**：权限的每一次转移都有完整的链式记录，可验证、可审计。
4. **协议无关执行**：权限的验证和执行不依赖于特定平台、区块链或中心化服务。
5. **人人、智能体、物平等**：所有参与者（人类、AI Agent、IoT设备）使用同一套身份和权限体系。
6. **默认拒绝（Deny by Default）**：任何未被显式授权的操作一律拒绝，不存在隐含权限。
7. **市场中立（Market Neutrality）**：协议不偏袒任何市场主体，流量数据归参与方所有，任何实现方均可基于协议搭建市场，市场之间可互通。
8. **反供应商锁定（Anti Vendor Lock-in）**：协议只规定互操作要求，不绑定特定技术栈、平台或供应商；参与方可自由选择实现方案并随时迁移。
9. **低成本适配（Low Adaptation Cost）**：通过智能体编程等机制，为现有应用和系统提供低侵入、标准化的适配路径，降低改造门槛。
10. **实物虚拟统一（Unified Physical & Virtual）**：实物资产与虚拟资产（软件、数据、服务等）使用统一的流通协议，支持跨品类组合交易。
11. **求同存异（Harmony in Diversity）**：协议统一互操作标准，但不规定内部治理方式。各参与方在遵守协议的前提下，可自由选择实现方案、治理模式和文化表达，在差异中达成共识，在共识中尊重差异。

## 二、协议架构

### 2.1 分层模型

```text
┌─────────────────────────────────────────────────────────┐
│                    应用层（Application）                 │
│      商场、交易平台、共享平台、组织内部系统等             │
├─────────────────────────────────────────────────────────┤
│              智能体适配层（Agent Adaptation）            │
│   智能体编程、协议桥接、遗留系统低侵入适配               │
├─────────────────────────────────────────────────────────┤
│              市场流通层（Market Circulation）            │
│   资产挂牌、发现、撮合、结算、流量度量                   │
├─────────────────────────────────────────────────────────┤
│                   权限执行层（Enforcement）              │
│    权限验证、策略决策点(PDP)、策略执行点(PEP)            │
├─────────────────────────────────────────────────────────┤
│                   权限传输层（Transfer）                 │
│    权限令牌的创建、签名、委托、撤销、交换                │
├─────────────────────────────────────────────────────────┤
│                   权利描述层（Description）              │
│    权限的标准化建模与表达                                │
├─────────────────────────────────────────────────────────┤
│                   身份与信任层（Identity）               │
│    去中心化身份(DID)、可验证凭证(VC)                     │
└─────────────────────────────────────────────────────────┘
```text

各层职责边界：

| 层级 | 职责 | 不负责 |
| --- | --- | --- |
| 身份与信任层 | 实体身份的创建、解析、验证 | 权限语义 |
| 权利描述层 | 权限的建模、序列化、校验 | 权限的传输与存储 |
| 权限传输层 | 权限令牌的发行、委托、撤销通信 | 权限的执行决策 |
| 权限执行层 | 访问请求的决策与执行 | 权限的创建与传输 |
| 市场流通层 | 资产挂牌、发现、撮合、结算、流量度量 | 业务逻辑编排 |
| 智能体适配层 | 协议桥接、遗留系统适配、自动化编排 | 协议核心机制 |
| 应用层 | 业务逻辑编排 | 协议底层机制 |

### 2.2 核心角色

| 角色 | 定义 | 必选 |
| --- | --- | --- |
| **权利主体（Subject）** | 持有权限的实体，可以是人、智能体或设备 | 是 |
| **权利客体（Object）** | 权限所作用的资源（实物、数据、软件、服务等） | 是 |
| **权利操作（Operation）** | 对客体可执行的动作（读、写、执行、委托、交易等） | 是 |
| **权利发行方（Issuer）** | 创建并签发权限的权威实体 | 是 |
| **权利验证方（Verifier）** | 验证权限真实性和有效性的实体 | 是 |
| **权利注册表（Registry）** | 记录权限状态的可信存储（实现方式不限） | 否* |
| **权利审计方（Auditor）** | 对权限操作进行独立审计的第三方实体 | 否 |
| **资产挂牌方（Lister）** | 将资产挂牌到市场进行流通的权利主体 | 否 |
| **市场运营方（Marketplace）** | 基于协议搭建流通/交易市场的参与方 | 否 |
| **撮合方（Matcher）** | 对挂牌资产与需求进行匹配的参与方或智能体 | 否 |
| **结算方（Settler）** | 处理交易结算（权利交割与对价支付）的参与方 | 否 |
| **流量度量方（Metrics Provider）** | 客观记录并发布市场流量数据的参与方 | 否 |

> *注册表为可选组件：在完全离线场景下，可通过纯密码学验证（签名链）替代注册表查询，但会丧失实时撤销能力。
>
> 市场相关角色均为可选，任何参与方均可同时承担多个角色。协议不规定角色必须由特定实体承担，确保市场中立与反锁定。

## 三、协议详细规范

### 3.1 权利描述语言（Rights Description Language, RDL）

基于W3C ODRL（Open Digital Rights Language）框架扩展，定义权限的标准化表达。

#### 3.1.1 RDL 数据模型

```json
{
  "@context": "https://oip.dev/rdl/v1",
  "type": "Permission",
  "id": "oip:perm:abc123def456",
  "issuer": "did:oip:alice",
  "subject": "did:oip:bob",
  "object": {
    "type": "Dataset",
    "id": "oip:data:sensor_001",
    "location": "oip://storage/node/xyz"
  },
  "operation": ["read", "query"],
  "constraints": {
    "temporal": { "start": "2026-07-01T00:00:00Z", "end": "2026-12-31T23:59:59Z" },
    "spatial": { "scope": "zone-a" },
    "frequency": { "max": 1000, "per": "day" },
    "purpose": { "allowed": ["research", "analytics"], "denied": ["marketing"] },
    "attribution": { "required": true }
  },
  "delegation": {
    "allow": true,
    "maxDepth": 2,
    "canEscalate": false,
    "shrinkOnly": true
  },
  "obligations": [
    { "action": "log", "params": { "level": "info" }, "trigger": "after-use" },
    { "action": "notify", "params": { "target": "did:oip:alice" }, "trigger": "on-delegate" }
  ],
  "issuedAt": "2026-06-23T10:00:00Z",
  "version": "1.0.0",
  "signature": {
    "algorithm": "Ed25519",
    "value": "...",
    "keyId": "did:oip:alice#key-1"
  }
}
```text

#### 3.1.2 RDL 正式 JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://oip.dev/rdl/v1/schema.json",
  "title": "OIP Rights Description Language v1",
  "type": "object",
  "required": ["@context", "type", "id", "issuer", "subject", "object", "operation", "issuedAt", "signature"],
  "properties": {
    "@context": { "type": "string", "const": "https://oip.dev/rdl/v1" },
    "type": { "enum": ["Permission", "Prohibition", "Duty"] },
    "id": { "type": "string", "pattern": "^oip:perm:[a-zA-Z0-9]{12,}$" },
    "issuer": { "type": "string", "pattern": "^did:oip:.+$" },
    "subject": { "type": "string", "pattern": "^did:oip:.+$" },
    "object": {
      "type": "object",
      "required": ["type", "id"],
      "properties": {
        "type": { "enum": ["Dataset", "Service", "Compute", "Device", "Stream", "Container", "PhysicalAsset", "Software", "DataProduct", "DigitalAsset", "ResourceBundle"] },
        "id": { "type": "string" },
        "location": { "type": "string" },
        "metadata": { "type": "object" }
      }
    },
    "operation": {
      "type": "array",
      "items": { "enum": ["read", "write", "execute", "delete", "delegate", "revoke", "transfer", "query", "derive", "list", "offer", "accept", "match", "settle", "rent", "subscribe"] },
      "minItems": 1,
      "uniqueItems": true
    },
    "constraints": { "$ref": "#/$defs/Constraints" },
    "delegation": { "$ref": "#/$defs/Delegation" },
    "obligations": { "type": "array", "items": { "$ref": "#/$defs/Obligation" } },
    "issuedAt": { "type": "string", "format": "date-time" },
    "version": { "type": "string", "pattern": "^\\d+\\.\\d+\\.\\d+$" },
    "signature": { "$ref": "#/$defs/Signature" }
  },
  "$defs": {
    "Constraints": {
      "type": "object",
      "properties": {
        "temporal": {
          "type": "object",
          "required": ["start", "end"],
          "properties": {
            "start": { "type": "string", "format": "date-time" },
            "end": { "type": "string", "format": "date-time" }
          }
        },
        "spatial": {
          "type": "object",
          "required": ["scope"],
          "properties": { "scope": { "type": "string" } }
        },
        "frequency": {
          "type": "object",
          "required": ["max", "per"],
          "properties": {
            "max": { "type": "integer", "minimum": 1 },
            "per": { "enum": ["second", "minute", "hour", "day", "week", "month"] }
          }
        },
        "purpose": {
          "type": "object",
          "properties": {
            "allowed": { "type": "array", "items": { "type": "string" } },
            "denied": { "type": "array", "items": { "type": "string" } }
          }
        },
        "attribution": {
          "type": "object",
          "properties": { "required": { "type": "boolean" } }
        }
      }
    },
    "Delegation": {
      "type": "object",
      "required": ["allow"],
      "properties": {
        "allow": { "type": "boolean" },
        "maxDepth": { "type": "integer", "minimum": 0 },
        "canEscalate": { "type": "boolean", "default": false },
        "shrinkOnly": { "type": "boolean", "default": true }
      }
    },
    "Obligation": {
      "type": "object",
      "required": ["action", "trigger"],
      "properties": {
        "action": { "enum": ["log", "notify", "delete-after", "encrypt", "watermark"] },
        "params": { "type": "object" },
        "trigger": { "enum": ["before-use", "after-use", "on-delegate", "on-revoke", "on-expire"] }
      }
    },
    "Signature": {
      "type": "object",
      "required": ["algorithm", "value", "keyId"],
      "properties": {
        "algorithm": { "enum": ["Ed25519", "ES256K", "ES256"] },
        "value": { "type": "string" },
        "keyId": { "type": "string" }
      }
    }
  }
}
```text

#### 3.1.3 原子权限类型

| 权限类型 | 说明 | 可委托 | 备注 |
| --- | --- | --- | --- |
| `read` | 读取数据/资源内容 | 是 | 最基础权限 |
| `write` | 写入/创建数据 | 是 | 包含 append 语义 |
| `execute` | 执行/调用服务或计算 | 是 | 适用于 API、合约 |
| `delete` | 删除数据/资源 | 是 | 高危操作，建议附加审批 |
| `query` | 查询/检索（不读取原始数据） | 是 | 适用于聚合统计场景 |
| `derive` | 派生/加工生成新数据 | 是 | 派生数据需声明溯源 |
| `delegate` | 委托权限给他人 | 是 | 受 `delegation.maxDepth` 约束 |
| `revoke` | 撤销已授出的权限 | 否 | 仅原发行方或被授权方可执行 |
| `transfer` | 转移权限所有权 | 否 | 转移后原持有者丧失权限 |
| `list` | 将资产挂牌到市场进行流通 | 是 | 触发市场流通层挂牌流程 |
| `offer` | 发起交易要约（报价/换物） | 是 | 包含对价与交割条件 |
| `accept` | 接受交易要约 | 否 | 触发结算流程 |
| `match` | 对挂牌资产与需求进行撮合 | 否 | 撮合方专用，不转移权限 |
| `settle` | 执行交易结算（权利交割+对价支付） | 否 | 结算方专用 |
| `rent` | 出租使用权（限时转移） | 是 | 到期自动回收 |
| `subscribe` | 订阅资产更新或使用权 | 是 | 周期性授权 |

#### 3.1.4 约束评估规则

约束评估在权限验证时执行，遵循**最严格原则**——委托链中所有层级的约束取交集：

| 约束维度 | 评估逻辑 | 委托传播规则 |
| --- | --- | --- |
| `temporal` | 当前时间 ∈ [start, end] | 子级时间范围必须是父级的子集 |
| `spatial` | 请求来源 ∈ scope | 子级 scope 必须是父级的子集 |
| `frequency` | 计数器 ≤ max/per | 子级 max ≤ 父级 max，周期不变 |
| `purpose` | 请求声明的用途 ∈ allowed 且 ∉ denied | 子级 allowed ⊆ 父级 allowed，denied ⊇ 父级 denied |
| `attribution` | 使用时是否标注来源 | 子级 required ≥ 父级 required |

**评估伪代码**：
```text
function evaluateConstraints(token, request):
    chain = resolveDelegationChain(token)
    for each level in chain:
        if not checkTemporal(level.constraints, request.time): return DENY
        if not checkSpatial(level.constraints, request.location): return DENY
        if not checkFrequency(level.constraints, request.counter): return DENY
        if not checkPurpose(level.constraints, request.purpose): return DENY
    return ALLOW
```text

### 3.2 权限令牌（Rights Token）

采用**基于能力的授权（Capability-based Authorization）**范式，结合UCAN（User Controlled Authorization Networks）的委托链设计。为保证跨实现互操作性，令牌采用 JWT（RFC 7519）作为规范序列化格式。

#### 3.2.1 令牌结构

```text
┌─────────────────────────────────────────────┐
│              Rights Token (JWT)              │
├─────────────────────────────────────────────┤
│  Header: { typ: "JWT", alg, kid }           │
├─────────────────────────────────────────────┤
│  Payload:                                    │
│    - iss: 发行方DID                          │
│    - sub: 持有者DID                          │
│    - aud: 目标资源URI                        │
│    - cap: [权限能力列表]                     │
│    - prf: 父级权限证明（委托链CID或内联）    │
│    - exp: 过期时间（Unix时间戳）             │
│    - nbf: 生效时间（Unix时间戳）             │
│    - iat: 签发时间（Unix时间戳）             │
│    - jti: 令牌唯一ID（防重放）               │
│    - nonce: 随机数（防重放）                 │
│    - scope: 作用域约束                       │
│    - dpath: 委托路径（DID数组）              │
│    - ddepth: 当前委托深度                    │
├─────────────────────────────────────────────┤
│  Signature: 发行方/委托方签名                │
└─────────────────────────────────────────────┘
```text

**JWT Header 示例**：

```json
{
  "typ": "JWT",
  "alg": "EdDSA",
  "kid": "did:oip:alice#key-1"
}
```text

**JWT Payload 示例**：

```json
{
  "iss": "did:oip:alice",
  "sub": "did:oip:bob",
  "aud": "oip://storage/node/xyz",
  "cap": ["read", "query"],
  "prf": "bafyreig...", 
  "exp": 1798761599,
  "nbf": 1751328000,
  "iat": 1750675200,
  "jti": "urn:uuid:f81d4fae-7dec-11d0-a765-00a0c91e6bf6",
  "nonce": "a1b2c3d4e5f6",
  "scope": { "spatial": "zone-a", "frequency": { "max": 1000, "per": "day" } },
  "dpath": ["did:oip:alice", "did:oip:bob"],
  "ddepth": 0
}
```text

#### 3.2.2 委托链机制

```text
Alice (发行方, depth=0) 
  → 签发权限给 Bob (depth=1) 
    → Bob 委托部分权限给 Carol (depth=2, 不能超出Bob权限范围)
      → Carol 委托给 Device-X (depth=3, 受maxDepth约束)
```text

每次委托都附加父级证明（`prf`），形成完整的可追溯链条，且**权限只能收窄不能扩张（no escalation）**。

#### 3.2.3 委托链验证算法

```text
function verifyDelegationChain(token):
    chain = []
    current = token
    
    // 1. 从叶子节点向根遍历
    while current.prf != null:
        parent = resolveProof(current.prf)
        chain.append(current)
        
        // 2. 验证签名
        if not verifySignature(current, current.iss): 
            return INVALID("signature_verification_failed")
        
        // 3. 验证发行方=父级持有者
        if current.iss != parent.sub:
            return INVALID("issuer_subject_mismatch")
        
        // 4. 验证权限不扩张（子集检查）
        if not isSubset(current.cap, parent.cap):
            return INVALID("capability_escalation")
        
        // 5. 验证约束不弱化
        if not isConstraintNarrower(current.scope, parent.scope):
            return INVALID("constraint_weakening")
        
        // 6. 验证委托深度
        if current.ddepth > parent.ddepth + 1:
            return INVALID("depth_exceeded")
        
        // 7. 验证父级允许委托
        if parent.delegation?.allow != true:
            return INVALID("delegation_not_permitted")
        
        // 8. 验证时间窗口
        if current.exp > parent.exp:
            return INVALID("expiry_exceeds_parent")
        if current.nbf < parent.nbf:
            return INVALID("nbf_before_parent")
        
        current = parent
    
    chain.append(current)  // 根令牌
    
    // 9. 验证根令牌签名
    if not verifySignature(current, current.iss):
        return INVALID("root_signature_failed")
    
    // 10. 检查注册表中的撤销状态
    if registryAvailable:
        for each t in chain:
            if registry.isRevoked(t.jti):
                return INVALID("token_revoked: " + t.jti)
    
    return VALID(chain)
```text

#### 3.2.4 离线验证模式

当无法访问注册表时，支持降级为纯密码学验证：

| 验证项 | 在线模式 | 离线模式 |
| --- | --- | --- |
| 签名验证 | ✅ | ✅ |
| 委托链完整性 | ✅ | ✅ |
| 约束评估 | ✅ | ✅ |
| 过期时间 | ✅ | ✅ |
| 撤销状态 | ✅ 实时 | ❌ 不可用 |
| 频率计数 | ✅ 可共享 | ⚠️ 仅本地 |

离线模式下，令牌的 `exp` 成为唯一的失效机制。建议离线令牌设置较短的有效期（如15分钟），并在恢复在线后立即同步撤销状态。

### 3.3 权限传输协议

OIP 定义基于 HTTPS 的 RESTful API 作为规范传输绑定。请求和响应均使用 JSON 编码。实现方必须提供符合本节规范的 API 端点。

#### 3.3.1 统一错误响应

所有接口在出错时返回统一格式：

```json
{
  "error": {
    "code": "OIP_4001",
    "message": "权限不足：请求的能力超出父级令牌范围",
    "details": {
      "requested": ["read", "write"],
      "parentAllows": ["read"]
    },
    "requestId": "req-uuid-xxx"
  }
}
```text

**错误码定义**：

| 错误码 | HTTP状态码 | 说明 |
| --- | --- | --- |
| `OIP_4001` | 400 | 请求参数格式错误 |
| `OIP_4002` | 400 | RDL Schema 校验失败 |
| `OIP_4003` | 400 | 委托权限超出父级范围 |
| `OIP_4004` | 400 | 约束弱于父级约束 |
| `OIP_4005` | 400 | 委托深度超限 |
| `OIP_4011` | 401 | 未认证或签名验证失败 |
| `OIP_4012` | 401 | 令牌已过期 |
| `OIP_4013` | 401 | 令牌已被撤销 |
| `OIP_4031` | 403 | 无权执行此操作 |
| `OIP_4032` | 403 | 资源不在权限作用域内 |
| `OIP_4041` | 404 | 令牌或资源不存在 |
| `OIP_4091` | 409 | 令牌状态冲突（如重复撤销） |
| `OIP_4291` | 429 | 频率限制触发 |
| `OIP_5001` | 500 | 注册表内部错误 |
| `OIP_5031` | 503 | 注册表不可用 |

#### 3.3.2 权限发行（Issue）

```text
POST /oip/v1/rights/issue
Authorization: Bearer <issuer_did_proof>

Request:
{
  "issuer": "did:oip:alice",
  "subject": "did:oip:bob",
  "object": { "type": "Dataset", "id": "oip:data:sensor_001" },
  "capabilities": ["read", "query"],
  "constraints": {
    "temporal": { "start": "2026-07-01T00:00:00Z", "end": "2026-12-31T23:59:59Z" }
  },
  "delegation": { "allow": true, "maxDepth": 2 }
}

Response 201:
{
  "token": "eyJhbGciOiJFZERTQSIs...",
  "tokenId": "oip:perm:abc123def456",
  "expires": "2026-12-31T23:59:59Z",
  "registered": true
}

Response 400 (OIP_4002):
{
  "error": {
    "code": "OIP_4002",
    "message": "RDL Schema 校验失败：constraints.temporal.end 缺失",
    "requestId": "req-uuid-xxx"
  }
}
```text

#### 3.3.3 权限委托（Delegate）

```text
POST /oip/v1/rights/delegate
Authorization: Bearer <parent_token>

Request:
{
  "parentToken": "eyJhbGciOiJFZERTQSIs...",
  "subject": "did:oip:carol",
  "capabilities": ["read"],
  "constraints": {
    "temporal": { "start": "2026-08-01T00:00:00Z", "end": "2026-10-31T23:59:59Z" }
  }
}

Response 201:
{
  "childToken": "eyJhbGciOiJFZERTQSIs...",
  "tokenId": "oip:perm:def789ghi012",
  "chain": [
    { "iss": "did:oip:alice", "sub": "did:oip:bob", "ddepth": 0 },
    { "iss": "did:oip:bob", "sub": "did:oip:carol", "ddepth": 1 }
  ],
  "expires": "2026-10-31T23:59:59Z"
}

Response 400 (OIP_4003):
{
  "error": {
    "code": "OIP_4003",
    "message": "委托权限超出父级范围",
    "details": { "requested": ["read", "write"], "parentAllows": ["read"] }
  }
}
```text

#### 3.3.4 权限验证（Verify）

```text
POST /oip/v1/rights/verify

Request:
{
  "token": "eyJhbGciOiJFZERTQSIs...",
  "resource": "oip://storage/node/xyz",
  "operation": "read",
  "context": {
    "time": "2026-08-15T10:30:00Z",
    "location": "zone-a",
    "purpose": "research",
    "nonce": "client-nonce-xxx"
  }
}

Response 200:
{
  "valid": true,
  "decision": "ALLOW",
  "chain": [...],
  "constraints": { ... },
  "remainingQuota": { "frequency": { "used": 42, "max": 1000, "per": "day" } }
}

Response 200 (验证失败):
{
  "valid": false,
  "decision": "DENY",
  "reason": "frequency_exceeded",
  "details": { "used": 1000, "max": 1000 }
}
```text

#### 3.3.5 权限撤销（Revoke）

```text
POST /oip/v1/rights/revoke
Authorization: Bearer <issuer_did_proof>

Request:
{
  "tokenId": "oip:perm:abc123def456",
  "issuer": "did:oip:alice",
  "reason": "expired",
  "cascade": true
}

Response 200:
{
  "status": "revoked",
  "timestamp": "2026-06-23T12:00:00Z",
  "cascadedTokens": [
    { "tokenId": "oip:perm:def789ghi012", "subject": "did:oip:carol" },
    { "tokenId": "oip:perm:ghi345jkl678", "subject": "did:oip:device-x" }
  ]
}
```text

#### 3.3.6 撤销传播机制

**级联撤销**是委托链安全的核心。当父级权限被撤销时，所有由其派生的子级权限必须同步失效。

撤销传播策略：

| 策略 | 说明 | 适用场景 |
| --- | --- | --- |
| **即时级联（Immediate Cascade）** | 撤销请求同步传播到所有子级令牌 | 高安全场景 |
| **延迟级联（Lazy Cascade）** | 子级令牌在下次验证时发现父级已撤销而失效 | 高性能场景 |
| **TTL 级联（TTL Cascade）** | 子级令牌在父级撤销后 TTL 时间内自动失效 | 折中方案 |

**即时级联流程**：
```text
1. Issuer 发起撤销请求 (cascade=true)
2. Registry 查询所有 prf 指向该令牌的子级令牌
3. 递归标记所有子级令牌为 REVOKED 状态
4. 发布撤销事件到事件总线 (WebSocket/SSE)
5. 所有订阅方收到事件后更新本地缓存
```text

**延迟级联验证逻辑**：
```text
function verifyWithLazyCascade(token):
    chain = resolveDelegationChain(token)
    for each level in chain:
        status = registry.getStatus(level.jti)
        if status == REVOKED:
            // 标记当前令牌及其所有子级为已撤销
            registry.batchRevoke(getDescendants(token.jti))
            return INVALID("parent_revoked")
    return VALID(chain)
```text

#### 3.3.7 本地与局域网优先路由

为提升性能、降低网络延迟，OIP 传输层在解析对端地址时**优先选择本地或局域网路径**，仅在本地/局域网不可达时回退到广域网。

**路由优先级**：

| 优先级 | 路径类型 | 判定条件 | 说明 |
| --- | --- | --- | --- |
| P0 | 同进程/同主机 | 对端 DID 解析到本机 loopback | 零网络开销 |
| P1 | 局域网 | 对端地址与本地在同一子网（RFC 1918） | 低延迟、高带宽 |
| P2 | 同自治域（AS） | 对端 IP 属于同一 ASN | 域内路由，延迟较低 |
| P3 | 广域网 | 以上均不可达 | 标准公网路径 |

**地址解析流程**：

```text
function resolveEndpoint(peerDid):
    // 1. 查询 DID 文档，获取对端所有可用端点
    endpoints = didDocument(peerDid).serviceEndpoints
    
    // 2. 按优先级分类端点
    local    = filter(endpoints, isLocalHost)
    lan      = filter(endpoints, isSameSubnet)
    intraAS  = filter(endpoints, isSameAS)
    wan      = filter(endpoints, isPublicRoutable)
    
    // 3. 按优先级探测，返回首个可达端点
    for endpoint in (local + lan + intraAS + wan):
        if probe(endpoint, timeout=100ms):
            return endpoint
    
    return UNREACHABLE
```text

**端点声明**（DID 文档中的 service 字段扩展）：

```json
{
  "service": [
    {
      "id": "did:oip:bob#oip-local",
      "type": "OIPTransfer",
      "serviceEndpoint": "https://192.168.1.100:8443/oip/v1",
      "scope": "lan"
    },
    {
      "id": "did:oip:bob#oip-public",
      "type": "OIPTransfer",
      "serviceEndpoint": "https://oip.bob.example.com/oip/v1",
      "scope": "wan"
    }
  ]
}
```text

**路由策略要求**：

| 要求编号 | 要求 | 说明 |
| --- | --- | --- |
| ROUTE-001 | 实现方须支持端点优先级排序 | 按 P0→P3 顺序探测 |
| ROUTE-002 | 局域网端点探测超时不超过 100ms | 避免局域网故障拖慢整体 |
| ROUTE-003 | 回退到广域网时须记录事件日志 | 便于排查局域网故障 |
| ROUTE-004 | 不得绕过对端声明的端点 | 尊重对端的端点配置主权 |
| ROUTE-005 | 局域网通信仍须使用 TLS 1.2+ | 不因局域网而降低安全性 |

> 本地/局域网优先路由对组织内部流通场景（§4.6）尤为重要——跨部门资源流通的大部分流量可在组织内网完成，无需经过公网绕行。

### 3.4 身份与信任层

- **去中心化标识符（DID）**：每个参与者拥有全球唯一的DID，遵循 W3C DID Core 规范，使用 `did:oip` 方法
- **可验证凭证（VC）**：用于证明身份属性、资质、角色等，遵循 W3C VC Data Model
- **信任锚点**：支持多种信任模型：

| 信任模型 | 说明 | 适用场景 |
| --- | --- | --- |
| 中心化CA | 单一权威机构签发身份 | 企业内部系统 |
| 分布式信任 | 多节点共识验证身份 | 联盟链场景 |
| Web of Trust | P2P 信任网络，信任由互相担保建立 | 去中心化社区 |
| DID + VC | 自主身份 + 可验证凭证 | 跨域互操作 |

### 3.5 权限注册表（Rights Registry）

#### 3.5.1 信任模型

注册表是系统的信任锚点之一，其信任模型必须明确定义：

| 实现方式 | 运营方 | 信任假设 | 防作恶机制 |
| --- | --- | --- | --- |
| 区块链 | 无需许可的验证者网络 | 多数节点诚实 | 共识协议（PoS/PoW 等） |
| 联盟链 | 联盟成员 | 多数成员诚实 | BFT 共识 + 准入控制 |
| 分布式哈希表（DHT） | P2P 节点 | 多数节点诚实 | 冗余存储 + 签名验证 |
| 中心化数据库 | 单一运营方 | 运营方可信 | 审计日志 + 法律约束 |

#### 3.5.2 注册表核心接口

- `register(permission)` — 注册新权限
- `update(permissionId, status)` — 更新权限状态
- `resolve(permissionId)` — 查询权限详情
- `verifyChain(permissionId)` — 验证委托链完整性
- `getDescendants(permissionId)` — 获取所有子级权限（用于级联撤销）
- `subscribe(eventType, callback)` — 订阅权限变更事件

#### 3.5.3 权限状态机

```text
                 register
                    │
                    ▼
              ┌──────────┐
              │  ACTIVE  │──── revoke ───>┌──────────┐
              └──────────┘                │ REVOKED  │
                    │                     └──────────┘
                    │ exp 到期                  ▲
                    ▼                           │
              ┌──────────┐                cascade
              │ EXPIRED  │                revoke
              └──────────┘                     │
                    │                     ┌────┴─────┐
                    │ cleanup             │ 任何状态  │
                    ▼                     └──────────┘
              ┌──────────┐
              | ARCHIVED |
              └──────────┘
```text

### 3.6 冲突解决机制

当同一资源上存在多个权限时，按以下优先级处理：

1. **Prohibition 优先于 Permission**：禁止规则总是优先于允许规则
2. **最严格约束优先**：多个权限同时适用时，取约束的交集
3. **发行方权威排序**：资源所有者签发的权限优先于委托权限
4. **时间戳排序**：同一层级的权限冲突时，后签发的覆盖先签发的（需资源所有者授权）

冲突解决伪代码：
```text
function resolveConflicts(permissions, request):
    prohibitions = filter(permissions, type=Prohibition)
    if any match(prohibition, request): return DENY
    
    permissions = filter(permissions, type=Permission)
    if none match(permissions, request): return DENY
    
    // 取所有匹配权限的约束交集
    mergedConstraints = intersectAll([p.constraints for p in permissions])
    
    return evaluate(mergedConstraints, request)
```text

### 3.7 市场流通与交易协议

OIP 市场流通层定义了基于权利令牌的**去中心化流通与交易协议**。任何参与方均可基于本协议搭建市场（商场、交易平台、共享平台、组织内部流通平台等），市场之间通过统一的协议互通，**流量数据归参与方所有，不被任何中心化平台锁定**。

#### 3.7.1 资产描述模型

资产（Asset）是市场流通的基本单元，可以是实物或虚拟物。资产描述扩展自 RDL 的 `object` 字段：

```json
{
  "@context": "https://oip.dev/asset/v1",
  "type": "Asset",
  "id": "oip:asset:abc123",
  "assetType": "PhysicalAsset",
  "owner": "did:oip:merchant-a",
  "title": "工业传感器模块 SN-2026",
  "description": "高精度温湿度传感器，支持 OIP 标准接口",
  "attributes": {
    "category": "industrial-iot",
    "condition": "new",
    "warranty": "12-months"
  },
  "location": "oip://logistics/warehouse/shanghai-01",
  "provenance": [
    { "owner": "did:oip:factory-x", "from": "2026-01-15T00:00:00Z", "action": "manufactured" },
    { "owner": "did:oip:merchant-a", "from": "2026-03-01T00:00:00Z", "action": "purchased" }
  ],
  "rights": ["oip:perm:read001", "oip:perm:use001", "oip:perm:resell001"],
  "transferable": true,
  "divisible": false,
  "issuedAt": "2026-06-23T10:00:00Z",
  "signature": { "algorithm": "Ed25519", "value": "...", "keyId": "did:oip:merchant-a#key-1" }
}
```text

**资产类型枚举**：

| 资产类型 | 说明 | 示例 |
| --- | --- | --- |
| `PhysicalAsset` | 实物资产 | 设备、商品、房产 |
| `Software` | 软件资产 | 应用、组件、智能体 |
| `DataProduct` | 数据产品 | 数据集、数据流、API |
| `Service` | 服务资产 | 计算服务、存储服务 |
| `DigitalAsset` | 数字资产 | 数字凭证、NFT、版权 |
| `Compute` | 计算资源 | CPU/GPU 算力、带宽 |
| `ResourceBundle` | 资源组合 | 跨品类组合包 |

#### 3.7.2 挂牌协议（Listing）

资产挂牌方将资产及其流通权限发布到市场：

```text
POST /oip/v1/market/listings
Authorization: Bearer <lister_token>

Request:
{
  "asset": { "id": "oip:asset:abc123", "type": "PhysicalAsset" },
  "marketId": "oip:market:marketplace-x",
  "listingType": "sale",
  "price": { "amount": "1000", "currency": "oip:credit", "unit": "CNY" },
  "conditions": {
    "minOrder": 1,
    "maxOrder": 100,
    "delivery": "oip://logistics/standard",
    "settlement": "atomic"
  },
  "constraints": {
    "temporal": { "start": "2026-07-01T00:00:00Z", "end": "2026-12-31T23:59:59Z" },
    "spatial": { "scope": "CN" }
  },
  "delegation": { "allow": true, "maxDepth": 2 }
}

Response 201:
{
  "listingId": "oip:listing:xyz789",
  "status": "ACTIVE",
  "publishedAt": "2026-06-23T10:00:00Z",
  "marketId": "oip:market:marketplace-x"
}
```text

**挂牌类型**：

| 挂牌类型 | 说明 | 权利流转方式 |
| --- | --- | --- |
| `sale` | 出售 | 转移所有权（transfer） |
| `rent` | 出租 | 限时转移使用权（rent） |
| `share` | 共享 | 授予使用权（read/execute） |
| `auction` | 拍卖 | 竞价后转移所有权 |
| `barter` | 以物易物 | 双向转移所有权 |
| `subscribe` | 订阅 | 周期性授权 |

#### 3.7.3 发现协议（Discovery）

市场发现协议支持跨市场搜索，确保流量不被单一市场锁定。发现请求可广播到多个市场，结果聚合返回：

```text
POST /oip/v1/market/discover

Request:
{
  "query": {
    "assetType": ["PhysicalAsset", "DataProduct"],
    "category": "industrial-iot",
    "priceRange": { "min": "100", "max": "5000", "currency": "CNY" },
    "location": "CN",
    "attributes": { "condition": "new" }
  },
  "markets": ["oip:market:marketplace-x", "oip:market:marketplace-y"],
  "aggregation": "merge",
  "sortBy": "price-asc",
  "limit": 20
}

Response 200:
{
  "results": [
    {
      "listingId": "oip:listing:xyz789",
      "marketId": "oip:market:marketplace-x",
      "asset": { "id": "oip:asset:abc123", "type": "PhysicalAsset", "title": "..." },
      "price": { "amount": "1000", "currency": "CNY" },
      "lister": "did:oip:merchant-a",
      "relevanceScore": 0.95
    }
  ],
  "totalFound": 42,
  "marketsQueried": 2,
  "metricsRef": "oip:metrics:discover:session-001"
}
```text

> 发现协议不规定市场必须返回所有结果，但返回的结果必须真实可验证。市场运营方不得伪造挂牌信息，挂牌方可通过签名验证挂牌真实性。

#### 3.7.4 撮合协议（Matching）

撮合可由市场运营方、独立撮合方或智能体执行。撮合方持有 `match` 权限，但不转移任何权限：

```text
POST /oip/v1/market/match
Authorization: Bearer <matcher_token>

Request:
{
  "listings": ["oip:listing:xyz789", "oip:listing:abc456"],
  "demands": [
    { "subject": "did:oip:buyer-b", "assetType": "PhysicalAsset", "maxPrice": "1200" }
  ],
  "strategy": "best-price",
  "constraints": { "location": "CN" }
}

Response 200:
{
  "matches": [
    {
      "listingId": "oip:listing:xyz789",
      "demand": { "subject": "did:oip:buyer-b" },
      "matchScore": 0.92,
      "suggestedPrice": { "amount": "1000", "currency": "CNY" },
      "validUntil": "2026-06-24T10:00:00Z"
    }
  ]
}
```text

#### 3.7.5 要约与结算协议（Offer & Settlement）

交易通过要约（offer）→ 接受（accept）→ 结算（settle）三步完成：

```text
POST /oip/v1/market/offers
Authorization: Bearer <buyer_token>

Request:
{
  "listingId": "oip:listing:xyz789",
  "buyer": "did:oip:buyer-b",
  "price": { "amount": "1000", "currency": "CNY" },
  "quantity": 1,
  "settlementMethod": "atomic",
  "delivery": { "method": "oip://logistics/standard", "address": "oip://addr/buyer-b" }
}

Response 201:
{
  "offerId": "oip:offer:def456",
  "status": "PENDING",
  "expiresAt": "2026-06-24T10:00:00Z"
}
```text

**结算模式**：

| 结算模式 | 说明 | 适用场景 |
| --- | --- | --- |
| `atomic` | 原子结算：权利交割与对价支付同时完成 | 标准交易 |
| `escrow` | 托管结算：第三方托管对价，确认后释放 | 高价值交易 |
| `deferred` | 延迟结算：先交割权利，后支付对价 | 信用交易 |
| `barter` | 以物易物：双向权利交割 | 换物交易 |

**结算流程**：

```text
1. 结算方验证 offer 双方签名与权限
2. 验证挂牌方持有 transfer 权限
3. 执行权利交割：
   - 发行新 Rights Token 给买方（transfer 语义）
   - 撤销卖方原 Rights Token
4. 执行对价支付（协议不规定支付通道，由结算方对接）
5. 记录交易凭证（含双方签名、资产ID、价格、时间戳）
6. 发布交易事件到流量度量方
```text

#### 3.7.6 流量度量协议（Traffic Metrics）

流量度量协议确保市场流量数据**客观中立地反映市场情况，归参与方所有**：

```text
POST /oip/v1/market/metrics/report
Authorization: Bearer <marketplace_token>

Request:
{
  "marketId": "oip:market:marketplace-x",
  "period": { "start": "2026-06-01T00:00:00Z", "end": "2026-06-30T23:59:59Z" },
  "metrics": {
    "totalListings": 1523,
    "activeListings": 892,
    "totalTransactions": 341,
    "totalVolume": { "amount": "452300", "currency": "CNY" },
    "uniqueParticipants": 287,
    "assetBreakdown": {
      "PhysicalAsset": { "listings": 450, "transactions": 120 },
      "DataProduct": { "listings": 320, "transactions": 180 }
    }
  },
  "signature": { "algorithm": "Ed25519", "value": "...", "keyId": "did:oip:marketplace-x#key-1" }
}

Response 200:
{
  "metricsId": "oip:metrics:2026-06:marketplace-x",
  "verified": true,
  "publishedAt": "2026-07-01T00:00:00Z"
}
```text

**流量度量原则**：

1. **参与方自主拥有**：流量数据由参与方自行记录和签名，不依赖中心化平台统计
2. **可验证**：所有度量数据附带签名，可被独立审计
3. **可聚合**：多个市场的流量数据可按统一格式聚合，形成全局市场视图
4. **不可篡改**：度量数据发布后通过注册表锚定，防止事后篡改
5. **隐私保护**：聚合数据不泄露个体交易细节，支持零知识证明验证总量

#### 3.7.7 跨市场互通

基于协议的市场天然支持互通，无需市场间签订双边协议：

| 互通能力 | 实现方式 | 说明 |
| --- | --- | --- |
| 跨市场发现 | 发现协议广播到多市场 | 买方可同时搜索多个市场 |
| 跨市场交易 | 要约可指向任意市场的挂牌 | 交易不受市场边界限制 |
| 跨市场结算 | 结算方独立于市场运营方 | 结算可由第三方执行 |
| 流量聚合 | 流量度量协议统一格式 | 全局流量可聚合统计 |
| 身份互通 | 统一 DID 体系 | 同一身份可在任意市场使用 |

> 市场运营方可自行决定是否开放跨市场互通，但协议不提供技术层面的锁定机制。这确保了**反供应商锁定**原则在协议层得到保障。

### 3.8 智能体适配层

智能体适配层（Agent Adaptation Layer）为现有应用和系统提供**低侵入、标准化的适配路径**，通过智能体编程降低改造和适配成本，避免供应商锁定。

#### 3.8.1 适配层架构

```text
┌─────────────────────────────────────────────────────────┐
│              现有应用/系统（Legacy Systems）             │
│   ERP、CRM、电商平台、共享平台、IoT 平台等              │
├─────────────────────────────────────────────────────────┤
│              适配连接器（Adaptation Connector）          │
│   协议桥接、数据映射、事件转换                          │
├─────────────────────────────────────────────────────────┤
│              智能体运行时（Agent Runtime）               │
│   智能体调度、策略执行、自动化编排                      │
├─────────────────────────────────────────────────────────┤
│              OIP 协议核心（Protocol Core）               │
│   身份、权限、令牌、市场流通                            │
└─────────────────────────────────────────────────────────┘
```text

#### 3.8.2 适配连接器规范

适配连接器将现有系统的权限/交易模型映射到 OIP 协议，**无需改造现有系统核心逻辑**：

| 适配类型 | 映射方向 | 说明 |
| --- | --- | --- |
| 身份映射 | 系统 UserID → DID | 现有用户身份映射为 OIP DID |
| 权限映射 | ACL/Role → RDL Permission | 现有权限模型映射为 RDL 权限 |
| 令牌映射 | Session Token → Rights Token | 现有会话令牌映射为 OIP 令牌 |
| 资产映射 | 商品/资源 → Asset | 现有商品/资源映射为 OIP 资产 |
| 交易映射 | 订单 → Offer+Settlement | 现有订单流程映射为 OIP 交易 |
| 事件映射 | 系统事件 → OIP 事件 | 现有事件转换为 OIP 标准事件 |

**适配连接器声明**（实现方须提供）：

```json
{
  "@context": "https://oip.dev/adapter/v1",
  "type": "Adapter",
  "id": "oip:adapter:erp-bridge-001",
  "targetSystem": "SAP-ERP",
  "version": "1.0.0",
  "mappings": {
    "identity": { "source": "sap-user-id", "target": "did:oip:{mapped}" },
    "permission": { "source": "sap-role", "target": "oip:rdl:permission" },
    "asset": { "source": "sap-material", "target": "oip:asset" }
  },
  "capabilities": ["read", "write", "list", "offer", "settle"],
  "invasiveness": "low",
  "signature": { "algorithm": "Ed25519", "value": "...", "keyId": "..." }
}
```text

#### 3.8.3 智能体编程模型

智能体（Agent）作为 OIP 的一等参与方，可自主执行权限获取、资产交易、流程编排等操作：

```json
{
  "@context": "https://oip.dev/agent/v1",
  "type": "Agent",
  "id": "did:oip:agent-procurement",
  "name": "采购智能体",
  "owner": "did:oip:org-alpha",
  "capabilities": ["discover", "offer", "accept", "settle", "delegate"],
  "policies": [
    {
      "trigger": "inventory_below_threshold",
      "action": "discover_and_offer",
      "constraints": {
        "maxBudget": { "amount": "50000", "currency": "CNY" },
        "preferredMarkets": ["oip:market:marketplace-x"],
        "autoApprove": true
      }
    },
    {
      "trigger": "offer_accepted",
      "action": "settle_and_notify",
      "constraints": { "settlementMethod": "atomic" }
    }
  ],
  "delegation": {
    "fromOwner": "oip:perm:procure001",
    "maxDepth": 1,
    "shrinkOnly": true
  }
}
```text

**智能体权限约束**：

- 智能体持有的权限来自所有者委托，遵循委托链规则（权限只能收窄）
- 智能体的策略（policies）定义其自主行为边界，超出边界须请求所有者审批
- 智能体的所有操作记录在 OIP 审计日志中，可追溯

#### 3.8.4 适配成本控制

| 适配维度 | 传统方式 | OIP 适配层 | 成本降低 |
| --- | --- | --- | --- |
| 身份对接 | 双边开发认证接口 | 统一 DID 映射 | 显著降低 |
| 权限对接 | 逐系统适配 ACL/角色 | 统一 RDL 映射 | 显著降低 |
| 交易对接 | 逐平台开发订单接口 | 统一 Offer+Settlement | 显著降低 |
| 市场接入 | 逐平台签约入驻 | 协议级自动互通 | 显著降低 |
| 系统迁移 | 全量数据迁移+改造 | 适配连接器可替换 | 显著降低 |

> 适配连接器本身也是 OIP 资产，可挂牌流通。这确保了适配方案的**可竞争性**——任何参与方均可提供适配方案，避免适配层本身成为新的锁定点。

## 四、协议交互流程

### 4.1 典型场景：Alice授权Bob访问她的传感器数据

```text
┌──────┐                                      ┌──────┐
│Alice │                                      │ Bob  │
└──┬───┘                                      └──┬───┘
   │                                               │
   │ 1. 创建权限描述 (RDL)                         │
   │ 2. 签名并注册到Registry                       │
   │ 3. 发送Rights Token ─────────────────────────>│
   │                                               │
   │                                               │ 4. 向资源发起访问请求(携带Token)
   │                                               │
   │                          ┌────────────────────┘
   │                          │
   │                          ▼
   │                    ┌──────────┐
   │                    │ Resource │
   │                    │  (PEP)   │
   │                    └────┬─────┘
   │                         │
   │                    5. PEP向PDP请求决策
   │                    6. PDP验证Token
   │                    (查询Registry + 校验签名 + 评估约束)
   │                         │
   │                    7. PDP返回决策(ALLOW/DENY)
   │                         │
   │                    8. PEP执行决策
   │                    (允许访问 / 拒绝 + 记录日志)
   │                         │
   │                    9. 返回数据/错误
   │                         │
   │                          ◄────────────────────┘
```text

### 4.2 委托场景：Bob委托权限给Carol

```text
┌──────┐         ┌──────┐         ┌──────┐
│Alice │         │ Bob  │         │Carol │
└──┬───┘         └──┬───┘         └──┬───┘
   │                │                │
   │ (已持有Token)  │                │
   │                │ 1. 创建子级RDL │
   │                │    (收窄权限)  │
   │                │ 2. 签名子Token │
   │                │ 3. 注册到Registry
   │                │ 4. 发送子Token>│
   │                │                │
   │                │                │ 5. Carol使用子Token访问
   │                │                │
   │                │                │ 6. PDP验证委托链
   │                │                │    (Alice→Bob→Carol)
   │                │                │
   │                │                │ 7. 通知Bob(oblige触发)
   │                │                │ 8. 返回数据
```text

### 4.3 撤销场景：Alice撤销Bob的权限

```text
┌──────┐         ┌──────┐         ┌──────┐         ┌──────────┐
│Alice │         │ Bob  │         │Carol │         │ Registry │
└──┬───┘         └──┬───┘         └──┬───┘         └────┬─────┘
   │                │                │                   │
   │ 1. 发起撤销(cascade=true)       │                   │
   │ ──────────────────────────────────────────────────>│
   │                                                   │
   │                2. 标记Bob Token为REVOKED           │
   │                3. 查找子级(Carol Token)            │
   │                4. 标记Carol Token为REVOKED         │
   │                                                   │
   │                5. 发布撤销事件 ◄───────────────────│
   │                (WebSocket/SSE推送)                 │
   │                                                   │
   │                6. Bob/Carol本地缓存失效            │
   │                                                   │
   │ <────────────────── 7. 返回撤销结果 ──────────────│
   │    (含级联撤销的令牌列表)                          │
```text

### 4.4 智能体自主交互

AI Agent可持有自己的DID和权限令牌，自主完成权限的获取、使用和委托：

```text
Agent-A (持有多项权限) 
  → 发现需要访问的资源R
  → 检查自身权限是否覆盖
  → 如不覆盖，向权利人发起权限请求（自动化）
    → 请求包含：Agent DID、所需能力、用途声明、约束建议
  → 权利人（或其代理）评估请求
    → 自动审批（基于策略规则）或人工审批
  → 获得权限后执行操作
  → 操作完成后可选择释放或转委托权限
  → 记录操作日志（满足obligations要求）
```text

**智能体权限请求示例**：

```json
{
  "agent": "did:oip:agent-a",
  "request": {
    "resource": "oip://storage/node/xyz",
    "capabilities": ["read", "query"],
    "purpose": "training_model_v2",
    "duration": "PT24H",
    "constraints": {
      "frequency": { "max": 10000, "per": "hour" }
    }
  },
  "proof": {
    "vc": "did:oip:agent-a/credential/agent-cert",
    "signature": "..."
  }
}
```text

### 4.5 市场交易场景：跨市场购买实物资产

```text
┌────────┐    ┌──────────┐    ┌──────────┐    ┌────────┐    ┌────────┐
│ Buyer  │    │Market-X  │    │Market-Y  │    │Lister  │    │Settler │
└───┬────┘    └────┬─────┘    └────┬─────┘    └───┬────┘    └───┬────┘
    │              │               │              │             │
    │ 1. Discover(跨市场搜索)      │              │             │
    │ ────────────>│               │              │             │
    │              │ ────────────>│              │             │
    │ <────────────│ <────────────│              │             │
    │ (聚合结果)   │               │              │             │
    │              │               │              │             │
    │ 2. 选择 Market-X 的挂牌      │              │             │
    │ 3. 发起 Offer                │              │             │
    │ ────────────>│               │              │             │
    │              │ ───────────────────────────>│             │
    │              │ (转发要约给挂牌方)           │             │
    │              │ <───────────────────────────│             │
    │              │ (挂牌方接受)                │             │
    │ <────────────│                              │             │
    │ (要约已接受) │                              │             │
    │              │                               │             │
    │ 4. 请求结算  │                               │             │
    │ ────────────────────────────────────────────────────────>│
    │              │                                │            │
    │              │           5. Settler 验证双方签名与权限     │
    │              │           6. 权利交割(发行新Token给Buyer)  │
    │              │           7. 对价支付(对接支付通道)        │
    │              │           8. 记录交易凭证                  │
    │              │           9. 发布交易事件到流量度量方      │
    │              │                                │            │
    │ <────────────────────────────────────────────────────────│
    │ (结算完成，持有资产权利Token)                              │
```text

### 4.6 组织内部流通场景：跨部门资源共享

```text
┌────────────┐    ┌────────────┐    ┌────────────┐
│ 部门A      │    │ 组织内部   │    │ 部门B      │
│ (资源所有方)│    │ 流通平台   │    │ (资源使用方)│
└─────┬──────┘    └─────┬──────┘    └─────┬──────┘
      │                 │                 │
      │ 1. 资产挂牌(list)│                 │
      │ ───────────────>│                 │
      │ (内部流通权限)   │                 │
      │                 │                 │
      │                 │ 2. 发现资源     │
      │                 │ <───────────────│
      │                 │ (搜索内部市场)  │
      │                 │ ───────────────>│
      │                 │                 │
      │                 │ 3. 发起要约     │
      │                 │ <───────────────│
      │                 │                 │
      │ 4. 审批(可配置自动/人工)          │
      │ <───────────────│                 │
      │ ───────────────>│                 │
      │                 │ ───────────────>│
      │                 │ (要约已接受)    │
      │                 │                 │
      │ 5. 结算(内部结算，可无对价)       │
      │ ──────────────────────────────────>│
      │                 │                 │
      │                 │ 6. 部门B获得使用权Token           │
      │                 │    (受组织策略约束)               │
      │                 │                 │
      │                 │ 7. 流量度量(组织内部流量统计)     │
```text

> 组织内部流通场景下，可配置组织策略（如审批规则、使用限制等）作为 RDL 约束，无需开发独立的权限系统。

## 五、安全与隐私

### 5.1 威胁模型

| 威胁 | 描述 | 缓解措施 |
| --- | --- | --- |
| **令牌窃取** | 攻击者截获他人令牌冒用 | TLS 传输 + 令牌绑定 DID + nonce 防重放 |
| **委托链伪造** | 伪造父级签名进行非法委托 | Ed25519 签名验证 + 注册表锚定 |
| **权限扩张** | 委托时超出父级权限范围 | 委托时子集校验 + 验证时链式检查 |
| **撤销绕过** | 利用缓存延迟继续使用已撤销权限 | TTL 缓存 + 事件推送 + 即时级联 |
| **注册表作恶** | 注册表运营者篡改权限状态 | 区块链不可篡改性 + 多节点冗余 |
| **重放攻击** | 重放已截获的验证请求 | nonce + 时间戳 + jti 去重 |
| **密钥泄露** | 私钥被盗导致身份冒用 | 密钥轮转机制 + DID 文档多密钥 + 撤销旧密钥 |
| **Sybil 攻击** | 创建大量虚假身份获取权限 | DID 声誉系统 + VC 准入 + 速率限制 |

### 5.2 密钥管理与轮转

- **密钥存储**：实现方应采用安全的密钥存储方案（如硬件安全模块、安全飞地等）
- **密钥轮转**：DID 文档支持多密钥，轮转时添加新密钥、标记旧密钥为过期
- **密钥撤销**：通过更新 DID 文档移除被泄露的密钥，所有使用该密钥签发的令牌自动失效
- **支持的签名算法**（实现方须支持至少一种）：
  - `Ed25519`（高性能，签名体积小）
  - `ES256K`（secp256k1，与区块链生态兼容）
  - `ES256`（P-256，与 WebAuthn 生态兼容）

### 5.3 隐私考量

权限流转本身可能泄露参与方之间的关系图谱。以下措施保护隐私：

| 隐私风险 | 缓解措施 |
| --- | --- |
| 委托链暴露完整关系链 | 支持零知识证明验证委托链合法性，不暴露中间节点身份 |
| 注册表查询泄露权限持有者 | 支持权限ID使用哈希化标识，查询需持有对应令牌 |
| 验证请求泄露资源访问模式 | PDP 不记录请求内容，仅记录决策结果和令牌 jti |
| 审计日志泄露操作细节 | 日志脱敏处理，敏感字段使用哈希或加密 |

### 5.4 通用安全要求

1. **防重放攻击**：Token 中包含 `nonce` 和 `jti`，验证方维护去重缓存
2. **最小权限原则**：默认拒绝，显式授权
3. **定期审计**：所有权限操作记录不可篡改日志
4. **速率限制**：注册表和验证接口实施速率限制，防止 DoS
5. **传输安全**：所有通信强制 TLS 1.2+ 加密

## 六、一致性要求与互操作保证

### 6.1 协议一致性要求

任何声称符合 OIP 规范的实现，**必须**满足以下要求。满足这些要求的实现之间无需任何预先约定即可互操作。

#### 6.1.1 身份层一致性

| 要求编号 | 要求 | 验证方式 |
| --- | --- | --- |
| ID-001 | 实现 DID 的创建、解析、验证 | 给定 DID，能解析出对应的公钥材料 |
| ID-002 | 支持至少一种注册的签名算法 | 能使用该算法对令牌签名并验证 |
| ID-003 | 支持密钥轮转与撤销 | 轮转后旧密钥签发的令牌验证失败 |

#### 6.1.2 权利描述层一致性

| 要求编号 | 要求 | 验证方式 |
| --- | --- | --- |
| RDL-001 | RDL 文档必须通过 §3.1.2 定义的 JSON Schema 校验 | 提交非法文档时返回 OIP_4002 |
| RDL-002 | 支持所有 §3.1.3 定义的原子权限类型 | 各类型均可正确发行与验证 |
| RDL-003 | 约束评估遵循 §3.1.4 的最严格原则 | 委托链约束取交集后正确评估 |

#### 6.1.3 令牌层一致性

| 要求编号 | 要求 | 验证方式 |
| --- | --- | --- |
| TOK-001 | 令牌包含 §3.2.1 定义的所有必选字段 | 缺失字段的令牌验证失败 |
| TOK-002 | 委托链验证遵循 §3.2.3 算法 | 伪造/扩张/深度超限的委托被拒绝 |
| TOK-003 | 支持离线验证模式（§3.2.4） | 无注册表时签名链验证仍然有效 |
| TOK-004 | 令牌序列化格式为 JWT | 不同实现的令牌可互相解析 |

#### 6.1.4 传输层一致性

| 要求编号 | 要求 | 验证方式 |
| --- | --- | --- |
| TRANS-001 | 实现 §3.3 定义的所有 API 端点 | 各端点请求/响应格式符合规范 |
| TRANS-002 | 错误响应遵循 §3.3.1 统一格式 | 错误时返回正确的错误码和结构 |
| TRANS-003 | 所有通信使用 TLS 1.2+ 加密 | 明文通信被拒绝 |
| TRANS-004 | 支持 §3.3.7 本地/局域网优先路由 | 局域网可达时优先使用局域网端点 |
| TRANS-005 | 局域网端点探测超时不超过 100ms | 探测超时后正确回退广域网 |

#### 6.1.5 注册表一致性（可选）

| 要求编号 | 要求 | 验证方式 |
| --- | --- | --- |
| REG-001 | 实现注册表核心接口（§3.5.2） | 各接口行为符合规范 |
| REG-002 | 支持权限状态机（§3.5.3） | 状态流转符合定义 |
| REG-003 | 支持级联撤销（§3.3.6） | 父级撤销后子级同步失效 |

#### 6.1.6 市场流通层一致性（可选）

| 要求编号 | 要求 | 验证方式 |
| --- | --- | --- |
| MKT-001 | 资产描述符合 §3.7.1 模型 | 非法资产描述被拒绝 |
| MKT-002 | 实现挂牌接口（§3.7.2） | 挂牌请求/响应格式正确 |
| MKT-003 | 实现发现接口（§3.7.3）并支持跨市场查询 | 跨市场发现返回聚合结果 |
| MKT-004 | 实现要约与结算接口（§3.7.5） | 交易流程完整可执行 |
| MKT-005 | 结算后正确执行权利交割（发行新Token、撤销旧Token） | 交割后买卖双方权限状态正确 |
| MKT-006 | 流量度量数据附带签名（§3.7.6） | 度量数据可被独立验证 |
| MKT-007 | 不得伪造挂牌信息 | 挂牌方可通过签名验证挂牌真实性 |
| MKT-008 | 不对跨市场互通设置技术锁定 | 跨市场发现与交易可正常执行 |

#### 6.1.7 智能体适配层一致性（可选）

| 要求编号 | 要求 | 验证方式 |
| --- | --- | --- |
| ADP-001 | 适配连接器须提供 §3.8.2 声明 | 声明字段完整且签名有效 |
| ADP-002 | 适配连接器不得要求改造现有系统核心逻辑 | 现有系统无需修改即可接入 |
| ADP-003 | 智能体须通过委托链获得权限（§3.8.3） | 无委托链的智能体操作被拒绝 |
| ADP-004 | 智能体权限不得超出所有者授权范围 | 智能体操作受 shrinkOnly 约束 |
| ADP-005 | 适配连接器本身可替换，不形成新锁定 | 替换连接器后协议功能正常 |
| ADP-006 | 智能体操作记录在审计日志中 | 所有智能体操作可追溯 |

### 6.2 互操作保证

OIP 的互操作性建立在以下原则之上，确保任何两个独立实现的参与方无需额外约定即可互通：

1. **统一的序列化格式**：RDL 使用 JSON、令牌使用 JWT，任何实现产出的数据可被其他实现解析
2. **统一的密码学原语**：签名算法使用标准曲线参数（Ed25519、secp256k1、P-256），签名验证结果跨实现一致
3. **统一的 API 语义**：所有端点的请求/响应字段名称、类型、语义完全一致，错误码统一
4. **统一的验证逻辑**：委托链验证算法、约束评估规则、冲突解决机制的行为完全确定，不依赖实现方自定义
5. **无中心依赖**：任何参与方只需自身实现协议即可发行、委托、验证权限，不依赖特定第三方服务（注册表为可选增强）

**互操作测试矩阵**：

| 测试场景 | 参与方A | 参与方B | 预期结果 |
| --- | --- | --- | --- |
| 跨实现发行 | 实现X发行令牌 | 实现Y验证令牌 | 验证通过 |
| 跨实现委托 | 实现X委托 | 实现Y验证委托链 | 验证通过 |
| 跨实现撤销 | 实现X撤销 | 实现Y查询状态 | 状态为已撤销 |
| 跨实现错误 | 实现X发起非法请求 | 实现Y返回错误 | 错误码符合规范 |
| 离线互操作 | 实现X离线签发 | 实现Y离线验证 | 签名链验证通过 |

### 6.3 与其他协议的互操作

OIP 作为权利流通的底层协议，可与其他协议层叠使用。以下互操作方式为协议级映射，不构成 OIP 的实现依赖：

| 外部协议 | 互操作方式 | 映射关系 |
| --- | --- | --- |
| OAuth 2.0 / OIDC | 令牌桥接 | OAuth2 Access Token → OIP Rights Token（通过桥接服务转换） |
| W3C Solid | 客体映射 | Solid Pod 资源 URI → OIP Object.id |
| 数据空间协议（DSP） | 层叠组合 | OIP 作为 DSP 的权限管理子层 |
| XACML | 策略映射 | XACML Policy → RDL Permission（通过策略转换） |
| UCAN | 令牌兼容 | UCAN 委托链 → OIP 委托链（字段映射） |

> 上述映射为协议级指导，具体桥接实现由参与方自行决定，不属于 OIP 规范的强制要求。

### 6.4 一致性测试要求

符合 OIP 规范的实现应通过以下一致性测试。测试用例由 OIP 规范工作组维护，任何实现均可自行运行：

| 测试类别 | 测试项 | 说明 |
| --- | --- | --- |
| RDL 校验 | Schema 合规性 | 所有 RDL 文档必须通过 JSON Schema 校验 |
| RDL 校验 | 非法文档拒绝 | 格式错误的 RDL 必须被拒绝并返回 OIP_4002 |
| 令牌签名 | 签名验证 | 所有支持的签名算法的正确验证 |
| 令牌签名 | 篡改检测 | 任何字段被篡改后签名验证失败 |
| 委托链 | 子集检查 | 委托权限不得超出父级 |
| 委托链 | 深度限制 | 超出 maxDepth 的委托必须被拒绝 |
| 委托链 | 约束收窄 | 子级约束不得弱于父级 |
| 委托链 | 伪造检测 | 伪造的父级签名被检测并拒绝 |
| 撤销 | 即时级联 | 父级撤销后子级立即失效 |
| 撤销 | 延迟级联 | 子级在下次验证时失效 |
| 约束评估 | 时间窗口 | 超出时间范围的请求被拒绝 |
| 约束评估 | 频率限制 | 超出频率的请求被拒绝 |
| 约束评估 | 用途限制 | 不在 allowed 列表中的用途被拒绝 |
| 离线验证 | 降级模式 | 无注册表时签名链验证仍然有效 |
| 互操作 | 跨实现令牌解析 | A 实现签发的令牌可被 B 实现解析 |
| 互操作 | 跨实现委托链验证 | A 实现的委托链可被 B 实现验证 |
| 互操作 | 跨实现错误码 | A 实现的错误响应可被 B 实现正确解读 |

## 七、治理与演进

### 7.1 治理模型

| 层级 | 职责 | 组成 |
| --- | --- | --- |
| **OIP 指导委员会** | 协议重大变更决策、路线图审批 | 核心贡献者 + 生态代表 |
| **技术工作组** | 规范编写、技术评审、一致性测试 | 技术专家 |
| **互操作工作组** | 跨协议桥接、兼容性测试 | 生态参与方 |
| **安全工作组** | 威胁模型更新、安全审计、漏洞响应 | 安全专家 |

### 7.2 版本管理

- 协议版本号采用语义化版本（MAJOR.MINOR.PATCH）
- 通过 `@context` 中的版本标识实现向后兼容
- 重大变更提供迁移工具
- 旧版本在两个大版本周期后废弃

### 7.3 扩展点

1. **新的权限类型**：通过 RDL 的 `@context` 机制扩展
2. **新的约束维度**：在 `constraints` 字段中添加自定义维度
3. **新的信任模型**：通过可插拔的验证机制
4. **新的传输绑定**：传输层与核心逻辑解耦，可增加非 HTTP 传输绑定
5. **新的注册表后端**：注册表接口为抽象规范，支持多种存储后端实现

## 八、总结

OIP的核心创新在于**将权限从系统的附属品提升为独立可流动的数字资产**。通过标准化的权利描述语言、可验证的委托链令牌、去中心化的注册表，以及市场流通与智能体适配两层扩展，OIP让人、智能体和设备能够在遵守统一协议的基础上，实现权限的创建、流转、委托、交易和验证——**让权利像数据一样流动，让利益像资金一样可编程**。

这不是又一个数据互操作协议，而是**互操作的元协议**——它不关心数据以什么格式存储、通过什么通道传输，它只关心一件事：**谁有权对什么做什么，以及这个权利是怎么来的**。

### 8.1 全球数字治理的公共基础设施

OIP 的定位是**全球数字治理的公共基础设施**。传统统一大市场依赖权力中心发布标准并依靠强制力执行（如书同文、车同轨、统一度量衡），而 OIP 采用开放协议路径：基于每个参与方的平等权利，借助智能体的能力，让全球各方自主协商沟通，逐步达成全网统一。

OIP 的提出根植于中国传统文化中"天下为公"的理想、"己所不欲勿施于人"的平等协商伦理、"和而不同"的包容智慧。这些思想与当今世界的开放、平等、透明、自决等主流价值观高度契合，使 OIP 能够跨越不同政治制度、经济模式和文化背景，成为全球各方都能接受的公共基础设施。

开放协议不输出价值观，只提供互操作的协议基础——就像 TCP/IP 不关心你传输什么内容，OIP 不关心你如何治理，只确保权利流通的标准统一。开放协议的深层逻辑与自然界和数学中"寻找最优解"的规律一致——数学的最短路径、物理的最小作用量、生物学的进化演化、优化理论的梯度下降，底层逻辑都是**通过局部调整汇聚成全局最优**。在 OIP 网络中，人与人、人与智能体、智能体与智能体基于统一协议开放沟通，每一次协商、交易、委托都是一次局部更新，全网逐步收敛到权利流通的最优平衡点。

### 8.2 核心价值

基于 OIP，可以构建**去中心化的流通与交易市场**：

- **市场流量回归用户**：流量数据由参与方自主记录和签名，客观中立地反映市场情况，不被中心化平台锁定
- **实物虚拟统一流通**：实物资产与虚拟资产（软件、数据、服务等）使用统一协议，支持跨品类组合交易
- **跨市场主体互通**：商场、交易平台、共享平台、组织内部系统等不同市场主体基于协议自动互通
- **超大组织内部流通**：组织内部跨部门、跨子公司的资源流通通过统一协议标准化，无需开发独立权限系统
- **低成本适配接入**：通过智能体编程和适配连接器，现有应用和系统无需改造核心逻辑即可接入
- **避免供应商锁定**：协议只规定互操作要求，不绑定技术栈、平台或供应商，参与方可自由选择并随时迁移

### 8.3 愿景

OIP 的目标是让权利流动的协议层成为像 TCP/IP 一样的全球公共基础设施——**开放、中立、可互操作，属于全人类**。

协议不命令任何人，但所有人都能基于它互通；不偏好任何治理模式，但不同制度下的市场能在其上自然生长；不输出价值观，但为全球数字治理提供了公平、透明、高效的技术基础。

这是数字时代全球治理的开放协议之路——中国智慧与全球共识的交汇，技术中立与公平普惠的统一。**天下为公，协议为器。**
