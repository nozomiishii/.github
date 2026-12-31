# 業務経歴書

## 基本情報

|        |                                  |
| ------ | -------------------------------- |
| 名前   | 石井　希                         |
| GitHub | <https://github.com/nozomiishii> |
| Web    | <https://nozomiishii.dev>        |

## 概要

ものづくりが好きです。作ったプロダクトでだれかの生活が豊かになったり、遊んでもらえたりしたら幸せです。アイデアの発想から実装、ユーザーに届けるまでの全てを楽しみながら開発しています。

フロントエンドを軸に、バックエンド・モバイル・macOSネイティブ・ブラウザ拡張・IaCまで手掛け、新規立ち上げから保守運用まで幅広いフェーズを経験してきました。チームリーダーとして進捗管理・コードレビュー・技術指導を担った経験もあります。

得意なのは、仕組みで品質を守る開発環境づくりです。ドキュメントは想定より読まれない、人為的なミスは避けられない、という実体験から、CI/CDやLint、テスト自動化、IaCによる環境再現を整備し、手動作業に頼らずに品質を保てる体制を設計してきました。過去のプロジェクトでは、4人が1日かけていた手動テストを30分の自動テストに置き換えています。

現在は個人プロダクトとOSSの開発を通じて、AIエージェントの運用整備、Cloudflare Workers・OpenTofuによる自動運用、マルチプラットフォーム開発を実践しています。

これからも、電子工学からプロダクトデザインまでコンピューターにまつわる領域を幅広く学びながら、ものづくりを続けていきます。

## 技術

### プログラミング言語

TypeScript | Swift | Rust

### フロントエンドフレームワーク・ライブラリ

Next.js | TanStack Start | React | Vite | Tailwind CSS | Storybook | Chromatic | ESLint | Oxfmt | Lefthook | pnpm | Turborepo | Paraglide JS | Zod | Orval | GSAP | React Three Fiber | p5.js | Playwright | Vitest | MSW

### バックエンドフレームワーク・ライブラリ

Hono | Drizzle ORM | Better Auth | Cloudflare Agents SDK | MCP | Bun | OpenAPI | GraphQL | gRPC

### モバイルフレームワーク・ライブラリ

Capacitor | Electron | SwiftUI | WXT | Expo

### ミドルウェア

PostgreSQL | SQLite | Cloudflare D1 | Cloudflare R2

### モニタリング

Sentry

### AIツール・LLMサービス

Claude Code | Codex | Cursor

### 技術系その他（CI、検索エンジン、コード管理）

GitHub Actions | Renovate | release-please | OpenTofu | AWS | GCP | Cloudflare Workers | Cloudflare Access | Vercel | Docker | mise | Stripe | RevenueCat

### デザイン

Figma

### ビジネスツール・コミュニケーション

Linear

### その他

1Password

<https://whatweuse.dev>を参考に分類。

## 強みが発揮されやすい業務

- AIエージェント開発の品質と再現性を保つ運用設計
- GitHub Actions・Renovate・release-pleaseを用いたCI/CDとリリース自動化
- Playwright・Vitest・Storybook・Chromaticを用いた自動テスト（単体・コンポーネント・E2E・VRT・アクセシビリティ）の整備
- OpenTofu・Cloudflare・1PasswordによるIaCと運用セキュリティ設計
- 単一コードベースでのマルチプラットフォーム設計開発
- React・TypeScriptによるコンポーネント設計と共通ライブラリ・デザイントークン構築
- ESLint・Oxfmt・Lefthook・miseによる開発標準化とMonorepo開発
- アクセシビリティに配慮したUI設計と多言語化

## 主な業務経歴

### 個人プロダクト開発 (2025 年 5 月 〜 現在)

#### 【担当業務】プロダクト企画/マルチプラットフォーム開発/AIエージェント基盤設計/IaC・CI基盤構築

