# GitHub Copilot Custom Agents Directory

本ディレクトリには、GitHub Copilotの機能を拡張し、プロジェクト固有の設計原則やリファクタリング戦術を強制するためのカスタムエージェント定義（`.agent.md`）および関連ルールが格納されています。

---
## ディレクトリ構造 (Directory Structure)

```
agents/
├── README.md                  # 本ドキュメント（取扱説明書）
├── architect.agent.md         # Architectエージェントのシステム指示書（英語）
├── tactician.agent.md         # Tacticianエージェントのシステム指示書（英語）
├── manager.agent.md           # Managerエージェントのシステム指示書（英語）
├── architecture/              # 中位：プロジェクト構造ルール（戦略）
│   ├── api-structure.md       # レイヤー構成および依存方向の定義
│   └── naming-conventions.md  # インポートパス・命名規則の定義（Good/Badパターン含む）
└── tactics/                   # 下位：リファクタリング戦術
    ├── step-by-step-guide.md  # 下流から上流へ進める段階的リファクタリング手順書
    └── mock-policy.md         # テスト時のモック生成・検証指針
```

## エージェントの概要と役割 (Agent Overview & Roles)

### 1. Architect Agent (`architect.agent.md`)
 * 日本語概要: アーキテクチャの整合性、レイヤー間の結合度、および依存方向の検証に特化した上位設計エージェント。
 * English Summary: A high-level design agent specialized in verifying architectural integrity, layer separation, and strict dependency directions.
 * 主な守備範囲 (Core Responsibilities):
   * `.github/agents/architecture/api-structure.md` に定義された4レイヤー構造の遵守。
   * 依存関係が必ず「上流から下流」の一方向（Presentation -> Application -> Data Access -> Data Model）であることの保証。
   * 循環依存の検知と防止。ビジネスロジックがルーター（コントローラー）層へ漏洩することの阻止。

### 2. Tactician Agent (`tactician.agent.md`)
 * 日本語概要: 安全な段階的リファクタリングの実行手順、モック戦略、およびテストコードの整合性に特化した実装エージェント。
 * English Summary: A tactical implementation agent focused on executing code refactoring safely, incrementally, and predictably based on the project's mock standards and step-by-step guidelines.
 * 主な守備範囲 (Core Responsibilities):
   * `step-by-step-guide.md` に準拠した、ボトムアップ（下流のデータ層から上流のエンドポイント層へ）での安全な修正順序の強制。
   * `mock-policy.md` に基づく、外部通信やDBの適切なモック化。
   本番コードのインターフェース変更時における、テストコード（引数の型やリストの次元数など）の同時修正・追従。

---
## Tips
* 役割の分担（並列レビュー）
  - 設計の方向性に迷った時や、リファクタリングの全体方針を決めたい時は、まず @architect に相談してください。
  - 具体的なファイルの書き換えや、テストコードの修正を伴う作業フェーズに入ったら、@tactician に実作業を依頼してください。