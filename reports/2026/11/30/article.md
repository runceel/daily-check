# Copilot SDK の承認範囲、Aspire の実行待機、ASP.NET Core の回復性 — 2026 年 11 月 30 日

Copilot SDK は stable の **v2.0.4** と **v2.0.5 preview** を公開し、tool の承認範囲や重複実行、MCP settings の更新を修正しました。Aspire では CLI の一時ファイルの保護、Dashboard の初期化、child process の再起動や Kusto emulator の readiness が改善され、ASP.NET Core では OpenAPI・Razor の割り当てと Blazor の切断復帰・スクロール挙動の修正が merged になっています。

対象は **11 月 27 日 02:00:19 UTC から 11 月 30 日 00:22:25 UTC（09:22:25 JST）まで**の更新です。[詳細レポート](./index.md) は checkpoint の 11 月 24 日以降を累積していますが、この記事は前回区切り後の変更を中心にまとめています。以下で merged とする変更は公開 package への収録とは別です。実測値や不具合の再現は、記載された作者・報告者の結果であり、今回の独立実測ではありません。

## Copilot SDK v2.0.4：MCP の承認を built-in tool に波及させない

11 月 27 日に公開された [microsoft/copilot-sdk v2.0.4](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.4) は、MCP server の名前が `shell` や `memory` の場合、その server の承認が同名の built-in tool の承認まで意味してしまう問題を修正しました。session の再開でも同じ区別を保ちます。承認するのは特定の MCP server であって、同じ文字列を持つ別種の tool ではない、という境界を正す変更です。extension の起動時の承認と、その後の状態照合でも、拒否した判断を失わないようにしています。

tool の置き換えについては、6 言語の SDK に `onlyOverridesBuiltInTool` が加わりました。指定した built-in が実在する場合に限って置き換え、MCP tool は対象にしません。従来の `overridesBuiltInTool` と同時に指定すると新しい指定が優先されます。名前の照合を可視性 filter より先に行い、model の変更後にも確認するため、単に同名の tool を登録する挙動とは区別が必要です。また次の logical model turn が `maxToolTurns` を超える場合は、request をエラーで終了する契約が明記されました。

host の認証連携にも変更があります。Entra callback は ID token を渡す形ではなく、opaque な `accountId` / `tenantId` を使う形になり、account inventory と `accountId` による選択が追加されました。Rust host で `managed_allowed_sources` を exhaustive に扱っている場合も影響があります。さらに Fusion の provisional な staged delta は既定で無効になり、必要な場合は `HYDRAFUSION_STAGED_STREAMING` で明示的に有効にする方式です。Single route の streaming は変わりません。**stable の修正版であっても、host callback・enum の網羅・Fusion の途中出力に依存するコードは release notes の契約確認が必要です。**

usage の `inputTokens` は cache read / write をすでに含むことも明記されました。これは token 計測方式の新変更ではなく、加算の解釈を正す説明です。cache の値を再び `inputTokens` に加えると二重計上になります。

## SDK preview：Python の重複 tool と MCP 設定の競合を分けて修正

