# 差分レポート — 2026-11-30 版 (インデックス)

| 項目 | 値 |
| --- | --- |
| レポート生成日時 (UTC) | `2026-11-30 00:22:25` |
| レポート生成日時 (JST) | `2026-11-30 09:22:25` |
| 前回チェック時刻 (UTC) | `2026-11-24 00:20:24` |
| 対象期間 (UTC) | `2026-11-24 00:20:24 〜 2026-11-30 00:22:25` |

読み物は **[.NET・Azure・AI 開発アップデート — 2026 年 11 月 30 日](./article.md)** を参照してください。以下の 13 単位ファイルは checkpoint 以降の**累積**で、既出分を含みます。記事は最新の完成済み前回レポート（11 月 27 日）の区切り `2026-11-27 02:00:19 UTC` より後の変更を中心にしています。参照可能な 11 月 28・29 日の完成レポートはありませんでした。

> **本体の収集欠落・checkpoint 据え置き**: Agent Framework 本体は今回の API が HTTP 404、Search も失敗し未集計です。ユーザーから 11 月 27 日夕方に一時非公開で 404 は想定内との情報提供があり、その文脈と区別して今回の取得事実を記載します。問題の詳細・影響・公式発表は推測しません。Copilot SDK は今回 API で `microsoft/copilot-sdk` / `private: false` を確認し、旧名 Search の失敗を canonical 転送先で手動補完できました。本体の欠落を関連 repo で代替せず、`-Finalize` は実行しません。`timestamp.md` は `2026-11-24 00:20:24 UTC` のままです。

Azure RSS **10 件**・GitHub Changelog **2 件**はすべて前回区切り以前で、**前回以降の両 feed の新着は 0 件**です。Copilot SDK は前回以降に stable Release 1 件・preview Release 3 件を確認しました。PR の merge・Release の公開・Issue の作成 / close / 本文更新は別の事実です。

| 単位 | ファイル |
| --- | --- |
| Azure 更新 | [azure.md](./azure.md) |
| GitHub Changelog | [github-changelog.md](./github-changelog.md) |
| microsoft/agent-framework | [agent-framework.md](./agent-framework.md) |
| microsoft/agent-framework-durable-extension | [agent-framework-durable-extension.md](./agent-framework-durable-extension.md) |
| dotnet/aspnetcore | [aspnetcore.md](./aspnetcore.md) |
| Azure/azure-functions-dotnet-worker | [azure-functions-dotnet-worker.md](./azure-functions-dotnet-worker.md) |
| dotnet/extensions | [extensions.md](./extensions.md) |
| runceel/ReactiveProperty | [reactiveproperty.md](./reactiveproperty.md) |
| microsoft/aspire | [aspire.md](./aspire.md) |
| microsoft/mxc | [mxc.md](./mxc.md) |
| github/copilot-sdk → microsoft/copilot-sdk | [copilot-sdk.md](./copilot-sdk.md) |
| Azure/azure-functions-agents-runtime | [azure-functions-agents-runtime.md](./azure-functions-agents-runtime.md) |

## ⚠ 全体の重要な変更（要確認）

分類を一次ソース本文・必要な実差分で補正し、重要 merged は通常の PR 詳細枠を超えて解説しました。**merged は公開 release とは別、open は未採用の案・未解決の報告、未マージ closed は取り込み済みではありません。**

