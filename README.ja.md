# Parallel Life AI｜もう一つの人生

[English](README.md)  ·  **日本語**  ·  [简体中文](README.zh-CN.md)

「あのとき、別の街で働いていたら？」人生の分岐点を一つ入力すると、二つの架空の人生を年表で見比べられます。分岐図で転機をたどったり、片方の人生を短編として読んだりできます。

[物語ビュー](components/timeline/StoryMode.tsx)　·　Next.js 16 · React 19 · TypeScript · OpenRouter · Vitest

## 入力例

> 遠方の小さなデザイン事務所から内定をもらった。家族の近くに住みたかったので、地元の大きな会社に就職した。

架空のプロフィールと上の文章を入力します。二つの人生に差が出た年を選び、[年表](components/timeline/TimelineView.tsx) と [SVG の分岐図](components/timeline/BranchTree.tsx) で同じ出来事がどう見えるか比べてみてください。どちらも同じ生成結果を使います。

## 生成した物語を画面に出すまで

- **両方の年表を検証。** [API](app/api/generate/route.ts) で入力とリクエスト頻度を確認します。[モデルクライアント](lib/claude.ts) は応答から JSON を取り出し、各年表にタイトルと 4〜10 件の出来事があるか、年・年齢・感情などが所定の形式かを調べます。
- **履歴はブラウザに最大 10 件。** [保存処理](lib/storage.ts) で固定や削除も扱います。サイトデータを消すと履歴も消えます。
- **データベースを使わずに共有。** [共有処理](lib/share.ts) は入力内容と生成結果を URL に含めます。リンクを知る人は両方を読めるため、個人情報は避けてください。長い URL は送信時に途切れることがあります。

## ローカルで動かす

Node.js 20.19 以上と npm を使います。テストにはモデルの API キーは不要です。

```sh
git clone https://github.com/notyourtei-tech/parallel-life.git
cd parallel-life
npm ci
npm test
```

[.env.local.example](.env.local.example) を `.env.local` にコピーし、サーバー側で `OPENROUTER_API_KEY` と利用可能な `OPENROUTER_MODEL` を設定します。生成時には入力内容が接続先に送られます。互換 API を使う場合は `OPENROUTER_BASE_URL` も指定します。

```sh
npm run dev
```

[localhost:3000](http://localhost:3000) を開きます。公開時は `NEXT_PUBLIC_SITE_URL` に公開先の URL を設定し、`npm run build` と `npm start` を順に実行します。

[プロンプト](prompts/templates.ts) · [共有のテスト](tests/share.test.ts) · [CI](.github/workflows/ci.yml) · [MIT ライセンス](LICENSE)