- TanStack Start SPA・Cloudflare Workers・Capacitor・ElectronによるWeb・iOS・macOS共通UI構成の設計
- ブラウザ完結型のダンス振り付け解析アプリケーション開発（ffmpeg.wasm・MediaPipe・Web Audio API・IndexedDB）
- 分散学習と発音評価を備えた語学学習アプリケーション開発（Azure Speech SDK）
- YouTubeカスタマイズ向けブラウザ拡張開発（WXT・React）
- Better Auth・Stripe・RevenueCatによる認証（Passkey・OAuth・Magic Link）・課金・日次Cron突合・Sentry監視の実装
- 個人サイト[nozomiishii.dev](https://nozomiishii.dev)の構築（React Three Fiber・GSAP・p5.js）
- フルスタック標準テンプレートの構築（Better Auth・Paraglide JS・Storybook VRT・`@storybook/addon-a11y`・Playwright E2E）
- Claude Code・Codexを並行運用する開発指針・場面別ガイド・スキル・定期実行の整備
- 食事記録・好み管理・飲食店検索を提供する個人向けRemote MCPサーバー開発（Cloudflare Agents SDK・Hono・D1）
- OpenTofu・1Password CLI・self-hosted runnerを用いたCloudflare・AWS・GCP・GitHubのIaC構築（state暗号化、予算上限、リポジトリ設定管理）

前案件の区切りを機に個人プロダクト開発へ注力し、アイデア検証からリリース・監視まで一貫して手掛けています。認証・E2Eテスト・VRT・アクセシビリティ検証まで組み込んだ標準テンプレートと共有設定（`@nozomiishii/config`）を切り出すことで、個人でも同じ品質基準のまま新プロダクトを立ち上げられるようにしました。

マルチプラットフォーム構成では、Web・iOS・macOSのUIを単一ソースへ集約し、プラットフォームごとの重複実装を避けました。ダンス振り付け解析アプリケーションでは、動画の著作権やインフラ費用の課題を避けるため、動画をサーバーへ送信せず、音声抽出・ビート検出・姿勢解析をブラウザ端末内だけで完結させています。課金機能はWebのStripeとiOSのRevenueCatを統一インターフェースで抽象化し、日次Cronで課金状態のずれを検知します。

開発運用では、複数のAIエージェントを並行稼働させても品質を保てるよう、開発指針・場面別ガイド・スキル・定期実行を整備しました。OpenTofuのstate暗号化、シークレットをリポジトリに置かず1Password CLI経由で注入する運用、Pull RequestごとのCloudflare Access保護付きプレビュー生成とクローズ時削除を取り入れ、手動デプロイを廃止してCIからの自動デプロイに統一することで、個人リポジトリ群を安全に保守しています。

### 企業や自治体のCO2排出量の可視化や削減を支援するサービスプラットフォーム開発 (2024 年 5 月 〜 2025 年 4 月)

#### 【担当業務】新規アプリケーション開発/開発環境構築/フロントエンド開発/現行機能の保守運用

- Next.js 15 App Router・Turborepo・pnpmによるMonorepoアプリケーション開発
- Cursor・Claude Codeを活用したAI支援開発の設計とチーム展開
- Vitestの単体テスト、ChromaticのVRT、Playwrightのコンポーネント・E2Eテスト自動化（CI並列実行・権限別シナリオ）
- 社内UIライブラリの開発とrelease-pleaseによる配布自動化
- OpenAPI・Orvalによるコード自動生成とMSWを活用したテスト環境整備
- React Server Componentsの動作仕様を踏まえたi18n基盤構築と翻訳キー差分検査
- zxを使ったタスク自動化
- Sentry監視の導入（リリース連携・機密値マスク設定）

新規アプリケーションの設計・開発をフロントエンドの立場で主導しつつ、現行アプリケーションの保守運用も担当しました。スキーマファーストのコード自動生成を起点にバックエンドチームとの並行開発を進め、複数プロジェクト横断の社内UIライブラリと監視運用まで一貫して整えました。

AI支援開発では、設定ファイルとプロンプトを継続的に保守し、誰が使っても再現性高く開発できるようチームへ展開しました。単体テスト・コンポーネントテスト・E2Eテストの3層で仕様どおりに動作することを検証し、AI生成コードを含めても品質を保てる開発体制にしました。

### 銀行業界向けデジタルインフラ新規開発 (2023 年 5 月 〜 2024 年 4 月)

#### 【担当業務】開発環境構築/フロントエンド開発/社内共通ライブラリ開発

- Next.js 14 App Routerを使用したアプリケーション開発
- pnpm・Turborepoを使用したMonorepo開発
- Storybookを使用したUIカタログ作成
- Figmaからのデザイントークン自動生成
- Storybook・MSWによるRSCコンポーネントテスト環境とPlaywrightによるE2Eテスト環境の構築
- Lint設定やコンポーネントを再利用するための社内共通ライブラリ開発

銀行業務という厳格な要件のもと、社内プロジェクト間の認識のずれや実装のばらつきを抑えるため、設定の共通化と自動化に注力しました。ほぼ全てのコンポーネントと関数にテストを整備してCIで自動実行する体制を確立し、高い品質と効率的な開発プロセスを両立させました。scaffdogを利用して、テンプレートからすぐにコードを書き始められる仕組みも整えました。
デザイナーやエンジニアリングマネージャーと密に連携し、Figmaからのデザイントークン生成を自動化しました。Storybookでのコンポーネント可視化とあわせて、プロジェクト間で一貫したUIを効率よく開発できる基盤を構築しました。

### 製造業受発注プラットフォーム開発 (2022 年 10 月 〜 2023 年 3 月)

#### 【担当業務】開発環境構築/フロントエンド開発/BFF開発/バックエンド開発/現行機能の保守運用

- Next.jsを使用したアプリケーション開発、保守運用
- NestJSを使用したREST API、GraphQL、gRPC開発、保守運用
- Rustを使用したgRPC開発、保守運用
- Yarn Workspaces・Lernaを使用したMonorepo開発
- DDDでのバックエンド開発
- Playwrightを使用したE2Eテストの自動化
- Storybookを使用したUIカタログ、コンポーネントテスト作成

リリースからわずか2ヶ月後、開発環境がまだ整っていない時期に参画しました。CIの最適化、Git hooksの導入、Zodによるスキーマバリデーションなどを提案・実施し、開発者が効率よく作業できる環境を立て直しました。
E2EテストへのPlaywright導入を提案し、設計から知見の共有までリードした結果、4人が1日かけていた手動テストを30分で完了できるようになりました。Storybookを軸にしたコンポーネント開発と単体テスト・コンポーネントテストの強化により、リファクタリングや修正を迅速に行える設計基盤も確立しました。
実装以外でも要件定義と仕様作成に責任を持ち、エンドユーザーからのフィードバックを活かしながら開発を進めました。

### NFTマーケットの新規開発 (2022 年 3 月 〜 2022 年 7 月)

#### 【担当業務】フロントエンド開発/API設計/チームリーダー

- Next.js・Reactを使用したアプリケーション開発
- Turborepoを使用したMonorepo開発
- OpenAPIを使用したAPI設計
- Tailwind CSSの導入
- SWR・Recoilを使用した状態管理
- チームリーダーとして他のプロジェクトとの進捗共有、API設計のレビュー

新規プロジェクトの立ち上げから参画し、リモート主体で業務委託メンバーが半数を占めるチームをリーダーとしてまとめました。
メンバーの交代や新規参入が多い前提に立ち、開発環境の初期設定をスクリプト化して、コマンド1つで開発を始められるようにしました。OpenAPIを用いたスキーマファーストの設計でバックエンドとの並行開発を可能にし、LintとFormatterをCIに組み込むことで、担当者が入れ替わってもコード品質を保てる環境を確立しました。
Recoil、SWR、Turborepoといった未経験の技術スタックも短期間で習得し、効率的な実装につなげました。

### 通話サービス系スタートアップの新規開発 (2021 年 4 月 〜 2022 年 1 月)

#### 【担当業務】アーキテクチャ設計/API開発/DevOps基盤構築/チームマネジメント/フロントエンド開発

- Nxを使用したMonorepo開発
- NestJS・PostgreSQL・OpenAPIを使用したスキーマファーストでのREST API設計、開発
- Jest・Cypress・Docker・GitHub Actions・Cloud Runを使用したCI/CD構築
- プロジェクトの進捗管理
- Next.js・Vercelを使用したSSRアプリケーション開発
- Agora・Socket.IOを使用した通話機能開発
- Tailwind CSSの導入、技術指導
- Vercel・AWSからGCPへの移行
- GCPでのアプリケーション導入、運用
- Framer Motionを使用したアニメーション実装

事業の立ち上げから参画し、アーキテクチャ設計、社内外エンジニアチームのマネジメント、技術未経験者への指導までを担いました。多岐にわたる機能要望に対して、開発リソースとユーザーニーズを照らし合わせて通話機能を中心に要件と技術選定を絞り込み、期限内のリリースを実現しました。
OpenAPIから型定義ライブラリを自動生成してフロントエンドとバックエンドの連携を確立し、型の不整合リスクを抑えながらフロントエンドが独立して開発できる体制を整えました。APIドキュメントとER図も自動生成し、チームが拡大しても仕様が属人化しない仕組みを構築しました。
CSSの開発アプローチはCSS Modules、styled-components、Emotion、Tailwind CSSを比較検討し、開発速度とコードの統一性からTailwind CSSを採用しました。勉強会を主催し、チーム全体への浸透も図りました。

### クラウドファンディングリターン管理アプリケーション開発 (2021 年 6 月)

#### 【担当業務】PWAでのWebアプリケーション制作

- Heroku・PostgreSQLを使用したデータベース構築
- Next.jsを使用したSSRアプリケーションを開発、PWA化
- GSAPを使用したアニメーション実装

2週間という短い納期の中で、クライアント企業と直接やり取りしながら、要件定義から設計、実装、納品までを1人で完遂しました。
利用ユーザーが限られる業務アプリケーションのため、運用コストを最小限に抑える技術選定を行いました。短期間ながらGSAPで高品質なアニメーションを実装し、ユーザー体験にもこだわりました。

### スマートロック/不動産管理アプリケーション開発 (2020 年 6 月 〜 2021 年 3 月)

#### 【担当業務】自律分散型システムを用いた新規機能開発/現行機能の保守運用

- Reactを使用したSPAアプリケーション開発
- React Nativeを使用したクロスプラットフォーム開発、保守運用
- Swiftを使用したiOS開発
- Expressを使用したREST API開発
- Firebaseを使用したアプリケーションの保守運用
- Cloud Functionsを使用したサーバーレスアプリケーション実装
- GCPでのアプリケーション監視
- Sentryでのアプリケーション監視

業務未経験の状態からReact NativeとSwiftを習得し、自社スマートロック製品の開発と保守運用を担当しました。営業、ファームウェア、デザイン、QAの各部門と密接に連携し、スマートロックの設置フローやユーザー権限管理機能を実装しました。
B2C向けアプリケーションにとどまらず、B2B向けの不動産管理アプリケーションや社内システムも開発しました。社内システムでは、広告部門が独立してキャンペーン通知を操作できるようにし、UI/UXにはスキューモーフィズムのデザインを採用しました。
コンポーネントのモジュール化とStorybookによる可視化で社内プロジェクト間の再利用性を高め、開発速度の向上につなげました。

### Apple Japan合同会社 (2018 年 11 月 〜 2020 年 4 月)

#### 【担当業務】Genius BarにてiOSデバイスのトラブルシューティング

Genius BarでiOSデバイスのトラブルシューティングサポートを担当しました。商業導入の獲得に向けたセールス活動では、月間業績で全国1位を達成しています。
教育プログラム「Apple Camp」では、Spheroを用いた小学生向けのプログラミング教育をサポートしました。
エンジニアリング職ではありませんが、製品のエンドユーザーと直接向き合って得た知見は、現在のプロダクト開発にも活きています。

## 公開OSS

設計・開発からCI/CD、配布自動化、継続保守まで手掛けている公開リポジトリです。

- [Brooklyn](https://github.com/nozomiishii/Brooklyn): Apple Silicon向けmacOSスクリーンセーバー（Swift 6・SwiftUI・XcodeGen）
  - ScreenSaver App Extension構成、Apple純正CLIでの署名・公証CI、[homebrew-tap](https://github.com/nozomiishii/homebrew-tap)自動更新
- [git-harvest](https://github.com/nozomiishii/git-harvest): AIエージェント開発で増えるGitブランチ・worktreeの整理CLI（TypeScript・Vitest）
  - 稼働中エージェントのworktree保護
- [pm](https://github.com/nozomiishii/pm): Visual Studio Code Project Manager連携のプロジェクト切替CLI・Raycast拡張（TypeScript・fzf・Raycast）
  - macOS・Linux向け単体バイナリの自動配布
- [@nozomiishii/config](https://github.com/nozomiishii/config): ESLint・Oxfmt・remark・Storybook・Vitestの共有設定パッケージ（TypeScript・GitHub Actions・Fumadocs）
  - a11y・VRT検証を含むReusable Workflow、AI導入スキル、[公式ドキュメント](https://config.nozomiishii.dev)の公開
- [design](https://github.com/nozomiishii/design): DTCG 2025.10準拠でFigma VariablesとTailwind CSS v4を同期するデザイントークン基盤（Terrazzo・TypeScript・Zod）
- [renovate](https://github.com/nozomiishii/renovate): 公開経過日数制限・SHA固定・devEngines追跡を組み込んだサプライチェーン対策プリセット（Renovate・JSONata）
- [dotfiles](https://github.com/nozomiishii/dotfiles): mise統合によるmacOS開発環境とAIエージェント設定の再現自動化（mise・zsh・macOS）

### 外部OSSへの貢献

2026年にマージされた外部OSSへの主なPull Requestです。

- [SchemaStore/schemastore#5512](https://github.com/SchemaStore/schemastore/pull/5512): `pnpm-workspace.yaml`スキーマへの`reporter`プロパティの追加
- [secretlint/secretlint#1511](https://github.com/secretlint/secretlint/pull/1511): DockerイメージへのOCIソースラベルの追加
- [vscode-icons/vscode-icons#4031](https://github.com/vscode-icons/vscode-icons/pull/4031)・[#4117](https://github.com/vscode-icons/vscode-icons/pull/4117): `.opentofu-version`および`devenv`アイコンの追加
- [buo/homebrew-cask-upgrade#314](https://github.com/buo/homebrew-cask-upgrade/pull/314): サードパーティtap由来Caskの名前衝突バグの修正
