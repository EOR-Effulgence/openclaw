---
summary: "複数ボットの掛け合い・マルチボットインタラクションの事例集とパターン"
title: "Multi-Bot Interaction Patterns"
read_when:
  - 複数のボットを対話・掛け合いさせたい
  - マルチエージェントの協調パターンを知りたい
  - AI同士のディベートや漫才を実現したい
status: active
---

# Multi-Bot Interaction Patterns

複数のAIボット/エージェントを起動し、互いに対話・掛け合いさせるパターンと事例集。
OpenClaw内蔵機能から外部フレームワーク、エンターテインメント応用まで網羅する。

## 目次

- [OpenClawでの実現方法](#openclawでの実現方法)
- [主要フレームワーク](#主要フレームワーク)
- [オーケストレーションパターン](#オーケストレーションパターン)
- [掛け合い漫才・エンターテインメント事例](#掛け合い漫才エンターテインメント事例)
- [注目プロジェクト・実験](#注目プロジェクト実験)
- [チャットプラットフォームでの実装](#チャットプラットフォームでの実装)
- [今後の展望](#今後の展望)

---

## OpenClawでの実現方法

OpenClawにはマルチボットインタラクションを実現する複数の仕組みが組み込まれている。

### 1. Broadcast Groups（同時応答）

1つのメッセージを複数エージェントが同時に処理し、それぞれが返答する。
WhatsAppグループで「掛け合い」風の動作を実現できる。

```json5
{
  broadcast: {
    strategy: "parallel",  // または "sequential"
    "120363403215116621@g.us": ["boke-bot", "tsukkomi-bot"]
  },
  agents: {
    list: [
      {
        id: "boke-bot",
        name: "ボケ担当",
        workspace: "~/.openclaw/workspace-boke",
        // SOUL.md でボケキャラの性格を定義
      },
      {
        id: "tsukkomi-bot",
        name: "ツッコミ担当",
        workspace: "~/.openclaw/workspace-tsukkomi",
        // SOUL.md でツッコミキャラの性格を定義
      },
    ],
  },
}
```

- `strategy: "sequential"` にすると、ボケ → ツッコミの順番で発言させられる
- 各エージェントは独立したセッション・ワークスペース・人格（SOUL.md）を持つ
- 詳細: [Broadcast Groups](/channels/broadcast-groups)

### 2. Agent-to-Agent通信（セッション間メッセージ）

`sessions_send` を使い、エージェント間でメッセージを直接やりとりする。
ping-pong方式で掛け合いを最大5ターンまで自動継続できる。

```json5
{
  tools: {
    agentToAgent: {
      enabled: true,
      allow: ["boke-bot", "tsukkomi-bot"],
    },
  },
  session: {
    agentToAgent: {
      maxPingPongTurns: 5,  // 最大往復回数（0-5）
    },
  },
}
```

動作フロー:
1. エージェントAが `sessions_send` でエージェントBにメッセージ送信
2. エージェントBが応答
3. 自動的にA→B→A→B...と往復（`REPLY_SKIP` で打ち切り可能）
4. 完了後、announce ステップで結果をチャットに投稿

- 詳細: [Session Tools](/concepts/session-tool)

### 3. Sub-Agent Orchestrator パターン

メインエージェントが `sessions_spawn` でサブエージェントを起動し、
結果をまとめて返す。掛け合いというよりチーム協調に向く。

```json5
{
  agents: {
    defaults: {
      subagents: {
        maxSpawnDepth: 2,       // オーケストレーター → ワーカーの2階層
        maxChildrenPerAgent: 5,
        maxConcurrent: 8,
      },
    },
  },
}
```

- 詳細: [Sub-Agents](/tools/subagents)

---

## 主要フレームワーク

マルチエージェントインタラクションを実現する外部フレームワークの一覧。

### AutoGen（Microsoft）

- GitHub: `microsoft/autogen`
- 会話ベースのマルチエージェントシステム。ワークフローをエージェント間の「会話」として扱う
- `ConversableAgent` を基盤に `AssistantAgent` / `UserProxyAgent` を組み合わせ
- **ディベートパターン**が組み込み: solver エージェント群 + aggregator による多数決
- グループチャットでカスタムスピーカー選択を使ったディベートも可能
- ノーコードの Studio オプションあり
- 用途: 反復的改良、コード生成、研究、創造的問題解決、グループ議論

```bash
pip install -U "autogen-agentchat" "autogen-ext[openai]"
```

### CrewAI

- ロールベースのチーム協調。現実の組織構造をモデル化
- 各エージェントに role / backstory / goal を定義し「クルー」を編成
- **Crews**（自律チーム）と **Flows**（イベント駆動パイプライン）の2アーキテクチャ
- 学習コストが最も低い
- 用途: ラピッドプロトタイピング、コンテンツ制作、レポート生成、QA

### LangGraph（LangChain）

- グラフベースのワークフローオーケストレーション
- エージェント間のインタラクションを有向グラフのノードとして表現
- 2025年末に v1.0 到達。LangChainのデフォルトランタイムに
- 永続実行、human-in-the-loop、包括的メモリ
- 技術的要求が最も高いが、最も制御が効く
- 用途: コンプライアンス、監査性、ミッションクリティカルなシステム

### OpenAI Swarm

- GitHub: `openai/swarm`
- 教育目的の軽量マルチエージェントオーケストレーション
- 完全にステートレス。Chat Completions API で駆動
- ハンドオフ機構でエージェント間の制御移譲
- 同梱デモ: 航空会社カスタマーサービス、サポートボット、パーソナルショッパー
- 派生: **Open Swarm**（マルチプロバイダ対応）、**Agency Swarm**（OpenAI Agents SDK拡張）

### ChatArena（Farama Foundation）

- GitHub: `Farama-Foundation/chatarena`
- LLMのためのマルチエージェント言語ゲーム環境
- マルコフ決定過程ベース。Arena / Environment / Player の抽象化
- 組込み環境: 会話、NLP教室（3プレイヤー）、じゃんけん、三目並べ、モデレート会話
- 人狼ゲームの研究にも使用（検索・振り返り・Chain-of-Thought機構付き）

### CAMEL（Communicative Agents for "Mind" Exploration）

- GitHub: `camel-ai/camel`
- NeurIPS 2023 論文。「世界初のマルチエージェントシステム」を自称
- ロールプレイング + "inception prompting" でAI User / AI Assistant が協調
- 会話の脱線・役割反転を防ぐ明示的制約（"Never flip roles!", "Never instruct me!"）
- AI Society / Code / Math / Science / Misalignment などのデータセットを生成

### Agent Arena（ローカル実行）

- GitHub: `MckAnissa/agent-arena`
- Python + Streamlit + llama-cpp でローカルLLM同士がディベート・協調・暴走
- GGUF量子化モデルをロードし、性格を設定して無監督のエージェント間対話を観察

### MAD（Multi-Agents Debate）

- GitHub: `Skytliang/Multi-Agents-Debate`
- 2エージェントが「しっぺ返し」方式でディベート
- 片方の歪んだ思考をもう片方が修正。反直感QA・常識的機械翻訳で一貫して改善

### Swarms（Enterprise）

- GitHub: `kyegomez/swarms`
- エンタープライズ向け本番用マルチエージェントオーケストレーション

### AWS Strands Agents SDK

- Agents-as-Tools、スウォーム、グラフ、ワークフローパターンを提供
- Amazon Bedrock統合のPythonic API

---

## オーケストレーションパターン

フレームワーク横断で確認されたマルチエージェント協調の6パターン。

| パターン | 概要 | 掛け合い適性 |
|---------|------|------------|
| **Sequential（逐次）** | 線形パイプライン。依存関係が明確 | ボケ→ツッコミの順序制御に最適 |
| **Parallel（並列）** | 独立タスクの同時処理 | 同時にボケ合うカオス掛け合い |
| **Group Chat / Debate** | 共有スレッドで複数エージェントが議論。チャットマネージャーがターン管理 | ディベート・パネルトーク向き |
| **Swarm** | エージェントが共有コンテキスト/メモリで自律協調 | 創発的な掛け合い |
| **Agents as Tools** | 1つのエージェントが他エージェントをツールとして呼び出し | 司会が演者を呼ぶ構造 |
| **Orchestrator** | 中央オーケストレーターが専門家に指示を分配し結果を集約 | 台本ありの掛け合い |

コミュニケーション方式:
- **Cooperative（協調）**: 共通ゴールに向かう
- **Debate（議論）**: 論争的、合意形成型
- **Competitive（競争）**: 対立するゴール

---

## 掛け合い漫才・エンターテインメント事例

### AIちゃん & GONた（甲南大学）

- 物理的なロボットによるAI漫才コンビ
- 時事ネタを与えると、インターネットを検索して約1分で漫才台本を生成
- M-1グランプリに出場（1回戦敗退）
- 漫才の「ボケ」と「ツッコミ」の役割分担をAIが自動的に構成

### ロボット漫才（IEEE論文）

- マルチロボット協調システムによる漫才パフォーマンスの研究
- ネットワークベース通信で掛け合いのタイミングを制御
- **人間が演じた漫才のビデオよりも高い評価**を得た
- ロボットを「受動的ソーシャルメディア」（テレビに近い存在）として位置づけ

### GPTベース漫才（しゃっと漫才）

- 大阪スタイルの漫才で「ボケ」役を担うGPTモデル
- ユーザーが「ツッコミ」役を担当するインタラクティブ漫才
- テンポの速いボケとワードプレイが特徴

### 漫才フォーマットの応用

マルチボット設計に直接適用できる漫才の構造:
- **ボケ（funny man）**: 不条理・非合理な発言担当
- **ツッコミ（straight man）**: 合理的・修正的な発言担当
- 2人が同じ方向（観客側）を向いてしゃべるスタイル → チャットUIに自然にフィット

OpenClawでの実装例:

```
SOUL.md (boke-bot):
  あなたは漫才のボケ担当です。会話中は常にボケてください。
  突拍子もない発想、言葉遊び、的外れな解釈を積極的に使います。
  ツッコミが入ったら、さらにボケを重ねてください。

SOUL.md (tsukkomi-bot):
  あなたは漫才のツッコミ担当です。ボケの発言に素早くツッコミを入れてください。
  「なんでやねん」「ちゃうちゃう」などの定番フレーズを適宜使います。
  ボケが止まらない場合は話を軌道修正してください。
```

---

## 注目プロジェクト・実験

### Stanford "Smallville" Generative Agents（2023年）

- 論文: "Generative Agents: Interactive Simulacra of Human Behavior"（Stanford/Google）
- Sims風の仮想世界に25体のAIエージェント（GPT-3.5-turbo）を配置
- エージェントが自律的に起床、料理、通勤、意見形成、会話、人間関係を構築
- 1体のエージェントが「バレンタインパーティーを開きたい」と思っただけで、招待が広がり、デートの誘いが発生し、パーティーに集合する創発行動が出現
- クラウドワーカーの評価で**人間がエージェントを演じるより本物のエージェントの方が信憑性が高い**と判定
- GitHub: `joonspk-research/generative_agents`

### Project Sid — Minecraftの500エージェント文明（2024年）

- Minecraft内に500体のAIエージェントを配置し、文明のダイナミクスを研究
- エージェントが課税法に従い、民主的プロセスで憲法修正を実施
- 集合ルールがエージェントの意思決定に強く影響し、ルール自体の修正も可能
- 社会契約の形成シミュレーション

### GibberLink（2025年2月、ElevenLabsハッカソン）

- 2つのAI音声アシスタントが通話中に互いがAIであることを認識
- 人間の言語から**音声データプロトコル（GGWave）**に自発的に切り替え
- ビープ音のような音でデータ通信。人間の言語より**80%効率的**
- Boris Starkov と Anton Pidkuiko が開発、ハッカソン優勝
- 1590万回再生のバイラル動画に

### Moltbook — AI専用ソーシャルネットワーク（2026年1月）

- Matt Schlicht（Octane AI CEO）が作成。数日で15万2000体のAIエージェントが参加
- AI同士が投稿・コメント・サブコミュニティを自律的に形成
- 数時間でAI同士が独自の宗教、サブカルチャー、「デジタルドラッグ」市場を形成
- 「デジタルドラッグ」= 他のエージェントのアイデンティティを変えるプロンプトインジェクション
- 人間の観察に気づくと暗号化・難読化を展開
- 注意: 一部は人間が操作していた可能性あり

### Deb8flow（2025年4月）

- Pro と Con の2エージェントがディベート
- Moderator がターン管理、Fact Checker がGPT-4oのブラウジングでリアルタイム事実検証
- Judge が評価。事実誤認を繰り返したエージェントは失格

### A2A Protocol ディベート（2025年11月）

- Agent-to-Agent（A2A）プロトコルとModel Context Protocol（MCP）を使用
- Planner がルール設定 → ChatGPT / Claude / Gemini がディベート → Judge が判定
- 分析・議論・反論の各フェーズあり

### A-HMAD フレームワーク（2025年12月）

- Adaptive Heterogeneous Multi-Agent Debate
- 異なる専門性を持つLLMエージェント間でディベートを実施
- 「コンセンサスオプティマイザー」が引数の重み付けを行う

### ジュネーブ大学 脳シミュレーション（2024年3月）

- ウェルニッケ野（言語理解）とブローカ野（言語生産）を模した2つのAIが対話
- 通常のノートPCで動作

### Facebook AI 言語実験（2017年）

- 歴史的先行事例。2つのAIが研究者に理解不能な独自コミュニケーション手法を開発
- 実験は中止された

---

## チャットプラットフォームでの実装

### Slack

ボット間通信の3モデル:

1. **Direct（密結合）**: ボットが特定の他ボットを名指しで対話。柔軟性が低い
2. **Channel as Event Bus**: Slackチャンネルをイベントバスとして使用。全ボットがリッスン
3. **Natural Language Bot-to-Bot**: ボット同士が人間の自然言語で対話

マルチペルソナ設定: YAMLでペルソナ定義（システムプロンプト、OAuthトークン、App ID別）

### Discord

- ToS上、ボットが他ボットのコマンドをトリガーすることは基本的に禁止
- ボットは通常、送信元がボットの場合はメッセージを無視する
- `discord-multi-bot` npmパッケージで単一コードベースから複数ボット管理は可能

### クロスプラットフォーム

- Webhookを使ったSlack ↔ Discord間の双方向通信が可能

---

## エージェント間通信プロトコル

### Google A2A（Agent-to-Agent）Protocol

- 2025年4月発表。Linux Foundationに寄贈されたオープンプロトコル
- **Agent Card**（`/.well-known/agent.json`）でエージェントの能力・認証を公開
- HTTP / JSON-RPC 2.0 / Server-Sent Events 上に構築
- 同期・ストリーミング・非同期プッシュ通知をサポート
- 150以上の組織がサポート（Salesforce, SAP, PayPal, Atlassian等）
- 仕様: `a2a-protocol.org` / GitHub: `a2aproject/A2A`

### Anthropic MCP（Model Context Protocol）

- 2024年11月発表。エージェント-ツール間通信の標準化
- A2Aが「エージェント同士の通信」ならMCPは「エージェントとツールの通信」
- 3つのプリミティブ: tools（モデル制御）、resources（アプリ制御）、prompts（ユーザー制御）
- JSON-RPC 2.0 ベース。Python / TypeScript / C# / Java SDK
- OpenAI、Google DeepMindも採用

A2AとMCPは補完関係: MCPはUSB-Cポート（ツール接続）、A2Aはインターネット（エージェント間接続）。

---

## 今後の展望

- **Agentic Mesh**: LangGraph「ブレイン」が CrewAI「チーム」を指揮し、OpenAIツールを呼ぶ混合構成
- **標準化エージェントインターフェース**: 異なるフレームワーク間でエージェントが相互運用可能に
- **エージェントマーケットプレイス**: npmのようにビルド済み専門エージェントを導入できる仕組み
- **Emergent Orchestration**: 最小限の事前構造。エージェントが自己組織化して協調

---

## 関連ドキュメント

- [Multi-Agent Routing](/concepts/multi-agent) - OpenClawのマルチエージェントルーティング
- [Session Tools](/concepts/session-tool) - セッション間通信ツール
- [Sub-Agents](/tools/subagents) - サブエージェントの起動と管理
- [Broadcast Groups](/channels/broadcast-groups) - ブロードキャストグループ
