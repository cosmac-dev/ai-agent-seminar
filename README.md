# AI Agent Seminar

AI エージェントの実装を段階的に学ぶための教材リポジトリです。

## 勉強会開催の背景

AI プロジェクトでは、AI を活用した製品・サービスを開発します。そこでは、AI そのものに関する専門知識と、それを動くソフトウェアとして形にする実装スキルの両方を備えた技術者が必要です。この勉強会は、その土台となる知識を体系的に身につける場として開催しています。

## この勉強会の目的

この勉強会の目的は、**AI エージェントを開発するために必要な知識を身につけること**です。LLM の基本的な仕組みを理解したうえで、記憶・RAG・Planning・Tool といった構成要素を自分の手で実装できる状態を目指します。

> **注意:** この勉強会の目的は「AI エージェントや AI ツールを使いこなせるようになること」ではありません。
> 作る側のスキルと使う側のスキルはまったく別のものです。後者を身につけたい場合は、この勉強会とは別の機会が必要になります。

## 学習範囲の位置づけ

AI エージェントは、LLM をはじめとする生成モデルを利用して作られる **アプリケーション** です。そのアプリケーションは、生成モデル・深層学習・機械学習といったコア技術のレイヤーの上に成り立っています。

```mermaid
block
  columns 1
  block:app["アプリケーション\n\n\n"]:1
    columns 2
    space:2
    agent["★ AI エージェント"]:1
    chatbot["AI チャットボット"]:1
  end
  block:gen["生成モデル\n\n\n"]:1
    columns 2
    space:2
    llm["LLM（大規模言語モデル）"]:1
    ldm["拡散モデル"]:1
end
block:dl["深層学習\n\n\n"]:1
    columns 3
    space:3
    tf["Transformer"]
    cnn["CNN"]
    rnn["RNN"]
end
block:ml["機械学習\n\n\n"]:1
    columns 4
    space:4
    sup["教師あり学習"]
    unsup["教師なし学習"]
    selfsup["自己教師あり学習"]
    rl["強化学習"]
end
  style agent stroke-width:3px, fill: #8B008B
  style sup stroke-width:3px
  style selfsup stroke-width:3px
  style rl stroke-width:3px
  style tf stroke-width:3px
  style llm stroke-width:3px
    
```

| レイヤー         | 主な例                                                 | 説明                                                   |
| ---------------- | ------------------------------------------------------ | ------------------------------------------------------ |
| アプリケーション | **AI エージェント**、AI チャットボット                 | 生成モデルを組み込み、ユーザー向けに提供する機能や製品 |
| 生成モデル       | LLM、拡散モデル                                        | テキスト・画像などを生成するモデル                     |
| 深層学習         | Transformer、CNN、RNN                                  | 多層ニューラルネットワークで表現学習を行う手法         |
| 機械学習         | 教師あり学習、教師なし学習、自己教師あり学習、強化学習 | データからパターンを学習し予測・意思決定を行う手法     |

### 下位レイヤーの学習的意義

- **挙動を理解する** — **生成モデル（LLM）** と **深層学習（Transformer）** の知識は、ハルシネーションや出力のばらつきの原因特定と、プロンプト／コンテキスト設計による対策に必要です。
- **技術を選ぶ** — **生成モデル** の性能・速度・コストや、**機械学習（教師あり学習・自己教師あり学習）** に基づくファインチューニング／蒸留／量子化の理解は、RAG にするか学習するか、どのモデルを載せるかといったエージェント構成の判断に役立ちます。
- **品質を測る** — **機械学習（教師あり学習）** におけるデータ分割・データリーク・評価指標の基礎は、エージェントの回帰テストや LLM-as-a-Judge による自動評価の設計に必要です。
- **応用範囲を広げる** — **機械学習**（検索・埋め込み・リランキング）は RAG 実装に、**深層学習（CNN）** と **生成モデル（拡散モデル）** は画像・音声・動画を扱うエージェントに役立ちます。
- **ハーネス設計への応用** — **機械学習（強化学習）** の探索・報酬の考え方は、複数候補からの選別、テストによる検証ループ、モデルのルーティング、メモリ管理の自動最適化といったエージェント・ハーネスの設計に応用されています。

## セッション一覧

| セッション             | タイトル                            |
| ---------------------- | ----------------------------------- |
| [第1回](./session01/)  | LLMを動かして理解する①              |
| [第2回](./session02/)  | LLMを動かして理解する②              |
| [第3回](./session03/)  | LLMを動かして理解する③              |
| [第4回](./session04/)  | ReAct                               |
| [第5回](./session05/)  | Memory Management①                  |
| [第6回](./session06/)  | Memory Management②                  |
| [第7回](./session07/)  | RAG                                 |
| [第8回](./session08/)  | ファイル操作・コマンド実行・Web検索 |
| [第9回](./session09/)  | Human-in-the-Loop                   |
| [第10回](./session10/) | Sandbox                             |
| [第11回](./session11/) | Planning and Reflection①            |
| [第12回](./session12/) | Planning and Reflection②            |
| [第13回](./session13/) | MCP                                 |
| [第14回](./session14/) | A2A                                 |
| [第15回](./session15/) | マルチエージェント（初稿） |
| [第16回](./session16/) | フレームワーク                      |
| [第17回](./session17/) | Computer Use                        |
| [第18回](./session18/) | Routing                             |
| 第19回以降 | テーマ未定 |

