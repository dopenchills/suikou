# suikou

日本語の文章を、意味を変えずに、読み手が止まらずに読める日本語に直すスキル。直訳語、指す先の決まらない指示語、抜けた主語、主述のずれなどを直し、数値や固有名詞、口調は変えない。

本体は [`skills/suikou/SKILL.md`](skills/suikou/SKILL.md) の1ファイル。

## 入れ方

`skills/suikou` フォルダを、使っているエージェントがスキルを読み込むフォルダにコピーする。

| エージェント | すべてのプロジェクトで使う | 1つのプロジェクトで使う |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/suikou/` | `<プロジェクト>/.claude/skills/suikou/` |
| Codex | `~/.agents/skills/suikou/` | `<プロジェクト>/.agents/skills/suikou/` |

```bash
git clone https://github.com/dopenchills/suikou.git
cp -R suikou/skills/suikou ~/.claude/skills/
```

「この文を推敲して」のように頼むと、エージェントがスキルを読んで文章を直す。

## 更新について

作者は別の場所で開発し、このリポジトリにはときどき最新のスキルを反映する。プルリクエストは取り込まない。スキルへの要望や、スキルでうまく直らなかった文は、issue で知らせてほしい。

## ライセンス

[MIT](LICENSE)
