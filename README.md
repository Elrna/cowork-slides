# cowork-slides

Claude（Claude Code）が主体となって**勉強会・プレゼン資料を作成する**ためのワークフロー設定です。
このリポジトリは、プロジェクトの `.claude/` ディレクトリそのものです。資料作成の手順・制約・レビュー用サブエージェントを定義しています。

## 使い方

資料を作りたいプロジェクトの `.claude/` としてこのリポジトリを配置します。

```bash
# 例: プロジェクト直下に .claude として clone
git clone https://github.com/Elrna/cowork-slides.git .claude
```

あとは Claude Code に「〇〇のテーマで勉強会資料を作って」と依頼すれば、[CLAUDE.md](CLAUDE.md) のワークフローに沿って進みます。

## ワークフロー概要

テーマごとにフォルダを作り、次の順で進めます（詳細は [CLAUDE.md](CLAUDE.md)）。

| フェーズ | 工程 | 主な成果物 |
|---------|------|-----------|
| 設計 | ①フォルダ作成 → ②ヒアリング（時間/対象者/トーン）→ ③リサーチ → ④全体構成（ユーザー確定） | `work/research/`, `work/構成.md` |
| 制作 | ⑤PPTX生成（デザイン制約）→ ⑥台本作成＋ノート反映 | `deliverable/*.pptx`, `script/台本.md` |
| 仕上げ | ⑦2視点レビュー（品質＋質問つぶし）→ ⑧整合性チェック（条件付き）→ ⑨読み上げ用台本 | `script/読み上げ台本.txt` |

完了条件は「ユーザーが実際にプレゼンを実施できる状態」。PPTX 単体では終わらず、**台本をスライドのノート欄に反映**し、**ベテラン視点の鋭い質問に答えられる資料**まで仕上げます。

## サブエージェント（`agents/`）

| エージェント | モデル | 役割 |
|------------|--------|------|
| [presentation-reviewer](agents/presentation-reviewer.md) | Sonnet | 配色・表示崩れ・言葉づかい・禁止表現の体裁レビュー |
| [script-reviewer](agents/script-reviewer.md) | Opus | 大ベテラン技術者視点で技術的正確性・論理・鋭い質問を洗い出す |
| [consistency-checker](agents/consistency-checker.md) | Sonnet | 台本（ノート欄）とスライドの整合性をスライド単位で照合 |
| [fix-planner](agents/fix-planner.md) | Opus | 検出結果から修正プランを立てる（判断担当） |
| [fix-applier](agents/fix-applier.md) | Sonnet | プランどおりに実ファイルへ反映（適用担当） |

高度な推論は Opus、機械的作業は Sonnet と役割で使い分け、ループの重複起動を避けてコストを抑えます。

## 成果物のフォルダ構成

```
テーマ名/
├── deliverable/   # ユーザーが使う成果物（PPTX、仕様書、サンプルコード等）
├── script/        # 台本.md, 読み上げ台本.txt
└── work/          # Cowork が生成する作業ファイル（research/, 構成.md 等）
```

## 主な制約

- **デザイン**: フォント Noto Sans JP／見出し白抜き太字／本文すべて太字／背景白／アクセント青／文字は黒に近いグレー（`#333` 前後）。配色は3色構成・70:25:5。
- **言葉と画像**: 正本 [禁止事項.md](禁止事項.md) を全文章で厳守（翻訳調・大げさな比喩・AIチックな表現の排除、AI生成画像の禁止）。

## ファイル

- [CLAUDE.md](CLAUDE.md) — ワークフローと制約の本体
- [禁止事項.md](禁止事項.md) — 言葉づかい・画像ルールの正本
- [agents/](agents/) — レビュー・修正用サブエージェント定義
