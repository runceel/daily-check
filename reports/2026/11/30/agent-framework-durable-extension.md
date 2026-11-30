# microsoft/agent-framework-durable-extension *(詳細モード)*

対象期間: 2026-11-24 00:20:24 〜 2026-11-30 00:22:25 (UTC)

## 統計サマリー

| 区分                    | 件数 |
| ----------------------- | ---- |
| マージ済み PR           | 0 |
| オープン中の新規 PR     | 5 |
| クローズ (未マージ) PR  | 1 |
| 新規 Issue              | 1 |
| クローズ Issue          | 0 |
| 主要コントリビューター  | — |

## ⚠ 重要な変更（要確認）

- **CI の安全性・互換性、未採用** [microsoft/agent-framework-durable-extension#183](https://github.com/microsoft/agent-framework-durable-extension/pull/183) — Actions 更新案の上流説明に checkout の安全性・破壊的変更が含まれます。CI 担当者が workflow 条件を確認する変更で、Durable runtime のセキュリティ修正 release ではありません。
- **セキュリティ・非推奨を含む依存更新案** [microsoft/agent-framework-durable-extension#195](https://github.com/microsoft/agent-framework-durable-extension/pull/195) — urllib3 2.8.0 の上流説明には proxy TLS・chunk・Deflate の修正と Retry の非推奨が含まれます。Python の通信・retry 設定を確認する項目ですが、PR は open で未採用です。
- **セキュリティ・非推奨を含む依存更新案（分類漏れ補完）** [microsoft/agent-framework-durable-extension#196](https://github.com/microsoft/agent-framework-durable-extension/pull/196) — cryptography 50.0.0 の上流説明に PKCS7 の oracle 対策と FFDH 非推奨があります。使用 API・互換性を確認する更新案で、今回 package に修正が公開されたとはしません。

## このリポジトリの要点

前回区切り後の新しい動きは、ハイフンを含む登録 agent 名の保持案 [microsoft/agent-framework-durable-extension#198](https://github.com/microsoft/agent-framework-durable-extension/pull/198) です。既存の不具合報告 #193 に対応する open PR で、修正 release ではありません。
累積では merged 0 件、依存更新案と新規 #198 の open PR 5 件、外部履歴 sample #178 の未マージ close 1 件です。
urllib3 / cryptography と Actions の注意は上流更新説明に基づく未採用の項目です。本体 Agent Framework の取得不可を、この拡張の取得結果で補完したことにはしません。

## 新規の修正案（未マージ）

### [microsoft/agent-framework-durable-extension#198](https://github.com/microsoft/agent-framework-durable-extension/pull/198) — 登録名と workflow routing ID を分離

**変更概要**

workflow の executor ID が `weather-assessor` を `weather_assessor` に正規化すると、Durable Task の entity dispatch が登録時とは別の名前を使う問題への案です。
workflow routing は既存の ID を使い続け、entity 呼び出しだけは元の `AIAgent.Name` を使います。
ハイフンとアンダースコアの名前を同一視しないことが目的で、公開 API の名前変更を要求する案ではありません。

**コミットレベルの詳細 (API 変化・破壊的変更)**

コミット `3a7d4444` は内部 record `WorkflowExecutorInfo` に `string? AgentName = null` を追加します。`WorkflowAnalyzer.CreateExecutorInfo` を internal にして runner と解析側を統一し、agentic binding の `AIAgent.Name` を保持します。
dispatcher は `executorInfo.AgentName ?? WorkflowNamingHelper.GetExecutorName(executorInfo.ExecutorId)` で既存 fallback を残します。変更は Workflows の 4 ソースファイルと trust-boundary test の計 5 ファイルです。

**既存利用者への影響**

PR は open、#193 も未解決です。登録名を保持する修正案として読む必要があり、今回採用できる package の version は確認できません。
作者は `weather-assessor` / `weather_assessor` の回帰 test と unit test 1,859 件の成功を報告しています。これは作者の検証で、本レポートによる独立再現や環境依存 integration test の成功ではありません。

## その他の変更

| 種別 | 番号 | タイトル | 状態 | 作者 | リンク |
| ---- | ---- | -------- | ---- | ---- | ------ |
| PR | #198 | Preserve registered agent names in durable workflows | open | ilia-sokolov | <https://github.com/microsoft/agent-framework-durable-extension/pull/198> |
| PR | #197 | Bump multidict from 6.7.1 to 6.9.1 in /python/packages/azurefunctions | open | dependabot[bot] | <https://github.com/microsoft/agent-framework-durable-extension/pull/197> |
| PR | #196 | Bump cryptography from 49.0.0 to 50.0.0 in /python/packages/azurefunctions | open | dependabot[bot] | <https://github.com/microsoft/agent-framework-durable-extension/pull/196> |
| PR | #195 | Bump urllib3 from 2.7.0 to 2.8.0 in /python/packages/azurefunctions | open | dependabot[bot] | <https://github.com/microsoft/agent-framework-durable-extension/pull/195> |
| PR | #194 | Bump pip from 26.1.2 to 26.2 in /python/packages/azurefunctions | open | dependabot[bot] | <https://github.com/microsoft/agent-framework-durable-extension/pull/194> |
| PR | #178 | Reject JSON null external history documents in the custom history sample | closed | soufiane77-eng | <https://github.com/microsoft/agent-framework-durable-extension/pull/178> |
| Issue | #193 | .NET: Durable workflow fails with "Agent '<name>' not found" when the agent name contains a hyphen | open | jaliyaudagedara | <https://github.com/microsoft/agent-framework-durable-extension/issues/193> |
