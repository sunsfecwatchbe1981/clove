# 🔐 Clove SessionKey 到 OAuth Token 完整技术流程详解

## 📌 目录
1. [背景介绍](#背景介绍)
2. [核心概念](#核心概念)
3. [完整流程图](#完整流程图)
4. [详细步骤分解](#详细步骤分解)
5. [代码实现分析](#代码实现分析)
6. [安全机制解析](#安全机制解析)
7. [自动化管理](#自动化管理)
8. [实际使用示例](#实际使用示例)

---

## 背景介绍

### 什么是 SessionKey？
SessionKey (格式: `sk-ant-sid01-***`) 是 Claude.ai 网站使用的 **Cookie 认证凭证**，用于用户在浏览器中访问 claude.ai 时的身份验证。

### 为什么需要转换为 OAuth Token？
- **Claude.ai Web API** (Cookie认证): 功能受限，不支持某些高级特性
- **Claude Official API** (OAuth认证): 完整功能，支持系统消息、预填充、工具调用等
- **Claude Code** 使用的就是 OAuth 认证方式

### Clove 的创新
Clove 发现了一个关键突破点：**可以使用 Cookie 自动完成 OAuth 认证流程**，无需手动在 Claude Code 中登录！

---

## 核心概念

### 认证类型对比

| 特性 | Cookie 认证 (sessionKey) | OAuth 认证 (access_token) |
|------|-------------------------|--------------------------|
| 使用场景 | claude.ai 网页版 | Claude API / Claude Code |
| 有效期 | 长期有效（除非手动登出） | 1小时（需刷新） |
| 功能 | 受限（网页功能） | 完整（官方API功能） |
| 获取方式 | 浏览器登录后提取 | OAuth 流程 |
| 稳定性 | 中等 | 高 |

### OAuth 2.0 PKCE 流程
PKCE (Proof Key for Code Exchange) 是一种增强的 OAuth 流程，特别适用于公共客户端：

```
Client                                          Authorization Server
  |                                                       |
  |---(1) Generate code_verifier & code_challenge------->|
  |                                                       |
  |---(2) Authorization Request + code_challenge-------->|
  |                                                       |
  |<--(3) Authorization Code----------------------------|
  |                                                       |
  |---(4) Token Request + code_verifier----------------->|
  |                                                       |
  |<--(5) Access Token + Refresh Token------------------|
```

---

## 完整流程图

```
┌─────────────────────────────────────────────────────────────┐
│                    用户提供 SessionKey                        │
│              sk-ant-sid01-xxxxx...                           │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  步骤 1: 生成 PKCE 参数                                       │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ code_verifier = random(32 bytes)                     │   │
│  │ code_challenge = SHA256(code_verifier)               │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  步骤 2: 获取组织信息                                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ GET https://claude.ai/api/organizations              │   │
│  │ Header: Cookie: sessionKey=sk-ant-sid01-xxxxx        │   │
│  │                                                       │   │
│  │ Response:                                            │   │
│  │ {                                                    │   │
│  │   "uuid": "org-xxxxx",                              │   │
│  │   "capabilities": ["chat", "pro", "max"]            │   │
│  │ }                                                    │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  步骤 3: 请求授权码（关键步骤！）                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ POST https://claude.ai/v1/oauth/{org_uuid}/authorize │   │
│  │ Header: Cookie: sessionKey=sk-ant-sid01-xxxxx        │   │
│  │                                                       │   │
│  │ Body:                                                │   │
│  │ {                                                    │   │
│  │   "client_id": "9d1c250a-e61b-44d9-88ed-5944d...",  │   │
│  │   "code_challenge": "abc123...",                    │   │
│  │   "scope": "user:profile user:inference"            │   │
│  │ }                                                    │   │
│  │                                                       │   │
│  │ Response:                                            │   │
│  │ {                                                    │   │
│  │   "redirect_uri": "https://console.anthropic.com/   │   │
│  │                    oauth/code/callback?code=xyz..."  │   │
│  │ }                                                    │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  步骤 4: 交换 Token                                           │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ POST https://console.anthropic.com/v1/oauth/token    │   │
│  │                                                       │   │
│  │ Body:                                                │   │
│  │ {                                                    │   │
│  │   "code": "xyz...",                                 │   │
│  │   "code_verifier": "original_verifier",             │   │
│  │   "grant_type": "authorization_code"                │   │
│  │ }                                                    │   │
│  │                                                       │   │
│  │ Response:                                            │   │
│  │ {                                                    │   │
│  │   "access_token": "sk-ant-apik-xxxxx",             │   │
│  │   "refresh_token": "sk-ant-refrsh-xxxxx",          │   │
│  │   "expires_in": 3600                                │   │
│  │ }                                                    │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  步骤 5: 使用 Access Token 调用 Claude API                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ POST https://api.anthropic.com/v1/messages           │   │
│  │ Header: Authorization: Bearer sk-ant-apik-xxxxx      │   │
│  │                                                       │   │
│  │ 完整的 Claude API 访问权限！                          │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 详细步骤分解

### 步骤 1: 生成 PKCE 参数

#### 📍 代码位置
`app/services/oauth.py:27-39`

#### 📝 详细说明
PKCE 是一种安全增强机制，防止授权码被拦截后滥用。

#### 🔧 实现代码
```python
def _generate_pkce(self) -> Tuple[str, str]:
    """Generate PKCE verifier and challenge."""
    # 1. 生成 32 字节的随机数作为 verifier
    verifier = (
        base64.urlsafe_b64encode(secrets.token_bytes(32))
        .decode("utf-8")
        .rstrip("=")  # 移除 padding
    )

    # 2. 对 verifier 进行 SHA256 哈希，生成 challenge
    challenge = (
        base64.urlsafe_b64encode(
            hashlib.sha256(verifier.encode("utf-8")).digest()
        )
        .decode("utf-8")
        .rstrip("=")  # 移除 padding
    )

    return verifier, challenge
```

#### 📤 输出示例
```python
verifier = "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
challenge = "E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM"
```

#### 🔑 关键点
- **verifier**: 保密，只在 Token 交换时使用
- **challenge**: 公开，在授权请求时发送
- **算法**: SHA256 哈希 + Base64URL 编码
- **安全性**: 即使 challenge 被拦截，攻击者也无法伪造 verifier

---

### 步骤 2: 获取组织信息

#### 📍 代码位置
`app/services/oauth.py:81-124`

#### 📝 详细说明
使用 sessionKey (Cookie) 从 claude.ai 获取用户的组织 UUID 和账户能力。

#### 🌐 HTTP 请求详情

**请求**:
```http
GET /api/organizations HTTP/1.1
Host: claude.ai
Cookie: sessionKey=sk-ant-sid01-EXAMPLE_SESSION_KEY_REPLACE_WITH_YOUR_ACTUAL_KEY
Accept: application/json
Accept-Language: en-US,en;q=0.9
Cache-Control: no-cache
Origin: https://claude.ai
Referer: https://claude.ai/new
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
```

**响应**:
```json
[
  {
    "uuid": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Personal Workspace",
    "capabilities": ["chat", "pro"],
    "created_at": "2024-01-01T00:00:00Z",
    "settings": {}
  },
  {
    "uuid": "660e8400-e29b-41d4-a716-446655440001",
    "name": "Team Workspace",
    "capabilities": ["chat", "pro", "max"],
    "created_at": "2024-01-01T00:00:00Z",
    "settings": {}
  }
]
```

#### 🔧 实现代码
```python
async def get_organization_info(self, cookie: str) -> Tuple[str, List[str]]:
    """Get organization UUID and capabilities."""
    url = f"{settings.claude_ai_url.encoded_string().rstrip('/')}/api/organizations"
    headers = self._build_headers(cookie)

    try:
        response = await self._request("GET", url, headers=headers)
        org_data = await response.json()

        if org_data and isinstance(org_data, list):
            organization_uuid = None
            max_capabilities = []

            # 遍历所有组织，找到能力最多的那个
            for org in org_data:
                if "uuid" in org and "capabilities" in org:
                    capabilities = org.get("capabilities", [])

                    # 必须有 chat 能力
                    if "chat" not in capabilities:
                        continue

                    # 选择能力最多的组织
                    if len(capabilities) > len(max_capabilities):
                        organization_uuid = org.get("uuid")
                        max_capabilities = capabilities

            if organization_uuid:
                logger.info(
                    f"Found organization UUID: {organization_uuid}, "
                    f"capabilities: {max_capabilities}"
                )
                return organization_uuid, max_capabilities

            raise OrganizationInfoError(
                reason="No valid organization found with chat capabilities"
            )

    except Exception as e:
        logger.error(f"Error getting organization UUID: {e}")
        raise OrganizationInfoError(reason=str(e))
```

#### 📤 输出示例
```python
organization_uuid = "660e8400-e29b-41d4-a716-446655440001"
capabilities = ["chat", "pro", "max"]
```

#### 🔑 关键点
- **选择策略**: 选择能力最多的组织（优先 max > pro > free）
- **必要条件**: 组织必须有 `chat` 能力
- **错误处理**: Cookie 无效会返回 403 错误

---

### 步骤 3: 请求授权码（核心步骤）

#### 📍 代码位置
`app/services/oauth.py:126-192`

#### 📝 详细说明
这是整个流程的**最关键步骤**！使用 Cookie 向 claude.ai 的 OAuth 端点发起授权请求，自动获取授权码。

#### 🌐 HTTP 请求详情

**请求**:
```http
POST /v1/oauth/660e8400-e29b-41d4-a716-446655440001/authorize HTTP/1.1
Host: claude.ai
Cookie: sessionKey=sk-ant-sid01-EXAMPLE_SESSION_KEY_REPLACE_WITH_YOUR_ACTUAL_KEY
Content-Type: application/json
Accept: application/json
Origin: https://claude.ai
Referer: https://claude.ai/new
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36

{
  "response_type": "code",
  "client_id": "9d1c250a-e61b-44d9-88ed-5944d1962f5e",
  "organization_uuid": "660e8400-e29b-41d4-a716-446655440001",
  "redirect_uri": "https://console.anthropic.com/oauth/code/callback",
  "scope": "user:profile user:inference",
  "state": "random_state_string_abc123xyz",
  "code_challenge": "E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM",
  "code_challenge_method": "S256"
}
```

**响应**:
```json
{
  "redirect_uri": "https://console.anthropic.com/oauth/code/callback?code=auth_code_abc123xyz789&state=random_state_string_abc123xyz"
}
```

#### 🔧 实现代码
```python
async def authorize_with_cookie(
    self, cookie: str, organization_uuid: str
) -> Tuple[str, str]:
    """
    Use Cookie to automatically get authorization code.
    Returns: (authorization code, verifier)
    """
    # 1. 生成 PKCE 参数
    verifier, challenge = self._generate_pkce()

    # 2. 生成随机 state（防止 CSRF 攻击）
    state = (
        base64.urlsafe_b64encode(secrets.token_bytes(32))
        .decode("utf-8")
        .rstrip("=")
    )

    # 3. 构建授权请求 URL
    authorize_url = settings.oauth_authorize_url.format(
        organization_uuid=organization_uuid
    )
    # 结果: https://claude.ai/v1/oauth/{org_uuid}/authorize

    # 4. 构建请求 payload
    payload = {
        "response_type": "code",
        "client_id": settings.oauth_client_id,  # Claude Code 的 client ID
        "organization_uuid": organization_uuid,
        "redirect_uri": settings.oauth_redirect_uri,
        "scope": "user:profile user:inference",
        "state": state,
        "code_challenge": challenge,  # PKCE challenge
        "code_challenge_method": "S256",  # SHA256 算法
    }

    # 5. 设置 headers（包含 Cookie）
    headers = self._build_headers(cookie)
    headers["Content-Type"] = "application/json"

    # 6. 发送请求
    logger.debug(f"Requesting authorization from: {authorize_url}")
    response = await self._request(
        "POST", authorize_url, json=payload, headers=headers
    )

    # 7. 解析响应
    auth_response = await response.json()
    redirect_uri = auth_response.get("redirect_uri")

    if not redirect_uri:
        logger.error("No redirect_uri in authorization response")
        raise CookieAuthorizationError(reason="No redirect URI found in response")

    logger.info(f"Got redirect URI: {redirect_uri}")

    # 8. 从 redirect_uri 中提取授权码
    parsed_url = urlparse(redirect_uri)
    query_params = parse_qs(parsed_url.query)

    if "code" not in query_params:
        logger.error("No authorization code in redirect_uri")
        raise CookieAuthorizationError(
            reason="No authorization code found in response"
        )

    auth_code = query_params["code"][0]
    response_state = query_params.get("state", [None])[0]

    logger.info(f"Extracted authorization code: {auth_code[:20]}...")

    # 9. 组合完整的授权码（包含 state）
    if response_state:
        full_code = f"{auth_code}#{response_state}"
    else:
        full_code = auth_code

    return full_code, verifier
```

#### 📤 输出示例
```python
full_code = "auth_code_abc123xyz789#random_state_string_abc123xyz"
verifier = "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
```

#### 🔑 关键参数解析

| 参数 | 值 | 说明 |
|------|-----|------|
| `client_id` | `9d1c250a-e61b-44d9-88ed-5944d1962f5e` | **Claude Code 官方 Client ID** |
| `scope` | `user:profile user:inference` | 请求的权限范围 |
| `code_challenge` | SHA256(verifier) | PKCE challenge |
| `code_challenge_method` | `S256` | SHA256 算法 |
| `redirect_uri` | `https://console.anthropic.com/oauth/code/callback` | 授权回调地址 |
| `state` | 随机字符串 | 防止 CSRF 攻击 |

#### 💡 为什么这步能成功？
关键在于：
1. **Cookie 认证**: 请求带有有效的 sessionKey，证明用户已登录
2. **Claude Code Client ID**: 使用官方 Client ID，被 Anthropic 信任
3. **自动授权**: 因为用户已登录，claude.ai 自动批准授权请求

这等同于用户在 Claude Code 中点击"授权"按钮，但完全自动化！

---

### 步骤 4: 交换 Access Token

#### 📍 代码位置
`app/services/oauth.py:194-236`

#### 📝 详细说明
使用授权码和 PKCE verifier 向 Anthropic 的 Token 端点交换 Access Token 和 Refresh Token。

#### 🌐 HTTP 请求详情

**请求**:
```http
POST /v1/oauth/token HTTP/1.1
Host: console.anthropic.com
Content-Type: application/json

{
  "code": "auth_code_abc123xyz789",
  "grant_type": "authorization_code",
  "client_id": "9d1c250a-e61b-44d9-88ed-5944d1962f5e",
  "redirect_uri": "https://console.anthropic.com/oauth/code/callback",
  "code_verifier": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "state": "random_state_string_abc123xyz"
}
```

**响应**:
```json
{
  "access_token": "sk-ant-apik01-abc123xyz789...",
  "refresh_token": "sk-ant-refrsh01-def456uvw012...",
  "expires_in": 3600,
  "token_type": "Bearer",
  "scope": "user:profile user:inference"
}
```

#### 🔧 实现代码
```python
async def exchange_token(self, code: str, verifier: str) -> Dict:
    """Exchange authorization code for access token."""
    # 1. 分离授权码和 state
    parts = code.split("#")
    auth_code = parts[0]
    state = parts[1] if len(parts) > 1 else None

    # 2. 构建请求数据
    data = {
        "code": auth_code,
        "grant_type": "authorization_code",
        "client_id": settings.oauth_client_id,
        "redirect_uri": settings.oauth_redirect_uri,
        "code_verifier": verifier,  # 关键！PKCE 验证
    }

    if state:
        data["state"] = state

    try:
        # 3. 发送 Token 交换请求
        response = await self._request(
            "POST",
            settings.oauth_token_url,  # https://console.anthropic.com/v1/oauth/token
            json=data,
            headers={"Content-Type": "application/json"},
        )

        # 4. 解析响应
        token_data = await response.json()

        # 5. 验证响应完整性
        if (
            "access_token" not in token_data
            or "refresh_token" not in token_data
            or "expires_in" not in token_data
        ):
            logger.error("Invalid token response received")
            raise OAuthExchangeError(reason="Invalid token response")

        return token_data

    except AppError as e:
        raise e

    except Exception as e:
        logger.error(f"Error exchanging token: {e}")
        raise OAuthExchangeError(reason=str(e))
```

#### 📤 输出示例
```python
{
    "access_token": "sk-ant-apik01-abc123xyz789def456...",
    "refresh_token": "sk-ant-refrsh01-uvw012ghi345jkl678...",
    "expires_in": 3600,
    "token_type": "Bearer"
}
```

#### 🔑 PKCE 验证流程
```
服务器端验证:
1. 接收 code_verifier
2. 计算 SHA256(code_verifier)
3. 与之前存储的 code_challenge 比较
4. 如果匹配，发放 Token
5. 如果不匹配，拒绝请求
```

这确保了只有拥有原始 verifier 的客户端才能完成 Token 交换！

---

### 步骤 5: 使用 Access Token 调用 API

#### 📍 代码位置
`app/processors/claude_ai/claude_api_processor.py:215-222`

#### 📝 详细说明
使用获得的 Access Token 调用 Claude 官方 API，享受完整功能。

#### 🌐 HTTP 请求详情

**请求**:
```http
POST /v1/messages HTTP/1.1
Host: api.anthropic.com
Authorization: Bearer sk-ant-apik01-abc123xyz789def456...
anthropic-beta: oauth-2025-04-20
anthropic-version: 2023-06-01
Content-Type: application/json

{
  "model": "claude-opus-4-20250514",
  "messages": [
    {
      "role": "user",
      "content": "Hello, Claude!"
    }
  ],
  "max_tokens": 1024,
  "system": "You are Claude Code, Anthropic's official CLI for Claude."
}
```

**响应**:
```json
{
  "id": "msg_01XYZ...",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Hello! I'm Claude Code..."
    }
  ],
  "model": "claude-opus-4-20250514",
  "usage": {
    "input_tokens": 15,
    "output_tokens": 50
  }
}
```

#### 🔧 实现代码
```python
def _prepare_headers(self, access_token: str) -> Dict[str, str]:
    """Prepare headers for Claude API request."""
    return {
        "Authorization": f"Bearer {access_token}",
        "anthropic-beta": "oauth-2025-04-20",  # OAuth beta 标识
        "anthropic-version": "2023-06-01",
        "Content-Type": "application/json",
    }

async def process(self, context: ClaudeAIContext) -> ClaudeAIContext:
    # 1. 获取账户（优先使用 OAuth 账户）
    account = await account_manager.get_account_for_oauth(
        is_max=True if (context.messages_api_request.model in settings.max_models) else None
    )

    with account:
        # 2. 准备请求
        request_json = context.messages_api_request.model_dump_json(exclude_none=True)
        headers = self._prepare_headers(account.oauth_token.access_token)

        # 3. 创建 HTTP 会话
        session = create_session(
            proxy=settings.proxy_url,
            timeout=settings.request_timeout,
            impersonate="chrome",
            follow_redirects=False,
        )

        # 4. 发送请求
        response = await self._request_messages_api(
            session, request_json, headers
        )

        # 5. 处理响应
        if response.status_code == 429:
            # 速率限制
            raise ClaudeRateLimitedError(resets_at=account.resets_at)

        if response.status_code >= 400:
            # 错误处理
            error_data = await response.json()
            raise ClaudeHttpError(...)

        # 6. 流式返回结果
        async def stream_response():
            async for chunk in response.aiter_bytes():
                yield chunk
            await session.close()

        context.response = StreamingResponse(
            stream_response(),
            status_code=response.status_code,
            headers=filtered_headers,
        )
```

#### 🔑 关键 Header 说明

| Header | 值 | 说明 |
|--------|-----|------|
| `Authorization` | `Bearer {access_token}` | OAuth 访问令牌 |
| `anthropic-beta` | `oauth-2025-04-20` | 表明使用 OAuth 认证 |
| `anthropic-version` | `2023-06-01` | API 版本 |

#### ✨ 与 Claude Code 完全相同
此时的 API 调用方式与 Claude Code 完全一致，享受：
- ✅ 完整的系统消息支持
- ✅ 预填充功能
- ✅ 扩展思考（Extended Thinking）
- ✅ 工具调用（Tool Use）
- ✅ 更高的速率限制
- ✅ 更稳定的服务

---

## 代码实现分析

### 类关系图

```
┌─────────────────────────────────────────────────────────────┐
│                    OAuthAuthenticator                        │
│  (app/services/oauth.py)                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ - _generate_pkce()                                   │   │
│  │ - get_organization_info()                            │   │
│  │ - authorize_with_cookie()                            │   │
│  │ - exchange_token()                                   │   │
│  │ - refresh_access_token()                             │   │
│  │ - authenticate_account()                             │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────┬───────────────────────────────────────┘
                      │ 使用
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                    AccountManager                            │
│  (app/services/account.py)                                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ - add_account()                                      │   │
│  │ - get_account_for_oauth()                            │   │
│  │ - _attempt_oauth_authentication()    (自动升级)      │   │
│  │ - _refresh_account_token()           (自动刷新)      │   │
│  │ - _task_loop()                       (后台任务)      │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────┬───────────────────────────────────────┘
                      │ 管理
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                        Account                               │
│  (app/core/account.py)                                      │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ - organization_uuid: str                             │   │
│  │ - cookie_value: Optional[str]                        │   │
│  │ - oauth_token: Optional[OAuthToken]                  │   │
│  │ - auth_type: AuthType                                │   │
│  │ - status: AccountStatus                              │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────┬───────────────────────────────────────┘
                      │ 使用
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                  ClaudeAPIProcessor                          │
│  (app/processors/claude_ai/claude_api_processor.py)        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ - process()                                          │   │
│  │ - _prepare_headers()                                 │   │
│  │ - _request_messages_api()                            │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 状态机模型

```
┌─────────────────┐
│  COOKIE_ONLY    │ ← 初始状态（仅有 Cookie）
└────────┬────────┘
         │
         │ 自动尝试 OAuth 认证
         │ (后台异步)
         ▼
    ┌─────────┐
    │  BOTH   │ ← 成功获得 OAuth Token
    └────┬────┘
         │
         ├─→ Token 刷新成功 → 保持 BOTH
         │
         └─→ Token 刷新失败 → 降级到 COOKIE_ONLY

┌─────────────────┐
│  OAUTH_ONLY     │ ← 仅提供 OAuth Token（如手动认证）
└────────┬────────┘
         │
         └─→ Token 刷新失败 → INVALID (账户失效)

┌─────────────────┐
│  VALID          │ ← 账户可用
└────────┬────────┘
         │
         ├─→ 速率限制 → RATE_LIMITED (等待重置)
         │
         └─→ 认证失败 → INVALID (账户失效)
```

---

## 安全机制解析

### 1. PKCE (Proof Key for Code Exchange)

#### 原理
```
攻击场景（无 PKCE）:
1. 攻击者拦截授权码
2. 攻击者使用授权码换取 Token
3. 攻击成功

防御（有 PKCE）:
1. 攻击者拦截授权码
2. 攻击者使用授权码换取 Token (但没有 code_verifier)
3. 服务器验证失败，拒绝请求
4. 攻击失败
```

#### 数学原理
```
verifier: 随机 32 字节
challenge = BASE64URL(SHA256(verifier))

服务器验证:
received_challenge == BASE64URL(SHA256(received_verifier))
```

SHA256 是单向函数，从 challenge 无法推导出 verifier。

### 2. State 参数（CSRF 防护）

#### 原理
```
攻击场景（无 State）:
1. 攻击者构造恶意授权链接
2. 用户点击并授权
3. 授权码发送到攻击者的回调
4. 攻击成功

防御（有 State）:
1. 客户端生成随机 state
2. 授权请求包含 state
3. 授权响应必须返回相同的 state
4. 客户端验证 state 是否匹配
5. 不匹配则拒绝
```

### 3. Cookie 安全

#### sessionKey 的特性
- **HttpOnly**: 无法通过 JavaScript 访问（防止 XSS）
- **Secure**: 仅通过 HTTPS 传输（防止中间人攻击）
- **SameSite**: 防止 CSRF 攻击

#### Clove 的处理
```python
headers = {
    "Cookie": cookie_value,  # 直接使用用户提供的 Cookie
    "User-Agent": "Mozilla/5.0...",  # 伪装成浏览器
    "Origin": "https://claude.ai",
    "Referer": "https://claude.ai/new",
}
```

模拟真实浏览器请求，通过 Cloudflare 保护。

### 4. Token 安全存储

#### 存储结构
```python
@dataclass
class OAuthToken:
    access_token: str      # 访问令牌（1小时有效）
    refresh_token: str     # 刷新令牌（长期有效）
    expires_at: float      # 过期时间戳
```

#### 持久化存储
```json
{
  "organization_uuid": {
    "oauth_token": {
      "access_token": "sk-ant-apik01-...",
      "refresh_token": "sk-ant-refrsh01-...",
      "expires_at": 1704067200.0
    }
  }
}
```

存储在 `~/.clove/data/accounts.json`，文件权限应设置为 `600`（仅所有者可读写）。

---

## 自动化管理

### 1. 自动 OAuth 升级

#### 触发时机
```python
# app/services/account.py:122-124
if auth_type == AuthType.COOKIE_ONLY:
    # 用户只提供了 Cookie，后台自动尝试获取 OAuth Token
    asyncio.create_task(self._attempt_oauth_authentication(account))
```

#### 流程
```
用户添加账户 (仅 Cookie)
    ↓
创建 COOKIE_ONLY 账户
    ↓
后台任务启动
    ↓
执行完整 OAuth 流程
    ↓
成功 → 升级到 BOTH
    ↓
失败 → 保持 COOKIE_ONLY
```

### 2. 自动 Token 刷新

#### 检查逻辑
```python
# app/services/account.py:350-362
async def _check_and_refresh_accounts(self) -> None:
    """Check and refresh expired/expiring tokens."""
    current_timestamp = datetime.now(UTC).timestamp()

    for account in self._accounts.values():
        if (
            account.auth_type in [AuthType.OAUTH_ONLY, AuthType.BOTH]
            and account.oauth_token
            and account.oauth_token.refresh_token
            and account.oauth_token.expires_at
        ):
            # 如果 Token 在 5 分钟内过期，触发刷新
            if account.oauth_token.expires_at - current_timestamp < 300:
                asyncio.create_task(self._refresh_account_token(account))
```

#### 刷新请求
```http
POST /v1/oauth/token HTTP/1.1
Host: console.anthropic.com
Content-Type: application/json

{
  "grant_type": "refresh_token",
  "refresh_token": "sk-ant-refrsh01-...",
  "client_id": "9d1c250a-e61b-44d9-88ed-5944d1962f5e"
}
```

#### 刷新响应
```json
{
  "access_token": "sk-ant-apik01-new...",
  "refresh_token": "sk-ant-refrsh01-new...",
  "expires_in": 3600
}
```

注意：刷新后会获得**新的 refresh_token**，旧的失效。

### 3. 速率限制恢复

#### 检查逻辑
```python
# app/services/account.py:333-348
async def _check_and_recover_accounts(self) -> None:
    """Check and recover rate-limited accounts."""
    current_time = datetime.now(UTC)

    for account in self._accounts.values():
        # 检查速率限制账户
        if (
            account.status == AccountStatus.RATE_LIMITED
            and account.resets_at
            and current_time >= account.resets_at
        ):
            # 重置时间到了，恢复账户
            account.status = AccountStatus.VALID
            account.resets_at = None
            logger.info(f"Recovered rate-limited account: {account.organization_uuid[:8]}...")
```

#### 状态转换
```
VALID → (429 错误) → RATE_LIMITED (设置 resets_at)
    ↓
等待重置时间
    ↓
RATE_LIMITED → (时间到) → VALID (清除 resets_at)
```

### 4. 后台任务循环

#### 主循环
```python
# app/services/account.py:320-331
async def _task_loop(self) -> None:
    """Background loop for AccountManager."""
    while True:
        try:
            # 恢复速率限制账户
            await self._check_and_recover_accounts()

            # 刷新即将过期的 Token
            await self._check_and_refresh_accounts()

        except asyncio.CancelledError:
            break

        except Exception as e:
            logger.error(f"Error in task loop: {e}")

        finally:
            # 默认每 60 秒检查一次
            await asyncio.sleep(self._account_task_interval)
```

#### 启动与停止
```python
# 应用启动时
await account_manager.start_task()

# 应用关闭时
await account_manager.stop_task()
```

---

## 实际使用示例

### 示例 1: 基础使用流程

```python
import asyncio
from app.services.account import account_manager

async def main():
    # 1. 添加账户（仅提供 Cookie）
    sessionKey = "sk-ant-sid01-EXAMPLE_SESSION_KEY_REPLACE_WITH_YOUR_ACTUAL_KEY"

    account = await account_manager.add_account(
        cookie_value=sessionKey
    )

    print(f"账户已添加: {account.organization_uuid}")
    print(f"认证类型: {account.auth_type}")  # 输出: COOKIE_ONLY
    print(f"能力: {account.capabilities}")    # 输出: ['chat', 'pro']

    # 2. 等待自动 OAuth 认证完成（后台进行）
    await asyncio.sleep(5)

    # 3. 检查账户状态
    print(f"认证类型: {account.auth_type}")  # 输出: BOTH
    print(f"有 OAuth Token: {account.oauth_token is not None}")  # 输出: True

    # 4. 使用账户调用 API
    # （实际使用时通过 ClaudeAPIProcessor）

if __name__ == "__main__":
    asyncio.run(main())
```

### 示例 2: 手动完成完整流程

```python
from app.services.oauth import oauth_authenticator

async def manual_oauth_flow():
    sessionKey = "sk-ant-sid01-..."

    # 步骤 1: 获取组织信息
    org_uuid, capabilities = await oauth_authenticator.get_organization_info(sessionKey)
    print(f"组织 UUID: {org_uuid}")
    print(f"能力: {capabilities}")

    # 步骤 2: 获取授权码
    auth_code, verifier = await oauth_authenticator.authorize_with_cookie(
        sessionKey, org_uuid
    )
    print(f"授权码: {auth_code[:30]}...")
    print(f"Verifier: {verifier[:30]}...")

    # 步骤 3: 交换 Token
    token_data = await oauth_authenticator.exchange_token(auth_code, verifier)
    print(f"Access Token: {token_data['access_token'][:30]}...")
    print(f"Refresh Token: {token_data['refresh_token'][:30]}...")
    print(f"过期时间: {token_data['expires_in']} 秒")

    return token_data

if __name__ == "__main__":
    import asyncio
    asyncio.run(manual_oauth_flow())
```

### 示例 3: 使用 Access Token 调用 API

```python
import anthropic

# 使用 Clove 代理
client = anthropic.Anthropic(
    base_url="http://localhost:5201",
    api_key="your-api-key"  # 在 Clove 管理界面创建
)

# 调用 API（底层使用 OAuth Token）
response = client.messages.create(
    model="claude-opus-4-20250514",
    messages=[
        {"role": "user", "content": "解释量子纠缠"}
    ],
    max_tokens=1024,
    system="你是一位物理学教授"
)

print(response.content[0].text)
```

### 示例 4: cURL 测试

```bash
# 使用 Clove 代理调用 Claude API
curl -X POST http://localhost:5201/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: your-api-key" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-opus-4-20250514",
    "messages": [
      {
        "role": "user",
        "content": "Hello, Claude!"
      }
    ],
    "max_tokens": 1024
  }'
```

### 示例 5: 监控账户状态

```python
async def monitor_accounts():
    while True:
        status = await account_manager.get_status()

        print(f"总账户: {status['total_accounts']}")
        print(f"可用账户: {status['valid_accounts']}")
        print(f"速率限制: {status['rate_limited_accounts']}")
        print(f"无效账户: {status['invalid_accounts']}")
        print(f"活动会话: {status['active_sessions']}")

        for account_info in status['accounts']:
            print(f"\n账户: {account_info['organization_uuid']}")
            print(f"  状态: {account_info['status']}")
            print(f"  认证类型: {account_info['auth_type']}")
            print(f"  会话数: {account_info['sessions']}")
            print(f"  有 OAuth: {account_info['has_oauth']}")

        await asyncio.sleep(60)

if __name__ == "__main__":
    import asyncio
    asyncio.run(monitor_accounts())
```

---

## 配置说明

### 环境变量配置

```bash
# .env 文件

# OAuth 相关配置（通常不需要修改）
OAUTH_CLIENT_ID=9d1c250a-e61b-44d9-88ed-5944d1962f5e
OAUTH_AUTHORIZE_URL=https://claude.ai/v1/oauth/{organization_uuid}/authorize
OAUTH_TOKEN_URL=https://console.anthropic.com/v1/oauth/token
OAUTH_REDIRECT_URI=https://console.anthropic.com/oauth/code/callback

# Cookie 配置
COOKIES=sessionKey=sk-ant-sid01-...,sessionKey=sk-ant-sid01-...

# 账户管理配置
ACCOUNT_TASK_INTERVAL=60  # Token 刷新检查间隔（秒）
MAX_SESSIONS_PER_COOKIE=3  # 每个账户最大并发会话数

# API 配置
CLAUDE_AI_URL=https://claude.ai
CLAUDE_API_BASEURL=https://api.anthropic.com

# 代理配置（可选）
PROXY_URL=http://proxy.example.com:8080
```

### 运行时配置

```python
# 配置文件: ~/.clove/data/config.json
{
  "account_task_interval": 60,
  "max_sessions_per_cookie": 3,
  "request_timeout": 60,
  "oauth_client_id": "9d1c250a-e61b-44d9-88ed-5944d1962f5e"
}
```

---

## 常见问题

### Q1: sessionKey 从哪里获取？

**答**:
1. 打开浏览器，访问 https://claude.ai
2. 登录你的 Claude 账户
3. 打开浏览器开发者工具（F12）
4. 切换到 "Application" 或 "存储" 标签
5. 找到 Cookies → https://claude.ai
6. 复制 `sessionKey` 的值

### Q2: OAuth 认证失败怎么办？

**答**:
- 检查 Cookie 是否有效（在浏览器中能否正常使用）
- 检查网络连接（是否能访问 claude.ai）
- 查看日志输出，确认具体错误
- Clove 会自动降级到网页反代模式，不影响使用

### Q3: Token 多久过期？

**答**:
- **Access Token**: 1 小时
- **Refresh Token**: 长期有效（除非被撤销）
- Clove 会在 Token 过期前 5 分钟自动刷新

### Q4: 可以同时使用多个账户吗？

**答**:
可以！Clove 支持多账户负载均衡：
```bash
COOKIES=sessionKey=account1...,sessionKey=account2...,sessionKey=account3...
```

### Q5: OAuth Token 存储在哪里？

**答**:
- 文件路径: `~/.clove/data/accounts.json`
- 格式: JSON
- 权限: 建议设置为 `600`（仅所有者可读写）

### Q6: 如何验证 OAuth 认证成功？

**答**:
```python
# 方法 1: 查看日志
# 成功: "Successfully authenticated account with OAuth: org-xxxxx..."

# 方法 2: 检查账户状态
status = await account_manager.get_status()
for account in status['accounts']:
    print(f"有 OAuth: {account['has_oauth']}")
    print(f"认证类型: {account['auth_type']}")  # 应该是 'both' 或 'oauth_only'
```

---

## 总结

### 核心流程回顾

```
sessionKey → 组织信息 → 授权码 → Access Token → Claude API
   (Cookie)     (UUID)     (code)    (Bearer)      (完整功能)
```

### 技术亮点

1. **完全自动化**: 用户只需提供 Cookie，其余全部自动完成
2. **PKCE 安全**: 防止授权码被拦截滥用
3. **智能管理**: 自动刷新 Token、恢复速率限制账户
4. **负载均衡**: 多账户智能分配
5. **优雅降级**: OAuth 失败自动切换到网页反代

### 创新点

- **首个支持 OAuth 的 Claude 反向代理**
- **复用 Claude Code 官方 Client ID**
- **完全自动化的 OAuth 流程**
- **双模式认证系统**

### 实际价值

- ✅ 访问完整的 Claude API 功能
- ✅ 更高的稳定性和性能
- ✅ 更好的速率限制
- ✅ 与 Claude Code 完全一致的体验

---

## 附录

### A. OAuth 端点汇总

| 端点 | URL | 用途 |
|------|-----|------|
| 组织信息 | `https://claude.ai/api/organizations` | 获取 UUID 和能力 |
| 授权 | `https://claude.ai/v1/oauth/{org_uuid}/authorize` | 获取授权码 |
| Token 交换 | `https://console.anthropic.com/v1/oauth/token` | 换取 Token |
| Claude API | `https://api.anthropic.com/v1/messages` | 调用模型 |

### B. Token 格式

```
sessionKey:    sk-ant-sid01-{base64_encoded_data}
access_token:  sk-ant-apik01-{base64_encoded_data}
refresh_token: sk-ant-refrsh01-{base64_encoded_data}
```

### C. Scope 权限说明

| Scope | 权限 |
|-------|------|
| `user:profile` | 访问用户资料信息 |
| `user:inference` | 执行 AI 推理（调用模型） |

### D. 错误码参考

| 状态码 | 含义 | 处理方式 |
|-------|------|---------|
| 200 | 成功 | 正常处理 |
| 400 | 请求错误 | 检查参数 |
| 401 | 未授权 | Token 无效或过期 |
| 403 | 禁止访问 | Cookie 无效或 IP 被封 |
| 429 | 速率限制 | 等待重置时间 |
| 500 | 服务器错误 | 重试请求 |

---

**文档版本**: 1.0
**最后更新**: 2025-11-05
**作者**: Claude Code Analysis Team
