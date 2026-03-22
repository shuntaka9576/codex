# Codex CLI プロジェクト読解ガイド

## プロジェクト概要

**Codex CLI** は OpenAI が開発したローカル動作のAIコーディングエージェント。ターミナル上でインタラクティブに動作し、コード修正・コマンド実行・ファイル操作をサンドボックス内で安全に行う。

- **言語**: Rust（コア）+ TypeScript/Node.js（CLIラッパー・SDK）
- **構成**: ハイブリッドモノレポ（Cargo workspace 77クレート + pnpm workspace 4パッケージ）
- **ビルド**: Cargo（開発）、Bazel（クロスプラットフォームリリース）、pnpm（JS側）

---

## 推奨する読み進め順序

### Phase 1: 全体像の把握（まず最初に）

| 順序 | ファイル | 目的 |
|------|----------|------|
| 1 | `README.md` | プロジェクトの目的・使い方の概要 |
| 2 | `AGENTS.md` | コーディング規約・アーキテクチャの全体方針 |
| 3 | `codex-rs/Cargo.toml` | 77クレートの一覧と依存関係の俯瞰 |
| 4 | `codex-rs/README.md` | Rust側の構造説明 |
| 5 | `justfile` | 開発コマンド一覧（fmt, test, build等） |

### Phase 2: エントリポイントを追う

ユーザーが `codex` コマンドを実行してから応答が返るまでの流れを追う。

| 順序 | ファイル | 役割 |
|------|----------|------|
| 1 | `codex-cli/bin/codex.js` | Node.jsラッパー。プラットフォーム検出→Rustバイナリをspawn |
| 2 | `codex-rs/cli/src/main.rs` | Rust CLIエントリ。clap引数パース→サブコマンド分岐 |
| 3 | `codex-rs/tui/src/lib.rs` | TUI起動。認証→app-server起動→接続確立 |
| 4 | `codex-rs/app-server/src/lib.rs` | メッセージプロセッサの初期化。JSON-RPCサーバー |
| 5 | `codex-rs/app-server/src/message_processor.rs` | リクエストのディスパッチ |
| 6 | `codex-rs/core/src/lib.rs` | コアビジネスロジック。LLM呼び出し・ツール実行 |

### Phase 3: プロトコル・データモデル

エージェントがどのようなメッセージをやり取りするかを理解する。

| 順序 | ファイル | 内容 |
|------|----------|------|
| 1 | `codex-rs/protocol/src/protocol.rs` | Submission（入力）とEvent（出力）の定義 |
| 2 | `codex-rs/app-server-protocol/src/` | JSON-RPCリクエスト/レスポンス型 |
| 3 | `codex-rs/config/src/lib.rs` | 設定ロード・マージの仕組み |

### Phase 4: サンドボックス・セキュリティ

Codexの最大の特徴であるサンドボックス実行を理解する。

| ファイル | 内容 |
|----------|------|
| `codex-rs/execpolicy/` | 実行承認ポリシー |
| `codex-rs/linux-sandbox/` | Linux Landlock/seccomp サンドボックス |
| `codex-rs/core/src/` 内のsandbox関連 | macOS Seatbelt統合 |
| `codex-rs/windows-sandbox-rs/` | Windows制限トークン |

### Phase 5: 拡張ポイント

| ファイル | 内容 |
|----------|------|
| `codex-rs/mcp-server/` | MCP（Model Context Protocol）サーバー実装 |
| `codex-rs/rmcp-client/` | MCPクライアント |
| `codex-rs/connectors/` | Ollama/LMStudio等のコネクタ |
| `sdk/typescript/src/` | TypeScript SDK |

### Phase 6: ビルド・CI

| ファイル | 内容 |
|----------|------|
| `MODULE.bazel` | Bazelビルド設定（クロスコンパイル） |
| `.github/workflows/rust-ci.yml` | Rust CI（最も包括的） |
| `.github/workflows/ci.yml` | Node/pnpm CI |

---

## アーキテクチャのデータフロー

```
ユーザー入力 (Terminal)
    ↓
codex.js (Node.js) → プラットフォーム検出 → Rustバイナリ spawn
    ↓
cli/main.rs → 引数パース → TUI or Exec モード
    ↓
tui/lib.rs → 認証 → app-server 起動
    ↓
app-server → JSON-RPC 2.0 → MessageProcessor
    ↓
core (codex-core) → LLM API 呼び出し → レスポンスストリーミング
    ↓
ツール実行要求 → 承認ワークフロー → サンドボックス内で実行
    ↓
結果をEvent として TUI に返却 → 画面描画
```

---

## 読解のコツ

1. **`codex-rs/README.md` のクレート一覧を手元に置く** - 77クレートの関係を見失わないため
2. **Phase 2 のエントリポイント追跡が最重要** - ここで全体の流れが掴める
3. **`protocol/` を先に読む** - データ型を知っていると他のコードが格段に読みやすくなる
4. **utils/ は必要になったら読む** - ユーティリティは後回しでOK
5. **Bazel関連は最後** - 開発時はCargoで十分、Bazelはリリースビルド用
