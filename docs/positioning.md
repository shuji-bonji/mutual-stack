# Mutual Stack の位置づけ

この文書は、Mutual Stack が AI の連携ツールや仕様駆動開発のツールとどう違い、どう組み合わせるかを説明します。

> [!NOTE]
> Mutual Stack は構想段階です。この文書では「今あるもの」と「目指すこと」を分けて書きます。
> ほかのツールの説明は、2026-12-31 に各ツールの公式のリポジトリと文書を読んで確かめた範囲に限ります。読んだ文書は「出典」にまとめています。
> ここに挙げるツールの採用は決めていません。議論の場は、当面は agentchattr を使い、最終的には自作を目指します。

## 主眼

Mutual Stack は、コーディングエージェントやハーネス、ループの仕組みを用いてバイブコーディングを行うためのものではありません。

主眼は、要求から要件を洗い出し、設計を行い、運用保守と改善を継続的に行うことです。また、これらに共通するデータ構造を用いて、全工程でトレーサビリティを確保し、人と AI の役割を明確にしたうえで、双方が目的や経緯を常に把握できる方法で開発することです。

コーディングエージェントやハーネス、ループの仕組みは、この主眼のために使う手段です。それ自体は目的ではありません。

## 要点

- AI の連携ツールが扱うのは、「どの AI に、どの順で、どう仕事を渡すか」です。Mutual Stack が扱うのは、「何を作るか、なぜ決めたか、誰が承認したか、変更がどこに及ぶか」です。層が違うので競合しません。
- 連携ツールは、Mutual Stack の下で使う部品の候補です。部品を入れ替えても、仕様・議論の記録・承認は Mutual Stack の側に残します。
- 目的が近いのは、仕様駆動開発のツールです。ID によるつながりや変更時の見直しの提示は、すでに備えているツールがあります。Mutual Stack は、足りる部分を自作せず、どこに重点を置くかを確かめながら進めます。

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
```

図は、層の上下の関係を示します。下の 3 つの層は、必要になった段階で選ぶ部品で、すべてを使うとは限りません。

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

## 4. この文書の限界

- ほかのツールの説明は、2026-12-31 に読んだ公式の文書にもとづきます。どのツールも更新が速いので、判断に使う前に最新の文書を確かめてください。
- 実際に動かして確かめたのは、agentchattr だけです。ほかのツールは、文書を読んだだけです。
- 仕様駆動開発のツールは、上の 3 つの観点に関係する文書だけを読みました。全体の比較調査は行っていません。
- A2A を使う CLI は、個別のツールを確認していません。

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
