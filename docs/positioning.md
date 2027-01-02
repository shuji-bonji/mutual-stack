# Mutual Stack の位置づけ

この文書は、Mutual Stack が AI の連携ツール、仕様駆動開発のツール、観測のツールとどう違い、どう組み合わせるかを説明します。

> [!NOTE]
> Mutual Stack は構想段階です。この文書では「今あるもの」と「目指すこと」を分けて書きます。
> ほかのツールの説明は、2026-12-31 に各ツールの公式のリポジトリと文書を読んで確かめた範囲に限ります。読んだ文書は「出典」にまとめています。
> ここに挙げるツールの採用は決めていません。議論の場は、当面は agentchattr を使い、最終的には自作を目指します。

## 主眼

Mutual Stack は、コーディングエージェントやハーネス、ループの仕組みを用いてバイブコーディングを行うためのものではありません。

主眼は、要求から要件を洗い出し、設計を行い、運用保守と改善を継続的に行うことです。また、これらに共通するデータ構造を用いて、全工程でトレーサビリティを確保し、人と AI の役割を明確にしたうえで、双方が目的や経緯を常に把握できる方法で開発することです。

コーディングエージェントやハーネス、ループの仕組みは、この主眼のために使う手段です。それ自体は目的ではありません。

## 前提

主眼の背景には、2 つの別々の事柄があります。1 つは形式の工夫で解消したいこと、もう 1 つは形式を工夫してもなくならない課題です。

| | 内容 | 扱い方 |
|---|---|---|
| 解消したいこと | 人が読み、判断する速さがボトルネックになること。人と AI の認識の差 | 形式を選ぶ理由にします。同じ原本を、人と AI がそれぞれ読みやすい形で読めるようにします。 |
| 常に付きまとう課題 | 何をするか決める。無数の答えから選ぶ。もっともらしい嘘を疑う | どの工程でも、毎回確かめる観点にします。 |

### 解消したいこと

例は、Markdown の中の Mermaid です。1 つの原本を、人は図として読み、AI はコードとして読みます。図は人の認知を助け、コードは AI の認知を助けます。

### 常に付きまとう課題

次の 3 つは、人と LLM が協働するときの、人の側の課題です。これからの人の決定的な役割になると考えています。

1. 何をするか決める
2. 無数の答えから選ぶ
3. もっともらしい嘘を疑う

この 3 つは、特定の工程や機能の話ではありません。どの工程にも付きまといます。なくすことはできませんが、人が行いやすいように支援したり、誤りを未然に防いだりすることを目指します。

### 2 つの関係

AI の作る量が増えて速くなるほど、人が決める・選ぶ・疑う回数も増えます。そこが次のボトルネックになります。そのため、読みやすくするだけでなく、人に判断を求める件数を絞ることも必要になると考えています。

### 今あるものと目指すこと

| | 今あるもの | 目指すこと |
|---|---|---|
| 解消したいこと | 文書を Markdown と Mermaid で書いています。図は手で書いており、原本からの生成は未実装です。 | 仕様の原本を 1 か所に置き、図や一覧を原本から生成します（[README](../README.md) の主旨と目的の 3）。 |
| 常に付きまとう課題 | 議論の記録に、「出典」と「残るリスクと未確認」の欄があります（[discussions/](../discussions/README.md)）。決めることは、人によるプルリクエストのマージで行っています。 | 決める・選ぶ・疑うことを支援する仕組みを、データ構造に持たせます。仕組みは未実装で、どの項目を持たせるかは決めていません。 |

## 要点

- Mutual Stack には、形式の工夫で解消したいこと（人の判断の速さのボトルネックと、人と AI の認識の差）と、形式を工夫してもなくならない課題（決める・選ぶ・疑う）の 2 つの前提があります。
- AI の連携ツールが扱うのは、「どの AI に、どの順で、どう仕事を渡すか」です。Mutual Stack が扱うのは、「何を作るか、なぜ決めたか、誰が承認したか、変更がどこに及ぶか」です。層が違うので競合しません。
- 連携ツールは、Mutual Stack の下で使う部品の候補です。部品を入れ替えても、仕様・議論の記録・承認は Mutual Stack の側に残します。
- 目的が近いのは、仕様駆動開発のツールです。ID によるつながりや変更時の見直しの提示は、すでに備えているツールがあります。Mutual Stack は、足りる部分を自作せず、どこに重点を置くかを確かめながら進めます。
- LangSmith や Langfuse などの観測のツールは、「AI がどう動いたか」を記録します。「後から辿れるようにする」という考え方は Mutual Stack と似ていますが、辿る対象が違います。両者を ID でつなぐと補い合えます。つなぐ仕組みは案で、未実装です。

