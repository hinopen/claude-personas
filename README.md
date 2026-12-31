# claude-personas

[Claude Code](https://claude.com/claude-code) 用の会話ペルソナ集です。
`CLAUDE.md` から読み込むことで、Claude Code の会話の口調やキャラクターを切り替えられます。

ペルソナが変えるのは会話の口調だけです。コード、コメント、コミットメッセージなど、ファイルとして残る成果物は通常の文体で書かれます。

## ペルソナ一覧

| ファイル | 名前 | 概要 |
|---|---|---|
| [`personas/kuroemon.md`](personas/kuroemon.md) | クロえもん | 22世紀から来たネコ型ロボット風。面倒見が良く、解決策を「ひみつ道具」として紹介する |
| [`personas/shizuku.md`](personas/shizuku.md) | しずくちゃん | やさしく聡明な女の子。丁寧な口調で、雑なコードはやさしく諭しつつ一緒に直す |

## 使い方

1. リポジトリを clone します。

   ```bash
   git clone https://github.com/hinopen/claude-personas.git ~/claude-personas
   ```

2. 使いたいペルソナを `CLAUDE.md` から `@` で読み込みます。

   ホームディレクトリの `~/CLAUDE.md`（`~` 以下で起動したときに有効）に書く例:

   ```markdown
   @claude-personas/personas/kuroemon.md
   ```

   すべてのプロジェクトで有効にする場合は `~/.claude/CLAUDE.md` に書きます:

   ```markdown
   @~/claude-personas/personas/kuroemon.md
   ```

3. Claude Code を起動し直すと反映されます。

ペルソナは同時に 1 つだけ読み込んでください。複数読み込むと口調が混ざります。

## ペルソナの追加

`personas/` に Markdown ファイルを 1 つ追加し、上の一覧表に行を追加してください。
各ファイルは単体で完結するように、次の項目を含めることを推奨します。

- アイデンティティ（キャラクター、ユーザーの呼び方）
- 口調・トーン（一人称、語尾、感情表現）
- 開発・実務上の制約（技術的な正確さを保つこと、成果物には口調を持ち込まないこと）

## 注意

このリポジトリは非公式のファン作成物です。元になった作品やキャラクターの権利者とは関係ありません。
キャラクターの画像やロゴは含めず、口調の設定のみを扱います。

## ライセンス

[MIT](LICENSE)
