# claude-code-dev-team-skills

ひとり開発でも、[Claude Code](https://claude.com/claude-code) の Agent Skills を使って「開発チーム」を仮想化するための6つのスキルです。

背景と設計の意図はこちらのブログ記事にまとめています:
[ひとり開発なのに「開発チーム」を作った話｜Claude Code の Agent Skills で6つの役割を仮想化する](https://www.homie-bridge.com/blog/claude-code-virtual-dev-team-skills)

## 構成

```
skills/
├── tech-advisor/  # 技術選定・アーキテクチャ相談の入口（チームのハブ）
├── pm/            # 要件をMVPスコープ・ユーザーストーリーに落とし込む
├── backend/       # API・DB設計・実装
├── qa/            # テスト戦略とテストコード
├── review/        # コード/PRレビュー
└── devops/        # CI/CD・デプロイ・インフラ
```

`tech-advisor` を入口としたハブ・アンド・スポーク構造になっています。各スキルの `SKILL.md` の `description` 末尾に、次に引き継ぐべき役割を明記しているので、会話が進むにつれて適切なスキルへ自然に受け渡されます。

## 使い方

1. このリポジトリの `skills/` 配下を、自分のプロジェクトの `.claude/skills/` にコピーする
2. **`tech-advisor/SKILL.md` の「ユーザーの前提」セクションと、`backend/SKILL.md` の言語前提を、自分の主要スタックに書き換える**（このリポジトリはPHP/Laravel + Pythonを前提にした例です）
3. Claude Code を起動し、「〇〇を作りたい」「このAPIを実装して」「レビューして」のように話しかければ、該当スキルが自動的に発動します

## カスタマイズのポイント

- **前提スタックの書き換えが最重要**：`tech-advisor` と `backend`・`qa` には具体的な言語・フレームワーク前提が書かれています。ここを自分の状況に合わせないと、的外れな提案が返ってきます
- **役割はチームの実情に合わせて増減してよい**：デザインレビューやセキュリティ専任が必要なら、同じ形式でスキルを足せます
- **引き継ぎの一文は削らない**：各スキルの `description` 末尾にある「次はこのスキルに引き継ぐ」という一文が、スキル同士の受け渡しを機能させています

## ライセンス

MIT License（[LICENSE](LICENSE) 参照）。自由に改変・再配布してください。
</content>
