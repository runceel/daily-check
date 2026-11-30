# dotnet/aspnetcore

対象期間: 2026-11-24 00:20:24 〜 2026-11-30 00:22:25 (UTC)

## 統計サマリー

| 区分                       | 件数 |
| -------------------------- | ---- |
| マージ済み PR              | 52 |
| クローズ (未マージ) PR     | 15 |
| 新規 PR (オープン中)       | 43 |
| 新規 Issue                 | 31 |
| クローズ Issue             | 19 |

## ⚠ 重要な変更（要確認）

- **ユーザー別 cache の隔離・キー互換性（既出、merged）** [dotnet/aspnetcore#69312](https://github.com/dotnet/aspnetcore/pull/69312) — claims ベースの識別へ統一します。Cache Tag Helper の旧キーは miss になり、Antiforgery token は byte-for-byte 互換を維持します。アプリの一意・安定した claim と issuer を確認してください。
- **入力検証の強化（既出、merged）** [dotnet/aspnetcore#69238](https://github.com/dotnet/aspnetcore/pull/69238) / [dotnet/aspnetcore#69234](https://github.com/dotnet/aspnetcore/pull/69234) — HTTP/2・HTTP/3 の `:path` は byte 化の前に printable ASCII を検証し、SignalR は既知のトップレベル JSON 属性の重複を `InvalidDataException` で拒否します。独自 client の不正な出力を確認する変更で、通常の percent-encoding と未知の拡張属性の扱いは維持します。
- **Blazor Identity の open redirect 対策（既出、merged）** [dotnet/aspnetcore#70796](https://github.com/dotnet/aspnetcore/pull/70796) / [dotnet/aspnetcore#70833](https://github.com/dotnet/aspnetcore/pull/70833) — template の生成済みアプリは `IdentityRedirectManager` のコピーを更新する必要があります。package の更新だけで既存生成コードが直るとは扱いません。
- **非推奨化の提案（新規、open）** [dotnet/aspnetcore#70889](https://github.com/dotnet/aspnetcore/issues/70889) — Response Caching middleware API の obsolete 化は未解決の API 提案です。下記の互換 policy も未マージで、現時点の移行義務や廃止期限は確定していません。

分類の訂正: #70175 は logger category の割り当て削減、#69559 は authorization metrics の boxing / JIT 最適化です。「Security」の文字を含みますが、本文は未マージの性能改善案で、脆弱性修正ではありません。上記 merged の採用 release は別途確認が必要です。

## 主要な変更点

- **新着 merged・OpenAPI** [dotnet/aspnetcore#70171](https://github.com/dotnet/aspnetcore/pull/70171) は type の全 attribute の生成を避け、Description だけを取得、Obsolete / Required は `IsDefined` で判定します。property は従来の attribute 配列を 1 回走査し、派生 attribute・最後の Description / DefaultValue・schema 適用順を維持します。
- **新着 merged・Razor** [dotnet/aspnetcore#70128](https://github.com/dotnet/aspnetcore/pull/70128) は writer / tag-helper stack と section collection を遅延確保し、layout / `_ViewStart` がない描画の collection を省きます。公開 API・描画動作は維持され、PR の 100 partials 測定は割り当て約 15% / 12.5% 減です。作者の測定値で、本レポートの benchmark ではありません。
- **新着 merged・Blazor circuit** [dotnet/aspnetcore#69767](https://github.com/dotnet/aspnetcore/pull/69767) は一時切断中の navigation interop timeout を回復可能として扱います。生きている circuit の `UnhandledException` を発生させず、実差分では `NavigationTimedOut` を Debug で記録します。予期しない JS error の失敗動作は維持します。
- **新着 merged・Virtualize** [dotnet/aspnetcore#70630](https://github.com/dotnet/aspnetcore/pull/70630) は anchor restore 後に次の scroll をユーザー操作として再分類し、scrollTop が実際に変わるときだけ ignore flag を立てます。filter を解除して先頭へ戻る際の spacer だけの表示を防ぐ変更で、#70540 の件数増加による jump 全体を解決したとはしません。
- **新規 open・cache 移行案** #70890〜#70893 は Output Caching 内部準備、Response Caching 互換 policy、Vary / query key、`UseResponseCachingSemantics()` を段階追加する stack です。#70889 の obsolete 提案と一緒に確認しますが、採用済み API ではありません。
- **新規 open・HTTP の報告と案** #70898 は大文字を含む `form-data` part が落ちる報告、#70899 は `Accept-Encoding` の `q=0` と `*` 後の coding を無視する報告、#70896 は StaticFiles の弱い If-None-Match / 強い If-Match 比較案です。いずれも独立再現・修正 release は確認していません。
- **既出の累積事項** claims cache・Kestrel path・SignalR JSON・Blazor Identity の重要変更と、JS interop / 圧縮 / CORS / cache の割り当て削減を含みます。NativeAOT の WebView manifest 案 #70875 は未マージ closed、別の試作 #70863 は open で、NativeAOT 対応完成ではありません。

統計は checkpoint `2026-11-24 00:20:24 UTC` 以降の累積です。「新着」は前回区切り `2026-11-27 02:00:19 UTC` より後の作成・merge / close を指し、公開 SDK の新 release とは区別します。

## 変化のあった PR / Issue

| 種別 | 番号 | タイトル | 状態 | 作者 | リンク |
| ---- | ---- | -------- | ---- | ---- | ------ |
| PR | #70171 | Avoid materializing all custom attributes during OpenAPI schema generation | merged | davidfowl | <https://github.com/dotnet/aspnetcore/pull/70171> |
| PR | #70128 | Reduce per-render allocations in RazorPage, RazorView and RazorViewEngine | merged | davidfowl | <https://github.com/dotnet/aspnetcore/pull/70128> |
| PR | #70897 | Sync shared code from runtime | merged | github-actions[bot] | <https://github.com/dotnet/aspnetcore/pull/70897> |
| PR | #70772 | [main] Update dependencies from dotnet/extensions | merged | dotnet-maestro[bot] | <https://github.com/dotnet/aspnetcore/pull/70772> |
| PR | #70630 | Release the Virtualize scroll source after an anchor restore | merged | joshbarros | <https://github.com/dotnet/aspnetcore/pull/70630> |
| PR | #70882 | [main] (deps): Bump dotnet/arcade/.github/workflows/backport-base.yml from c27ac90fa251c0460888a432a4fb41f22643a64f to a41280025cf493207b2c676e03ff5e4f1ce17683 | merged | dependabot[bot] | <https://github.com/dotnet/aspnetcore/pull/70882> |
| PR | #70881 | [main] (deps): Bump actions/create-github-app-token from 3.3.0 to 3.4.0 | merged | dependabot[bot] | <https://github.com/dotnet/aspnetcore/pull/70881> |
| PR | #70880 | [main] (deps): Bump dotnet/arcade/.github/workflows/inter-branch-merge-base.yml from c27ac90fa251c0460888a432a4fb41f22643a64f to a41280025cf493207b2c676e03ff5e4f1ce17683 | merged | dependabot[bot] | <https://github.com/dotnet/aspnetcore/pull/70880> |
| PR | #70871 | [main] Source code updates from dotnet/dotnet | merged | dotnet-maestro[bot] | <https://github.com/dotnet/aspnetcore/pull/70871> |
| PR | #69767 | Keep reconnected circuits alive after navigation interop timeouts | merged | surya3655 | <https://github.com/dotnet/aspnetcore/pull/69767> |
| PR | #70526 | Fix Blazor browser option handling | merged | ilonatommy | <https://github.com/dotnet/aspnetcore/pull/70526> |
| PR | #70140 | Use pooled buffer for UTF-8 payload in DotNetDispatcher.EndInvokeJS | merged | davidfowl | <https://github.com/dotnet/aspnetcore/pull/70140> |
| PR | #70197 | Avoid per-response allocations when matching Content-Type in ResponseCompressionProvider | merged | davidfowl | <https://github.com/dotnet/aspnetcore/pull/70197> |
| PR | #70148 | Reduce allocations in output/response caching key generation and policy collection | merged | davidfowl | <https://github.com/dotnet/aspnetcore/pull/70148> |
| PR | #70145 | Reduce allocations in CorsService.EvaluatePolicy | merged | davidfowl | <https://github.com/dotnet/aspnetcore/pull/70145> |
| PR | #69238 | [Kestrel] Tighten HTTP/2 and HTTP/3 path validation | merged | javiercn | <https://github.com/dotnet/aspnetcore/pull/69238> |
| PR | #69234 | [SignalR] Reject duplicate JSON properties | merged | javiercn | <https://github.com/dotnet/aspnetcore/pull/69234> |
| PR | #70860 | [blazor] Harden overlapping navigation lock tests | merged | maraf | <https://github.com/dotnet/aspnetcore/pull/70860> |
| PR | #70536 | [blazor] Sync runtime dotnet.d.ts to Blazor | merged | maraf | <https://github.com/dotnet/aspnetcore/pull/70536> |
| PR | #70850 | Remove a bunch of dead code | merged | MihaZupan | <https://github.com/dotnet/aspnetcore/pull/70850> |
| PR | #69312 | Unify claims principal cache identity | merged | javiercn | <https://github.com/dotnet/aspnetcore/pull/69312> |
| PR | #70200 | Reduce allocations in QueryHelpers.AddQueryString | merged | davidfowl | <https://github.com/dotnet/aspnetcore/pull/70200> |
| PR | #70786 | [test-quarantine] Unquarantine BlazorWebJsInitializersTest.InitializersRunsClassicInitializersWhenEnabled | merged | github-actions[bot] | <https://github.com/dotnet/aspnetcore/pull/70786> |
| PR | #70856 | [main] Source code updates from dotnet/dotnet | merged | dotnet-maestro[bot] | <https://github.com/dotnet/aspnetcore/pull/70856> |
| PR | #70749 | [main] (deps): Bump src/submodules/googletest from `845e54d` to `a46a601` | merged | dependabot[bot] | <https://github.com/dotnet/aspnetcore/pull/70749> |
| PR | #70387 | Cleanup unused parameter from /PasskeyRequestOptions | merged | Youssef1313 | <https://github.com/dotnet/aspnetcore/pull/70387> |
| PR | #70310 | Fix signedness disagreement in ILEmitTrieFactory | merged | Youssef1313 | <https://github.com/dotnet/aspnetcore/pull/70310> |
| PR | #70859 | Dispose cert in certificate forwarding | merged | Youssef1313 | <https://github.com/dotnet/aspnetcore/pull/70859> |
| PR | #70790 | Forward request cancellation for non-UTF-8 JSON output | merged | Youssef1313 | <https://github.com/dotnet/aspnetcore/pull/70790> |
| PR | #70788 | Honor cancellation for OutputCache waiters | merged | mariam-abdulla | <https://github.com/dotnet/aspnetcore/pull/70788> |
| PR | #70836 | [blazor] Stabilize persisted state Auto render test | merged | maraf | <https://github.com/dotnet/aspnetcore/pull/70836> |
| PR | #70829 | [blazor] Stabilize navigation lock cancellation test | merged | maraf | <https://github.com/dotnet/aspnetcore/pull/70829> |
| PR | #70835 | [release/10.0] Source code updates from dotnet/dotnet | merged | dotnet-maestro[bot] | <https://github.com/dotnet/aspnetcore/pull/70835> |
| PR | #70849 | Bump skill-eval Copilot CLI to 1.0.103 | merged | PureWeen | <https://github.com/dotnet/aspnetcore/pull/70849> |
| PR | #70840 | Use the code-review skill for /review | merged | PureWeen | <https://github.com/dotnet/aspnetcore/pull/70840> |
| PR | #70691 | Fix the target framework claim in the JwtBearer package README | merged | farisbasha | <https://github.com/dotnet/aspnetcore/pull/70691> |
| PR | #70189 | Allocate the HTTP/3 header encoding buffer on first use | merged | davidfowl | <https://github.com/dotnet/aspnetcore/pull/70189> |
| PR | #70195 | Use exact-size header arrays for output cache entries | merged | davidfowl | <https://github.com/dotnet/aspnetcore/pull/70195> |
| PR | #70796 | Harden identity redirect handling in Blazor template | merged | oroztocil | <https://github.com/dotnet/aspnetcore/pull/70796> |
| PR | #70817 | Update hosted review CLI and handle missing-tool diagnostics | merged | PureWeen | <https://github.com/dotnet/aspnetcore/pull/70817> |
| PR | #70762 | [main] Source code updates from dotnet/dotnet | merged | dotnet-maestro[bot] | <https://github.com/dotnet/aspnetcore/pull/70762> |
| PR | #70804 | Wait for real provider progress in the virtualization cancellation test | merged | richlander | <https://github.com/dotnet/aspnetcore/pull/70804> |
| PR | #70833 | [release/10.0] Harden identity redirect handling in Blazor template | merged | github-actions[bot] | <https://github.com/dotnet/aspnetcore/pull/70833> |
| PR | #70811 | [release/10.0] Source code updates from dotnet/dotnet | merged | dotnet-maestro[bot] | <https://github.com/dotnet/aspnetcore/pull/70811> |
| PR | #70795 | [release/11.0] Source code updates from dotnet/dotnet | merged | dotnet-maestro[bot] | <https://github.com/dotnet/aspnetcore/pull/70795> |
| PR | #70801 | Use Azure Linux 4 primary queues and supported Ubuntu 26.04 CI targets | merged | richlander | <https://github.com/dotnet/aspnetcore/pull/70801> |
| PR | #70735 | Gate Linux x64 native tools on the runtime ABI baseline | merged | richlander | <https://github.com/dotnet/aspnetcore/pull/70735> |
| PR | #70713 | Stabilize CookieStore_SharesPendingAcquisitionBetweenCallers | merged | irfanajaffer | <https://github.com/dotnet/aspnetcore/pull/70713> |
| PR | #67091 | Fix TryConvertTo<T> throwing exceptions in the TypeConverter fallback path | merged | irfanajaffer | <https://github.com/dotnet/aspnetcore/pull/67091> |
| PR | #70799 | [Blazor] Enable WebAssembly boot resource retries by default | merged | pavelsavara | <https://github.com/dotnet/aspnetcore/pull/70799> |
| PR | #70774 | [release/11.0] Update dependencies from dotnet/extensions | merged | dotnet-maestro[bot] | <https://github.com/dotnet/aspnetcore/pull/70774> |
| PR | #70689 | Run Components E2E tests in Chrome container | merged | richlander | <https://github.com/dotnet/aspnetcore/pull/70689> |
| PR | #70875 | [WIP] Skip WebView development manifest lookup for NativeAOT | closed | simonrozsival | <https://github.com/dotnet/aspnetcore/pull/70875> |
| PR | #70745 | [release/11.0] BL0014 NullReferenceException when array values are passed to attributes after @for loops | closed | github-actions[bot] | <https://github.com/dotnet/aspnetcore/pull/70745> |
| PR | #70872 | Sync shared code from runtime | closed | github-actions[bot] | <https://github.com/dotnet/aspnetcore/pull/70872> |
| PR | #70172 | Reduce allocations when serializing authentication tickets | closed | davidfowl | <https://github.com/dotnet/aspnetcore/pull/70172> |
| PR | #67015 | Enhance InputSelect tests by adding edge case scenarios | closed | karmegams02 | <https://github.com/dotnet/aspnetcore/pull/67015> |
| PR | #69330 | Add Kestrel architecture overview | closed | PureWeen | <https://github.com/dotnet/aspnetcore/pull/69330> |
| PR | #69292 | Add OpenAPI architecture overview | closed | PureWeen | <https://github.com/dotnet/aspnetcore/pull/69292> |
| PR | #69243 | Add MVC architecture overview | closed | PureWeen | <https://github.com/dotnet/aspnetcore/pull/69243> |
| PR | #69242 | Add Hosting integration architecture overview | closed | PureWeen | <https://github.com/dotnet/aspnetcore/pull/69242> |
| PR | #69216 | Add gRPC architecture overview | closed | PureWeen | <https://github.com/dotnet/aspnetcore/pull/69216> |
| PR | #70747 | [release/11.0] Fix excessive wheel scrolling over hovered rows in Virtualize | closed | github-actions[bot] | <https://github.com/dotnet/aspnetcore/pull/70747> |
| PR | #70718 | Fix MEV cross-assembly validation | closed | Youssef1313 | <https://github.com/dotnet/aspnetcore/pull/70718> |
| PR | #70821 | Run Arm64 Debian Helix tests on Azure Linux 4 | closed | richlander | <https://github.com/dotnet/aspnetcore/pull/70821> |
| PR | #68037 | Avoid defensive copies of RenderTreeFrame in RenderBatchWriter.Write | closed | vendasankarsf3945 | <https://github.com/dotnet/aspnetcore/pull/68037> |
| PR | #70766 | [DO NOT MERGE] Components E2E Ubuntu infrastructure control | closed | richlander | <https://github.com/dotnet/aspnetcore/pull/70766> |
| PR | #70895 | [main] Source code updates from dotnet/dotnet | open | dotnet-maestro[bot] | <https://github.com/dotnet/aspnetcore/pull/70895> |
| PR | #70883 | Run /review from the frozen pull request checkout | open | PureWeen | <https://github.com/dotnet/aspnetcore/pull/70883> |
| PR | #70884 | [release/11.0] Source code updates from dotnet/dotnet | open | dotnet-maestro[bot] | <https://github.com/dotnet/aspnetcore/pull/70884> |
| PR | #70896 | Use weak ETag comparison for If-None-Match in StaticFiles and strong … | open | bharatprajapati-coder | <https://github.com/dotnet/aspnetcore/pull/70896> |
| PR | #70828 | Fix HTTP/3 handshake failure when Kestrel SNI is configured | open | sabaka-chabaka | <https://github.com/dotnet/aspnetcore/pull/70828> |
| PR | #70891 | Output Caching: add an internal policy with Response Caching semantics | open | DeagleGross | <https://github.com/dotnet/aspnetcore/pull/70891> |
| PR | #70893 | Output Caching: add UseResponseCachingSemantics() and Response Caching comparison samples | open | DeagleGross | <https://github.com/dotnet/aspnetcore/pull/70893> |
| PR | #70892 | Output Caching: support Vary and VaryByQueryKeys in the Response Caching policy | open | DeagleGross | <https://github.com/dotnet/aspnetcore/pull/70892> |
| PR | #70890 | Output Caching: prepare internals for a Response Caching compatible policy | open | DeagleGross | <https://github.com/dotnet/aspnetcore/pull/70890> |
| PR | #70858 | [Blazor Server] Detect stalled client-to-server messages and trigger reconnection | open | irfanajaffer | <https://github.com/dotnet/aspnetcore/pull/70858> |
| PR | #70830 | Fix Blazor WebAssembly startup options set by JS initializers | open | karmegams02 | <https://github.com/dotnet/aspnetcore/pull/70830> |
| PR | #70874 | [WIP] JSInvokable source generator for opt-in generated-only JSInterop dispatch | open | simonrozsival | <https://github.com/dotnet/aspnetcore/pull/70874> |
| PR | #70863 | [WIP] Prototype NativeAOT-friendly Blazor WebView IPC and generated JS interop | open | simonrozsival | <https://github.com/dotnet/aspnetcore/pull/70863> |
| PR | #70808 | Isolate passkey state from two-factor authentication state | open | irfanajaffer | <https://github.com/dotnet/aspnetcore/pull/70808> |
| PR | #70877 | [release/11.0] Fix Blazor browser option handling | open | kotlarmilos | <https://github.com/dotnet/aspnetcore/pull/70877> |
| PR | #70879 | [release/10.0] Source code updates from dotnet/dotnet | open | dotnet-maestro[bot] | <https://github.com/dotnet/aspnetcore/pull/70879> |
| PR | #70873 | Fix Blazor event dispatch diagnostics for null-delegate callbacks | open | Yuvan111 | <https://github.com/dotnet/aspnetcore/pull/70873> |
| PR | #70824 | Fix JS interop timeout reporting and classification | open | BhaskarSuresh22 | <https://github.com/dotnet/aspnetcore/pull/70824> |
| PR | #70865 | Optimize HtmlDirectoryFormatter string operations | open | sabaka-chabaka | <https://github.com/dotnet/aspnetcore/pull/70865> |
| PR | #70827 | Marshal AbortSignal and CancellationToken across Blazor JS interop | open | jsakamotoIGJP | <https://github.com/dotnet/aspnetcore/pull/70827> |
| PR | #70825 | Improve error message for component references across interactive render-mode boundaries | open | Yuvan111 | <https://github.com/dotnet/aspnetcore/pull/70825> |
| PR | #70854 | Bind inherited [AsParameters] properties in the Request Delegate Generator | open | mzakaryanst | <https://github.com/dotnet/aspnetcore/pull/70854> |
| PR | #70813 | [release/11.0] [Blazor] Enable WebAssembly boot resource retries by default | open | github-actions[bot] | <https://github.com/dotnet/aspnetcore/pull/70813> |
| PR | #70807 | Fix required properties in MVC form OpenAPI schemas | open | VigneshwaranGovindharajan | <https://github.com/dotnet/aspnetcore/pull/70807> |
| PR | #70847 | Add a regression corpus for the code-review skill | open | PureWeen | <https://github.com/dotnet/aspnetcore/pull/70847> |
| PR | #70853 | Reset _requestBodyStarted in Http3Stream.Initialize | open | sabaka-chabaka | <https://github.com/dotnet/aspnetcore/pull/70853> |
| PR | #70802 | [release/10.0] Use Azure Linux 3 primary tests on Azure Linux 4 hosts | open | richlander | <https://github.com/dotnet/aspnetcore/pull/70802> |
| PR | #70800 | [release/11.0] Use Azure Linux 3 primary tests on Azure Linux 4 hosts | open | richlander | <https://github.com/dotnet/aspnetcore/pull/70800> |
| PR | #70839 | [release/11.0] Run Components E2E in Azure Linux 4 Chrome image | open | richlander | <https://github.com/dotnet/aspnetcore/pull/70839> |
| PR | #70822 | Use explicit Azure Linux Helix versions without expanding PR coverage | open | richlander | <https://github.com/dotnet/aspnetcore/pull/70822> |
| PR | #70810 | Stabilize Virtualize initial-index anchoring test | open | dariatiurina | <https://github.com/dotnet/aspnetcore/pull/70810> |
| PR | #70851 | Test Blazor Server reconnection with both classic scripts | open | javiercn | <https://github.com/dotnet/aspnetcore/pull/70851> |
| PR | #70843 | SignalR: index connections by user in DefaultHubLifetimeManager | open | GeekyDude | <https://github.com/dotnet/aspnetcore/pull/70843> |
| PR | #70842 | Add Web Locks API to Components.Platform | open | MayaKirova | <https://github.com/dotnet/aspnetcore/pull/70842> |
| PR | #70838 | [release/10.0] Run Components E2E in Azure Linux 4 Chrome image | open | richlander | <https://github.com/dotnet/aspnetcore/pull/70838> |
| PR | #70832 | [release/11.0] Harden identity redirect handling in Blazor template | open | github-actions[bot] | <https://github.com/dotnet/aspnetcore/pull/70832> |
| PR | #70823 | CacheView: Preserve pending captures across async parent re-renders | open | VigneshwaranGovindharajan | <https://github.com/dotnet/aspnetcore/pull/70823> |
| PR | #70819 | Load bundled PFX certificate chains in Kestrel | open | halter73 | <https://github.com/dotnet/aspnetcore/pull/70819> |
| PR | #70820 | Share ticket serialization format logic across buffer and virtual paths | open | halter73 | <https://github.com/dotnet/aspnetcore/pull/70820> |
| PR | #70816 | Update package description and doc for NodeServices and SpaServices | open | elinor-fung | <https://github.com/dotnet/aspnetcore/pull/70816> |
| PR | #70815 | Document that AddApacheModRewrite ignores the RewriteEngine directive | open | rokonec | <https://github.com/dotnet/aspnetcore/pull/70815> |
| PR | #70812 | Honor request decompression size-limit changes before the first read | open | Youssef1313 | <https://github.com/dotnet/aspnetcore/pull/70812> |
| PR | #70806 | Fix navigation race in Blazor recovery email template test | open | karmegams02 | <https://github.com/dotnet/aspnetcore/pull/70806> |
| Issue | #70898 | Multipart parts with a non-lowercase "form-data" Content-Disposition type are silently dropped | open | Manish-1kumar | <https://github.com/dotnet/aspnetcore/issues/70898> |
| Issue | #70900 | IHeaderDictionary to support Span based lookups | open | ladeak | <https://github.com/dotnet/aspnetcore/issues/70900> |
| Issue | #70899 | ResponseCompression ignores q=0 exclusions and codings listed after "*" in Accept-Encoding | open | Manish-1kumar | <https://github.com/dotnet/aspnetcore/issues/70899> |
| Issue | #70888 | Output Caching: add UseResponseCachingSemantics() and Response Caching comparison samples | open | DeagleGross | <https://github.com/dotnet/aspnetcore/issues/70888> |
| Issue | #70887 | Output Caching: support Vary and VaryByQueryKeys in the Response Caching policy | open | DeagleGross | <https://github.com/dotnet/aspnetcore/issues/70887> |
| Issue | #70886 | Output Caching: internal policy with Response Caching semantics | open | DeagleGross | <https://github.com/dotnet/aspnetcore/issues/70886> |
| Issue | #70885 | Output Caching: internal preparation for a Response Caching compatible policy | open | DeagleGross | <https://github.com/dotnet/aspnetcore/issues/70885> |
| Issue | #70889 | Obsolete the Response Caching middleware APIs | open | DeagleGross | <https://github.com/dotnet/aspnetcore/issues/70889> |
| Issue | #70878 | Address IL3000 warning from Assembly.Location in Blazor WebView for single-file and Native AOT | open | simonrozsival | <https://github.com/dotnet/aspnetcore/issues/70878> |
| Issue | #70869 | [Review agent] Follow stale owner references when teardown fails before replacement (#70495) | open | PureWeen | <https://github.com/dotnet/aspnetcore/issues/70869> |
| Issue | #70867 | [Review agent] Trace diagnostics when an assertion moves outside a browser wait (#70810) | open | PureWeen | <https://github.com/dotnet/aspnetcore/issues/70867> |
| Issue | #70868 | [Review agent] Keep browser-triggered provider over-fetch unresolved when only the managed branch is established (#70741) | open | PureWeen | <https://github.com/dotnet/aspnetcore/issues/70868> |
| Issue | #70866 | [Review agent] Check whether a replacement stylesheet can take over before retaining the outgoing stylesheet (#70743) | open | PureWeen | <https://github.com/dotnet/aspnetcore/issues/70866> |
| Issue | #70864 | EphemeralDataProtectionProvider: Unprotect fails for an empty payload on .NET 11 (Windows) | open | dlrivada | <https://github.com/dotnet/aspnetcore/issues/70864> |
| Issue | #70862 | [API Proposal] WIP generated JS interop registrations for Native AOT exploration | open | simonrozsival | <https://github.com/dotnet/aspnetcore/issues/70862> |
| Issue | #70861 | Output caching: a response being generated when its tag is evicted is stored afterwards, undoing the eviction until it expires | open | richardcocks | <https://github.com/dotnet/aspnetcore/issues/70861> |
| Issue | #70855 | Passkey login always fails with real authenticators: ES256 assertion signature verified as DER instead of raw r‖s | open | achlyss | <https://github.com/dotnet/aspnetcore/issues/70855> |
| Issue | #70857 | Design to keep Blazor's `/Error` page visible after WebAssembly activation | open | MohamedHasan3644 | <https://github.com/dotnet/aspnetcore/issues/70857> |
| Issue | #70841 | [API Proposal] Web Locks API support | open | MayaKirova | <https://github.com/dotnet/aspnetcore/issues/70841> |
| Issue | #70834 | Design to generate Blazor page URLs from component types | open | MohamedHasan3644 | <https://github.com/dotnet/aspnetcore/issues/70834> |
| Issue | #70826 | [API Proposal] Marshal AbortSignal and CancellationToken across Blazor JS interop | open | jsakamotoIGJP | <https://github.com/dotnet/aspnetcore/issues/70826> |
| Issue | #70845 | Kestrel HTTP/3: `_requestBodyStarted` not reset when a pooled `Http3Stream` is reused | open | DeagleGross | <https://github.com/dotnet/aspnetcore/issues/70845> |
| Issue | #70852 | Request Delegate Generator does not bind [AsParameters] properties declared in a base class | open | mzakaryanst | <https://github.com/dotnet/aspnetcore/issues/70852> |
| Issue | #70844 | Harden pr-docs-check workflow by reducing the set of commands the agent can run | open | DeagleGross | <https://github.com/dotnet/aspnetcore/issues/70844> |
| Issue | #70837 | RazorRuntimeCompilation: DefaultPageLoader caching is buggy | open | Youssef1313 | <https://github.com/dotnet/aspnetcore/issues/70837> |
| Issue | #70831 | Expose TLS ClientHello for HTTP/3 (QUIC) connections to enable JA3/JA4 fingerprinting | open | gimmickj | <https://github.com/dotnet/aspnetcore/issues/70831> |
| Issue | #70818 | MEV: inconsistent validation of interface rules and duplicate errors for overridden properties | open | oroztocil | <https://github.com/dotnet/aspnetcore/issues/70818> |
| Issue | #70803 | Synchronize virtualization cancellation E2E test with provider progress | closed | richlander | <https://github.com/dotnet/aspnetcore/issues/70803> |
| Issue | #70814 | Document that AddApacheModRewrite ignores the RewriteEngine directive | open | rokonec | <https://github.com/dotnet/aspnetcore/issues/70814> |
| Issue | #70805 | `RequestDecompressionMiddleware` ignores changes to `MaxRequestBodySize` made after it runs | open | mauroa | <https://github.com/dotnet/aspnetcore/issues/70805> |
| Issue | #70809 | ASP.NET Core 11 application crashes when SignalR disconnecting in "InProcess" hosting model. | open | SuriGabi | <https://github.com/dotnet/aspnetcore/issues/70809> |
| Issue | #69473 | Blazor Server: a server-initiated NavigateTo whose interop reply is lost during a transient disconnect terminates the reconnected circuit one minute later | closed | DevonEast | <https://github.com/dotnet/aspnetcore/issues/69473> |
| Issue | #68270 | Tighten the HTTP/2 and HTTP/3 `:path` guard to the printable-ASCII bound | closed | cincuranet | <https://github.com/dotnet/aspnetcore/issues/68270> |
| Issue | #68756 | Reject duplicate 'target' properties in SignalR hub protocol | closed | BrennanConroy | <https://github.com/dotnet/aspnetcore/issues/68756> |
| Issue | #69449 | Quarantine Microsoft.AspNetCore.Components.E2ETests.ServerRenderingTests.BlazorWebJsInitializersTest.InitializersRunsClassicInitializersWhenEnabled | closed | github-actions[bot] | <https://github.com/dotnet/aspnetcore/issues/69449> |
| Issue | #70307 | Routing IL Trie should have consistent handling of signedness of keys | closed | Youssef1313 | <https://github.com/dotnet/aspnetcore/issues/70307> |
| Issue | #70789 | SystemTextJsonOutputFormatter should forward cancellation token in the utf16 path | closed | Youssef1313 | <https://github.com/dotnet/aspnetcore/issues/70789> |
| Issue | #70752 | Honor cancellation for OutputCache waiters | closed | mariam-abdulla | <https://github.com/dotnet/aspnetcore/issues/70752> |
| Issue | #70044 | How Components.Platform should cancel browser operations with a CancellationToken | closed | jsakamotoIGJP | <https://github.com/dotnet/aspnetcore/issues/70044> |
| Issue | #70678 | Identity: DataProtectorTokenProvider ignores TimeProvider, though the ASP.NET Core 11 release notes list token expiration | closed | denisulmer | <https://github.com/dotnet/aspnetcore/issues/70678> |
| Issue | #70690 | JwtBearer PACKAGE.md claims support for .NET Core 3.0+ and .NET Standard 2.1 | closed | ojamte | <https://github.com/dotnet/aspnetcore/issues/70690> |
| Issue | #70510 | Blazor browser options are ignored or applied incorrectly | closed | ilonatommy | <https://github.com/dotnet/aspnetcore/issues/70510> |
| Issue | #69488 | [blazor-wasm] A cached empty or error response for a boot resource is reused forever (`force-cache`); the app never boots again, even after a hard reload | closed | Code-Chops | <https://github.com/dotnet/aspnetcore/issues/69488> |
| Issue | #70797 | Open redirect possible in Blazor template `IdentityRedirectManager.RedirectTo` | closed | oroztocil | <https://github.com/dotnet/aspnetcore/issues/70797> |
| Issue | #42435 | BindConverter throws exception on parse failure | closed | uecasm | <https://github.com/dotnet/aspnetcore/issues/42435> |
| Issue | #70697 | [Flakiness] CookieStore shared acquisition loses a recorded invocation | closed | mmitche | <https://github.com/dotnet/aspnetcore/issues/70697> |
| Issue | #69596 | [Blazor] Error UI is shown on a transient connection failure during reconnection when skipNegotiation is used, and stays after a successful reconnect | closed | vargavik | <https://github.com/dotnet/aspnetcore/issues/69596> |
| Issue | #70014 | Visual Studio Insiders blocks ASP.NET builds on unmatched scoped CSS endpoints | closed | vsfeedback | <https://github.com/dotnet/aspnetcore/issues/70014> |
| Issue | #70767 | Track Components E2E portability across newer Linux images | closed | richlander | <https://github.com/dotnet/aspnetcore/issues/70767> |
