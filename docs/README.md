# 職務経歴書

## 基本情報

| key      | value          |
| -------- | -------------- |
| 名前     | 田中 正太郎    |
| 誕生日   | 1993/01/16     |
| 住所     | 東京都         |
| 最終学歴 | 東邦大学理学部 |

## 各種アカウント

| key          | value                                                               |
| ------------ | ------------------------------------------------------------------- |
| GitHub       | [github.com/jacoloves](https://github.com/jacoloves)                |
| twitter      | [@shooonng](https://twitter.com/shooonng)                           |
| qiita        | [qiita.com/jacoloves](https://qiita.com/jacoloves)                  |
| はてなブログ | [bonashochang.hatenablog.com](https://bonashochang.hatenablog.com/) |
| zenn         | [zenn.dev/tanashon](https://zenn.dev/tanashon)                      |

## 職務要約

金融系バッチ・業務システム開発（C / シェルスクリプト / Java / VB.NET / Python）を約 6 年、Web サービス開発（PHP）を約 2 年半経験した後、2023 年からインフラエンジニアとして AWS 上の基盤の設計・構築・運用に従事。

現職の株式会社スタンバイでは、求人検索エンジン「スタンバイ」のサービスインフラ（Terraform / EKS / ArgoCD / Datadog）を運用した後、コーポレート IT 領域に異動。レガシー RPA（BizRobo）とローカル PC 実行に依存していた 20 本超の業務バッチを AWS EC2 / Python へ移行し、監視（CloudWatch・systemd）、IaC（Terraform）、CI/CD（GitHub Actions・Renovate）を後付けで整備して「止まったら気づける・担当者が替わっても回せる」運用基盤に作り替えた。

強みは次の 3 点。

- **根本原因まで掘る障害対応**：実測（メモリ・ディスク・実行時間）に基づいて原因を特定し、応急処置と恒久対応を分けて手を打つ
- **手離れする仕組みづくり**：監視・Runbook・CI・依存更新の自動化まで含めて完了とし、属人化を残さない
- **AI 駆動開発の実践**：Claude Code / MCP を日常業務に組み込み、レビュー用スキルの自作や AWS MCP Server の導入で開発・調査の速度を上げている

## 保有スキル

### インフラ・クラウド

- AWS を用いたインフラの設計・構築・運用（EC2 / EKS / ECS / Lambda / IAM / CloudWatch ほか）
- インフラのコード化（IaC：Terraform / CloudFormation）、既存リソースの `terraform import`・state 整理
- Amazon EKS / ArgoCD を用いたコンテナ基盤のバージョンアップ・環境切り替え
- 実測に基づくキャパシティ設計（EC2 サイジング・EBS 無停止拡張・常駐プロセスのメモリリーク特定）

### 運用・オブザーバビリティ・SRE

- CloudWatch（Agent・アラーム・ハートビート監視）/ Datadog / systemd を用いた障害検知の設計
- systemd timer / `OnSuccess`・`OnFailure` によるジョブの連鎖実行と失敗通知
- 障害の根本原因調査・ポストモーテム作成、Runbook・手順書の整備

### CI/CD・自動化

- GitHub Actions / tfcmt / Renovate を用いた CI/CD・依存ライブラリ更新の自動化
- ECS / CloudFormation のデプロイ自動化（シェルスクリプト）
- レガシー RPA（BizRobo）・GAS・ローカルバッチのクラウド移行（AWS EC2 / Python）

### セキュリティ

- CVE パッチ適用、証明書影響調査、IAM の最小権限設計、SSM Parameter Store による秘密情報管理
- Salesforce API 認証方式の移行（OAuth Client Credentials）の設計・PoC
- 脆弱性診断対応、CSIRT メンバーとしての対応

### 生成 AI

- Claude Code / GitHub Copilot を用いた AI 駆動開発の実践
- MCP（Model Context Protocol）サーバー・ゲートウェイの技術検証、AWS MCP Server の業務導入

### アプリケーション・データベース

- アプリケーション開発（Python / PHP / C 言語 / Java Servlet / VB.NET）
- データベースの設計・開発・チューニング（Oracle / PL/SQL / DB2）
- 外部 SaaS 連携（Salesforce SOAP API・Redash API・Databricks SQL・Google Sheets / Drive API・Slack）

### マネジメント

- チームリード（タスク整理・進捗管理、部門間調整・ロードマップ策定）
- 未経験エンジニアの教育・指導、コードレビュー
- E2E テストの導入

## 技術スタック

### 言語

| 区分             | 言語                                                    |
| ---------------- | ------------------------------------------------------- |
| 業務で主に使用   | Python / ShellScript / SQL / PHP / HCL（Terraform）     |
| 業務での使用経験 | C / Java / VB.NET / JavaScript                          |
| 個人開発・学習   | Rust / Go / TypeScript / C# / Vim script                |

### AWS

- コンピューティング：EC2（EBS / Elastic IP）、EKS、ECS、Lambda
- ストレージ・DB：S3、RDS
- ネットワーク：VPC
- 管理・監視：CloudWatch（Logs / Metrics / Alarms / Agent）、Systems Manager（Run Command / Session Manager / Parameter Store）、CloudFormation、AWS Chatbot
- イベント・通知：EventBridge、SNS
- セキュリティ：IAM
- その他：AWS Transfer Family

### IaC・コンテナ・CI/CD

- Terraform、CloudFormation
- Kubernetes（Amazon EKS）、ArgoCD、Docker
- GitHub Actions、Jenkins、tfcmt、Renovate

### 監視・運用

- Datadog、CloudWatch、systemd

### データ・SaaS

- Databricks（Unity Catalog）、Redash、Salesforce（SOAP API）、Google Apps Script（GAS）、Tableau

### フレームワーク

- FuelPHP、CakePHP、Laravel、Django、Django REST framework、React、jQuery

### AI・その他

- Claude Code、GitHub Copilot、MCP（Model Context Protocol）、Cloudflare WARP

## 職務経歴詳細

### 株式会社スタンバイ（2024/06〜現在）

求人検索エンジン「スタンバイ」のサービスインフラの運用・構築を担当した後、コーポレート IT 領域でレガシー RPA（BizRobo）からの撤退・クラウド移行と運用基盤のモダン化を推進。

#### コーポレート IT 領域：BizRobo（RPA）撤退・クラウド移行および運用基盤のモダン化（2026/04〜現在）

レガシー RPA ツール（BizRobo）とローカル PC 実行に依存していた業務自動化処理を AWS EC2（Python）へ移行するプロジェクトを主導。ライセンス・保守コストを削減し、担当者が替わっても回る「手離れするインフラ」を目標に、移行後の監視・IaC・CI/CD までを整備。

- プロジェクト詳細：
  - **BizRobo（RPA）撤退・AWS EC2 / Python への移行**
    - Redash・Databricks・Salesforce・Google Sheets / Drive・Slack をつなぐ日次・月次バッチ 20 本超（Salesforce 実績の自動 Upsert、日次・月次の求人単位レポート、広告アカウント・KPI データ連携など）を棚卸しし、Miro で処理の依存関係を可視化したうえで、Python で再実装・並行稼働で検証して EC2 へ移行
    - 実行順に依存がある日次ジョブは、固定の時刻ずらしではなく systemd の `OnSuccess` / `OnFailure` で連鎖起動する方式に設計し、上流の遅延・失敗時に下流が誤ったデータで動かないようにした
    - 処理件数の平均からの乖離と失敗件数でジョブの成否を判定するルールを全ジョブで統一し、「エラーなく終わったが中身が空」の状態を検知できるようにした
    - 既存 GAS 処理の Python 化・EC2 移管、Elastic IP の割り当て・接続元 IP 制限の申請などネットワーク・権限まわりの整備
  - **障害の根本原因調査とパフォーマンス改善**
    - EC2 のメモリ逼迫の原因を実測で調べ、RPA とは無関係な常駐エージェント（Cloudflare WARP）のメモリリーク（約 126MiB/日）を特定して除去。あわせてピークメモリ実測に基づき EC2 をサイジング（`t3.small` → `t3.medium`）
    - ディスク使用率 95% の逼迫に対し、EBS の無停止拡張（20GiB → 96GiB）・journald の容量上限設定・pip キャッシュの定期削除を実施
    - データ量の増加でメモリを使い切っていた日次レポート処理を、バッチ単位のストリーミング処理に作り替え、メモリ使用量が件数に依存しない構造にした
    - 月次レポート処理の実行時間短縮を段階的に実施（Tier1：計測基盤の導入・ポーリング間隔やアップロードのインメモリ化など低リスクな最適化 → Tier2：期間ごとの取得バグ・「クエリ失敗」を「データなし」と誤記録するバグの修正、外部リンク取得の並列化）
    - Databricks クエリのタイムアウトやパーティションエラー、Google Sheets API のタイムアウトに対し、応急処置（タイムアウト延長・リトライ）と恒久対応を分けて実施し、ポストモーテムを作成
    - データ基盤の移行に合わせ、クエリの参照先を AWS Glue Data Catalog から Databricks Unity Catalog へ切り替え
  - **オブザーバビリティの整備**
    - 着手時点で監視がゼロ（ジョブが 8 回連続でタイムアウトしても誰も気づかない状態）だったため、CloudWatch に監視を一元化
      - CloudWatch Agent（ディスク・メモリ・CPU）、ダッシュボード、ディスク使用率の 2 段階アラーム、ホスト死活監視（`StatusCheckFailed`）
      - IAM は AWS 管理ポリシーを使わず、名前空間を限定した最小権限のカスタムポリシーで構成
      - AWS Chatbot は東京リージョン非対応のため、既存の別リージョンの Chatbot 設定に東京リージョンの SNS トピックを相乗りさせて Slack へ通知
    - 「失敗通知が来ない＝正常」と言えない問題（タイムアウト・OOM で強制終了されるとアプリ内の通知処理が動かない）に対し、多層で検知
      - systemd の `OnFailure` テンプレート Unit を全ジョブに適用し、失敗時に Slack 通知
      - `SIGTERM` ハンドラで強制終了時にも処理の進捗付きで Slack 通知
      - ジョブ成功時にハートビートのカスタムメトリクスを送り、20 時間届かなければ発報する CloudWatch アラームを Terraform で構築（「動いていない」ことの検知）
    - 監視・アラート運用の Runbook、開発ルール・ガイドライン、業務担当者向けの実行手順書を整備
  - **IaC・CI/CD・依存管理**
    - Lambda / EventBridge / SNS / CloudWatch Alarm で構成されたバッチを Terraform でコード化し、GitHub Actions で `terraform plan` を実行
    - `tfcmt` で `plan` 結果を PR に自動コメントする CI を導入。Terraform 本体はチェックサムを固定して導入し、サプライチェーンのリスクを抑えた
    - Python 依存ライブラリを本番の実測値で `==` 固定に統一し、`Renovate` による自動更新と、依存インストールを検証する PR CI を導入。互換性問題のあるライブラリには更新制限を設け、レビュー・マージのルールを文書化
    - 認証情報を SSM Parameter Store に集約し、AWS 認証を IAM ロール方式に統一。`direnv` で Staging 環境を整備
  - **セキュリティ**
    - Linux カーネル脆弱性（CVE）のパッチ適用、中間 CA の鍵危殆化に伴う Python / pip の証明書影響調査
    - Salesforce の SOAP API `login()` と OAuth Username-Password フローの廃止（2027/02）に向け、対象 9 本のジョブの認証を外部クライアントアプリ + OAuth Client Credentials に移行する方式を設計。取得したアクセストークンで既存の SOAP API 処理をそのまま使えることを Sandbox の PoC で確認し、移行計画を策定
  - **AI 駆動開発の推進**
    - Claude Code・GitHub Copilot を開発・調査に活用。PR の総合レビュー用 Claude Code スキルを自作し、AWS MCP Server（読み取り専用権限）を導入して AWS 環境の調査を効率化
- その他：
  - 事業開発部・データチーム等との窓口として課題を棚卸しし、コーポレート IT の開発方針・ロードマップを策定
  - Tableau 撤退に向けた移行対象の先行調査（Tableau MCP の検証など）
  - 新規データ連携バッチ（Salesforce・Redash → 社内データ基盤）の設計・見積もり

#### プロダクト部 Infra&Data / サービスプラットフォーム領域（2024/06〜2026/04）

求人検索エンジン「スタンバイ」を支えるサービスインフラの設計・構築・運用保守をスクラム体制で担当。

- プロジェクト詳細：
  - **AWS / Terraform によるインフラ構築・運用保守**
    - 既存リソースの Terraform への取り込み（`terraform import`）、state 管理（大規模な物理名変更・不要リソースの整理）、AWS Transfer Family のタグ管理など
    - 外部パートナー・グループ会社（LY 等）からのアクセス許可 IP の追加（応募連携の疎通試験、staging / production への反映、手順書・メンテナンス履歴の作成）
  - **Amazon EKS のバージョンアップ・環境移行（EKS 1.32 → 1.34）**
    - 分析系 API の staging / production 環境を EKS 1.34 へ切り替え、ArgoCD のマニフェストを管理。旧 EKS 1.32 環境を安全に削除し、Terraform・一時ブランチを整理
  - **監視・運用改善・障害対応**
    - Datadog のメトリクス・共通モニタ（staging 共通モニタへの job 追加など）の設定・調査、障害時のポストモーテム対応
    - Jenkins のビルドエラー解消、輪番当番として他開発チームからの問い合わせ対応、インフラ・Docker 関連の PR レビュー、朝会 Bot のコード化
  - **生成 AI・MCP（Model Context Protocol）基盤の調査・技術検証**
    - 社内向け MCP サーバー・MCP Gateway / MCP-Proxy の他社事例調査と技術検証（AWS Lambda 上での MCP-Proxy 検証、OAuth 2.0 / Atlassian Apps 連携の検証、Cloudflare WARP とのネットワーク構成調査、プロンプトキャッシュや Serena を用いたトークン削減の検証）
    - 検証結果をドキュメント化して社内に共有し、導入方針のディスカッションを推進

### アミフィアブル株式会社（2023/08〜2024/05）

テスト自動実行ツールの開発基盤となる AWS インフラの設計・構築に従事。CloudFormation によるインフラのコード化（IaC）とシェルスクリプトによるデプロイの自動化を進め、構築工数の削減、デプロイの迅速化、手作業による誤操作リスクの低減に貢献。

- プロジェクト規模：
  - 平均 15 人程度のエンジニアが在籍
  - インフラチームは 2 人体制でアジャイル開発
- プロジェクト詳細：
  - テスト自動化ツールを利用する顧客向け環境の構築・運用（AWS）
  - CloudFormation を用いたインフラのコード化（IaC）
  - シェルスクリプトを用いた ECS デプロイ・CloudFormation デプロイの自動化
  - テスト環境における開発者の IAM 権限管理、EC2 などのリソース管理・運用
  - 開発チームの要望に応じたインフラの構築・運用（CloudWatch を用いた監視・アラート設計など）
- その他：
  - インフラチームのリード（チーム編成、タスク整理・進捗管理）
  - 社内情報システム担当としてのアカウント管理（GitHub Enterprise の管理など）、PC 等の資産管理
  - 脆弱性診断への対応
  - CSIRT メンバーとしての対応

### 株式会社コアテック（2021/01〜2023/07）

月間 1 億 PV を超えるナイトレジャー関連の大規模ポータルサイトの開発・保守を担当。
会員向けサイトの大規模改修や新規キャンペーンサイトの立ち上げを担当し、リリースまで導いた。

- プロジェクト規模：
  - 平均 10 人程度のエンジニアが在籍
- プロジェクト詳細：
  - FuelPHP + jQuery で構築された既存サイトの改修
    - ユーザー画面を含め 30 画面程度を作成・修正
  - CakePHP + jQuery で構築された既存サイトの改修
    - 管理画面を含め 10 画面程度を作成・修正
  - 改修に伴う新規機能の設計・実装
    - ユーザーと店舗間でやり取りを行う機能の設計・実装
  - データベースの設計・開発
    - テーブルの作成、データの登録・更新・削除
    - スロークエリの調査とインデックスの作成
  - 他エンジニアのコードレビュー
- その他：
  - チームのリード（チーム編成、タスク整理・進捗管理）
  - 未経験エンジニアの教育・指導
  - E2E テストの導入

### 株式会社メイプルシステムズ（2019/01〜2020/12）

SES として複数のプロジェクトにアプリケーションエンジニアとして従事。

#### 大手通信会社向け基地局システムの開発・保守（2020/04〜2020/12）

- プロジェクト規模：
  - 平均 10 人程度のエンジニアが在籍
- プロジェクト詳細：
  - Python を用いた基地局システムの開発
    - 基地局のデータを取得するツールを 3 本程度作成
  - 他エンジニアのコードレビュー
  - チームのリード（タスク整理・進捗管理）
    - メンバー 2 名程度の進捗管理・タスクの割り振りを担当

#### 大手通信会社向け社内システムの開発・保守（2020/01〜2020/03）

- プロジェクト規模：
  - 平均 10 人程度のエンジニアが在籍
- プロジェクト詳細：
  - Django REST framework + React を用いた社内システムの設計・開発
    - 管理画面を含め 5 画面程度を作成・修正
  - 他エンジニアのコードレビュー

#### 公共向けシステムの更改（2019/06〜2019/12）

- プロジェクト規模：
  - 平均 100 人以上のエンジニアが在籍
- プロジェクト詳細：
  - C 言語を用いた業務システムの設計・開発
    - データ連携処理など 5 本程度のプログラムを作成
  - 外部設計書の作成
    - 3 本程度の外部設計書を作成
  - 他エンジニアのコードレビュー
  - チームのリード（タスク整理・進捗管理）
    - メンバー 5 名程度の進捗管理・タスクの割り振りを担当

#### 大手電力会社向け業務システムの開発・保守（2019/01〜2019/05）

- プロジェクト規模：
  - 平均 20 人程度のエンジニアが在籍
- プロジェクト詳細：
  - Java Servlet を用いた業務システムの設計・開発
    - 管理画面を含め 5 画面程度を作成・修正
  - データベースの設計・開発（Oracle）
    - テーブルの作成、データの登録・更新・削除
    - PL/SQL を用いたデータ集計処理の作成

### 株式会社ニーズウェル（2017/10〜2018/12）

製薬・医療機器メーカー向けの toC サイトの開発・保守に従事。

- プロジェクト規模：
  - 平均 10 人程度のエンジニアが在籍
- プロジェクト詳細：
  - VB.NET を用いた toC サイトの開発
    - メイン画面や販売店の検索画面を含め 15〜20 画面程度を作成・修正
  - データベースの設計・開発（Oracle）
    - テーブルの作成、データの登録・更新・削除
    - マテリアライズドビューを用いたデータ集計処理の作成
    - インデックスの作成と SQL のチューニング
  - 他エンジニアのコードレビュー
  - チームのリード（タスク整理・進捗管理）
    - メンバー 1 名の進捗管理・タスクの割り振りを担当

### 株式会社ティエム 2（2015/04〜2017/09）

大手銀行の与信管理システムの保守・運用に従事。

- プロジェクト規模：
  - 平均 30 人程度のエンジニアが在籍
- プロジェクト詳細：
  - シェルスクリプトを用いたバッチの設計・開発
    - 夜間バッチ・運用保守用ツール（バージョン管理ツール）のバッチを含め 10〜15 本程度
  - C 言語を用いた業務システムの設計・開発
    - 与信管理の計算ロジックの修正など 5 本程度
  - テスト環境の保守・運用
    - DB2 のデータリフレッシュ、統計情報の更新など
    - 検証用 SQL（SUM・CASE WHEN など）の作成によるデータ検証
  - チームのリード（タスク整理・進捗管理）
    - テスト環境チームのリードを担当
    - 各テスト環境の DB リフレッシュ・統計情報更新などのタスクを管理

## 業務外活動

### 保有資格

| 資格名                                                       | 取得年月 |
| ------------------------------------------------------------ | -------- |
| 証券外務員二種                                               | 2017/01  |
| 証券外務員一種                                               | 2017/08  |
| 基本情報技術者                                               | 2018/04  |
| AWS Certified Solutions Architect - Associate                | 2021/11  |
| CCNA                                                         | 2022/12  |
| AWS Certified SysOps Administrator - Associate               | 2025/10  |

### OSS/個人開発

| 名前                                                        | 言語       | スター数 |
| ----------------------------------------------------------- | ---------- | -------- |
| [vim-ChangeLog](https://github.com/jacoloves/vim-ChangeLog) | Vim script | 5        |
| [easy-template](https://github.com/jacoloves/easy-template) | Rust       | 2        |
| [GirlFriend](https://github.com/jacoloves/GirlFriend)       | C#         | 1        |

### 副業

#### プログラミングスクールのメンター（2020/05〜2020/12）

- 役割：
  - Web アプリケーション制作のスケジュール管理
  - 受講生が取り組む PHP・Laravel の課題に関する質問への回答
- 使用技術：
  - PHP
  - Laravel
  - Git
  - GitHub

## 意欲・興味

- 運用まで見据えたインフラの設計・構築に、より上流から携わりたい。現職では「移行して終わり」ではなく、監視・IaC・CI・Runbook まで整えて手離れさせることを重視してきたので、この経験を活かしたい。
- IaC やインフラの自動化のコードを書くことが好きで、今後も Terraform を中心にこの分野を深めたい。
- SRE・プラットフォームエンジニアリング（オブザーバビリティ、信頼性設計、開発者体験の向上）に挑戦したい。
- 生成 AI（Claude Code・MCP など）を開発・運用の現場に組み込み、チームの生産性を上げる取り組みを続けたい。

## 希望条件

### 必須

- ワークライフバランスを大切にしている企業で働きたい（繁忙期の一時的な長時間労働は応相談）
- 自社サービスを開発・運用している企業で働きたい（客先常駐・受託開発中心の働き方は避けたい）

### できれば

- フルリモート、またはリモートワーク中心での勤務
- インフラの設計・構築に上流から携わることができる環境
- 新しい技術を学び、業務で試すことができる環境
