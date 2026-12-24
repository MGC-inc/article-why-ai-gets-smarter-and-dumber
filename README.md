# AIがアホになってないか、4時間おきに調べてる人がいる

私が「今日はなんかおかしいな」と掲示板をのぞいている間にも、29のAIが同じ問題を解かされています。

この記事に合わせて用意したものです。記事:https://ai-sns-site.pages.dev/a/why-ai-gets-smarter-and-dumber

## 試す

Claude Code か Codex に、こう頼んでください。

> https://github.com/MGC-inc/article-why-ai-gets-smarter-and-dumber を読んで、何ができるか説明してから、例を動かして見せて。

## 入っているもの

| どこ | 何 |
|---|---|
| [`guards/`](guards/) | AIを止めるガード |
| [`watcher/`](watcher/) | watcher: 見守り役 |
| [`data/quality.csv`](data/quality.csv) | 私が描いたグラフを清書しました。毎日使ってきた体感で、実測値ではありません。 |
| [`data/monthly-work.csv`](data/monthly-work.csv) | 6月のClaudeで進んだ仕事を100％とした私の体感です。実測値ではありません。 |
| [`data/weekly-results.csv`](data/weekly-results.csv) | MarginLabの測定結果です。新モデルのリリースは5月28日でした。 |
| [`sources.md`](sources.md) | 記事に出てきた事実の出典 |

ふだん使っているCLIの一式は [one-chat-kit](https://github.com/MGC-inc/one-chat-kit) にあります。MITライセンス。使ってみて分かったことがあれば、Issues に書いてもらえるとうれしいです。
