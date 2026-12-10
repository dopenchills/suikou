# suikou

日本語の文章を直す2つのスキル。

| スキル | 何をするか |
| --- | --- |
| [suikou](skills/suikou/SKILL.md)（推敲） | 意味を変えずに、読み手が止まらずに読める日本語に直す。直訳語、指す先の決まらない指示語、抜けた主語、主述のずれなどを直し、数値や固有名詞、口調は変えない |
| [kaikou](skills/kaikou/SKILL.md)（改稿） | 組み立てから書き直す。想定読者を決め、段落を並べ替える、同じことを言う段落を削る、読み手が知らない前提を足す。PR のテンプレートや報告の書式のように形が決まった文章は、形を変えずに中身だけを直す。最後に suikou の進め方で推敲する |

どちらも `SKILL.md` の1ファイル。

何をねらって作ったか、どう評価しているか、何を参照したかは、[docs/design.md](docs/design.md) に書いた。

## 入れ方

`skills/` の下のフォルダを、使っているエージェントがスキルを読み込むフォルダにコピーする。kaikou は最後に suikou を呼ぶので、kaikou を入れるなら suikou も入れる。

| エージェント | すべてのプロジェクトで使う | 1つのプロジェクトで使う |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `<プロジェクト>/.claude/skills/` |
| Codex | `~/.agents/skills/` | `<プロジェクト>/.agents/skills/` |

```bash
git clone https://github.com/dopenchills/suikou.git
cp -R suikou/skills/suikou suikou/skills/kaikou ~/.claude/skills/
```

「この文を推敲して」と頼むと suikou を、「この文章を改稿して」「構成から見直して」と頼むと kaikou を、エージェントが読んで文章を直す。

## 更新について

作者は別の場所で開発し、このリポジトリにはときどき最新のスキルを反映する。プルリクエストは取り込まない。スキルへの要望や、スキルでうまく直らなかった文は、issue で知らせてほしい。

## ライセンス

[MIT](LICENSE)
