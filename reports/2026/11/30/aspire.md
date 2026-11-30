# microsoft/aspire *(詳細モード)*

対象期間: 2026-11-24 00:20:24 〜 2026-11-30 00:22:25 (UTC)

## 統計サマリー

| 区分                    | 件数 |
| ----------------------- | ---- |
| マージ済み PR           | 79 |
| オープン中の新規 PR     | 38 |
| クローズ (未マージ) PR  | 49 |
| 新規 Issue              | 83 |
| クローズ Issue          | 44 |
| 主要コントリビューター  | JamesNK, radical, mitchdenny, aspire-repo-bot[bot], davidfowl, eerhardt |

## ⚠ 重要な変更（要確認）

- **一時ファイルの保護（新着 merged、分類漏れ補完）** [microsoft/aspire#22688](https://github.com/microsoft/aspire/pull/22688) — CLI の temp を owner-only の private session folder へ移します。運用担当者は Aspire home 配下の tmp のリンク・権限とエラー条件を確認してください。Dashboard / Hosting にはまだ適用されません。
- **保存設定の互換性・保護（既出 merged、分類漏れ補完）** [microsoft/aspire#22471](https://github.com/microsoft/aspire/pull/22471) — resource / group の移動、personal tag、metric pin を protected local storage へ移します。旧 plaintext の order / tag / pin は移行せず初期化されるため、保存済み customization に影響します。
- **破壊的変更（既出 merged）** [microsoft/aspire#22666](https://github.com/microsoft/aspire/pull/22666) — main の directory archive は `<image>.tar` と非圧縮 tar に統一。release/17.0 の [microsoft/aspire#22672](https://github.com/microsoft/aspire/pull/22672) は従来の `<repository>.tar.gz` 名を維持するため、CI の採用 branch と圧縮形式を分けて確認します。
- **破壊的変更（既出 merged）** [microsoft/aspire#22253](https://github.com/microsoft/aspire/pull/22253) — Foundry `AddAzureFunctionTool` の preview overload を `AzureFunctionToolOptions` へ置換。位置引数と BinaryData schema を options / `ParametersJson` に移します。
- **破壊的変更（既出 merged、分類漏れ補完）** [microsoft/aspire#22362](https://github.com/microsoft/aspire/pull/22362) — Pomelo から Microting へ package ID・settings 型・構成セクション・provider namespace の移行が必要です。.NET 10 / EF Core 10 向けの採用で、未マージ #22452 の .NET 11 案とは別です。
- **stable API（既出 merged）** [microsoft/aspire#22168](https://github.com/microsoft/aspire/pull/22168) — `ContainerResource.ShellExecution` の専用 experimental 診断が外れます。nullable 型と実行動作は維持し、サービス全体の GA 発表ではありません。
- **CI credential 保護（既出 merged）** [microsoft/aspire#21887](https://github.com/microsoft/aspire/pull/21887) — validation checkout の `persist-credentials: false`。workflow の後続 Git 認証を確認する defense-in-depth 変更で、漏洩が実証された修正ではありません。
- **将来の互換性計画（open）** [microsoft/aspire#22669](https://github.com/microsoft/aspire/issues/22669) — 対応 .NET SDK の workload check 修正後に version property を削除する計画。今削除されたわけではありません。
- **互換性・非推奨の案（open）** [microsoft/aspire#22189](https://github.com/microsoft/aspire/pull/22189) — canonical CLI tool 型を追加し旧 API を obsolete 化する案。既存 API は保持する計画で、warnings-as-errors と移行先は採用後に確認します。
- **依存・telemetry の変更案（open）** [microsoft/aspire#22452](https://github.com/microsoft/aspire/pull/22452) — MySqlConnector 3.0 / net11.0 と DB telemetry tag の移行案。#22362 の採用済み provider 移行と混同しません。
- **CI dependency 保守（open）** [microsoft/aspire#22475](https://github.com/microsoft/aspire/pull/22475) — 上流 security 記述を含む Actions 更新案。製品 runtime 修正の公開ではありません。
- **fixture の修正案（未マージ closed）** [microsoft/aspire#21455](https://github.com/microsoft/aspire/pull/21455) — Next.js / sharp fixture 限定。close を修正 release と扱いません。

分類の訂正: #21291 は test の MSBuild console / JSON parsing、#22389 は property 評価時刻の不具合、#22558 は EF Core 11 対応時期の質問で、breaking / 廃止 / GA 発表ではありません。#21195 は生成 API の deprecated metadata を出力する Go exporter で、API 廃止そのものではなく merge は 10 月です。
また #20251・#20188・#20051・#20047・#20045・#20043・#20042・#20041 は 9〜10 月に未マージ close 済みで、今回は本文更新だけを取得しました。これらの dependency / agent-init 案を今回の採用・close・release と扱いません。

## このリポジトリの要点

前回区切り後は Dashboard の storage / JS interop の並行初期化 #22568、hidden resource の telemetry 範囲 #22656、activity chart の失敗 trace へのリンク #22772 が merged です。private temp #22688、ChildProcess の終了ファイル競合 #21945、Kusto emulator の database readiness #22764 も入りました。
新規 open は EF migration の opt-in fast-path #22765、Type sort crash #22761、container inspection の list snapshot #22779 などです。作者の検証と独立再現、merged と公開 package を区別します。
累積には上記の archive / Foundry options / Microting / saved settings の互換性変更と ShellExecution stable 化・CI credential 保護を含み、重要 merged は通常 6 件の詳細枠を超えて補完しています。
最新の GitHub Release は [v17.0.0](https://github.com/microsoft/aspire/releases/tag/v17.0.0)（11 月 18 日公開）で、今回の merge が既にその release に入ったとはしません。

## 主要な PR (詳細)

> **重要度の高いマージ済み PR は件数制限の対象外**として確認しています。以下は取得した変更ファイル・コミットを含む詳細で、分類漏れの重要変更と主要な新着 merge も後半に補完しています。

### [#22666](https://github.com/microsoft/aspire/pull/22666) — Make layered .NET container archives match SDK archive output

- 作者: eerhardt / 状態: MERGED
- ラベル: `breaking-change` `needs-area-label`
- 変更行数: +423 / -79
- マージ日時 (UTC): `2026-11-25 21:36:53`

**変更概要**

layered .NET container の archive 名・圧縮を SDK の出力と揃えます。
Docker Engine 25+ の OCI layout と、container files を追加した場合の publish を修正します。
main の directory 出力は `<image>.tar` に平坦化し、明示 `.gz` / `.tgz` の場合も外側は非圧縮 tar と警告になります。前回掲載済みの merge です。

<details><summary>変更ファイル (9 件)</summary>

| ファイル | +追加 | -削除 |
| -------- | ----- | ----- |
| `src/Aspire.Hosting.Dotnet/README.md` | 15 | 10 |
| `src/Aspire.Hosting/ApplicationModel/ContainerImageReference.cs` | 5 | 4 |
| `src/Aspire.Hosting/ApplicationModel/DotnetProgramPublishing.cs` | 37 | 21 |
| `src/Aspire.Hosting/Publishing/DockerContainerRuntime.cs` | 52 | 5 |
| `src/Aspire.Hosting/Publishing/ResourceContainerImageManager.cs` | 18 | 1 |
| `tests/Aspire.Hosting.Tests/DotnetProgramPublishingTests.cs` | 8 | 6 |
| `tests/Aspire.Hosting.Tests/Publishing/DockerContainerRuntimeTests.cs` | 90 | 7 |
| `tests/Aspire.Hosting.Tests/Publishing/DotnetProgramArchiveTests.cs` | 195 | 23 |
| `tests/Aspire.Hosting.Tests/Publishing/ResourceContainerImageManagerTests.cs` | 3 | 2 |

</details>

<details><summary>コミット (3 件)</summary>

- `cff71d6` Make layered .NET container archives match SDK archive output
- `04849c7` Merge remote-tracking branch 'origin/main' into eerhardt-fix-containe…
- `96ce2c5` Name .NET directory archives <image>.tar and warn on compressed exten…

</details>

**コミットレベルの詳細 (API 変化・破壊的変更)**

**⚠ 破壊的変更**: archive の directory 出力名・圧縮前提が変わります。`DotnetProgramPublishing`、`DockerContainerRuntime`、`ContainerImageReference` を含む 9 ファイルで、SDK と runtime export の両経路に明示出力先を渡し、OCI layout 検査を追加します。

**既存利用者への影響**

CI のファイル名・展開方式を確認してください。release/17.0 は #22672 により従来の directory 名を維持するため、main の移行と混同しません。

### [#22253](https://github.com/microsoft/aspire/pull/22253) — Group AddAzureFunctionTool parameters into an options type

- 作者: tommasodotNET / 状態: MERGED
- ラベル: `area-integrations` `breaking-change`
- 変更行数: +185 / -75
- マージ日時 (UTC): `2026-11-25 02:05:28`

**変更概要**

Foundry の Azure Function tool の位置引数を options 型にまとめる preview API の整理です。
schema と optional properties を 1 つの設定型へ集約し、C# と polyglot fixture を同じ契約へ移します。
旧 overload を維持する追加ではなく置換で、前回掲載済みの merged です。

<details><summary>変更ファイル (8 件)</summary>

| ファイル | +追加 | -削除 |
| -------- | ----- | ----- |
| `src/Aspire.Hosting.Foundry/PromptAgent/PromptAgentBuilderExtensions.cs` | 11 | 50 |
| `src/Aspire.Hosting.Foundry/README.md` | 32 | 1 |
| `src/Aspire.Hosting.Foundry/ToolResources/AzureFunctionToolOptions.cs` | 46 | 0 |
| `tests/Aspire.Hosting.Foundry.Tests/PromptAgentTests.cs` | 60 | 14 |
| `tests/PolyglotAppHosts/Aspire.Hosting.Foundry/Go/apphost.go` | 9 | 1 |
| `tests/PolyglotAppHosts/Aspire.Hosting.Foundry/Java/AppHost.java` | 9 | 1 |
| `tests/PolyglotAppHosts/Aspire.Hosting.Foundry/Python/apphost.py` | 9 | 7 |
| `tests/PolyglotAppHosts/Aspire.Hosting.Foundry/TypeScript/apphost.mts` | 9 | 1 |

</details>

<details><summary>コミット (2 件)</summary>

- `a206cfe` Group Azure Function tool parameters into options
- `bc3a3ac` Migrate Foundry polyglot fixtures to Azure Function tool options

</details>

**コミットレベルの詳細 (API 変化・破壊的変更)**

**⚠ 破壊的変更**: `AddAzureFunctionTool` の設定を `AzureFunctionToolOptions` にまとめ、BinaryData の schema 引数を JSON 文字列 `ParametersJson` に移します。builder・新 options・README・C# / Go / Java / Python / TypeScript tests の 8 ファイルを 2 commit で更新します。

**既存利用者への影響**

この preview API を使う呼び出しは options 型と schema 文字列へ更新してください。修正を含む公開 package の採用版は別途確認が必要です。

### [#22772](https://github.com/microsoft/aspire/pull/22772) — Link activity chart error segments to error logs

- 作者: 4dwaffle / 状態: MERGED
- ラベル: `area-dashboard`
- 変更行数: +139 / -40
- マージ日時 (UTC): `2026-11-29 15:22:19`

**変更概要**

home の Live activity chart の赤い error segment を独立リンクにします。
同じ 30 秒区間の **失敗 trace** を開き、通常部分は従来どおり全 trace を開きます。
タイトルと初期 commit は error logs と書いていますが、最後の commit と実装は failed traces です。現在の resource selection は維持します。

<details><summary>変更ファイル (19 件)</summary>

| ファイル | +追加 | -削除 |
| -------- | ----- | ----- |
| `src/Aspire.Dashboard/Components/Controls/ApplicationSummary.razor` | 16 | 6 |
| `src/Aspire.Dashboard/Components/Controls/ApplicationSummary.razor.cs` | 5 | 1 |
| `src/Aspire.Dashboard/Components/Controls/ApplicationSummary.razor.css` | 7 | 2 |
| `src/Aspire.Dashboard/Resources/Resources.Designer.cs` | 9 | 0 |
| `src/Aspire.Dashboard/Resources/Resources.resx` | 3 | 0 |
| `src/Aspire.Dashboard/Resources/xlf/Resources.cs.xlf` | 5 | 0 |
| `src/Aspire.Dashboard/Resources/xlf/Resources.de.xlf` | 5 | 0 |
| `src/Aspire.Dashboard/Resources/xlf/Resources.es.xlf` | 5 | 0 |
| `src/Aspire.Dashboard/Resources/xlf/Resources.fr.xlf` | 5 | 0 |
| `src/Aspire.Dashboard/Resources/xlf/Resources.it.xlf` | 5 | 0 |
| `src/Aspire.Dashboard/Resources/xlf/Resources.ja.xlf` | 5 | 0 |
| `src/Aspire.Dashboard/Resources/xlf/Resources.ko.xlf` | 5 | 0 |
| `src/Aspire.Dashboard/Resources/xlf/Resources.pl.xlf` | 5 | 0 |
| `src/Aspire.Dashboard/Resources/xlf/Resources.pt-BR.xlf` | 5 | 0 |
| `src/Aspire.Dashboard/Resources/xlf/Resources.ru.xlf` | 5 | 0 |
| _... 他 4 件_ | | |

</details>

<details><summary>コミット (2 件)</summary>

- `9ce22c1` Link activity chart error segments to error logs
- `94a02b7` Link activity chart error segments to failed traces

</details>

**コミットレベルの詳細 (API 変化・破壊的変更)**

`ApplicationSummary` の Razor / code-behind / CSS と localization・tests の 19 ファイルです。SVG の sibling links に分け、error 側は timestamp 条件に `trace.status = Error` を追加し、専用 tooltip / aria-label を付けます。public API の変更はありません。

**既存利用者への影響**

アプリの移行は不要です。観測画面の navigation 改善で、error log 全体へのリンクや自動原因解析ではありません。公開 Dashboard 版への収録は別途確認します。

### [#22771](https://github.com/microsoft/aspire/pull/22771) — Prevent premature assertions in the RabbitMQ logging test

- 作者: radical / 状態: MERGED
- ラベル: `needs-area-label` `fixes-ci`
- 変更行数: +10 / -15
- マージ日時 (UTC): `2026-11-29 09:43:19`

**変更概要**

RabbitMQ の logging test が reconnect failure の log より先に assertion へ進む flake を修正します。
disconnect error と recovery-start の 2 件だけで count gate が開いていたため、recovery-error callback を待ちます。
forwarded log の内容・level の検証は維持し、製品の log forwarding を変更する PR ではありません。

<details><summary>変更ファイル (1 件)</summary>

| ファイル | +追加 | -削除 |
| -------- | ----- | ----- |
| `tests/Aspire.RabbitMQ.Client.Tests/AspireRabbitMQLoggingTests.cs` | 10 | 15 |

</details>

<details><summary>コミット (1 件)</summary>

- `a4cbb36` Wait for RabbitMQ recovery failure before checking logs

</details>

**コミットレベルの詳細 (API 変化・破壊的変更)**

`AspireRabbitMQLoggingTests.cs` 1 ファイルだけを更新し、count による待機から recovery event による同期へ変えます。public API・CI routing・runtime は変更しません。

**既存利用者への影響**

製品利用者の移行は不要です。作者の native RabbitMQ 4.4.0 の検証は CI の mirror-image leg と同じ環境とは限らず、本レポートで独立実行はしていません。

### [#22766](https://github.com/microsoft/aspire/pull/22766) — Fix "Text file busy" when tests launch fake peers

- 作者: radical / 状態: MERGED
- ラベル: `area-cli` `fixes-ci`
- 変更行数: +11 / -31
- マージ日時 (UTC): `2026-11-29 07:52:28`

**変更概要**

Unix の fake-peer test fixture で executable を書いた descriptor が別の fork に継承され、起動時の ETXTBSY になる競合を避けます。
既存の test-only writer を使い、短命な child process が script と executable mode を作ります。
test host が executable を書き込み open しないため、rename だけでは防げない descriptor 継承を避けます。

<details><summary>変更ファイル (2 件)</summary>

| ファイル | +追加 | -削除 |
| -------- | ----- | ----- |
| `tests/Aspire.Cli.Tests/Acquisition/PeerInstallProbeTests.cs` | 10 | 31 |
| `tests/Aspire.Cli.Tests/Aspire.Cli.Tests.csproj` | 1 | 0 |

</details>

<details><summary>コミット (1 件)</summary>

- `70a313d` Fix "Text file busy" when tests launch fake peers

</details>

**コミットレベルの詳細 (API 変化・破壊的変更)**

CLI の `PeerInstallProbeTests.cs` と test project の 2 ファイルを更新します。fake-peer builder 2 箇所を共有 writer に移し、script・assertion・製品 probe は維持します。public API の変更はありません。

**既存利用者への影響**

製品利用者の対応は不要です。作者の Ubuntu PR job / Linux ARM64 contention の検証に基づく test reliability 修正で、一般の Unix executable 全体の不具合を解消するものではありません。

### [#22748](https://github.com/microsoft/aspire/pull/22748) — Fix scheduled playground manifest generation

- 作者: radical / 状態: MERGED
- ラベル: `area-cli` `fixes-ci` `cif-pr`
- 変更行数: +21 / -1
- マージ日時 (UTC): `2026-11-29 07:41:58`

**変更概要**

scheduled Refresh Manifests が source-built AppHost と同じ未公開 CLI を DNX から取得しようとして失敗する問題を修正します。
`dotnet run --no-build` による run hook を避け、build output から既存 generate-manifest profile を直接実行します。
manifest publish は orchestrator 起動を必要とせず、最初の build / publish failure で止め、部分的な更新 PR を作らないようにします。

<details><summary>変更ファイル (2 件)</summary>

| ファイル | +追加 | -削除 |
| -------- | ----- | ----- |
| `eng/refreshManifests.ps1` | 11 | 1 |
| `playground/README.md` | 10 | 0 |

</details>

<details><summary>コミット (1 件)</summary>

- `c3d2a6b` Fix scheduled playground manifest generation

</details>

**コミットレベルの詳細 (API 変化・破壊的変更)**

`eng/refreshManifests.ps1` と playground README の 2 ファイルです。既存 launch profile の引数を source output に渡し、command の失敗を明示確認します。製品 API の変更はありません。

**既存利用者への影響**

通常の AppHost 利用者は変更不要です。repository の scheduled job 向けで、作者は 2 AppHost の manifest と fail-fast fixture を確認していますが、full Windows job の独立実行ではありません。

### [microsoft/aspire#22688](https://github.com/microsoft/aspire/pull/22688) — CLI の private temporary storage（重要変更の補完）

- 状態: MERGED / マージ日時 (UTC): `2026-11-27 05:43:59`

**変更概要**

CLI の一時ファイルを共有 system temp ではなく、解決済み Aspire home の `tmp/<random>/` に置きます。
Unix は directory 0700 / file 0600、Windows は owner-only・非継承 ACL で作成し、session に private lease を持たせます。
リンクや広い権限の tmp を自動修復せずエラーにする変更です。Aspire home 自体の既存権限は変更せず、CLI のみを対象とします。

<details><summary>主要な変更ファイル・コミット</summary>

- `src/Shared/PrivateTemporaryStorage.cs` と `FileLock` の private acquisition
- CLI bootstrap / project / temp call sites、DCP doctor probe、macOS certificate manager と tests
- `895a392` private session と shared file lease の導入
- 最終 assessed revision `5c66af8` は home の過剰な権限検証を外し、tmp 配下の検証を維持

</details>

**コミットレベルの詳細 (API 変化・破壊的変更)**

内部 `ITemporaryStorage` の CLI 実装を差し替え、`FileLock.AcquirePrivate` を追加します。no usable home の場合に system temp へ fallback せず明示失敗します。`ASPIRE_PRESERVE_TEMP_FILES` は `.preserve` marker を作り、macOS trust の temp path は `ProcessStartInfo.ArgumentList` に渡します。
public API は変わりませんが、一時保存先・permission failure という運用互換性が変わります。

**既存利用者への影響**

CLI の home / tmp のリンク・権限を確認してください。session 内容の後続 cleanup は別 PR で、今回自動削除機能が完成したわけではありません。Dashboard / Hosting の temp 保護も今回の対象外です。

### [microsoft/aspire#22471](https://github.com/microsoft/aspire/pull/22471) — 保存 customization の保護と既定 order（重要変更の補完）

- 状態: MERGED / マージ日時 (UTC): `2026-11-24 23:48:08`（既出）

**変更概要**

後から現れた resource / group を既定の type・name・display order に挿入し、全 list ではなく明示的な drag-and-drop の移動だけを保存します。
resource / group の移動、ユーザー追加 tag、metric pin を application ごとの protected local storage に移します。
AppHost の宣言 tag は変更せず、resource は parent の下に置く動作を維持します。

<details><summary>主要な変更ファイル</summary>

- `docs/specs/dashboard-persistence.md`
- Dashboard の resource ordering / tag / metric pin store、MetricPinButton と tests
- PR の最終差分で旧 plaintext の非移行と protected storage の上限を明文化

</details>

**コミットレベルの詳細 (API 変化・破壊的変更)**

**保存データの互換性変更**: 旧 full-list order・plaintext tag / pin は移行しません。復号 key が使えない場合も既定へ戻ります。resource move / group move / tag assignment / metric pin はそれぞれ 50 件の保存上限があり、削除済み resource の tag / pin も上限に数えられます。
宣言 `WithDisplayOrder` と個人操作の再適用を分け、公開 AppHost API の削除ではありません。

**既存利用者への影響**

保存済み personal tag / pin / order は初期化され得ます。AppHost の宣言設定を失う変更ではありません。obsolete pin / tag を専用 UI で一括消去する後続機能まで完成したとはしません。

### [microsoft/aspire#22362](https://github.com/microsoft/aspire/pull/22362) — Pomelo から Microting（重要変更の補完）

- 状態: MERGED / マージ日時 (UTC): `2026-11-25 21:42:15`（既出）

**変更概要**

Pomelo が EF Core 9 に留まるため、EF Core 10 を対象とする Microting fork に移行します。
integration と tests は net10.0 に揃え、単なる依存 version 更新ではなく package を置換します。
open #22452 の net11.0 / MySqlConnector 3.0 対応は含みません。

<details><summary>主要な変更ファイル・コミット（26 ファイル）</summary>

- `Directory.Packages.props`、`Aspire.slnx`
- `src/Components/Aspire.Microting.EntityFrameworkCore.MySql/` の package・settings・README と tests
- `7c46eec` provider 置換、`ac7baaa` central package 更新

</details>

**コミットレベルの詳細 (API 変化・破壊的変更)**

**⚠ 破壊的変更**: `Aspire.Pomelo.EntityFrameworkCore.MySql` → `Aspire.Microting.EntityFrameworkCore.MySql`、`PomeloEntityFrameworkCoreMySqlSettings` → `MicrotingEntityFrameworkCoreMySqlSettings`、構成 `Aspire:Pomelo:EntityFrameworkCore:MySql` → `Aspire:Microting:EntityFrameworkCore:MySql`。provider namespace も Microting に移ります。

**既存利用者への影響**

package reference・settings 型・構成セクション・直接参照する namespace を移行します。公開 package の採用版を確認し、.NET 11 対応済みとは扱いません。

### [microsoft/aspire#22672](https://github.com/microsoft/aspire/pull/22672) — 17.0 archive の命名互換性（重要変更の補完）

- 状態: MERGED / マージ日時 (UTC): `2026-11-26 02:18:51`（既出）

**変更概要**

main #22666 の OCI / layered archive 修正を release/17.0 に backport します。
directory OutputPath の `<repository>.tar.gz` 名を維持し、main の `<image>.tar` への rename と flattening は取り込みません。
明示 `.gz` / `.tgz` ファイルは非圧縮 tar と警告へ揃えます。

<details><summary>主要な変更ファイル・コミット（9 ファイル）</summary>

- `DotnetProgramPublishing.cs`、`DockerContainerRuntime.cs`、`ResourceContainerImageManager.cs`
- `0789dd4` archive 修正、`54cac3e` main 命名、`c26099f` 17.0 の directory 名を復元

</details>

**コミットレベルの詳細 (API 変化・破壊的変更)**

最終 commit が SDK の既存 directory 名を保持します。public API は変えず、OCI layout 検査・明示出力先を取り込み、警告は明示圧縮拡張子に限定します。

**既存利用者への影響**

17.0 の既定 directory 名は維持されます。拡張子だけで gzip と判断せず、layered の有無と採用 branch・公開版を確認してください。

### [microsoft/aspire#22168](https://github.com/microsoft/aspire/pull/22168) — ShellExecution の stable API 化（重要変更の補完）

- 状態: MERGED / マージ日時 (UTC): `2026-11-25 04:38:21`（既出）

**変更概要**

`ContainerResource.ShellExecution` の experimental 診断を外して stable API とします。
nullable bool と entrypoint / argument wrapping の従来動作は変えません。
新しい shell 実行方式や service 全体の GA 発表ではありません。

<details><summary>主要な変更ファイル・コミット（7 ファイル）</summary>

- `ContainerResource.cs`、`docs/list-of-diagnostics.md`、Redis / DCP consumer と tests
- `27e2bc8` Graduate container shell execution to stable

</details>

**コミットレベルの詳細 (API 変化・破壊的変更)**

`ASPIRECONTAINERSHELLEXECUTION001` の Experimental attribute と suppression を削除します。explicit / image-default entrypoint と null / true / false の DCP projection を検証し、API の型・他の実験契約は維持します。

**既存利用者への影響**

専用 suppression は不要になります。設定の意味は変わらず、公開 package への収録は別途確認します。

### [microsoft/aspire#21887](https://github.com/microsoft/aspire/pull/21887) — validation checkout credential（重要変更の補完）

- 状態: MERGED / マージ日時 (UTC): `2026-11-25 02:09:39`（既出）

**変更概要**

Markdown / TypeScript validation の checkout 後に不要な credential の保持を止めます。
Zizmor の artipacked 警告への defense-in-depth 変更で、認証付き initial checkout は維持します。
runner token の完全隔離や漏洩の独立実証ではありません。

<details><summary>変更ファイル・コミット</summary>

- `.github/workflows/markdownlint.yml`、`typescript-api-compat.yml`、`typescript-sdk-tests.yml`
- `f5781a4` Stop persisting validation checkout credentials

</details>

**コミットレベルの詳細 (API 変化・破壊的変更)**

3 checkout に `persist-credentials: false` を追加します。public-origin base-branch fetch は維持し、製品 runtime / public API は変更しません。

**既存利用者への影響**

アプリの移行は不要です。workflow の流用では後続 private Git fetch の認証要否を確認します。

### [microsoft/aspire#21945](https://github.com/microsoft/aspire/pull/21945) — RemoteHost の crash-loop recovery

- 状態: MERGED / マージ日時 (UTC): `2026-11-28 07:24:23`

**変更概要**

ChildProcess の終了 status reader と owner disposal が同じ completion file に同時アクセスする競合を修正します。
Windows の削除時 sharing violation により最初の crash 後に recovery が停止し、Linux では status を失う可能性がありました。
status 読み取りと削除を lifecycle lock で揃え、完全な終了値を保持します。

**コミットレベルの詳細 (API 変化・破壊的変更)**

`src/Shared/ChildProcess.cs` に nullable `_reportedExitCode` と `DeleteCompletionDirectory` を追加します。削除前に `int.TryParse` で完全な status だけを保存し、後から reader が再開しても返せます。`ChildProcessTests` に disposal / root-exit の並行回帰 test を追加し、public API は変えません。

**既存利用者への影響**

ソース merge 済みですが公開 CLI / package の収録は別です。一般の crash 原因を直す変更ではなく、既存 supervision の再起動を阻害する cleanup 競合への修正です。

### [microsoft/aspire#22568](https://github.com/microsoft/aspire/pull/22568) — Dashboard 初期化の往復削減

- 状態: MERGED / マージ日時 (UTC): `2026-11-27 22:18:14`

**変更概要**

独立した browser storage / JS interop read を逐次待機せず重ね、未保護の複数設定は snapshot で取得します。
Blazor Server の初期化で read のたびに往復する待ちを減らし、不要な ResourcePaneMode write も避けます。
PR の MainLayout / preferences は 6〜9 RTT の wave を 1 にまとめる設計値で、すべての画面の速度が同倍率になる保証ではありません。

**コミットレベルの詳細 (API 変化・破壊的変更)**

MainLayout / ResourcesLayout、ConsoleLogs / Resources、SummaryDetailsView、DashboardViewPreferences と tests の 12 ファイルです。`ReadUnprotectedSnapshotAsync` を使い、navigation / store write 時の prefetched selection invalidation と preference restore を commit で補います。protected personal setting を未保護へ戻す変更ではありません。

**既存利用者への影響**

通常のアプリ変更は不要です。legacy Dashboard 全体へ同じ最適化を適用する変更ではなく、公開版の収録を別途確認します。

### [microsoft/aspire#22656](https://github.com/microsoft/aspire/pull/22656) — hidden resource と telemetry の範囲

- 状態: MERGED / マージ日時 (UTC): `2026-11-27 22:11:51`

**変更概要**

resource list で隠した resource が All resources の metrics / logs / traces に残る不一致を修正します。
Show hidden resources を共有 aggregate telemetry scope に反映し、切り替え時に画面を更新します。
明示 hidden-resource link と visible resource を含む mixed trace の完全 waterfall は維持します。

**コミットレベルの詳細 (API 変化・破壊的変更)**

ApplicationSummary、ResourcesLayout、ConsoleLogs、Metrics と README / component tests の 13 ファイルです。明示 console-log link の維持と Metrics selection link の hidden-resource 条件を後続 commit で補います。public API は変わりません。

**既存利用者への影響**

All resources に表示される範囲が visibility 設定と揃います。telemetry の削除・送信停止や権限境界の導入ではありません。

### [microsoft/aspire#22764](https://github.com/microsoft/aspire/pull/22764) — Kusto emulator の database readiness

- 状態: MERGED / マージ日時 (UTC): `2026-11-29 07:33:06`

**変更概要**

cluster の `.show version` が成功しても既定 database がまだ query できず、healthy 直後に EntityNotFoundException となる race を修正します。
emulator の health check は database query が通ることを確認してから healthy とします。
本番 Kusto cluster の check は維持し、emulator の待機条件を厳密にする変更です。

**コミットレベルの詳細 (API 変化・破壊的変更)**

`AzureKustoBuilderExtensions` の `checkCluster: !resource.IsEmulator` と内部 health-check factory に変更し、query provider を dispose します。内部 helper の signature を factory ベースへ置換し、health-check regression を追加します。公開 `RunAsEmulator` の呼び出し方は変えません。

**既存利用者への影響**

待機中に利用者が別途 database query を急いで開始する race を減らします。作者の emulator probes / CI evidence に基づく変更で、本レポートの独立再現ではありません。

## その他のマージ済み PR

| 番号 | タイトル | 作者 | リンク |
| ---- | -------- | ---- | ------ |
| #22764 | Wait for the Kusto emulator default database before marking it healthy | radical | <https://github.com/microsoft/aspire/pull/22764> |
| #22755 | Fix the ChildProcess completion-status race test | radical | <https://github.com/microsoft/aspire/pull/22755> |
| #22749 | Stabilize the DCP session disposal test on Windows | radical | <https://github.com/microsoft/aspire/pull/22749> |
| #22750 | Stabilize the dashboard layout toggle test | radical | <https://github.com/microsoft/aspire/pull/22750> |
| #21945 | Fix ChildProcess completion-file race that stopped RemoteHost crash-loop recovery | davidfowl | <https://github.com/microsoft/aspire/pull/21945> |
| #22568 | Parallelize independent browser storage reads during Dashboard initialization | 4dwaffle | <https://github.com/microsoft/aspire/pull/22568> |
| #22656 | Respect hidden resources in dashboard telemetry views | JamesNK | <https://github.com/microsoft/aspire/pull/22656> |
| #22732 | Adjusted the docker network node to add ExternalName member | danie-guenter-memx | <https://github.com/microsoft/aspire/pull/22732> |
| #22723 | Polish dashboard filters and terminal controls | JamesNK | <https://github.com/microsoft/aspire/pull/22723> |
| #22688 | Use a private temporary storage area for the Aspire CLI | mitchdenny | <https://github.com/microsoft/aspire/pull/22688> |
| #22717 | Localized file check-in by OneLocBuild Task: Build definition ID 1602: Build ID 3147124 | dotnet-oneloc-localization[bot] | <https://github.com/microsoft/aspire/pull/22717> |
| #22686 | Disable product telemetry in E2E tests | mitchdenny | <https://github.com/microsoft/aspire/pull/22686> |
| #21811 | [automated] test: Replace the stapler retry JavaScript harness with C# | radical | <https://github.com/microsoft/aspire/pull/21811> |
| #22555 | Update Hex1b to 0.176.0 | mitchdenny | <https://github.com/microsoft/aspire/pull/22555> |
| #22730 | [automated] Stabilize the dashboard activity localization test | radical | <https://github.com/microsoft/aspire/pull/22730> |
| #22725 | Remove dashboard welcome notification | JamesNK | <https://github.com/microsoft/aspire/pull/22725> |
| #22720 | Use standard timestamp formatting in dashboard tooltips | JamesNK | <https://github.com/microsoft/aspire/pull/22720> |
| #22718 | Unify dashboard splitter styling | JamesNK | <https://github.com/microsoft/aspire/pull/22718> |
| #22722 | Fix CI enumeration for the MSTest playground | radical | <https://github.com/microsoft/aspire/pull/22722> |
| #22728 | [automated] Stabilize the dashboard canvas visibility cadence test | radical | <https://github.com/microsoft/aspire/pull/22728> |
| #22653 | Polish the dashboard resource picker and overview | JamesNK | <https://github.com/microsoft/aspire/pull/22653> |
| #22362 | Replace Pomelo MySQL EF Core provider with Microting fork | bart-vmware | <https://github.com/microsoft/aspire/pull/22362> |
| #22709 | fix(cli): avoid unnecessary DCP controllers in Doctor probe | radical | <https://github.com/microsoft/aspire/pull/22709> |
| #22711 | Localized file check-in by OneLocBuild Task: Build definition ID 1602: Build ID 3146450 | dotnet-oneloc-localization[bot] | <https://github.com/microsoft/aspire/pull/22711> |
| #22655 | Preserve the dashboard resource sidebar preference | JamesNK | <https://github.com/microsoft/aspire/pull/22655> |
| #21559 | Add experimental MSTest executable test resources and TRX collection | mitchdenny | <https://github.com/microsoft/aspire/pull/21559> |
| #22675 | Open resource terminals on a dedicated dashboard page | JamesNK | <https://github.com/microsoft/aspire/pull/22675> |
| #22705 | Include exception details in dashboard product telemetry | JamesNK | <https://github.com/microsoft/aspire/pull/22705> |
| #22646 | Preserve resource and metric selections in the Metrics dashboard | JamesNK | <https://github.com/microsoft/aspire/pull/22646> |
| #21527 | Add resource-bound aspire test with experimental live collectors | mitchdenny | <https://github.com/microsoft/aspire/pull/21527> |
| #22296 | Register GitHub Apps from a manifest with AddGitHubApp | mitchdenny | <https://github.com/microsoft/aspire/pull/22296> |
| #22672 | [release/17.0] Make layered .NET container archives match SDK archive output | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/22672> |
| #22647 | Add a CLI feature flag to disable config sources | JamesNK | <https://github.com/microsoft/aspire/pull/22647> |
| #22649 | Fix flaky dashboard terminal window test | JamesNK | <https://github.com/microsoft/aspire/pull/22649> |
| #22501 | Update System.CommandLine to 3.0.0 | eerhardt | <https://github.com/microsoft/aspire/pull/22501> |
| #22583 | Add aspire stop --wait to wait for resource teardown | sebastienros | <https://github.com/microsoft/aspire/pull/22583> |
| #22662 | CLI: keep surrogate pairs and markup escapes intact when truncating trace detail text | sebastienros | <https://github.com/microsoft/aspire/pull/22662> |
| #22673 | Localized file check-in by OneLocBuild Task: Build definition ID 1602: Build ID 3146232 | dotnet-oneloc-localization[bot] | <https://github.com/microsoft/aspire/pull/22673> |
| #22492 | Use .slnx solution files in project templates | eerhardt | <https://github.com/microsoft/aspire/pull/22492> |
| #21837 | Prevent aspire doctor from orphaning DCP processes | karolz-ms | <https://github.com/microsoft/aspire/pull/21837> |
| #22596 | [release/17.0] Sync OneLoc translations | JamesNK | <https://github.com/microsoft/aspire/pull/22596> |
| #22636 | [release/17.0] Expose AppHost SDK version during project evaluation | DamianEdwards | <https://github.com/microsoft/aspire/pull/22636> |
| #22581 | CLI: drop table borders and row dashboard links when stdout is not a terminal | sebastienros | <https://github.com/microsoft/aspire/pull/22581> |
| #22557 | [automated] Await the dashboard message bar close callback independently | radical | <https://github.com/microsoft/aspire/pull/22557> |
| #22168 | Graduate container shell execution to stable | maddymontaquila | <https://github.com/microsoft/aspire/pull/22168> |
| #21849 | Bound primary apt mirror builds before CLI E2E fallback | IEvangelist | <https://github.com/microsoft/aspire/pull/21849> |
| #21899 | Prioritize urgent PRs in the Team App review queue | joperezr | <https://github.com/microsoft/aspire/pull/21899> |
| #21457 | Merge App Service sticky slot settings into user-defined SlotConfigNames | davidfowl | <https://github.com/microsoft/aspire/pull/21457> |
| #22343 | Migrate playgrounds to AddDotnetProject | maddymontaquila | <https://github.com/microsoft/aspire/pull/22343> |
| #21917 | Wait for cancelled aspire doctor checks to clean up DCP before exiting | davidfowl | <https://github.com/microsoft/aspire/pull/21917> |
| #21887 | [automated] fix(ci): Stop persisting lint and TypeScript checkout credentials | radical | <https://github.com/microsoft/aspire/pull/21887> |
| #21919 | Stop the aspire doctor DCP probe gracefully instead of killing it | davidfowl | <https://github.com/microsoft/aspire/pull/21919> |
| #21911 | Ignore inspection requests aborted by the resource attach proof's own continue | davidfowl | <https://github.com/microsoft/aspire/pull/21911> |
| #22432 | Split automated dependency updates into OpenTelemetry, Azure, and other PRs | eerhardt | <https://github.com/microsoft/aspire/pull/22432> |
| #22470 | Update milestone changelog for 17.1 | JamesNK | <https://github.com/microsoft/aspire/pull/22470> |
| #22553 | Centralize temporary storage allocation behind an internal helper | mitchdenny | <https://github.com/microsoft/aspire/pull/22553> |
| #22551 | Link Overview activity to traces and speed up telemetry time filters | JamesNK | <https://github.com/microsoft/aspire/pull/22551> |
| #22554 | Document how to run playground apps from source | JamesNK | <https://github.com/microsoft/aspire/pull/22554> |
| #22547 | Dashboard: render header resource tabs as links and move narrow tabs into the nav menu | JamesNK | <https://github.com/microsoft/aspire/pull/22547> |
| #22471 | Keep dashboard resource ordering stable and protect saved customizations | JamesNK | <https://github.com/microsoft/aspire/pull/22471> |
| #22450 | Regenerate resource designer files | JamesNK | <https://github.com/microsoft/aspire/pull/22450> |
| #22348 | [ci] Archive CLI starter validation diagnostics before artifact upload | radical | <https://github.com/microsoft/aspire/pull/22348> |
| #21487 | Keep Azure DevOps logging commands unwrapped in CLI pipeline output | davidfowl | <https://github.com/microsoft/aspire/pull/21487> |
| #22587 | [release/17.0] fix(release): Allow WinGet submission from any release-pipeline branch, matching NuGet/npm/Homebrew | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/22587> |
| #22576 | [release/17.0] Avoid unsupported WebAssembly task hosting in Windows coordinated builds | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/22576> |
| #22584 | [release/17.0] Fix Homebrew cask style validation in CI | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/22584> |
| #22595 | fix(vscode): Preserve trailing CLI JSON and error output | radical | <https://github.com/microsoft/aspire/pull/22595> |
| #22516 | Dashboard: Share row actions and show up to two highlighted parameter commands | JamesNK | <https://github.com/microsoft/aspire/pull/22516> |
| #22592 | Localized file check-in by OneLocBuild Task: Build definition ID 1602: Build ID 3144414 | dotnet-oneloc-localization[bot] | <https://github.com/microsoft/aspire/pull/22592> |
| #22532 | Polish the dashboard resource selector | JamesNK | <https://github.com/microsoft/aspire/pull/22532> |
| #22513 | Default the dashboard resource list to Comfortable | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/22513> |
| #22512 | Avoid highlighting dashboard menu items on pointer open | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/22512> |
| #22561 | Improve telemetry navigation on the dashboard resource overview | JamesNK | <https://github.com/microsoft/aspire/pull/22561> |

## その他の変更

| 種別 | 番号 | タイトル | 状態 | 作者 | リンク |
| ---- | ---- | -------- | ---- | ---- | ------ |
| PR | #22779 | Snapshot ContainerImageConfig entrypoint and command lists | open | spboyer | <https://github.com/microsoft/aspire/pull/22779> |
| PR | #22745 | Localized file check-in by OneLocBuild Task: Build definition ID 1602: Build ID 3148731 | open | dotnet-oneloc-localization[bot] | <https://github.com/microsoft/aspire/pull/22745> |
| PR | #22778 | Add aspire doctor tidy to delete abandoned temporary sessions | open | mitchdenny | <https://github.com/microsoft/aspire/pull/22778> |
| PR | #22664 | [Automated] Update API Surface Area | open | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/22664> |
| PR | #22670 | [Automated] Update ATS API Surface Area | open | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/22670> |
| PR | #22776 | Remove the bottom gap from modern telemetry grids | open | JamesNK | <https://github.com/microsoft/aspire/pull/22776> |
| PR | #22659 | Consolidate startup JS interop calls in Dashboard | open | 4dwaffle | <https://github.com/microsoft/aspire/pull/22659> |
| PR | #22774 | Fix CLI PDB output collisions in Windows CI | open | radical | <https://github.com/microsoft/aspire/pull/22774> |
| PR | #22765 | Add opt-in fast-path to skip no-op EF Core startup migrations | open | 4dwaffle | <https://github.com/microsoft/aspire/pull/22765> |
| PR | #22651 | [Automated] Update Azure VM Sizes | open | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/22651> |
| PR | #22761 | Fix dashboard crash when sorting resources by Type | open | devbasilmartin | <https://github.com/microsoft/aspire/pull/22761> |
| PR | #22758 | Read only the undelivered tail in terminal log flushes | open | thomhurst | <https://github.com/microsoft/aspire/pull/22758> |
| PR | #22746 | Remember collapsed resource groups in dashboard resource picker | open | JamesNK | <https://github.com/microsoft/aspire/pull/22746> |
| PR | #22727 | Add a standalone dashboard overview for telemetry sources | open | JamesNK | <https://github.com/microsoft/aspire/pull/22727> |
| PR | #22741 | Bump dotnet-coverage and 6 others | open | dependabot[bot] | <https://github.com/microsoft/aspire/pull/22741> |
| PR | #22603 | Load stored resource views when the metrics write path loads a resource from the database | open | STARSCrazy | <https://github.com/microsoft/aspire/pull/22603> |
| PR | #22719 | Use GitHub host configuration for Microsoft init source | open | mitchdenny | <https://github.com/microsoft/aspire/pull/22719> |
| PR | #22652 | Create aspire admire command in CLI | open | thimok | <https://github.com/microsoft/aspire/pull/22652> |
| PR | #22731 | Mark GetNonExecutableReferences as MSBuildMultiThreadableTask | open | JanProvaznik | <https://github.com/microsoft/aspire/pull/22731> |
| PR | #22726 | Fix scheduled PR labeler poll fallback | open | matouskozak | <https://github.com/microsoft/aspire/pull/22726> |
| PR | #22606 | Support multiple resources and --all in aspire wait | open | sebastienros | <https://github.com/microsoft/aspire/pull/22606> |
| PR | #22716 | Extract shared experimental test output capture | open | mitchdenny | <https://github.com/microsoft/aspire/pull/22716> |
| PR | #22714 | Speed up CLI and dashboard tests | open | JamesNK | <https://github.com/microsoft/aspire/pull/22714> |
| PR | #22712 | [release/17.0] Include exception details in dashboard product telemetry | open | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/22712> |
| PR | #22710 | Bind Dashboard integration test listeners to loopback | open | JamesNK | <https://github.com/microsoft/aspire/pull/22710> |
| PR | #22684 | Harden aspire stop --wait: shared cleanup, client-side timeout, deterministic exit code | open | sebastienros | <https://github.com/microsoft/aspire/pull/22684> |
| PR | #22685 | Honor file OutputPath and LocalImageName/LocalImageTag for Dockerfile image archives | open | eerhardt | <https://github.com/microsoft/aspire/pull/22685> |
| PR | #22687 | Improve playground AppHost run guidance | open | JamesNK | <https://github.com/microsoft/aspire/pull/22687> |
| PR | #22633 | Add a connect command per resource to aspire describe and MCP list_resources | open | sebastienros | <https://github.com/microsoft/aspire/pull/22633> |
| PR | #22638 | Isolate MSBuild workers between DCP runs | open | karolz-ms | <https://github.com/microsoft/aspire/pull/22638> |
| PR | #22668 | Fix PR starter validation to check out the run merge commit | open | Copilot | <https://github.com/microsoft/aspire/pull/22668> |
| PR | #22643 | Consolidate Dependabot and aspire-repo-bot updates | open | adamint | <https://github.com/microsoft/aspire/pull/22643> |
| PR | #22635 | Fix azd AppHost detection before restore | open | karolz-ms | <https://github.com/microsoft/aspire/pull/22635> |
| PR | #22631 | Fix Helm lookups for Kubernetes ConfigMap keys outside Go identifier syntax | open | ZainnQureshii | <https://github.com/microsoft/aspire/pull/22631> |
| PR | #22632 | Add translator context for resource lifecycle command labels | open | adamint | <https://github.com/microsoft/aspire/pull/22632> |
| PR | #22628 | [automated] feat(ci): Allow CI failure analysis to adopt existing issues | open | radical | <https://github.com/microsoft/aspire/pull/22628> |
| PR | #22607 | Support app-wide .NET project build environment | open | karolz-ms | <https://github.com/microsoft/aspire/pull/22607> |
| PR | #22604 | Fix hosted Blazor startup before the first project restore | open | javiercn | <https://github.com/microsoft/aspire/pull/22604> |
| PR | #21475 | Keep metrics filter popover within the viewport | closed | davidfowl | <https://github.com/microsoft/aspire/pull/21475> |
| PR | #22740 | Bump dotnet-coverage and 3 others | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/22740> |
| PR | #22474 | Bump the create-video group with 8 updates | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/22474> |
| PR | #21341 | Bump the create-video group with 8 updates | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/21341> |
| PR | #22734 | Bump dotnet-coverage and 6 others | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/22734> |
| PR | #22733 | Bump dotnet-coverage and 3 others | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/22733> |
| PR | #22556 | Avoid managed PDB conversion for Windows CLI bundles | closed | radical | <https://github.com/microsoft/aspire/pull/22556> |
| PR | #21506 | Restore Visual Studio Aspire version discovery in empty template | closed | joperezr | <https://github.com/microsoft/aspire/pull/21506> |
| PR | #21562 | Bound GitRepository's post-exit output drain so git commands can't hang | closed | davidfowl | <https://github.com/microsoft/aspire/pull/21562> |
| PR | #15257 | Apply verify conventions | closed | SimonCropp | <https://github.com/microsoft/aspire/pull/15257> |
| PR | #15246 | add more copilot instructions for verify | closed | SimonCropp | <https://github.com/microsoft/aspire/pull/15246> |
| PR | #15247 | use VerifyXml | closed | SimonCropp | <https://github.com/microsoft/aspire/pull/15247> |
| PR | #18793 | Add wrap-lines toggle to result viewer dialogs | closed | afscrome | <https://github.com/microsoft/aspire/pull/18793> |
| PR | #19075 | Bump org.postgresql:postgresql from 42.7.11 to 42.7.12 in /playground/PostgresEndToEnd/PostgresEndToEnd.JavaService in the maven group across 1 directory | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/19075> |
| PR | #21262 | Update PackageValidationBaselineVersion to 13.6.3 | closed | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/21262> |
| PR | #22077 | Update PackageValidationBaselineVersion to 13.6.5 | closed | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/22077> |
| PR | #19936 | [Automated] Update ATS API Surface Area | closed | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/19936> |
| PR | #19938 | [Automated] Update API Surface Area | closed | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/19938> |
| PR | #21266 | Bump the npm_and_yarn group across 15 directories with 4 updates | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/21266> |
| PR | #21956 | [Automated] Update Microsoft Foundry Models | closed | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/21956> |
| PR | #22360 | [Automated] Update Azure VM Sizes | closed | aspire-repo-bot[bot] | <https://github.com/microsoft/aspire/pull/22360> |
| PR | #21353 | Bump the uv group across 2 directories with 2 updates | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/21353> |
| PR | #21455 | Fix Next.js publish fixture security dependencies | closed | IEvangelist | <https://github.com/microsoft/aspire/pull/21455> |
| PR | #21552 | Bump the npm_and_yarn group across 1 directory with 1 update | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/21552> |
| PR | #21551 | Bump follow-redirects from 1.16.1 to 1.16.2 in /.agents/skills/create-video/scripts/tts | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/21551> |
| PR | #20714 | Bump the uv group across 2 directories with 1 update | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/20714> |
| PR | #21762 | Bump the npm_and_yarn group across 2 directories with 1 update | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/21762> |
| PR | #21867 | Bump msedge-tts from 2.1.0 to 2.1.1 in /.agents/skills/create-video/scripts/tts in the create-video-npm group across 1 directory | closed | dependabot[bot] | <https://github.com/microsoft/aspire/pull/21867> |
| PR | #18079 | Fail cleanly when AppHost selection would require a prompt in non-interactive mode | closed | shauryalowkeygotaura | <https://github.com/microsoft/aspire/pull/18079> |
| PR | #21878 | Update container image tags to newer minor and patch releases | closed | joperezr | <https://github.com/microsoft/aspire/pull/21878> |
| PR | #22645 | Fix CS7036 build break in DcpConnectionHealthCheckTests | closed | adamint | <https://github.com/microsoft/aspire/pull/22645> |
| PR | #22637 | Keep Aspire Team App navigation responsive | closed | adamint | <https://github.com/microsoft/aspire/pull/22637> |
| PR | #21336 | Add Trustabl agent reliability check to CI | closed | Trustabl-Je | <https://github.com/microsoft/aspire/pull/21336> |
| PR | #22461 | Update French dashboard localization | closed | sebastienros | <https://github.com/microsoft/aspire/pull/22461> |
| PR | #22642 | Localized file check-in by OneLocBuild Task: Build definition ID 1602: Build ID 3145431 | closed | dotnet-oneloc-localization[bot] | <https://github.com/microsoft/aspire/pull/22642> |
| PR | #22623 | [release/9.0-rc1] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22623> |
| PR | #22622 | [release/9.5] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22622> |
| PR | #22621 | [release/13.2] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22621> |
| PR | #22620 | [release/13.0] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22620> |
| PR | #22619 | [release/9.0-efnpgsql] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22619> |
| PR | #22618 | [release/9.0] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22618> |
| PR | #22617 | [release/8.2] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22617> |
| PR | #22616 | [release/8.0] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22616> |
| PR | #22615 | [release/13.1] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22615> |
| PR | #22614 | [release/9.4] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22614> |
| PR | #22613 | [release/8.1] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22613> |
| PR | #22612 | [release/9.3] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22612> |
| PR | #22611 | [release/9.2] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22611> |
| PR | #22610 | [release/9.1] Remove obsolete Publish-Build-Assets group | closed | missymessa | <https://github.com/microsoft/aspire/pull/22610> |
| Issue | #22777 | Drone delivery template fails on ARM64 because SignalR emulator image lacks a compatible manifest | open | aspire-issue-bot[bot] | <https://github.com/microsoft/aspire/issues/22777> |
| Issue | #22775 | Tray: Use the full row width for AppHost name/path until hover actions appear | open | JamesNK | <https://github.com/microsoft/aspire/issues/22775> |
| Issue | #22752 | Windows rolling CI test builds fail downloading .NET toolsets | open | radical | <https://github.com/microsoft/aspire/issues/22752> |
| Issue | #22770 | [CI Failure] Polyglot Go SDK Validation image build fails: apt-get cannot reach archive.ubuntu.com | open | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22770> |
| Issue | #22747 | CI factory status | open | radical | <https://github.com/microsoft/aspire/issues/22747> |
| Issue | #22773 | [Failing test]: Windows Deno inspector attach times out when the owning Aspire session stops | open | radical | <https://github.com/microsoft/aspire/issues/22773> |
| Issue | #22769 | [CI Failure] Flaky: DcpConnectionLifetimeTests.TestConnectionAsync_WhenProbeCompletes_StopsDcpBeforeCallerExits times out after 20s on macOS | open | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22769> |
| Issue | #22768 | [Main CI Failure] Main branch CI failure at 4dcbfee1f5c6f6f8fa8c1dd4aac77c8b6d1174bd | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22768> |
| Issue | #22644 | [CI Failure] VS Code Deno AppHost inspector attach cleanup tests time out after 60 seconds on Windows | open | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22644> |
| Issue | #22753 | Scheduled workflow failing: Update Dependencies | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22753> |
| Issue | #22763 | [CI Failure] Flaky: KustoEmulator_Starts fails with EntityNotFoundException for NetDefaultDB | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22763> |
| Issue | #22754 | [Main CI Failure] Main branch CI failure at 14edfc684b2adf6aa624ebfb55c82ebc16b177f0 | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22754> |
| Issue | #22737 | [CI Failure] Flaky: ApplicationSummaryTests.Render_LayoutToggleChangesViewsWithMissingParameters bUnit UnknownEventHandlerIdException | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22737> |
| Issue | #22735 | [Main CI Failure] Main branch CI failure at fba4362efa9424710de884dd08f37b68957b6cd7 | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22735> |
| Issue | #22757 | Stopping resources takes seconds per resource when resource logging is enabled (default in DistributedApplicationTestingBuilder) | open | thomhurst | <https://github.com/microsoft/aspire/issues/22757> |
| Issue | #22756 | Persistent resources set service.instance.id to the full DCP name, so the resource page has no telemetry | open | mostmand | <https://github.com/microsoft/aspire/issues/22756> |
| Issue | #22751 | Azure DevOps release/17.0 build partially succeeds despite successful native packaging | open | radical | <https://github.com/microsoft/aspire/issues/22751> |
| Issue | #22648 | [automated] [CI Failure] Flaky: ApplicationSummaryTests.Render_ActivityAndInsights_UseLocalizedText waiting text assertion times out | closed | radical | <https://github.com/microsoft/aspire/issues/22648> |
| Issue | #22715 | [Main CI Failure] Main branch CI failure at 8e11facf594fe71de7399e82986d46164e0648e4 | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22715> |
| Issue | #22674 | [Main CI Failure] Main branch CI failure at 16f52aeb827e6415fa1e1d318a98dcdad607bcc5 | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22674> |
| Issue | #22704 | [Main CI Failure] Main branch CI failure at 9248621e37bc8aa2ea2f2d3a9889562b5bd3a3b8 | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22704> |
| Issue | #22625 | [CI Failure] Flaky: ApplicationSummaryTests.Live_DisposalStopsPeriodicRefresh query count mismatch after disposal | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22625> |
| Issue | #22738 | [CI Failure] Flaky: VS Code extension E2E resource debug tool test fails applying E2E control revision | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22738> |
| Issue | #22744 | Add option to show all URLs in new dashboard | closed | UniMichael | <https://github.com/microsoft/aspire/issues/22744> |
| Issue | #22742 | Aspire.Hosting.Maui: device/emulator telemetry isn't linked to its resource in the dashboard (random GUID service.instance.id) | open | aminparsa18 | <https://github.com/microsoft/aspire/issues/22742> |
| Issue | #22599 | Upgrade When Running from VS Doesn't Update the UI | open | mitchelsellers | <https://github.com/microsoft/aspire/issues/22599> |
| Issue | #22671 | Aspire dashboard does not work since 17.0.0 | open | MeikelLP | <https://github.com/microsoft/aspire/issues/22671> |
| Issue | #22739 | Support launching a specific resource as "root" and resolve only its dependencies | closed | manuelelucchi | <https://github.com/microsoft/aspire/issues/22739> |
| Issue | #22736 | Dashboard: Keep "All Resources" visible when scrolling the resources tree | open | Chicoo | <https://github.com/microsoft/aspire/issues/22736> |
| Issue | #22729 | Legacy ACA environment name changes when Azure.Provisioning.AppContainers 1.3.0 is in the graph | closed | thomas-refibuyai | <https://github.com/microsoft/aspire/issues/22729> |
| Issue | #22721 | Aspire Dashboard: Option to always show all resource URLs in Resources view | open | LarsPosthumaCZ | <https://github.com/microsoft/aspire/issues/22721> |
| Issue | #22713 | Investigate MTP option spellings bypassing AddMsTest reserved-argument validation | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22713> |
| Issue | #22708 | Investigate deferred MSTest arguments bypassing reserved reporting-option validation | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22708> |
| Issue | #22707 | Evaluate cleanup of temporary MSTest reports after AppHost shutdown | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22707> |
| Issue | #22706 | Evaluate rejecting MSTest Restart before stopping the active test | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22706> |
| Issue | #22703 | Use one final snapshot classification for aspire test late execution outcomes | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22703> |
| Issue | #22702 | Evaluate explicit test-session gating when TestOutputPath is stale | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22702> |
| Issue | #22701 | Investigate Windows summary replacement when a concurrent reader denies delete sharing | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22701> |
| Issue | #22700 | Track resolved aspire test RS0030 system-temp guard build failure | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22700> |
| Issue | #22699 | Investigate cancellation-token getter decoding in non-TypeScript test collectors | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22699> |
| Issue | #22698 | Investigate bounded shutdown completion after aspire test deadline expiry | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22698> |
| Issue | #22697 | Investigate Rust nested collector RPC callback registry deadlock | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22697> |
| Issue | #22692 | Handle DCP Terminated resource state in aspire test | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22692> |
| Issue | #22696 | Remove foundation aspire test CLI README additions and retain the dedicated spec | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22696> |
| Issue | #22695 | Preserve required TestResult fields in generated TypeScript and Python contracts | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22695> |
| Issue | #22694 | Distinguish child exit codes from aspire test timeout and cancellation outcomes | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22694> |
| Issue | #22693 | Support marker-only WithTesting calls in generated Rust AppHosts | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22693> |
| Issue | #22691 | Batch cumulative aspire test report snapshots for large test runs | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22691> |
| Issue | #22690 | Join started test producers when cancellation precedes aggregate waiting | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22690> |
| Issue | #22689 | Separate aspire test session cancellation from stream subscriber lifetime | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22689> |
| Issue | #22683 | Dockerfile image archives ignore file OutputPath and LocalImageName/LocalImageTag, and ContainerImageReference reports the wrong path | open | eerhardt | <https://github.com/microsoft/aspire/issues/22683> |
| Issue | #22676 | Hi everyone 💫 | open | mohamedsoady4artwooddecor | <https://github.com/microsoft/aspire/issues/22676> |
| Issue | #22681 | Evaluate credential-safe dashboard link rendering in aspire test | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22681> |
| Issue | #22677 | Evaluate an explicit testing indicator on the AppHost execution context | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22677> |
| Issue | #22680 | Evaluate a common resource test report and additional CI report formats | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22680> |
| Issue | #22679 | Evaluate publish and deploy defaults for resources marked for testing | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22679> |
| Issue | #22678 | Evaluate whether testing resources should start only under aspire test | open | mitchdenny | <https://github.com/microsoft/aspire/issues/22678> |
| Issue | #22591 | PublishWithContainerFiles: .NET project archive builds reject OCI on Docker and name/compress archives differently than non-layered builds | closed | eerhardt | <https://github.com/microsoft/aspire/issues/22591> |
| Issue | #22641 | CLI: drop table borders for the remaining table commands when stdout is not a terminal | open | sebastienros | <https://github.com/microsoft/aspire/issues/22641> |
| Issue | #22669 | Remove synthetic AspireHostingSDKVersion from Aspire.Hosting.AppHost once supported .NET SDKs drop the workload check | open | joperezr | <https://github.com/microsoft/aspire/issues/22669> |
| Issue | #22665 | CI failing on `release/ankj/validate-22586` | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22665> |
| Issue | #22667 | [CI] Starter validation fails on PRs branched before #22348: diagnostics staging script missing from PR head checkout | closed | sebastienros | <https://github.com/microsoft/aspire/issues/22667> |
| Issue | #22661 | [Aspire.Hosting.Maui] Pair-to-Mac support for AddiOSSimulator() / AddiOSDevice() on Windows | open | sbrunaugh | <https://github.com/microsoft/aspire/issues/22661> |
| Issue | #22660 | Executable resource whose command is a Microsoft Store app no longer starts on Windows: "could not assign process to cleanup job: Access is denied" | open | molinch | <https://github.com/microsoft/aspire/issues/22660> |
| Issue | #22658 | Support observing executable output from hosting integrations when WithTerminal() is enabled | open | cecilphillip | <https://github.com/microsoft/aspire/issues/22658> |
| Issue | #22654 | Stopping an AddDotnetProject resource doesn't run the app's graceful shutdown (worked with AddProject<T>) | open | davidkallesen | <https://github.com/microsoft/aspire/issues/22654> |
| Issue | #22650 | [17.1] Changelog feedback | open | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22650> |
| Issue | #22639 | dashboard console logs jumping when paused | open | ghorner2 | <https://github.com/microsoft/aspire/issues/22639> |
| Issue | #22640 | [aw] Failed jobs: Analyze CI Failure | open | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22640> |
| Issue | #22634 | RunAsFoundryLocal | open | ghorner2 | <https://github.com/microsoft/aspire/issues/22634> |
| Issue | #22630 | Localization quality: translator comments, AI translation review, and guards against hardcoded strings | open | adamint | <https://github.com/microsoft/aspire/issues/22630> |
| Issue | #22629 | [aw] Failed jobs: Analyze CI Failure | open | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22629> |
| Issue | #22627 | Aspire with watcher does not kill all child processes on Ctrl+C | open | jasverix | <https://github.com/microsoft/aspire/issues/22627> |
| Issue | #22626 | Add an `aspire admire` command that prints the Aspire logo | open | aspire-issue-bot[bot] | <https://github.com/microsoft/aspire/issues/22626> |
| Issue | #22624 | [Dashboard Feedback] "Show Hidden Resources" and "Collapse Child resources" in unexpected locations | open | afscrome | <https://github.com/microsoft/aspire/issues/22624> |
| Issue | #22609 | Tray - "Launch at sign-in" cannot be enabled | open | thimok | <https://github.com/microsoft/aspire/issues/22609> |
| Issue | #22605 | Follow-up: update the AGENTS.md start flow (#22506) to `aspire wait --all` once #16827 ships | open | sebastienros | <https://github.com/microsoft/aspire/issues/22605> |
| Issue | #22602 | Metrics rejected with KeyNotFoundException after restart (PersistenceMode=Resume) when a resource changed its attributes | open | STARSCrazy | <https://github.com/microsoft/aspire/issues/22602> |
| Issue | #22597 | Aspire tray shows a green status dot when no AppHosts are running | open | JamesNK | <https://github.com/microsoft/aspire/issues/22597> |
| Issue | #22598 | Aspire tray: Scrollbar does not respond to clicks or drags | open | JamesNK | <https://github.com/microsoft/aspire/issues/22598> |
| Issue | #22594 | Aspire tray panel covers its icon in the Windows system tray overflow | open | JamesNK | <https://github.com/microsoft/aspire/issues/22594> |
| Issue | #22593 | Use a friendly display name for the Aspire tray in Windows | open | JamesNK | <https://github.com/microsoft/aspire/issues/22593> |
| Issue | #22590 | [Dashboard feedback] Inconsistent ordering of resources | open | JamesNK | <https://github.com/microsoft/aspire/issues/22590> |
| Issue | #18608 | CI failing on `main` | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/18608> |
| Issue | #22578 | [CI Failure] Flaky: AspireRabbitMQLoggingTests.EndToEndLoggingTest fails with expected log filter not matched | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22578> |
| Issue | #21409 | [CI Failure] Flaky: TerminalHostSignalTests.TerminalHostControlShutdownUnlinksSockets throws TaskCanceledException on Windows | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/21409> |
| Issue | #20850 | [CI Failure] Flaky: DenoTelemetryFunctionalTests.VerifyDenoAppExportsNativeTelemetryToDashboard fixture InitializeAsync fails with 'denoapp' endpoint not allocated | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/20850> |
| Issue | #19005 | [CI Failure] GitHub artifact upload fails with ECONNRESET network error | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/19005> |
| Issue | #19252 | [CI Failure] GitHub artifact upload fails with ENOTFOUND DNS resolution error | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/19252> |
| Issue | #20982 | [CI Failure] GitHub artifact upload fails with ECONNRESET during FinalizeArtifact | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/20982> |
| Issue | #20912 | [CI Failure] Flaky: DotnetProjectBuildCoordinatorTests.FileAppRebuildCommandBuildsEditedSourceAndRestartsResource hits a Windows file-lock race reading worker-ran.txt | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/20912> |
| Issue | #20859 | [CI Failure] Flaky: DevTunnelMonitorTests.CancellingAHealthCallerDoesNotCancelTheSharedObserver throws ObjectDisposedException on disposed IServiceProvider | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/20859> |
| Issue | #21788 | [CI Failure] IntegrationHostProcessTests recovery fails on Windows: process scope cleanup cannot access 'exit-code' file in use | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/21788> |
| Issue | #21940 | [CI Failure] Flaky: IntegrationHostProcessTests.CrashLoop_StopsTheSessionAfterThreeRestartAttempts misses 'failed after 3 restart attempts' log on Windows | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/21940> |
| Issue | #20543 | [CI Failure] Aspire.Cli.Tests (macos-latest) test host killed with exit code 137 (SIGKILL) despite all tests passing | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/20543> |
| Issue | #22455 | CI factory board: active work and items needing a human | closed | radical | <https://github.com/microsoft/aspire/issues/22455> |
| Issue | #18231 | 🩺 Rolling CI Health — Last 7 days | closed | radical | <https://github.com/microsoft/aspire/issues/18231> |
| Issue | #18618 | Scheduled workflow failing: Generate ATS Diffs | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/18618> |
| Issue | #22150 | Remove Aspire.Pomelo.EntityFrameworkCore.MySql from the repo | closed | eerhardt | <https://github.com/microsoft/aspire/issues/22150> |
| Issue | #10192 | The solution file in the project template should use slnx | closed | Varorbc | <https://github.com/microsoft/aspire/issues/10192> |
| Issue | #22525 | [CI] Build broken on release/17.0 — 20261120.5 | closed | joperezr | <https://github.com/microsoft/aspire/issues/22525> |
| Issue | #22538 | [CI Failure] Flaky: DashboardMessageBarTests.LinkAsAction_CloseOnLinkClick bUnit WaitForFailedException timeout | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/22538> |
| Issue | #21236 | Can't add sticky slot app settings for app service | closed | jrunestone | <https://github.com/microsoft/aspire/issues/21236> |
| Issue | #21777 | [CI Failure] Flaky: VS Code resource debug E2E gets failed 'variables' response 'Evaluation aborted.' | closed | github-actions[bot] | <https://github.com/microsoft/aspire/issues/21777> |
| Issue | #16610 | Group AddAzureFunctionTool parameters into an options type | closed | eerhardt | <https://github.com/microsoft/aspire/issues/16610> |
| Issue | #22508 | CLI: drop table borders and dashboard links when stdout is not a terminal | closed | sebastienros | <https://github.com/microsoft/aspire/issues/22508> |
| Issue | #22510 | `aspire stop` returns before teardown; a start right after it adopts containers that are then removed | closed | sebastienros | <https://github.com/microsoft/aspire/issues/22510> |
| Issue | #20311 | [CLI] Debug output wraps Azure DevOps logging commands from child processes | closed | eerhardt | <https://github.com/microsoft/aspire/issues/20311> |
| Issue | #22480 | [CI] Build broken on main — 20261119.9 | closed | joperezr | <https://github.com/microsoft/aspire/issues/22480> |