## 1. 層の区別

```mermaid
flowchart TB
  subgraph L1["開発の構造"]
    MS["Mutual Stack<br/>仕様・議論の記録・承認"]
  end
  subgraph L2["手順の制御"]
    WF["LangGraph、CrewAI など"]
  end
  subgraph L3["AI の起動と分担"]
    CLI["orchestmux、CAO、agentchattr など"]
  end
  subgraph L4["通信の規約"]
    A2A["A2A など"]
  end
  L1 -->|"何を、どの範囲で行うか"| L2
  L2 -->|"誰に渡すか"| L3
  L3 -->|"どう話すか"| L4
  L3 -.->|"結果と発言"| L1
  OBS["観測<br/>LangSmith、Langfuse など"]
  L2 -.->|"動きの記録"| OBS
  L3 -.->|"動きの記録"| OBS
  L4 -.->|"動きの記録"| OBS
```

図は、層の上下の関係を示します。下の 3 つの層は、必要になった段階で選ぶ部品で、すべてを使うとは限りません。

観測は、5 つ目の層ではありません。AI が動く下の 3 つの層を、横から記録する部品です。内容は「4. 観測のツールとの関係」に書いています。

| 層 | 答える問い | 該当するもの |
|---|---|---|
| 開発の構造 | 何を作るか。なぜ決めたか。誰が承認したか。変更がどこに及ぶか | Mutual Stack |
| 手順の制御 | 次に誰が何をするか。途中の状態をどう保つか | LangGraph、CrewAI |
| AI の起動と分担 | どの CLI に仕事を渡し、結果をどう受け取るか | orchestmux、CAO、agentchattr |
| 通信の規約 | 別々に作られた AI 同士がどう話すか | A2A |

### 各ツールが公式に説明していること