[v2.0.5-preview.0](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.5-preview.0) は、Python で tool の結果を返す RPC がまだ進行中のときに同じ call が再送されても、handler を再び実行しないようにしました。[microsoft/copilot-sdk#2926](https://github.com/microsoft/copilot-sdk/issues/2926) は前回 open だった報告で、今回 completed で closed、かつ preview notes に修正内容が記載されています。close だけから修正を推定しているわけではありません。重複する副作用を避ける変更ですが、別の call ID を持つ正当な再実行まで禁止するものではありません。

同じ preview は `cacheReadTokens` が不明の場合に 0 を返さず、field を省略するようにしています。OpenTelemetry の tool definitions も request ごとの chat span に付け、空であると分かる場合の `[]` と、情報が不明で省略される場合を分けます。利用側の telemetry で「不明」と「既知のゼロ」を同じ値に潰さないための修正です。

[preview.1](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.5-preview.1) は、異なる MCP server の enable / disable を同時に行っても、片方の settings 更新で他方を上書きしないようにしました。route ごとの policy・authoritative pin の再取得、identity、shutdown、IPv4 loopback に関する修正も含みます。[preview.2](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.5-preview.2) の notes は「No SDK-facing changes」であり、番号が進んだことだけから SDK API の追加とは扱えません。これらは stable v2.0.4 とは別の **preview** 公開です。

## Microsoft Agent Framework の V2 adapter はまだ別の問題

SDK の修正版が出ても、Microsoft Agent Framework から V2 を使える時期が確定したわけではありません。新規の [microsoft/copilot-sdk#2937](https://github.com/microsoft/copilot-sdk/issues/2937) は、その adapter の対応時期を尋ねる open Issue です。今回確認した [公式 MAF guide](https://github.com/microsoft/copilot-sdk/blob/main/docs/integrations/microsoft-agent-framework.md) では、.NET の既存 adapter は旧 `GitHub.Copilot.SDK` に依存し、Python の旧 adapter も V2 対応ではありません。Python は旧 `github-copilot-sdk` と新しい package が `copilot` import 配下で重なるため、guide はこれら旧 adapter を V2 と併用しないよう明記しています。standalone SDK の例があることと、MAF adapter の対応とは分けて読む必要があります。

新規の [microsoft/copilot-sdk#2938](https://github.com/microsoft/copilot-sdk/issues/2938) では、推論を始める前に shell を呼ぶ使い方で、tool 自体は実行されても session の保存が再開用 journal を作らず、内部 flush が元の host を拒否するという報告が出ています。これは open の不具合報告で、今回再現した事実や一般的な全 session の保存障害ではありません。既存の MCP descriptor や Ask の modifiedArgs に関する Issue も open のままです。公開 release の修正項目を、これら別の報告がすべて解消した証拠にはしません。

## ASP.NET Core：OpenAPI と Razor の割り当てを、意味を変えずに減らす

[dotnet/aspnetcore#70171](https://github.com/dotnet/aspnetcore/pull/70171) は OpenAPI 生成時に不要な attribute instance を構築しないようにしました。すべての型属性を列挙してから選ぶ代わりに、必要な `Description` を取得し、`Obsolete` / `Required` は存在確認に切り替えます。property の属性も一度の走査で処理します。derived attribute や値の選択・operation の順序は維持するため、単に生成 document の情報を削って軽くする変更ではありません。

[dotnet/aspnetcore#70128](https://github.com/dotnet/aspnetcore/pull/70128) は Razor の writer / tag helper stack、section collection を必要になるまで作らず、layout や ViewStart が不要な経路の collection 生成も避けます。作者の 100 partial を使う例では割り当ての約 15%・12.5% 減が示されていますが、すべてのページで同じ削減率になるという保証ではありません。どちらも、使わない機構のために先に払っていた allocation を減らす修正です。

## Blazor：復帰した circuit を timeout で終了させず、次の scroll も捨てない

[dotnet/aspnetcore#69767](https://github.com/dotnet/aspnetcore/pull/69767) は、一時切断中の navigation JS interop が timeout になったあと、再接続できた circuit まで終了してしまう挙動を修正しました。navigation timeout は記録して circuit を維持しますが、想定外の JS 失敗を一律に無視する変更ではありません。PR の説明には warning とありますが、確認した差分の `NavigationTimedOut` は **Debug** level です。運用時の log level は本文の要約ではなく実装に合わせる必要があります。

[dotnet/aspnetcore#70630](https://github.com/dotnet/aspnetcore/pull/70630) は `Virtualize` の anchor 復元で `scrollTop` が実際に変わったときだけ、その復元に伴う scroll event を無視します。復元処理が位置を変えていないのに次の event まで無視すると、ユーザー操作や script の「先頭へ戻る」が失われるためです。spacer だけが動くケースの対策であり、item count が増えた場合のすべての scroll jump を解消したものではありません。

## Response Caching と Output Caching は、そのまま置き換えられるとは限らない

新規の [dotnet/aspnetcore#70889](https://github.com/dotnet/aspnetcore/issues/70889) は Response Caching API の obsolete 化を提案しています。ただし現時点では **open の提案**で、今回非推奨になった API や確定した移行期限ではありません。

背景には HTTP の cache semantics の違いがあります。Response Caching は request / response の `Cache-Control` を判断に使い、response の `Vary` や `VaryByQueryKeys` に基づいて cache key を拡張します。Output Caching の既定動作に機械的に置き換えると、request の `no-cache` や言語別の response の扱いまで同じになるとは限りません。

その互換動作を Output Caching に持たせる [dotnet/aspnetcore#70890](https://github.com/dotnet/aspnetcore/pull/70890) から [dotnet/aspnetcore#70893](https://github.com/dotnet/aspnetcore/pull/70893) の stack も、新規 open PR です。内部 policy、response 側の Vary、公開入口の `UseResponseCachingSemantics()` を段階的に追加する案になっています。API review・merge・release を待つ段階なので、記事中の提案コードを現行 package の移行手順とは扱えません。

## Aspire：Dashboard の待機を並行化し、失敗した trace へ直接移る

[microsoft/aspire#22568](https://github.com/microsoft/aspire/pull/22568) は、Dashboard の local storage と JS 初期化にある独立した待機を並行化しました。unprotected な preferences はまとめて snapshot を読み、同じ `ResourcePaneMode` を再度書く処理も避けます。MainLayout / preferences の 6〜9 個の逐次 round trip を 1 波にまとめる設計上の説明であり、全画面で応答時間が何倍になるという測定ではありません。個人設定の protected storage を plaintext に戻す変更でもありません。

観測の面では [microsoft/aspire#22656](https://github.com/microsoft/aspire/pull/22656) が「Show hidden resources」を telemetry の all-resources scope に反映します。hidden resource を明示的に開くリンクや、可視・非可視 resource が混在する trace waterfall は残ります。これは画面上の表示対象の整理で、アクセス制御の境界を追加したものではありません。

[microsoft/aspire#22772](https://github.com/microsoft/aspire/pull/22772) は、activity bar の error 部分から同じ 30 秒範囲・resource に対応する failed traces へ移れるようにしました。タイトルや初期 commit では error logs と説明されていますが、**最終差分は `trace.status=Error` を指定する trace へのリンク**です。通常の bar は全 trace、error 部分は失敗 trace という使い分けになり、log に飛ぶ機能として説明するのは正確ではありません。

## Aspire：CLI の private temp と、再起動・readiness の実際の条件

[microsoft/aspire#22688](https://github.com/microsoft/aspire/pull/22688) は CLI の一時ファイルを `<Aspire home>/tmp/<random>/` の session directory に移します。Unix は directory 0700 / file 0600、Windows は owner-only の非継承 ACL を使い、private な lease で管理します。Aspire home 自体の既存 permissions は勝手に変更せず、`tmp` subtree の permissions と symbolic link / reparse point を厳しく確認します。不適切な状態を黙って修復したり system temp に戻したりせず、エラーとして示す設計です。

対象は **CLI** で、Dashboard / Hosting の一時ファイルまで同時に変更するものではありません。`ASPIRE_PRESERVE_TEMP_FILES` は保存用の `.preserve` を残しますが、自動 cleanup がこの merge で完成したわけでもありません。session の削除を行う [microsoft/aspire#22778](https://github.com/microsoft/aspire/pull/22778) の `aspire doctor tidy` は、別の open PR です。

実行待機の修正として [microsoft/aspire#21945](https://github.com/microsoft/aspire/pull/21945) は completion file の読み取りと dispose の lifetime を lock で揃え、有効な reported exit code を保持します。Windows の sharing violation で crash-loop の再起動が進まないケースと、Linux で終了 status が失われるケースへの対策です。[microsoft/aspire#22764](https://github.com/microsoft/aspire/pull/22764) は Kusto emulator を `.show version` が通るだけで healthy とせず、default database に query できるまで待ちます。cluster が応答し始めたことと、アプリが使う database が準備できたことを区別する修正で、production cluster の readiness は変わりません。

これらの merged は、確認できた最新公開 Release の **v17.0.0（11 月 18 日公開）**に後から収録されたという意味ではありません。一方、EF migration の起動待機を短縮する [microsoft/aspire#22765](https://github.com/microsoft/aspire/pull/22765) はまだ open です。pending migration がない場合に `dotnet-ef` を省く案ですが、既定は無効のままにし、`UseSeeding` や pending model check を毎回実行する既存動作を維持します。手動の Update Database も常に実行する案で、無条件に startup を省略する提案ではありません。

## Durable workflow の登録名と ReactiveProperty の初回コスト

新規 open の [microsoft/agent-framework-durable-extension#198](https://github.com/microsoft/agent-framework-durable-extension/pull/198) は、workflow が保持する agent の登録名を dispatcher まで運びます。たとえば `weather-assessor` を executor の識別子用に `weather_assessor` へ sanitize すると、実際の登録名とは一致しません。`AIAgent.Name` を保存し、元の名前を優先して dispatch、ない場合のみ executor ID に戻す案です。名前の正規化と登録 lookup を混同しないための修正ですが、まだ merged / released ではありません。

[runceel/ReactiveProperty#576](https://github.com/runceel/ReactiveProperty/pull/576) は新着 merged で、getter / setter fallback の `Expression.Call` に渡す `Delegate.DynamicInvoke` の MethodInfo を cache し、IL2026 trimming warning を避けます。従来の fallback は残り、既存の IL2070 / IL2075 をすべて解消する変更ではありません。

その後 [runceel/ReactiveProperty#569 の closure 判断](https://github.com/runceel/ReactiveProperty/issues/569#issuecomment-7214026321) では、初回に同期的に typed adapter を構築し、互換引数の warm path は compiled delegate、非互換引数は DynamicInvoke に戻る方式を維持しました。作者の Windows ARM64 の測定では、cold path の DynamicInvoke は軽い一方、warm path は compiled の約 12.5〜12.8 ns に対して約 108〜141 ns でした。background compile も worker allocation を増やします。初回の数字だけで方式を入れ替えず、繰り返し呼ぶ経路と allocation を含めて現状を選んだ判断です。#576 の allocation 削減を、background compile 導入や warm call 高速化とは扱いません。

## MXC：process 分割は merged、Windows 起動と列挙権限は open

前回 open だった [microsoft/mxc#1861](https://github.com/microsoft/mxc/pull/1861) は merged になり、Windows process 処理を `process.rs` に分離しました。manager と RelayScope は元の責務に残す整理で、計画中の GA runtime が提供開始したことを意味しません。

新規 open の [microsoft/mxc#1865](https://github.com/microsoft/mxc/pull/1865) は、Windows DLL の delay-load と必要な経路に限った COM 初期化を提案しています。作者は x64 を確認していますが、ARM64 は未確認です。[microsoft/mxc#1863](https://github.com/microsoft/mxc/issues/1863) は caller が検証した executable descriptor を bwrap 実行へ渡す要望で、現在実装済みの機能ではありません。

[microsoft/mxc#1866](https://github.com/microsoft/mxc/issues/1866) は `enumeratePaths` が subtree の名前を列挙できる範囲の報告です。名前の可視性の問題を、file content も読めたという主張に拡大しません。また [microsoft/mxc#1864](https://github.com/microsoft/mxc/issues/1864) の `CreateProcessW` error 5 は、変更した local SDK での診断であり、公式配布物で再現した報告ではありません。

## Azure と GitHub の告知は新着なし、Agent Framework 本体は未収集

今回の [Azure RSS 10 件](./azure.md) と [GitHub Changelog 2 件](./github-changelog.md) は、すべて前回区切り以前の告知でした。GitHub の通知移行は **12 月 1 日から**、code review の未設定の課金先変更は **12 月 30 日**ですが、これらを週末の新規発表とは数えません。

Agent Framework 本体は今回も HTTP 404 / Search 失敗で収集できませんでした。ユーザーから 11 月 27 日夕方に、Agent Framework と SDK は問題対応のため一時非公開で 404 は想定内との情報提供がありました。一方 SDK は今回の API では public な `microsoft/copilot-sdk` として取得できています。再公開の時刻や、stable notes の個別修正と非公開の原因との関係は確認できていません。本体の期間データを取得できていないため、**checkpoint は 11 月 24 日のまま据え置き**ます。
