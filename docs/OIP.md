# 开放互联协议（Open Interconnect Protocol, OIP）

> **文档版本**：v3.0 | **最后更新**：2026-06-23 | **状态**：规范中立版
>
> **中立性声明**：本文档定义开放互联协议的规范要求，不规定实现语言、技术栈或部署架构。任何参与方按照本规范实现协议后，即可与其他符合规范的实现互操作，无需双方预先约定或相互依赖。

## 一、核心设计理念

### 1.1 问题洞察

当前数联网、数据互操作协议等方案的共同缺陷在于：**它们都在谈数据流动，却忽略了真正的主体——权利**。数据本身不会产生价值，是附着于数据之上的**使用权、操作权、收益权、委托权**等权利在创造价值。

利益已经可以在线流动——通过中心化的银行系统和去中心化的区块链，价值传递已基本解决。但**权利的流动**仍处于原始状态：权限以ACL、角色绑定等静态方式附着于系统，无法像数据或资金一样被独立地创建、转移、委托、撤销。

**OIP的核心目标**：将权限作为一等公民（first-class citizen），使其能够像数据一样被标准化描述、在线传输、动态组合、可编程执行。

### 1.2 设计原则

1. **权利即资产（Rights as Assets）**：每一项权限都是可独立存在的数字资产，有自己的标识符、生命周期和所有权。
2. **最小特权与最大可组合**：权限粒度足够细（原子化），同时支持灵活组合成复合权限。
3. **委托链可追溯**：权限的每一次转移都有完整的链式记录，可验证、可审计。
4. **协议无关执行**：权限的验证和执行不依赖于特定平台、区块链或中心化服务。
5. **人人、智能体、物平等**：所有参与者（人类、AI Agent、IoT设备）使用同一套身份和权限体系。
6. **默认拒绝（Deny by Default）**：任何未被显式授权的操作一律拒绝，不存在隐含权限。

## 二、协议架构

### 2.1 分层模型

```text
┌─────────────────────────────────────────────────────────┐
│                    应用层（Application）                 │
│         具体的业务逻辑、服务编排、用户体验               │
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
| 应用层 | 业务逻辑编排 | 协议底层机制 |

### 2.2 核心角色

| 角色 | 定义 | 必选 |
| --- | --- | --- |
| **权利主体（Subject）** | 持有权限的实体，可以是人、智能体或设备 | 是 |
| **权利客体（Object）** | 权限所作用的资源（数据、服务、计算资源等） | 是 |
| **权利操作（Operation）** | 对客体可执行的动作（读、写、执行、委托等） | 是 |
| **权利发行方（Issuer）** | 创建并签发权限的权威实体 | 是 |
| **权利验证方（Verifier）** | 验证权限真实性和有效性的实体 | 是 |
| **权利注册表（Registry）** | 记录权限状态的可信存储（实现方式不限） | 否* |
| **权利审计方（Auditor）** | 对权限操作进行独立审计的第三方实体 | 否 |

> *注册表为可选组件：在完全离线场景下，可通过纯密码学验证（签名链）替代注册表查询，但会丧失实时撤销能力。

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
        "type": { "enum": ["Dataset", "Service", "Compute", "Device", "Stream", "Container"] },
        "id": { "type": "string" },
        "location": { "type": "string" }
      }
    },
    "operation": {
      "type": "array",
      "items": { "enum": ["read", "write", "execute", "delete", "delegate", "revoke", "transfer", "query", "derive"] },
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

#### 6.1.5 注册表一致性（可选）

| 要求编号 | 要求 | 验证方式 |
| --- | --- | --- |
| REG-001 | 实现注册表核心接口（§3.5.2） | 各接口行为符合规范 |
| REG-002 | 支持权限状态机（§3.5.3） | 状态流转符合定义 |
| REG-003 | 支持级联撤销（§3.3.6） | 父级撤销后子级同步失效 |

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

OIP的核心创新在于**将权限从系统的附属品提升为独立可流动的数字资产**。通过标准化的权利描述语言、可验证的委托链令牌、以及去中心化的注册表，OIP让人、智能体和设备能够在遵守统一协议的基础上，实现权限的创建、流转、委托和验证——**让权利像数据一样流动，让利益像资金一样可编程**。

这不是又一个数据互操作协议，而是**互操作的元协议**——它不关心数据以什么格式存储、通过什么通道传输，它只关心一件事：**谁有权对什么做什么，以及这个权利是怎么来的**。