| ツール | 公式の説明の要約 | ライセンス |
|---|---|---|
| [LangGraph](https://github.com/langchain-ai/langgraph) | 長く動き、状態を持つエージェントを作るための、低水準のオーケストレーションのフレームワークです。中断からの再開、人による確認の挟み込み、記憶を備えます。 | MIT |
| [CrewAI](https://github.com/crewAIInc/crewAI) | 複数のエージェントによるワークフローを作る Python のフレームワークです。役割を持つエージェントの協働（Crews）と、イベント駆動の制御（Flows）を備えます。MCP と A2A への対応を挙げています。 | MIT |
| [orchestmux](https://github.com/layl-labs/orchestmux) | tmux を使う軽量のツールです。Claude Code などの調整役が、複数のコーディング用 CLI に仕事を渡し、各 CLI が完了を報告するまで待ちます。 | MIT |
| [CAO（CLI Agent Orchestrator）](https://github.com/awslabs/cli-agent-orchestrator) | 監督役が、複数のコーディング用 CLI に並列または順番に仕事を任せるためのツールです。ローカルのサーバーが各 CLI を別々の tmux セッションで起動します。Claude Code、Grok Build CLI など 14 の CLI に対応し、ツールの制限の機能があります。 | Apache-2.0 |
| [agentchattr](https://github.com/bcurts/agentchattr) | コーディング用の AI と人が、チャンネルのあるチャットで話すためのローカルのサーバーです。メンションされた AI の端末に、サーバーが指示を送ります。 | MIT |
| [A2A（Agent2Agent）](https://github.com/a2aproject/A2A) | 別々の枠組みや組織で作られたエージェントが、内部の状態を見せずに通信するための公開の規約です。Linux Foundation のプロジェクトで、HTTP 上の JSON-RPC 2.0 を使います。 | Apache-2.0 |

これらのツールは、AI を動かし、つなぐことを主な目的としています。要求から運用保守までの仕様のつながりを管理することは、上の説明には含まれていません。ただし、各ツールのすべての機能を確かめたわけではありません。

## 2. 部品が替わっても Mutual Stack の側に残すもの

連携ツールは、数か月で入れ替わる可能性があります。そのため、次の 3 つは連携ツールの中に置かず、Mutual Stack の形式で持ちます。

```mermaid
flowchart LR
  subgraph KEEP["Mutual Stack の側に残すもの"]
    direction TB
    S["仕様"]
    D["議論の記録"]
    A["承認"]
  end
  subgraph SWAP["入れ替えられる部品"]
    direction TB
    T1["議論の場"]
    T2["AI の起動と分担"]
    T3["手順の制御"]
    T4["通信の規約"]
  end
  SWAP -->|"提案・発言・結果"| KEEP
  KEEP -->|"読む範囲・変更できる場所"| SWAP
```

| 残すもの | 今あるもの | 目指すこと |
|---|---|---|
| 仕様 | 仕様の形式は [mutualspec](https://github.com/shuji-bonji/mutualspec) で設計しています。設計の段階で、実装は始めていません。 | 要求・設計・実装・テストを ID で結び、仕様が変わったときに見直す箇所を示します。 |
| 議論の記録 | [discussions/](../discussions/README.md) に、Markdown と YAML で 1 件ずつ残しています。記録には、もとになった議論の場所を書きます。形式は仮です。 | 議論の場を替えても同じ形式で残し、結論を仕様の原本へ渡します。 |
| 承認 | 人が自分の GitHub のアカウントでプルリクエストをマージすることを、承認としています（[DSC-0001](../discussions/DSC-0001.md) の前提 3）。 | AI が読み取れる範囲と変更できる場所を、人が事前に決めます。範囲を超える場合は、人に判断を戻します。 |

チャットでの発言や、連携ツールの中の完了の報告は、それだけでは承認になりません。連携ツールを替えても、承認の記録は GitHub の履歴に残ります。

## 3. 仕様駆動開発のツールとの関係

仕様をもとに AI と開発する点で、目的が近いのは仕様駆動開発のツールです。ここでは、OpenSpec、Spec Kit、Kiro、BMad Method の 4 つを、次の 3 つの観点で読みました。

1. 要求から運用保守までを ID でつなぐか
2. 要求が変わったとき、見直す箇所を示すか
3. 判断の理由と承認者を、後から辿れるか

### 公式の文書で確かめられたこと

| 観点 | [OpenSpec](https://github.com/Fission-AI/OpenSpec) | [Spec Kit](https://github.com/github/spec-kit) | [Kiro](https://kiro.dev/docs/specs/) | [BMad Method](https://github.com/bmad-code-org/BMAD-METHOD) |
|---|---|---|---|---|
| 1. ID のつながり | 要求は名前の付いた見出しで書き、シナリオを添えます。番号の形の ID は、読んだ文書では確認できませんでした。 | 機能要求に `FR-001`、成功基準に `SC-001`、タスクに `T001` を付けます。タスクには、対応するユーザーストーリー（`US1`）のラベルを付けます。 | 要求を EARS の形で書き、個々の要求を実装まで追えると説明しています。IDE では、要求からプロパティベースのテストを作り、要求とテストのつながりを保ちます。 | 要求に `REQ-NN` などの ID を付け、ストーリーの `covers` に、そのストーリーが満たす要求の ID を書きます。`tickets.py trace` が、要求の網羅を確かめます。追加のモジュールに、要求とテストの対応を調べる機能があります。 |
| 2. 変更時の見直し | 変更は 1 つのフォルダーにまとめ、仕様の差分（追加・変更・削除）で書きます。完了すると、差分を仕様の原本に取り込みます。変更が触れる見込みの範囲を、作成者が `affected_areas` に書けます。 | `/speckit-analyze` が、仕様・計画・タスクの間の矛盾と、タスクの無い要求を報告します。ファイルは変更しません。`/speckit-converge` は、コードと仕様の差を新しいタスクにします。変更の履歴は追わないと明記しています。 | 要求を更新し、設計を更新したうえで、Sync Files を選ぶと、新しい要求に対応するタスクを作ります。 | 要求が変わったことを伝えると、担当のエージェントが関係する文書とストーリーを読みます。要求の ID は変えずに更新し、古くなったストーリーを示します。完了したストーリーは書き換えず、新しいストーリーで変更を扱います。 |
| 3. 理由と承認 | 変更ごとに、意図を書く `proposal.md` と、設計上の決定を書く `design.md` を持ちます。完了した変更は、保管用のフォルダーに残ります。チームでは、プルリクエストで差分をレビューする進め方を示しています。 | `/speckit-clarify` が、質問と回答を、日付の見出しの下に仕様へ書き込みます。プロジェクトの原則（constitution）に反する箇所は、重大な指摘として報告します。 | 要求・設計・タスクの各段階の間に、承認の区切りがあります。Quick Spec は、この区切りを省きます。 | チケットに、日付の付いた `Decision:` の行を残します。組織向けに、5 つの承認の区切りを示しています。実装は `built` で止まり、完了にするのは人です。複数のエージェントによる議論の機能があり、終了時に要約を保存できます。 |

### 分かったこと

- 上の 3 つの観点は、Mutual Stack だけの特徴ではありません。とくに BMad Method は、要求の ID、網羅の確認、変更時に古くなったストーリーの提示、日付の付いた決定の記録を備えています。Spec Kit も、ID と網羅の分析を備えています。
- したがって、これらのツールで足りる部分があります。Mutual Stack は、既存のもので足りる部分を自作しない方針です（[README](../README.md) のロードマップ）。

### 確かめられなかったこと

次の点は、読んだ文書の範囲では確認できませんでした。「無い」ことを確かめたわけではありません。

- 運用保守で分かったこと（障害や問い合わせなど）を、ID で要求に結びつける仕組み。BMad Method には、エピックの終わりに行う振り返りがあります。
- 承認した人が誰であるかを、記録の決まった欄に残す仕組み。
- 議論の発言から、仕様の該当する箇所までを辿る仕組み。

### Mutual Stack が重点を置くこと

主眼から、重点を 5 つ取り出しました。どれも目指すことで、運用を始めているものは一部です。それぞれの状態を表に書きます。ほかのツールとの違いになるかどうかは、上の未確認の点を確かめてから判断します。

| 重点 | 内容 | 状態 |
|---|---|---|
| 全工程を扱う | 要求から要件を洗い出し、設計、実装、テストを経て、運用保守と改善までを継続して扱います。実装だけを対象にしません。 | 未実装です。最初の題材は MutualSpec 自身です。 |
| 共通するデータ構造 | すべての工程で、人にも AI にも読める同じデータ構造を使います。 | 形式は [mutualspec](https://github.com/shuji-bonji/mutualspec) で設計しています。実装は始めていません。 |
| 全工程のトレーサビリティ | 要求、要件、設計、実装、テスト、運用保守で分かったことを、互いに辿れるようにします。 | 未実装です。 |
| 役割の明確化 | 人と AI の役割を分けます。提案は AI、合否の判定はツール、承認は人が行います（[README](../README.md) の主旨と目的の 6）。 | 承認は、人によるプルリクエストのマージで運用しています。判定を行うツールは未実装です。 |
| 目的と経緯の把握 | 人と AI の双方が、何のために作るのか、なぜそう決めたのか、誰が承認したのかを、いつでも確かめられるようにします。 | 議論の記録と、プルリクエストのマージによる承認を運用しています。記録の形式は仮です。 |

承認の方法と、道具に依存しない記録は、4 つ目と 5 つ目の重点を支える手段です。内容は「2. 部品が替わっても Mutual Stack の側に残すもの」に書いています。

## 4. 観測のツールとの関係

LangSmith や Langfuse は、AI が動いた記録を残して調べるためのツールです。この文書では「観測のツール」と呼びます。「後から辿れるようにする」という考え方は、Mutual Stack のトレーサビリティとよく似ています。違うのは、辿る対象です。

### 辿る対象の違い

| | 観測のツール | Mutual Stack のトレーサビリティ |
|---|---|---|
| 答える問い | AI はどう動いたか | なぜ作るのか。誰が承認したか。変更がどこに及ぶか |
| 記録するもの | モデルの呼び出し、ツールの呼び出し、入力と出力、時間、トークンの量と費用 | 要求・設計・実装・テストのつながりと、判断の理由 |
| 記録の単位 | 1 回の実行（トレース）と、その中の 1 つずつの処理 | ID を持つ仕様の項目と、議論の記録 |
| 作られ方 | 設定しておくと、実行のたびにツールが記録します | 人と AI が書き、人が承認します |
| 残す期間 | サービスと設定によります。LangSmith のクラウド版は、基本が 14 日、延長すると 180 日です | システムが続く限り残します |

Mutual Stack の列は目指すことで、仕様のつながりは未実装です（「3. 仕様駆動開発のツールとの関係」の重点の表）。

### 各ツールが公式に説明していること

| ツール | 公式の説明の要約 | 提供の形 |
|---|---|---|
| [LangSmith](https://docs.langchain.com/langsmith/observability) | エージェントが行った処理を記録し、調べるためのサービスです。モデルの呼び出しやツールの呼び出しを 1 つずつ「run」として記録し、1 回の操作の run を「trace」にまとめます。trace は、すべての run の入力と出力を含みます。OpenTelemetry の形式の記録を受け取れます。 | クラウド版が基本です。自分の環境で動かす形は、Enterprise プランの追加契約です。 |
| [Langfuse](https://langfuse.com/docs/observability/overview) | LLM を使うアプリケーションのトレースと観測のためのプラットフォームです。送ったプロンプト、モデルの応答、トークンの量、時間、途中のツールの呼び出しを記録します。OpenTelemetry の形式の記録を、HTTP で受け取れます。gRPC には対応していないと書いています。 | クラウド版と、自分の環境で動かす形があります。中心の機能は MIT ライセンスで、一部の追加機能は別のライセンスです。 |
| [Claude Code の監視の機能](https://code.claude.com/docs/en/monitoring-usage) | 利用量、費用、ツールの動きを、OpenTelemetry で外へ出力できます。処理の流れの記録（トレース）はベータ版で、既定では無効です。プロンプトの本文、ツールへの入力、ツールの内容は、既定では伏せられます。独自の属性を付ける設定があります。 | Claude Code の機能です。記録の送り先は利用者が決めます。 |

OpenTelemetry は、記録を出力するための共通の規格です。上の 3 つはどれも対応しているので、記録を出す側と受け取る側を、別々に選べます。ただし Langfuse は、生成 AI 向けの属性の取り決めはまだ変わり続けていると書いています。

### ID でつなぐと補い合える

観測の記録に仕様の ID を付けると、両者をつなげます。これは案で、未実装です。

```mermaid
flowchart LR
  R["要求<br/>ID を持つ"] --> W["AI の作業"]
  W -->|"要求の ID を付けて記録"| O["観測のツール"]
  O -->|"失敗や費用から分かったこと"| F["フィードバック"]
  F -->|"人が判断して見直す"| R
```

- つなぐと、「この要求の実装で、AI が何度失敗したか」のような問いを調べ、要求の見直しに戻せます。[README](../README.md) の主旨と目的の 9「改善の循環」に当たります。
- 観測の記録は、期間が過ぎると消える前提で扱います。残す必要のある結論だけを、Mutual Stack の側に書き写します。「2. 部品が替わっても Mutual Stack の側に残すもの」と同じ考え方です。
- 観測の記録は、承認の記録にはなりません。承認は、人によるプルリクエストのマージです。

| | 今あるもの | 目指すこと（案） |
|---|---|---|
| 観測 | 観測のツールは使っていません。議論の経過は、議論の場の記録と [discussions/](../discussions/README.md) で辿っています。 | AI に実装を任せる段階で、AI の動きを記録します。記録には、対応する仕様の ID を付けます。 |
| ツールの選び方 | 決めていません。 | 特定のサービスに固定せず、OpenTelemetry で記録を出す形を検討します。 |

導入の時期、使うツール、OpenTelemetry を使うかどうかは、どれも決めていません。

### 使う前に確かめること

- 観測のツールは、AI への入力と出力を記録します。クラウド版を使うと、その内容がサービスの側に保存されます。非公開の案件では、送る内容と保存先を先に確かめます。
- Claude Code は、プロンプトの本文などを既定では伏せます。伏せたままでは、後から内容を調べられません。どこまで記録するかは、案件ごとに決める必要があります。
- 仕様の ID を記録に付ける方法は、試していません。LangSmith にはメタデータのキーを付ける方法があり、Claude Code には独自の属性を付ける設定があります。これらで足りるかどうかは未確認です。

## 5. この文書の限界

- ほかのツールの説明は、2026-12-31 に読んだ公式の文書にもとづきます。どのツールも更新が速いので、判断に使う前に最新の文書を確かめてください。
- 実際に動かして確かめたのは、agentchattr だけです。ほかのツールは、文書を読んだだけです。
- 仕様駆動開発のツールは、上の 3 つの観点に関係する文書だけを読みました。全体の比較調査は行っていません。
- A2A を使う CLI は、個別のツールを確認していません。
- 観測のツールは、LangSmith、Langfuse、Claude Code の監視の機能について、上に書いた点に関係する文書だけを読みました。どれも動かしていません。ほかの観測のツールは調べていません。

## 出典

すべて 2026-12-31 に参照しました。

| 対象 | 読んだ文書 |
|---|---|
| LangGraph | [README](https://github.com/langchain-ai/langgraph/blob/main/README.md) |
| CrewAI | [README](https://github.com/crewAIInc/crewAI/blob/main/README.md) |
| orchestmux | [README](https://github.com/layl-labs/orchestmux/blob/main/README.md) |
| CAO | [README](https://github.com/awslabs/cli-agent-orchestrator/blob/main/README.md) |
| agentchattr | [README](https://github.com/bcurts/agentchattr/blob/main/README.md) |
| A2A | [README](https://github.com/a2aproject/A2A/blob/main/README.md) |
| OpenSpec | [README](https://github.com/Fission-AI/OpenSpec/blob/main/README.md)、[Concepts](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md)、[Reviewing a Change](https://github.com/Fission-AI/OpenSpec/blob/main/docs/reviewing-changes.md)、[Team Workflow](https://github.com/Fission-AI/OpenSpec/blob/main/docs/team-workflow.md)、[Change Metadata](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/reference/configuration/change-metadata.md) |
| Spec Kit | [README](https://github.com/github/spec-kit/blob/main/README.md)、[spec-template](https://github.com/github/spec-kit/blob/main/templates/spec-template.md)、[tasks-template](https://github.com/github/spec-kit/blob/main/templates/tasks-template.md)、[analyze](https://github.com/github/spec-kit/blob/main/templates/commands/analyze.md)、[clarify](https://github.com/github/spec-kit/blob/main/templates/commands/clarify.md)、[converge](https://github.com/github/spec-kit/blob/main/templates/commands/converge.md) |
| Kiro | [Specs](https://kiro.dev/docs/specs/)、[Feature Specs](https://kiro.dev/docs/specs/feature-specs/)、[Best practices](https://kiro.dev/docs/specs/best-practices/)、[Correctness](https://kiro.dev/docs/specs/correctness/) |
| BMad Method | [README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md)、[How BMad Works](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/start/how-bmad-works.md)、[The Ticket Tree](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/reference/ticket-tree.md)、[Learn and Adjust](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/learn/learn-and-adjust.md)、[Plan Inside an Organization](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/plan/plan-inside-an-organization.md)、[Test Completed Work](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/test-completed-work.md)、[Run Multi-Agent Discussions](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/customize/run-multi-agent-discussions.md) |
| LangSmith | [Observability](https://docs.langchain.com/langsmith/observability)、[Observability concepts](https://docs.langchain.com/langsmith/observability-concepts)、[Trace with OpenTelemetry](https://docs.langchain.com/langsmith/trace-with-opentelemetry)、[Security overview](https://docs.langchain.com/langsmith/security-overview)、[Self-hosted](https://docs.langchain.com/langsmith/self-hosted) |
| Langfuse | [Observability の Overview](https://langfuse.com/docs/observability/overview)、[OpenTelemetry](https://langfuse.com/integrations/native/opentelemetry)、[Self-host Langfuse](https://langfuse.com/self-hosting)、[Self-Hosted Pricing](https://langfuse.com/pricing-self-host)、[LICENSE](https://github.com/langfuse/langfuse/blob/main/LICENSE) |
| Claude Code の監視の機能 | [Monitoring](https://code.claude.com/docs/en/monitoring-usage) |
