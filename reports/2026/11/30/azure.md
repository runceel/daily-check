# Azure 更新

取得元: <https://www.microsoft.com/releasecommunications/api/v2/azure/rss>

対象期間: 2026-11-24 00:20:24 〜 2026-11-30 00:22:25 (UTC)

チェックポイント以降の Azure RSS は **10 件** です。すべて前回の収集区切り `2026-11-27 02:00:19 UTC` 以前で、その後の新着は **0 件**です。以下は前回掲載分を含む累積の記録です。

## [In preview] Public Preview: ECMP Nexthop

- 公開日 (UTC): `2026-11-25 23:14:20`
- リンク: <https://azure.microsoft.com/updates?id=582326>

Azure Virtual Network の単一 UDR で複数のネットワークアプライアンスへ通信を分散する ECMP の**パブリックプレビュー**です。
ネットワーク構成担当者が次ホップを複数設定する機能で、既存ルートを変更する義務や GA の告知ではありません。[対応条件](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#equal-cost-multipath-routing-for-user-defined-routes-public-preview)を確認してください。

## Retirement: Support for Java 8, 11 and 17 in Azure Functions ends on September 1, 2027

- 公開日 (UTC): `2026-11-25 21:53:30`
- リンク: <https://azure.microsoft.com/updates?id=568586>

**2027 年 9 月 1 日に Azure Functions の Java 8・11・17 のサポートが終了**します。アプリは動作を続けますが、セキュリティ更新とカスタマーサポートは終了します。
対象アプリは期限前に **Java 25 への移行**を確認してください。[移行手順](https://go.microsoft.com/fwlink/?LinkId=2373703)を参照し、.NET Functions のサポート終了とは区別します。

## [Launched] Generally Available: Azure Site Recovery support for zonal disaster recovery for Ultra disks

- 公開日 (UTC): `2026-11-24 17:48:22`
- リンク: <https://azure.microsoft.com/updates?id=582171>

Ultra ディスクを使う VM の Zone-to-Zone DR が **GA** になりました。Availability Zone 障害に備え、同一リージョンの別 Zone へレプリケーション・復旧できます。
運用担当者は[対応条件](https://learn.microsoft.com/en-us/azure/site-recovery/feature-updates-whats-new#azure-site-recovery-support-for-zonal-disaster-recovery-for-ultra-disks)と復旧計画を確認します。リージョン全体の障害対策とは別の機能です。

## [In preview] Public Preview: Optimize agents from insights in Foundry Agent Service

- 公開日 (UTC): `2026-11-24 16:52:07`
- リンク: <https://azure.microsoft.com/updates?id=581483>

Foundry portal の対象となる prompt-agent trace の insight から、指示と function-calling tool の説明の改善候補を生成・評価する**プレビュー**です。
エージェント作者が観測した問題を改善候補につなぐ機能で、すべてのエージェントを自動変更するものではありません。評価対象・権限・副作用を確認してから候補を採用します。

## [In preview] Public Preview: Govern MCP tools with your own gateway in Microsoft Foundry Agent Service

- 公開日 (UTC): `2026-11-24 16:50:47`
- リンク: <https://azure.microsoft.com/updates?id=581498>

MCP tool の通信を組織が管理する AI Gateway / Azure API Management の endpoint に通す**パブリックプレビュー**です。
運用担当者が gateway 側の MCP ルートを先に設定し、その経由 endpoint を Foundry に登録します。直接接続が告知だけで自動置換されるわけではなく、gateway のポリシー・認証を構成する必要があります。

## [Launched] Generally Available: Use Azure Storage permissions in Azure AI Search and Foundry IQ

- 公開日 (UTC): `2026-11-24 16:49:39`
- リンク: <https://azure.microsoft.com/updates?id=581303>

対応する Azure Storage の権限を検索結果のアクセス制御に利用する機能が **GA** になりました。設定後はユーザーの権限に基づいて検索アプリ・AI エージェントへ content を返し、独自フィルターの保守を減らせます。
RAG 実装者は[document-level access control の対応範囲](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)を確認し、必要な indexer / knowledge source の設定を行います。Storage のすべての権限形式が無条件で引き継がれるとは扱いません。

## [In preview] Public Preview: Native A2A passthrough for hosted agents in Foundry Agent Service

- 公開日 (UTC): `2026-11-24 16:48:25`
- リンク: <https://azure.microsoft.com/updates?id=581313>

既存の A2A agent に要求を渡す際、Responses protocol への変換を挟まず native A2A として転送する hosted-agent 向け**プレビュー**です。
A2A アプリを Agent Service に載せる作者が対象です。プロトコル変換なしの受信経路という変更で、任意の agent 間接続を自動構成する告知ではありません。

## [In preview] Public Preview: Azure Developer CLI extension for Azure Document Intelligence and Content Understanding in Foundry Tools

- 公開日 (UTC): `2026-11-24 16:45:59`
- リンク: <https://azure.microsoft.com/updates?id=581318>

Azure Developer CLI の `azd ai cu` から Document Intelligence / Content Understanding を使い、解析結果を Markdown または JSON に保存する**プレビュー**です。
文書処理の開発者が CLI から解析を実行できます。[公式手順](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/quickstart/use-content-understanding-cli)で拡張・接続・権限を確認し、サービス利用料金が不要という意味には解釈しません。

## [In preview] Public Preview: Cost controls for model and agent spending in Microsoft Foundry

- 公開日 (UTC): `2026-11-24 16:43:40`
- リンク: <https://azure.microsoft.com/updates?id=581323>

Foundry resource / project の金額・token budget に対し、設定した閾値で Azure Event Grid 通知または新規要求のブロックを行う**プレビュー**です。
AI 運用担当者が予算と動作を明示設定する機能です。[対象と計測条件](https://learn.microsoft.com/azure/foundry/concepts/cost-controls)を確認し、通知だけの設定を強制停止や確定請求額の絶対上限と混同しません。

## [In preview] Public Preview: Central governance of hosted-agent outbound domains in Foundry Agent Service

- 公開日 (UTC): `2026-11-24 16:42:20`
- リンク: <https://azure.microsoft.com/updates?id=581328>

Azure Policy で hosted agent の outbound domain を中央管理する**プレビュー**です。作者は準拠する egress policy を構成・添付してから agent version を作成します。
管理者と作者は[構成手順](https://learn.microsoft.com/azure/foundry/agents/how-to/govern-hosted-agent-egress-azure-policy)で許可先と必要な通信を確認します。既存 agent の送信先が告知だけで変更されたという意味ではありません。
