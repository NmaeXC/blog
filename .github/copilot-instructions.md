# Copilot 使用说明（针对本仓库）

以下内容为让 AI 编码/助手在本仓库中立即高效工作的关键信息。请把注意力放在引用的文件位置和可复现的命令上。

- **项目类型**：Next.js（app router）+ React 19 + TypeScript。Next 版本为 `16.x`，启用了 Turbopack（见 `next.config.ts`）。
- **包管理 / 常用命令**：本仓库使用 `pnpm`。
  - 启动开发：`pnpm run dev`（实际命令：`next dev --turbopack -p 2025`）
  - 生成 SVG 索引：`pnpm run svg`（脚本：`scripts/gen-svgs-index.js`，会输出 `src/svgs/index.ts`）
  - 构建：`pnpm run build`
  - 格式化：`pnpm run format`

- **重要文件和目录（快速索引）**
  - `src/app/(home)`：首页所有组件与 Card，修改首页内容优先查看此目录（例如 `hi-card.tsx`、`page.tsx`）。
  - `src/app`：app-router 路由与页面实现（多数页面在 `src/app/*`）。
  - `src/components`：复用 UI 组件（Card、Blog Preview、Layout 等）。
  - `src/lib`：重要工具与后端交互封装（如 `github-client.ts`、`blog-index.ts`、`utils.ts`）。AI 应优先参考这里的接口风格。
  - `src/config/site-content.json`：站点元信息与主题色，RootLayout 从这里读取（见 `src/app/layout.tsx`）。
  - `public/blogs`：博客内容的最终存放位置。`src/lib/blog-index.ts` 会操作 `public/blogs/index.json`。
  - `scripts/gen-svgs-index.js`：SVG 索引的生成脚本（仓库里有 watch 实现），用于 `src/svgs/index.ts` 的自动生成。

- **数据流与集成点（关键行为）**
  - 前端页面通过一组 `services/*` 模块调用 `src/lib/github-client.ts`（封装了对 GitHub 的读写），把内容以文件方式写入仓库（例如新增/更新博客、图片等）。因此：
    - 不直接修改 `public/blogs` 文件除非确认所做改动与 GitHub App 权限/提交逻辑一致。
    - 修改服务逻辑时，关注 `toBase64Utf8`、`putFile`、`readTextFileFromRepo` 等函数签名及异常处理。
  - `src/lib/blog-index.ts` 使用 `readTextFileFromRepo` 读取 `public/blogs/index.json`，并以 Base64 提交更新；这是修改文章索引的标准流程。

- **权限 / 部署注意**
  - 仓库通过 GitHub App 管理内容（详见根 README 中的“创建 Github App”部分）。AI 不应公开或硬编码任何私钥或 App ID。使用环境变量：
    - `NEXT_PUBLIC_GITHUB_OWNER`
    - `NEXT_PUBLIC_GITHUB_REPO`
    - `NEXT_PUBLIC_GITHUB_BRANCH`
    - `NEXT_PUBLIC_GITHUB_APP_ID`
  - 在需要操作仓库内容的改动中，请保持对私密凭证的最小更改范围（只改测试用的本地常量或使用环境变量）。

- **代码风格与约定（项目特有）**
  - 采用 app router（`src/app`），目录命名中使用分组（例如 `(home)`）以控制 layout；不要把这些括号改为普通目录名。
  - `pageExtensions` 包含 `.md` 和 `.mdx`：注意某些页面/内容可能以 Markdown 存放并由项目的 Markdown 渲染器处理（见 `src/lib/markdown-renderer.ts`）。
  - SVG 处理：项目用 `@svgr/webpack` 将 `.svg` 转为 React 组件，并通过 `scripts/gen-svgs-index.js` 维护 `src/svgs/index.ts`。
  - 某些模块使用 `'use client'`（例如 `src/lib/blog-index.ts`）或以 `services/` 命名的目录暴露可由 UI 调用的功能；在移动代码或重构时注意客户端/服务器组件边界。

- **可执行示例（修改博客索引）**
  - 参考 `src/lib/blog-index.ts::upsertBlogsIndex`：读取 `public/blogs/index.json`，合并条目，生成 JSON，再用 `putFile` 提交到仓库（Base64 编码）。
  - 在修改类似逻辑时，保留原有的错误吞掉策略（catch 空块）或明确改为抛错并在上层捕获——不要随意改变行为，除非你理解部署/回滚后果。

- **调试与本地运行小贴士**
  - 若需要本地查看 SVG 变化，运行 `pnpm run svg` 来刷新 `src/svgs/index.ts`。
  - 若修改 env 变量后需要生效，请重新部署或本地重启（`pnpm run dev`）。
  - Root layout 在 `src/app/layout.tsx` 中对 `site-content` 有直接依赖；更改 `site-content.json` 会影响布局与 css 变量。

- **不要触碰 / 风险点**
  - 不要把私钥或 Github App 的 Private Key 写入仓库（README 已多次提醒）。
  - 修改 `scripts/gen-svgs-index.js` 输出格式前，请检查所有依赖 `src/svgs/index.ts` 的导入处。

如果需要，我可以据此把某些常见任务（如“新增博客的最小代码路径”或“如何安全地修改 GitHub 提交逻辑”）写成更详细的子段落。请指出你想补充或更详细的部分。
