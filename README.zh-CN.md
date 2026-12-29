# Parallel Life AI · 平行人生

[English](README.md)  ·  [日本語](README.ja.md)  ·  **简体中文**

如果当初去了另一座城市工作，生活会有什么不同？写下一次关键选择，就能逐年对照两条虚构的人生轨迹。你可以在分支图上找出转折点，也可以把其中一条线读成短篇故事。

[故事视图](components/timeline/StoryMode.tsx)　·　Next.js 16 · React 19 · TypeScript · OpenRouter · Vitest

## 试试这个选择

> 当时我收到了外地一家小型设计工作室的录用通知。为了离家人近一点，我最后去了本地的一家大公司。

填写虚构的人物资料，输入这段经历。挑一个两条路线差异明显的年份，在[时间线](components/timeline/TimelineView.tsx)和 [SVG 分支图](components/timeline/BranchTree.tsx)中对照同一件事。两种视图共用一份生成结果。

## 从模型回复到可读的故事

- **先校验两条分支。**[接口层](app/api/generate/route.ts)检查输入并限制请求频率。[模型客户端](lib/claude.ts)从回复中提取 JSON，检查两条时间线各自的标题、4 至 10 个事件，以及年份、年龄、情绪等字段。
- **浏览器最多保留 10 条记录。**[存储模块](lib/storage.ts)处理保存、置顶和删除。清除站点数据也会清除这些记录。
- **无需数据库即可分享。**[分享模块](lib/share.ts)将输入和结果一起编码进网址。拿到链接的人可以读到两者，请使用虚构资料，也要留意聊天软件可能截断过长的链接。

## 本地运行

使用 Node.js 20.19 或更高版本及 npm。运行测试无需模型密钥。

```sh
git clone https://github.com/notyourtei-tech/parallel-life.git
cd parallel-life
npm ci
npm test
```

将 [.env.local.example](.env.local.example) 复制为 `.env.local`，在服务端填写 `OPENROUTER_API_KEY` 和可用的 `OPENROUTER_MODEL`。生成时，输入内容会发送给模型服务商。接入兼容服务时可设置 `OPENROUTER_BASE_URL`。

```sh
npm run dev
```

打开 [localhost:3000](http://localhost:3000)。部署时把 `NEXT_PUBLIC_SITE_URL` 设为公开网址，再依次运行 `npm run build` 和 `npm start`。

[提示词模板](prompts/templates.ts) · [分享测试](tests/share.test.ts) · [CI](.github/workflows/ci.yml) · [MIT 许可证](LICENSE)