## 実行環境

教材は次のいずれかの環境で実行できます。OpenAI API を利用するセルの実行には `OPENAI_API_KEY` が必要です。第8回以降の Web 検索には、別途 `TAVILY_API_KEY` を使用します。第17回は Docker コンテナの中で仮想デスクトップを動かすため、どの環境でも Docker が必要です。セッション固有の準備については、各ディレクトリの README またはノートブック冒頭も確認してください。

### VS Code（ローカル）

仮想環境を作らず、システム／ユーザー領域の Python に依存パッケージを直接入れます。環境を分離しないため、他のプロジェクトのパッケージと衝突する可能性があります。可能であれば [VS Code（ローカル仮想環境）](#vs-codeローカル仮想環境) の手順を推奨します。

1. Git、Python 3.10 以上、[Visual Studio Code](https://code.visualstudio.com/) をインストールします。
2. VS Code に Python 拡張機能と Jupyter 拡張機能をインストールします。
3. リポジトリをクローンします。

   ```bash
   git clone https://github.com/cosmac-dev/ai-agent-seminar.git
   cd ai-agent-seminar
   ```

4. Jupyter カーネルをインストールします。

   ```powershell
   # Windows PowerShell
   python -m pip install --upgrade pip
   python -m pip install jupyter ipykernel
   ```

   ```bash
   # macOS / Linux
   python3 -m pip install --upgrade pip
   python3 -m pip install jupyter ipykernel
   ```

   macOS / Linux で `externally-managed-environment` エラーが出る場合は、`--user` を付けるか、ディストリビューションの案内に従ってください（例: `python3 -m pip install --user jupyter ipykernel`）。

5. VS Code でリポジトリを開き、ノートブックのカーネルとして Python 3.10 以上のインタープリタを選択します。必要な依存パッケージは、各ノートブック冒頭のセットアップセルでインストールします。
6. `OPENAI_API_KEY` を環境変数に設定するか、ノートブックに表示される入力欄から設定して、セルを上から順に実行します。

パッケージ版や LangGraph Server を使用する場合は、各セッションの README に記載された追加手順を実行してください。

### VS Code（ローカル仮想環境）

1. Git、Python 3.10 以上、[Visual Studio Code](https://code.visualstudio.com/) をインストールします。
2. VS Code に Python 拡張機能と Jupyter 拡張機能をインストールします。
3. リポジトリをクローンし、仮想環境を作成します。

   ```bash
   git clone https://github.com/cosmac-dev/ai-agent-seminar.git
   cd ai-agent-seminar
   python -m venv .venv
   ```

4. 仮想環境を有効化し、Jupyter カーネルをインストールします。

   ```powershell
   # Windows PowerShell
   .\.venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   python -m pip install jupyter ipykernel
   ```

   ```bash
   # macOS / Linux
   source .venv/bin/activate
   python -m pip install --upgrade pip
   python -m pip install jupyter ipykernel
   ```

5. VS Code でリポジトリを開き、ノートブックのカーネルとして `.venv` を選択します。必要な依存パッケージは、各ノートブック冒頭のセットアップセルでインストールします。
6. `OPENAI_API_KEY` を環境変数に設定するか、ノートブックに表示される入力欄から設定して、セルを上から順に実行します。

パッケージ版や LangGraph Server を使用する場合は、各セッションの README に記載された追加手順を実行してください。

### Google Colab

1. セッションのディレクトリから対象の `*.ipynb` を開き、ノートブック上部の **Open in Colab** をクリックします。
2. ノートブックの案内に従って `OPENAI_API_KEY` を設定します。Colab シークレットに対応したノートブックでは、左側の鍵アイコンから同名のシークレットを登録して、ノートブックからのアクセスを許可します。それ以外のノートブックでは、実行時に表示される入力欄へ設定します。第8回・第9回の `TAVILY_API_KEY` も実行時の入力欄から設定します。
3. ノートブックの案内に従い、セットアップセルから順に実行します。第1回でオープンモデルを動かす場合は GPU ランタイムと Hugging Face の Read Access Token も準備してください。

Colab のランタイムを再起動すると環境変数やインストール済みパッケージが初期化されるため、セットアップセルを再実行してください。

第17回は Docker を使うため、Colab では実行できません。

### VS Code（Dev Container）

Docker、VS Code、[Dev Containers 拡張機能](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)をインストールします。コンテナを開く前に、ホスト側で `CMC_OPENAI_API_KEY` を設定してください。

```powershell
# Windows PowerShell
$env:CMC_OPENAI_API_KEY = "sk-..."
code .
```

```bash
# macOS / Linux
export CMC_OPENAI_API_KEY="sk-..."
code .
```

VS Code を同じターミナルから起動することで、Dev Containers がホスト側の環境変数を参照できます。その後、次の手順でコンテナを開きます。

1. コマンドパレットから **Dev Containers: Reopen in Container** を実行します。
2. 構成の選択を求められたら、実行するセッションに対応する `ai-agent-seminar-sessionNN` を選びます。第1回と第3回の `(NVIDIA GPU)` の付いた構成は NVIDIA GPU のあるマシン用です（第1回は NVIDIA GPU が必要で、GPU がない場合は Colab を使います）。
3. 共通イメージの取得とコンテナの作成が終わったら、ノートブックを開いてセットアップセルから実行します。

構成は、共通の Dev Container イメージ `ghcr.io/cosmac-dev/ai-agent-seminar-devcontainer` を使用します。イメージには Python 3.13、uv、Git、Docker CLI と、教材で使う LangChain・LangGraph・OpenAI SDK・FastMCP などが固定版で含まれます。`(NVIDIA GPU)` の付いた構成は、CUDA 版の PyTorch と Transformers などを含む GPU 用イメージ `ghcr.io/cosmac-dev/ai-agent-seminar-devcontainer-gpu`（取得するサイズはおよそ 4 GB）を使用します。コンテナから GPU を使うには、ホストに NVIDIA のドライバーと、Docker から GPU を使う設定（Linux は NVIDIA Container Toolkit、Windows は Docker Desktop の WSL 2 バックエンド）が必要です。第14回は `uv.lock` で固定された依存を `session14/.venv` に、第16回は `session16/requirements.txt` のフレームワーク群を `session16/.venv` に分けて導入します。第17回は、共通イメージに含まれない OpenAI Agents SDK をコンテナの作成時に導入します。

`.devcontainer` の設定により、環境変数は次のように引き継がれます。

| ホスト                      | Dev Container           | 用途                                       |
| --------------------------- | ----------------------- | ------------------------------------------ |
| `CMC_OPENAI_API_KEY`        | `OPENAI_API_KEY`        | OpenAI API の認証                          |
| `CMC_TAVILY_API_KEY`        | `TAVILY_API_KEY`        | Tavily API の認証（第8回〜第12回の構成）   |
| `CMC_GOOGLE_PLACES_API_KEY` | `GOOGLE_PLACES_API_KEY` | 任意。Google Places API（第14回の構成）    |
| `CMC_HF_TOKEN`              | `HF_TOKEN`              | 任意。Hugging Face の認証（第1回・第3回の NVIDIA GPU 版の構成） |
| `LLM_SERVER_HOST`           | `LLM_SERVER_HOST`       | 任意。コンテナの外の OpenAI 互換サーバーの接続先（第3回の構成。[`session03/README.md`](./session03/README.md)） |
| `OLLAMA_SERVER_HOST`        | `OLLAMA_SERVER_HOST`    | 任意。コンテナの外の Ollama の接続先（第3回の構成） |

`(NVIDIA GPU)` の付いた構成では、ホストで環境変数 `HF_HUB_CACHE` に Hugging Face のキャッシュの場所（既定は Linux・macOS が `~/.cache/huggingface/hub`、Windows が `%USERPROFILE%\.cache\huggingface\hub`）を設定すると、ホストにダウンロード済みのモデルをコンテナでも使えます。Docker のボリュームに置いたモデルも使えます。ボリュームは `ai-agent-seminar-hf-hub` を使い、ホストで環境変数 `HF_HUB_VOLUME` を設定すると別のボリュームを使います（モデルはボリュームの直下か `hub/` の下に置きます）。どちらも読み取り専用で使い、コンテナで新たにダウンロードしたモデルはコンテナを削除すると消えます。

セッション別の構成では、そのセッションをワークスペースとして開き、パッケージを持つ回では `src` のパッケージを使えるようにします（`PYTHONPATH` への追加、またはコンテナの作成時のインストール）。また、Python、Pylance、Jupyter の VS Code 拡張機能が自動的に導入されます。ノートブック冒頭のセットアップセルも実行してください。

ホストで API キーを設定していない場合は、ノートブックの入力欄から設定してください。環境変数を変更した後は、VS Code を起動し直して **Dev Containers: Rebuild Container** を実行します。

第10回〜第12回の構成ではノートブックの Docker サンドボックスを、第17回の構成では仮想デスクトップのコンテナを実行するために **Docker outside of Docker**（ホストの Docker ソケット共有）を有効にしています。その他の構成ではホストの Docker ソケットを共有しません。実行環境ごとの `ExecutionPolicy` の制限、macOS / Windows / WSL / Linux での準備手順と注意点は [`session10/README.md`](./session10/README.md) を参照してください。

コンテナ内でキーが設定されたことは、値そのものを表示せずに次のコマンドで確認できます。

```bash
python -c "import os; print(bool(os.getenv('OPENAI_API_KEY')))"
```