| 種別 | ソース | 参照 | タイトル・影響 | 状態 |
| --- | --- | --- | --- | --- |
| 一時ファイルの保護（新着） | microsoft/aspire | [microsoft/aspire#22688](https://github.com/microsoft/aspire/pull/22688) | CLI temp を owner-only の private session に移す。tmp の permission / link を確認 | merged、公開版は別 |
| 保存設定の互換性・保護（累積） | microsoft/aspire | [microsoft/aspire#22471](https://github.com/microsoft/aspire/pull/22471) | protected local storage。旧 plaintext tag / pin / order は移行しない | merged |
| 破壊的変更（累積） | microsoft/aspire | [microsoft/aspire#22666](https://github.com/microsoft/aspire/pull/22666) / [microsoft/aspire#22672](https://github.com/microsoft/aspire/pull/22672) | main の archive 名・圧縮、17.0 の命名互換性を区別 | merged |
| 破壊的変更（累積） | microsoft/aspire | [microsoft/aspire#22253](https://github.com/microsoft/aspire/pull/22253) / [microsoft/aspire#22362](https://github.com/microsoft/aspire/pull/22362) | Foundry options API と Microting package / settings / config への移行 | merged |
| stable API・CI 保護（累積） | microsoft/aspire | [microsoft/aspire#22168](https://github.com/microsoft/aspire/pull/22168) / [microsoft/aspire#21887](https://github.com/microsoft/aspire/pull/21887) | ShellExecution 診断除去、validation checkout credential 非保持 | merged |
| 将来の互換性・非推奨 | microsoft/aspire | [詳細](./aspire.md) | #22669 version property、#22189 CLI tool API、#22452 MySqlConnector、#22475 Actions | open、未採用 |
| fixture 修正案 | microsoft/aspire | [microsoft/aspire#21455](https://github.com/microsoft/aspire/pull/21455) | Next.js / sharp test fixture。修正 release ではない | 未マージ closed |
| 承認・host 契約（新着） | microsoft/copilot-sdk | [v2.0.4](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.4) | MCP 承認の built-in への波及修正、Entra / account / Rust / Fusion streaming の互換性 | stable Release 公開 |
| 重複 tool・settings（新着） | microsoft/copilot-sdk | [preview.0](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.5-preview.0) / [preview.1](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.5-preview.1) | Python 重複 tool、MCP concurrent settings、policy / shutdown / reporting | preview Release 公開 |
| adapter・実行 metadata・引数 | microsoft/copilot-sdk | [詳細](./copilot-sdk.md) | MAF V2 adapter は未対応、#2935 descriptor / #2936 Ask 引数 / #2938 persistence は未解決 | guide と open Issue |
| 入力・ユーザー cache（累積） | dotnet/aspnetcore | [詳細](./aspnetcore.md) | #69238 path / #69234 SignalR JSON / #69312 claims、旧 cache key は miss、token は互換 | merged |
| Blazor Identity（累積） | dotnet/aspnetcore | [dotnet/aspnetcore#70796](https://github.com/dotnet/aspnetcore/pull/70796) / [dotnet/aspnetcore#70833](https://github.com/dotnet/aspnetcore/pull/70833) | open redirect 対策。生成済みアプリのコード反映が必要 | merged |
| cache 非推奨化の案（新着） | dotnet/aspnetcore | [dotnet/aspnetcore#70889](https://github.com/dotnet/aspnetcore/issues/70889) | Response Caching API obsolete 化と互換 Output Caching stack | open、期限未確定 |
| 非推奨化提案の本文更新 | dotnet/extensions | [dotnet/extensions#6594](https://github.com/dotnet/extensions/issues/6594) | DisableCompression option の効果・warning。close は 10 月、今回の実装ではない | 既存 closed の更新 |
| 上流 security・非推奨 | microsoft/agent-framework-durable-extension | [詳細](./agent-framework-durable-extension.md) | #195 urllib3 / #196 cryptography、#183 Actions は未採用の依存更新案 | open |
| bwrap 環境・root 権限（累積） | microsoft/mxc | [microsoft/mxc#1807](https://github.com/microsoft/mxc/pull/1807) / [microsoft/mxc#1814](https://github.com/microsoft/mxc/pull/1814) | host 環境の継承遮断と subordinate ID mapping。root の allocation / grant 要確認 | merged |
| 列挙権限の報告（新着） | microsoft/mxc | [microsoft/mxc#1866](https://github.com/microsoft/mxc/issues/1866) | subtree の名前の列挙範囲。content 読み取りや独立再現済み脆弱性とはしない | open Issue |
| CI dependency 保守 | microsoft/mxc | [microsoft/mxc#1853](https://github.com/microsoft/mxc/pull/1853) | CodeQL / Actions 更新案。製品 runtime 修正と区別 | open |
| サポート終了予告（累積） | Azure 更新 | [告知](https://azure.microsoft.com/updates?id=568586) | Functions Java 8 / 11 / 17 は 2027-09-01 終了、Java 25 へ移行 | 要対応 |
| GA（累積） | Azure 更新 | [Ultra disk DR](https://azure.microsoft.com/updates?id=582171) / [Storage 権限検索](https://azure.microsoft.com/updates?id=581303) | 同一リージョン Zone-to-Zone DR、対応 Storage 権限の検索利用 | GA 告知 |
| 課金・通知の予告（累積） | GitHub Changelog | [詳細](./github-changelog.md) | code review は 12 月 30 日に未設定の課金先変更、通知は 12 月 1 日移行 | 既出の要確認事項 |

誤検出の訂正: ASP.NET Core #70175 / #69559 は open の性能案、Aspire #21291 は test parsing、#22389 は property の不具合、#22558 は対応時期の質問、#21195 は生成 API の deprecated metadata で、脆弱性修正・API 廃止・GA の発表ではありません。Aspire の 9〜10 月に未マージ close 済みの dependency / agent-init 案は本文更新だけです。MXC #1854・#1856〜#1859 の GA runtime 分離は計画で、#1861 の process 分割 merge が GA 提供を意味しません。

## エグゼクティブサマリー

- **Copilot SDK は公開 Release を確認**: [v2.0.4 と 2.0.5 preview](./copilot-sdk.md) は承認範囲・host / account 契約・Fusion streaming・Python 重複 tool・MCP settings を更新しました。preview.2 は SDK-facing changes なし。MAF V2 adapter と MCP descriptor / Ask 引数 / shell-first persistence の open 報告は別問題です。
- **Aspire は待機・観測・private temp を改善**: [Dashboard の並行初期化 / hidden telemetry / failed-trace link、CLI temp、ChildProcess cleanup、Kusto readiness](./aspire.md) が新着 merged。累積の archive / Foundry options / Microting / 保存設定の互換性、ShellExecution stable・CI credential と、open の将来 version property / CLI tool / MySqlConnector / CI dependencies、未マージ fixture 案も記録しています。
- **.NET は割り当てと回復性、表現力の議論**: [ASP.NET Core](./aspnetcore.md) の OpenAPI / Razor / Blazor circuit / Virtualize が新着 merged、Response Caching 移行は新規 open。累積の入力・cache 隔離と生成済み Identity code 対策は維持。[ReactiveProperty](./reactiveproperty.md) は trimming fallback 修正と first-use trade-off の判断、[Extensions](./extensions.md) は document extraction / UpDownCounter の新規 feedback と既存 compression 提案の更新です。[Functions Worker](./azure-functions-dotnet-worker.md) の sample / CI は新規 open で、Storage / SignalR release は既出です。
- **agent の登録名・隔離は状態別に確認**: [Durable #198](./agent-framework-durable-extension.md) は元の登録名を保持する新規 open、上流 security / 非推奨を含む依存更新も未採用。[MXC](./mxc.md) の process 分割は新着 merged、DLL / COM startup は open、列挙権限は未解決の報告です。累積の bwrap 環境 / root mapping と CI 依存案も区別します。
- **Azure / GitHub feed は新着なし**: [Azure](./azure.md) の Java サポート終了・DR / Storage 権限 GA と Foundry / ECMP preview は累積。[GitHub](./github-changelog.md) の code review 課金選択と明日からの通知移行も既出です。[Functions agents runtime](./azure-functions-agents-runtime.md) は既存 draft 更新のみ、本体 Agent Framework は未収集で checkpoint を進めません。

## 主要トレンド

前回区切り後は、ASP.NET Core の割り当て・circuit / scroll 回復、Aspire の initialization / readiness / process lifetime、Copilot SDK の shutdown / duplicate tool と、実行境界の待機・状態保持の改善が中心です。
private temp・MCP 承認範囲の修正は具体的な対象を持つ変更で、製品全体のセキュリティ保証や一時非公開の原因への推測には広げません。
Azure / GitHub feed の新規発表や agent runtime 全体の GA というトレンドは今回の新着からは導けません。open API / adapter / document-model の議論と公開 stable / preview Release を分けて読みます。

## 次回チェックに向けたメモ

- **収集復旧**: 本体 Agent Framework の公開アクセスが復旧したら checkpoint 以降を補完し、全監視先が揃うまで timestamp を進めません。SDK は今回 canonical から取得済みで、本体の欠落と混同しません。
- **.NET 入力・cache**: ASP.NET Core #69238 / #69234 / #69312 と allocation / #69767 / #70630 の公開版、Identity の生成コード反映を確認。#70861 tag eviction、#70864 Windows 空 payload、#70862 / #70863 / #70874 NativeAOT、#70889 / #70890〜#70893 の採用を継続。旧 Blazor / OAuth / Kestrel と ReactiveProperty UWP / Xamarin 除去後の互換性も引き継ぎます。
- **Aspire 互換性・release**: #22452 / #22189 / #22669、package-based AppHost、Microting / Foundry options / archive / saved settings、private temp の公開版を確認。前回 #22458 は未再確認、#22729 の既存 #20178 修正は v17.0.0 未収録との前回コメントを引き継ぎます。
- **Aspire 提案と test**: AddMsTest #22706 / #22707 / #22708 / #22713、foundation の終了 / 取消、#22727 Overview、#22719 init-source、#22731 / Functions #3551 build task は継続。#22732 network ExternalName は今回 merged に変わったため公開版を待ちます。#22765 migration fast-path / #22761 Type sort / #22779 list snapshot / #22778 doctor tidy は open です。
- **隔離・副作用**: MXC #1807 / #1814 の公開版・root 条件、merged #1861、open #1865 / #1866 / #1863 を確認。前回 #1825 は未再確認、Bubblewrap / WSLC proxy / filesystem policy を継続。Durable #193 / #198 と urllib3 / cryptography の採用を確認します。
- **SDK**: #2926 は completed close と preview.0 の修正記載を確認済み、採用 SDK / runtime での確認を残します。#2935 / #2936 / #2937 / #2938 は open。#2834 usage docs の `inputTokens` は cache を含むことが stable notes に明記され、二重加算を避けます。
- **Foundry / 期限**: Enterprise Knowledge Graph・Guardrails・IQ Retriever・model router と cost controls / gateway / egress / 最適化 / A2A / 文書解析 CLI の地域・料金・制約・次段階を継続。前回メモの「2027-04-30 Content Safety リタイア」は今回未再検証の監視事項です。Functions Java の Java 25 移行・2027-09-01 期限を確認します。
- **公開 package / GitHub**: Storage / SignalR は GitHub Release 公開済み、NuGet 採用版と SignalR #2833 は別途確認。Extensions の公開版と document extraction feedback を追跡し、code review 課金選択は 12 月 30 日前、通知フィルターは 12 月 1 日移行を確認します。

<!-- daily-check-meta: {"schema":1,"previousCheckAtUtc":"2026-11-24 00:20:24","generatedAtUtc":"2026-11-30 00:22:25"} -->
