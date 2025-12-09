# EXACG OpenAI Compatible Image Gateway (Cloudflare Worker) 🚀🖼️

一个部署在 **Cloudflare Worker** 上的 **OpenAI 兼容图像生成网关** ✨
它会把梦羽 AI 绘图服务（`https://sd.exacg.cc/api/v1/generate_image`）封装成标准的 OpenAI 接口：

- `GET /v1/models` ✅
- `POST /v1/chat/completions` ✅

因此你可以像调用 OpenAI 一样调用它，兼容大部分 **OpenAI SDK / 工具 / GPTs Custom API**（如 Cherry Studio 等）🎨

---

## 🌟 部署模式

本项目提供两种部署模式，请根据使用场景选择：

### 🔹 Single-User Mode（当前分支：`single-user`）

**适用场景：** 个人使用、简化部署、无需网关层保护

**特点：**
- ✅ 无需配置 Worker Secrets
- ✅ 所有参数通过请求传递（API Key、增强配置等）
- ✅ 支持所有 17 种 SD 模型（通过 `model_index` 参数）
- ✅ 客户端直接提供 SD API Key
- ⚠️ API Key 暴露给客户端（单用户场景可接受）

**快速开始：** 见下方 [Single-User 模式部署](#single-user-模式部署)

### 🔹 Multi-User Gateway Mode（主分支：`main`）

**适用场景：** 多用户共享、API Key 保护、生产环境

**特点：**
- ✅ Worker Secrets 保护上游 SD API Key
- ✅ 网关层 API Key 鉴权
- ✅ 固定模型索引（model_index: 5）
- ✅ 增强参数通过环境变量配置
- 🔒 客户端无法直接访问 SD API Key

**文档：** 切换到 `main` 分支查看完整文档

---

## ✨ 功能特性（Single-User 模式）

- ✅ **OpenAI `v1/chat/completions` 协议兼容**（当前仅支持非流式 `stream: false`）
- ✅ 支持 `GET /v1/models`，返回唯一模型：`"EXACG"`
- ✅ **🆕 支持所有 17 种 SD 模型**：通过 `model_index` 参数（0-16）选择模型
- ✅ **🆕 AI Prompt 增强**：自动将简单描述扩展为专业的图像生成提示词（可选）
- ✅ 自动从 `prompt` 中识别比例：`1:1 / 1:2 / 3:2 / 3:4 / 16:9 / 9:16`（需包含"比例"或"ratio"触发词）
- ✅ 每次请求默认使用随机 `seed`（除非客户端显式指定），避免重复画面
- ✅ 自动将结果封装为 **Markdown 图片**：客户端直接渲染 `![alt](url)` 即可
- ✅ **🆕 透明化展示**：返回内容包含原始输入、增强后的 prompt、比例和分辨率信息
- ✅ **🆕 无需 Worker Secrets**：所有配置通过请求参数传递
- ✅ 已开启 CORS，可在浏览器 / 前端直接调用

---

## 🧱 架构说明（Single-User 模式）

```text
Client (OpenAI style)
        |
        |  Authorization: Bearer <SD_API_KEY>
        |  POST /v1/chat/completions
        |  { model_index: 5, enhance_api_key: "...", ... }
        v
[ Cloudflare Worker ]
        |
        |  (可选) 调用 LLM 增强 prompt
        |
        |  POST https://sd.exacg.cc/api/v1/generate_image
        |  Authorization: Bearer <SD_API_KEY>
        v
   梦羽 API 服务
```

**关键变更：**
- 客户端 Authorization 头中的 API Key **直接用作上游 SD API Key**
- 无中间层验证，客户端需自行保管 SD_API_KEY
- 增强参数（`enhance_api_key`、`enhance_base_url`、`enhance_model`）通过请求 body 传递

---

## 🚀 Single-User 模式部署

### 方式 1：Cloudflare Dashboard 部署（推荐）

1. 进入 Cloudflare Dashboard → **Workers & Pages → Create Worker**
2. 将 `work.js` 内容复制到编辑器
3. 点击 **Deploy** 一键部署 ✅
4. **无需配置 Secrets**（所有参数通过请求传递）

部署完成后，你会得到一个类似：
```
https://your-worker-name.your-subdomain.workers.dev
```
的域名。

### 方式 2：Wrangler CLI 部署

```bash
# 安装 wrangler
npm install -g wrangler

# 登录 Cloudflare
wrangler login

# 部署
wrangler deploy
```

---

## 📡 API 说明（Single-User 模式）

### 1. 列出模型：`GET /v1/models` 📜

**请求：**
```bash
curl https://your-worker.workers.dev/v1/models
```

**响应示例：**
```json
{
  "object": "list",
  "data": [
    {
      "id": "EXACG",
      "object": "model",
      "created": 1730800000,
      "owned_by": "sd-exacg-gateway"
    }
  ]
}
```

---

### 2. 生成图片：`POST /v1/chat/completions` 🎨

**必需字段：**

- **Header：**
  - `Authorization: Bearer <YOUR_SD_API_KEY>` ⚠️ 使用你的真实 SD API Key

- **Body：**
  - `model`: 必须为 `"EXACG"`
  - `messages`: OpenAI Chat 风格的消息数组（取最后一个 `role: "user"` 作为 prompt）

**可选字段：**

- **🆕 模型选择：**
  - `model_index`: 整数（0-16），对应 17 种 SD 模型，默认 `5`
  - 参考 `exacg_API_info.md` 查看模型列表

- **🆕 Prompt 增强控制：**
  - `enhance_api_key`: LLM API Key（如 OpenAI API Key）
  - `enhance_base_url`: LLM 端点（默认 `https://api.openai.com/v1`）
  - `enhance_model`: 模型名称（默认 `gpt-4o-mini`）
  - 在 prompt 末尾添加 `no-enhance` 可跳过增强

- **分辨率控制：**
  - 在 prompt 中写 `比例 16:9` 或 `ratio 16:9`（需触发词）
  - 或直接传 `width` 和 `height` 参数

- **其他参数：**
  - `cfg`: 浮点数，默认 `7.0`
  - `seed`: 数值，不传则随机
  - `negative_prompt`: 负面提示词（字符串）

---

#### 🌈 请求示例 1：基础生成（无增强）

```bash
curl https://your-worker.workers.dev/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_SD_API_KEY" \
  -d '{
    "model": "EXACG",
    "messages": [
      { "role": "user", "content": "一只可爱的小狗" }
    ],
    "model_index": 5
  }'
```

→ 使用默认模型（index 5），无 prompt 增强，默认分辨率 2048x2048

---

#### 🎨 请求示例 2：启用 Prompt 增强

```bash
curl https://your-worker.workers.dev/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_SD_API_KEY" \
  -d '{
    "model": "EXACG",
    "messages": [
      { "role": "user", "content": "一只猫在看书" }
    ],
    "model_index": 5,
    "enhance_api_key": "sk-your-openai-key",
    "enhance_base_url": "https://api.openai.com/v1",
    "enhance_model": "gpt-4o-mini"
  }'
```

→ LLM 会将简单描述扩展为专业 prompt，并建议最佳比例

---

#### 📐 请求示例 3：指定比例 + 模型

```bash
curl https://your-worker.workers.dev/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_SD_API_KEY" \
  -d '{
    "model": "EXACG",
    "messages": [
      { "role": "user", "content": "未来城市，比例 16:9" }
    ],
    "model_index": 10,
    "cfg": 8.5,
    "seed": 42
  }'
```

→ 使用模型 10，锁定 16:9 比例（2048x1152），固定 seed

---

#### 📦 响应示例

```json
{
  "id": "chatcmpl-xxxx",
  "object": "chat.completion",
  "created": 1730800000,
  "model": "EXACG",
  "choices": [
    {
      "index": 0,
      "finish_reason": "stop",
      "message": {
        "role": "assistant",
        "content": "![A fluffy adorable puppy](https://.../image.webp)\n\n---\n**📝 Prompt:**\n一只可爱的小狗\n\n**🎨 Aspect Ratio:** 1:1\n**📐 Resolution:** 2048×2048"
      }
    }
  ],
  "usage": {
    "prompt_tokens": 0,
    "completion_tokens": 0,
    "total_tokens": 0
  }
}
```

---

## 🧰 与 OpenAI SDK 一起使用

```bash
npm install openai
```

```js
import OpenAI from 'openai';

const client = new OpenAI({
  baseURL: 'https://your-worker.workers.dev',
  apiKey: 'YOUR_SD_API_KEY', // 使用你的 SD API Key
});

const res = await client.chat.completions.create({
  model: 'EXACG',
  messages: [
    { role: 'user', content: '一只可爱的小狗' },
  ],
  // 自定义参数（OpenAI SDK 会透传）
  model_index: 5,
  enhance_api_key: 'sk-your-openai-key', // 可选
});

const fullContent = res.choices[0].message.content;
console.log(fullContent);

// 提取图片 URL
const match = fullContent.match(/!\[.*?\]\((https?:[^)]+)\)/);
const imageUrl = match ? match[1] : null;
console.log('Image URL:', imageUrl);
```

---

## 🎨 Prompt 增强最佳实践

### ✅ 推荐做法

1. **简单描述 + 增强参数**：
   ```json
   {
     "messages": [{"role": "user", "content": "一只猫在看书"}],
     "enhance_api_key": "sk-...",
     "enhance_model": "gpt-4o-mini"
   }
   ```

2. **指定比例**：
   ```
   "一只猫在看书，比例 16:9"
   "日落时的海滩，ratio 9:16"
   ```

3. **保留文字内容**（用引号）：
   ```
   "举着'欢迎来到冲绳'的牌子"
   ```

4. **跳过增强**（专业用户）：
   ```
   "A stunning portrait... no-enhance"
   ```

### ⚠️ 注意事项

- **比例触发词**：必须包含"比例"或"ratio"才能识别
- **增强失败**：自动降级使用原始 prompt，不影响生成
- **成本控制**：每次增强调用一次 LLM API（约 $0.00015/次）

---

## 🔄 上游 SD API 约定

Worker 会向 SD API 发送如下请求：

```json
{
  "prompt": "增强后的英文提示词（或原始 prompt）",
  "width": 2048,
  "height": 1152,
  "steps": 8,
  "cfg": 7.0,
  "model_index": 5,
  "seed": 123456789,
  "negative_prompt": "可选"
}
```

**参数说明：**
- `model_index`: 0-16（对应 17 种 SD 模型）
- `steps`: 固定为 `8`（快速生成）
- `seed`: 客户端指定或自动随机

---

## ⚠️ 限制与注意事项

- 当前只实现了两个接口：`GET /v1/models` 和 `POST /v1/chat/completions`
- 暂不支持流式响应（`stream: true`）
- `usage` 字段目前全部为 `0`，仅为结构兼容
- **安全提醒**：Single-User 模式下，客户端需自行保管 SD API Key

---

## 🧪 测试

本项目包含完整的测试套件（仅 `single-user` 分支）：

```bash
# 安装依赖
npm install

# 运行测试
npm test

# 查看覆盖率
npm run test:coverage
```

**测试覆盖率：** 92.49%（29 个测试用例）

---

## 📜 License

MIT License
