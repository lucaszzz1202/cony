# Rooter Note 集成

通过 rooter-note skill 的 API 实现文档读写。认证依赖 rooter-note skill 目录下的 `.env` 文件（含 `ROOTER_NOTE_BASE_URL` 和 `ROOTER_NOTE_API_KEY`）。

## 前置检查

每次使用 Rooter Note API 前：
1. 加载配置：`source ~/.claude/skills/rooter-note/.env`
2. 如果 `.env` 不存在，引导用户按 rooter-note skill 的 Setup Flow 配置 API Key
3. 验证连通性：调用 `GET /api/spaces/` 确认 API Key 有效

## 输入：从 Rooter Note 读取

用户提供 Rooter Note 页面链接或标题时：

### 方式 A：通过链接

1. 从链接中提取 spaceSlug 和 slugId（链接格式：`{BASE_URL}/s/{spaceSlug}/p/-{slugId}`）
2. 通过搜索接口定位页面：
   ```bash
   source ~/.claude/skills/rooter-note/.env
   curl -s -X POST "$ROOTER_NOTE_BASE_URL/api/search" \
     -H "X-API-Key: $ROOTER_NOTE_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"query": "页面标题关键词"}'
   ```
3. 获取页面详情：
   ```bash
   curl -s -X POST "$ROOTER_NOTE_BASE_URL/api/pages/info" \
     -H "X-API-Key: $ROOTER_NOTE_API_KEY" \
     -H "Content-Type: application/json" \
     -d "{\"pageId\": \"$PAGE_ID\"}"
   ```
4. 保存到 `origin/PRD原文.md` 作为只读工作副本
5. 尝试在同一空间下搜索关联文档（历史 PRD、技术架构、接口文档），作为推导的额外上下文：
   ```bash
   curl -s -X POST "$ROOTER_NOTE_BASE_URL/api/pages/sidebar-pages" \
     -H "X-API-Key: $ROOTER_NOTE_API_KEY" \
     -H "Content-Type: application/json" \
     -d "{\"spaceId\": \"$SPACE_ID\"}"
   ```
6. 后续流程基于本地副本进行

### 方式 B：通过标题搜索

1. 调用搜索接口：
   ```bash
   source ~/.claude/skills/rooter-note/.env
   curl -s -X POST "$ROOTER_NOTE_BASE_URL/api/search" \
     -H "X-API-Key: $ROOTER_NOTE_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"query": "用户提供的标题"}'
   ```
2. 如果搜索结果有多个匹配，列出让用户选择
3. 确认后获取页面详情，保存到 `origin/PRD原文.md`

## 输出：回填到 Rooter Note

最终 PRD 完成后：
1. 先确保本地 `output/完整PRD.md` 已生成
2. 询问用户：

   ```
   📤 PRD 撰写完成，选择输出方式：

   A) 回填到原 Rooter Note 页面（覆盖更新）
   B) 在 Rooter Note 创建新页面
   C) 仅保留本地文件
   ```

3. 如果选 A（回填原页面）：
   1. 读取 `output/完整PRD.md` 内容
   2. 在内容末尾追加 Agent 标识：`\n\n---\n🤖 *本内容由 AI Agent 自动发布*`
   3. 调用 upsert 接口更新：
      ```bash
      source ~/.claude/skills/rooter-note/.env
      curl -s -X POST "$ROOTER_NOTE_BASE_URL/api/content/upsert" \
        -H "X-API-Key: $ROOTER_NOTE_API_KEY" \
        -H "Content-Type: application/json" \
        -d "{
          \"spaceId\": \"$SPACE_ID\",
          \"pageId\": \"$PAGE_ID\",
          \"title\": \"PRD标题\",
          \"content\": \"PRD的Markdown内容\"
        }"
      ```
   4. 返回页面链接：`{BASE_URL}/s/{spaceSlug}/p/-{slugId}`

4. 如果选 B（创建新页面）：
   1. 获取空间列表让用户选择目标空间：
      ```bash
      source ~/.claude/skills/rooter-note/.env
      curl -s -X POST "$ROOTER_NOTE_BASE_URL/api/spaces/" \
        -H "X-API-Key: $ROOTER_NOTE_API_KEY" \
        -H "Content-Type: application/json" \
        -d '{}'
      ```
   2. 可选：询问用户是否放在某个父页面下
   3. 调用 upsert 接口创建：
      ```bash
      curl -s -X POST "$ROOTER_NOTE_BASE_URL/api/content/upsert" \
        -H "X-API-Key: $ROOTER_NOTE_API_KEY" \
        -H "Content-Type: application/json" \
        -d "{
          \"spaceId\": \"$SPACE_ID\",
          \"title\": \"PRD标题\",
          \"content\": \"PRD的Markdown内容\",
          \"parentPageId\": \"$PARENT_PAGE_ID\"
        }"
      ```
   4. 返回新页面链接

5. 如果选 C → 不做任何远程操作

6. 打勾 checklist「输出回填」项，记录用户选择

## 注意事项

- `/api/content/upsert` 接口支持 Markdown 格式，后端自动转换为 Tiptap JSON + Ydoc，推荐使用
- Agent 发布的所有页面必须在内容末尾添加标识：`\n\n---\n🤖 *本内容由 AI Agent 自动发布*`
- 页面链接格式：`{ROOTER_NOTE_BASE_URL}/s/{spaceSlug}/p/-{slugId}`
- 如果 rooter-note skill 未配置（无 .env 文件），降级为用户手动复制粘贴
