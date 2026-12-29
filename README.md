# Parallel Life AI

**English**  ·  [日本語](README.ja.md)  ·  [简体中文](README.zh-CN.md)

What if you had taken the job in another city? Describe a turning point and compare two fictional futures, year by year. Switch from the side-by-side timelines to a branching diagram or read either path as a short story.

[Story view](components/timeline/StoryMode.tsx)　·　Next.js 16 · React 19 · TypeScript · OpenRouter · Vitest

## Try a decision

> I had an offer from a small studio in another city. I stayed near my family and took a job at a larger company instead.

Open the generator, enter a fictional profile and paste the decision. Pick a year where the paths diverge and compare the events in the [timeline](components/timeline/TimelineView.tsx) and the [SVG tree](components/timeline/BranchTree.tsx). Both views use the same generated data.

## From model output to a readable story

- **Validate each branch.** The [API route](app/api/generate/route.ts) checks the input and limits requests. The [model client](lib/claude.ts) extracts JSON and checks both titles, 4–10 events per branch and fields such as year, age and emotion.
- **Keep the last ten timelines.** [Browser storage](lib/storage.ts) handles saves, pinning and removal. Clearing site data also clears this history.
- **Share without a database.** The [encoder](lib/share.ts) puts the input and result in the URL. Anyone with the link can read both. Use fictional details and watch for long links that messaging apps may truncate.

## Run locally

Use Node.js 20.19+ and npm. The tests run without a model key.

```sh
git clone https://github.com/notyourtei-tech/parallel-life.git
cd parallel-life
npm ci
npm test
```

Copy [.env.local.example](.env.local.example) to `.env.local`. Set `OPENROUTER_API_KEY` on the server and choose an available `OPENROUTER_MODEL`. Generation sends the submitted details to that provider. Set `OPENROUTER_BASE_URL` for a compatible gateway.

```sh
npm run dev
```

Open [localhost:3000](http://localhost:3000). For deployment set `NEXT_PUBLIC_SITE_URL` to the public origin, then run `npm run build` and `npm start`.

[Prompt templates](prompts/templates.ts) · [Sharing tests](tests/share.test.ts) · [CI](.github/workflows/ci.yml) · [MIT license](LICENSE)
