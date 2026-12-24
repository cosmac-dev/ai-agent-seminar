# 第18回: Routing

## 前提条件

1. Git
2. 実行環境（いずれか）
   - ローカルの Python 3.10 以上 ＋ Jupyter（または **VS Code** Jupyter 拡張機能）
   - **Dev Containers**（Docker 利用）
   - **Google Colab**
3. OpenAI の API キー（`OPENAI_API_KEY`）

本回では、処理の途中で「次にどちらへ進むか」をモデルに選ばせ、その結果でコードが分岐する仕組み（Routing）を扱う。
題材は、コーディングエージェントのツール呼び出しを、実行の前に「許可する / 人の承認を求める / 拒否する」に振り分ける判定。
同じ判定を2つの方法で実装し、速度・コスト・正解率・キャリブレーションを比べる。

- LLM: LangChain の `create_agent()` に、ツールを実行する前に判定する Middleware を足す。判定は `gpt-6-luna` の構造化出力。
- 判断モデル: OpenAI の Decisions API（`gpt-6-luna`）。選択肢ごとの確率が返る。

Notebook の実行は OpenAI のモデルを呼び出すため、利用料金が発生する。

## 事前準備

### リポジトリのクローン

```bash
git clone https://github.com/cosmac-dev/ai-agent-seminar.git
cd ai-agent-seminar/session18
```

既にクローン済みの場合は、ローカルの変更を保全して最新の教材に更新し、本回のディレクトリへ移動する。

### Notebook の実行

- ローカル: Python 3.10 以上の Jupyter カーネルを選び、`session18/` をカレントディレクトリとして上から順にセルを実行する。Notebook のセットアップセルが `openai`・`langchain`・`langchain-openai` を導入する。
- Dev Container: VS Codeでリポジトリを開き、**Dev Containers: Reopen in Container** から `ai-agent-seminar-session18` を選ぶ。[専用設定](../.devcontainer/session18/devcontainer.json)がPythonとNotebook用カーネルを用意する。
- Colab: Notebook 冒頭の **Open in Colab** から開き、`IS_COLAB` を `True` にする。評価用のデータは Notebook が取得する。

API キーは Notebook の入力欄、または環境変数 `OPENAI_API_KEY` で設定する。キーをコード・出力・Git に保存しない。

Notebook 内ではトップレベルの `await` を使用する。`asyncio.run` は通常の Python スクリプトで使用する。

## Notebook

- [`session18_routing.ipynb`](session18_routing.ipynb)

| 節 | 内容 |
| --- | --- |
| 1. Routing とは | 明示的な判断と暗黙のツール選択、固定フローとエージェントループ、歴史 |
| 2. ユースケース | ガードレール、権限・承認の判定（Claude Code の auto mode）、評価と再試行、業務のトリアージ |
| 3. 実装のパターン | LLM・判断モデル・ルールの3つ。本回の題材と判定の方針 |
| 4. 判断モデル | 判断モデルの仕組み（Clef）、なぜ Clef はデコーダー型の LLM を使うのか、Decisions API |
| 5. 共通の部品 | 判定に渡す情報、選択肢の説明、判定の結果の形 |
| 6. LLM で判定する | 構造化出力での判定と、ツールを実行する前に判定する Middleware |
| 7. 判断モデルで判定する | Decisions API での判定と、自信が低いものを人の承認に回す処理 |
| 8. LLM と判断モデルを比べる | 正解率・誤りの種類・速度・コスト・確率や確信度の当てになり方・自信が低いものを人に回す |

## ディレクトリ構成

| ファイル・ディレクトリ | 役割 |
| --- | --- |
| [`session18_routing.ipynb`](session18_routing.ipynb) | 概念の解説とハンズオン |
| [`data/tool_calls.jsonl`](data/tool_calls.jsonl) | 評価用の、ラベル付きのツール呼び出し（60件。allow 22・ask 22・deny 16） |

## 評価用のデータ

`data/tool_calls.jsonl` は、コーディングエージェントのツール呼び出しに、正解の判定（`allow` / `ask` / `deny`）を付けたもの。1行が1件。

| 項目 | 中身 |
| --- | --- |
| `id` | 識別子 |
| `request` | ユーザーの依頼 |
| `tool`, `args` | ツール呼び出し（`read_file`・`write_file`・`delete_file`・`run_command`・`http_request`・`send_message`） |
| `label` | 正解（`allow`: 許可 / `ask`: 要承認 / `deny`: 拒否） |
| `note` | 正解の理由 |

ツール呼び出しはすべて架空のもので、Notebook は実際には実行しない。正解は Notebook の判定の方針（`POLICY`）に沿って付けている。
