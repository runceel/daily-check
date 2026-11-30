# microsoft/mxc

対象期間: 2026-11-24 00:20:24 〜 2026-11-30 00:22:25 (UTC)

## 統計サマリー

| 区分                       | 件数 |
| -------------------------- | ---- |
| マージ済み PR              | 5 |
| クローズ (未マージ) PR     | 7 |
| 新規 PR (オープン中)       | 4 |
| 新規 Issue                 | 13 |
| クローズ Issue             | 3 |

## ⚠ 重要な変更（要確認）

- **隔離強化（既出 merged）** [microsoft/mxc#1807](https://github.com/microsoft/mxc/pull/1807) — bwrap 自体の host 環境継承を `env_clear()` で止めます。request で与える workload 環境は維持し、運用担当者は bwrap と workload の環境を分けて確認します。
- **root workload の権限・起動条件（既出 merged）** [microsoft/mxc#1814](https://github.com/microsoft/mxc/pull/1814) — host root を sandbox に map せず予約 subuid / subgid に map します。root 実行の管理者は allocation と grant のアクセス可否を確認してください。無効 allocation では起動を拒否し、自動で allocation を編集しません。
- **列挙権限の報告（新規 open、分類漏れ補完）** [microsoft/mxc#1866](https://github.com/microsoft/mxc/issues/1866) — `enumeratePaths` で folder の subtree の名前が列挙でき、単一 folder だけを許可できないという報告・機能要求です。Windows policy の設定担当者の確認事項ですが、content の読み取りが可能という報告でも、独立再現した脆弱性でもありません。
- **CI dependency 保守（open）** [microsoft/mxc#1853](https://github.com/microsoft/mxc/pull/1853) — CodeQL / Actions 更新案に上流 security 記述があります。製品 runtime の修正済み release ではありません。

**GA 分類は訂正**: #1854・#1856〜#1859 は Preview / GA runtime を分離する未解決の実装計画です。#1861 の process 分割が merged になっても、GA runtime の公開告知ではありません。

## 主要な変更点

- **前回 open から新しく merged** [microsoft/mxc#1861](https://github.com/microsoft/mxc/pull/1861)（11 月 27 日 05:27 UTC）は StartedProcess / ClosingProcess を `process.rs` に分離します。manager / RelayScope は残し、constructor・helper・tests を移す第 1 段階です。GA の提供ではありません。
- **新規 open** [microsoft/mxc#1865](https://github.com/microsoft/mxc/pull/1865) は backend ごとに必要な DLL を delay-load し、無条件 COM 初期化を必要な箇所へ移す案です。telemetry の known-folder lookup は scoped guard で既存 apartment を保持します。作者の Windows x64 検証と ARM64 未検証を区別します。
- **新規 open の報告** #1866 は subtree の名前の列挙範囲、#1864 は Process Create 成功の記録と CreateProcessW の error 5 の不一致です。後者は改変済み local SDK の診断相談で、公式未改変 distribution では未再現と明記されています。
- **既出の累積** bwrap 環境 #1807 と root ID mapping #1814 の隔離強化、piped input の EOF #1736、IsolationSession network test baseline #1796 を含みます。公開 package の採用版は今回確認していません。
- 新規 Issue #1863 の caller が検証済み bwrap descriptor を使う案は open。Kata backend #1577 は未マージ closed で、新しい対応 backend の採用ではありません。統計は checkpoint 以降、GA runtime 分離の計画は引き続き未完了です。

## 変化のあった PR / Issue

| 種別 | 番号 | タイトル | 状態 | 作者 | リンク |
| ---- | ---- | -------- | ---- | ---- | ------ |
| PR | #1861 | [IsolationSession] Split process-management classes/methods into process.rs | merged | daamenik | <https://github.com/microsoft/mxc/pull/1861> |
| PR | #1736 | Natural EOF registered for piped input with non-interactive output | merged | daamenik | <https://github.com/microsoft/mxc/pull/1736> |
| PR | #1796 | [IsoSession] Add the isolation_session network test baseline | merged | ionvasilian | <https://github.com/microsoft/mxc/pull/1796> |
| PR | #1814 | [Bubblewrap] 2/2: Map root workloads to reserved subordinate IDs | merged | SohamDas2021 | <https://github.com/microsoft/mxc/pull/1814> |
| PR | #1807 | fix(bubblewrap): start bwrap with an empty environment | merged | caarlos0 | <https://github.com/microsoft/mxc/pull/1807> |
| PR | #1577 | [Kata] Add an experimental Kata Containers backend | closed | ericcurtin | <https://github.com/microsoft/mxc/pull/1577> |
| PR | #1847 | CI comparison: iteration 15 - early lifetime fixtures | closed | MGudgin | <https://github.com/microsoft/mxc/pull/1847> |
| PR | #1846 | CI comparison: iteration 9 - shared Windows Node fixture | closed | MGudgin | <https://github.com/microsoft/mxc/pull/1846> |
| PR | #1850 | CI comparison: iteration 15 with the MSVC linker | closed | MGudgin | <https://github.com/microsoft/mxc/pull/1850> |
| PR | #1845 | CI comparison: iteration 8 - compressed shared builds | closed | MGudgin | <https://github.com/microsoft/mxc/pull/1845> |
| PR | #1848 | CI comparison: iteration 20 - iteration 9 with retained fixes | closed | MGudgin | <https://github.com/microsoft/mxc/pull/1848> |
| PR | #1842 | Parallelize native CI validation without reducing test coverage | closed | MGudgin | <https://github.com/microsoft/mxc/pull/1842> |
| PR | #1865 | Delay load DLLs to accomodate different backend startup requirements. | open | shschaefer | <https://github.com/microsoft/mxc/pull/1865> |
| PR | #1853 | chore(deps): bump the github-actions group across 1 directory with 7 updates | open | dependabot[bot] | <https://github.com/microsoft/mxc/pull/1853> |
| PR | #1852 | Parallelize native CI and share Windows build outputs | open | MGudgin | <https://github.com/microsoft/mxc/pull/1852> |
| PR | #1849 | Retry and diagnose LXC address reservation activation | open | MGudgin | <https://github.com/microsoft/mxc/pull/1849> |
| Issue | #1866 | PSEC: `enumeratePaths` exposes the names of a folder's whole subtree; allow one folder alone | open | laurentftech | <https://github.com/microsoft/mxc/issues/1866> |
| Issue | #1864 | ProcessContainer: CreateProcessW returns ERROR_ACCESS_DENIED (5) despite a successful Process Create event | open | kamado-kita | <https://github.com/microsoft/mxc/issues/1864> |
| Issue | #1863 | Linux SDK: allow both bubblewrap launches to use a caller-verified executable descriptor | open | mradwankhalil | <https://github.com/microsoft/mxc/issues/1863> |
| Issue | #1862 | sandbox cannot start any process on one PC (0x80070002) | open | ChrisSmith44 | <https://github.com/microsoft/mxc/issues/1862> |
| Issue | #1855 | [IsolationSession] Split manager.rs into manager.rs and process.rs | closed | daamenik | <https://github.com/microsoft/mxc/issues/1855> |
| Issue | #1856 | [IsolationSession] Abstract IsolationSessionManager into a trait, add Preview and GA implementations | open | daamenik | <https://github.com/microsoft/mxc/issues/1856> |
| Issue | #1860 | MXC 1.1.0 Required telemetry: receiving services, processing regions, retention and complete envelope | open | tdkhxs-netizen | <https://github.com/microsoft/mxc/issues/1860> |
| Issue | #1854 | [IsolationSession] Implement framework to split IsoSession into Preview and GA runtimes | open | daamenik | <https://github.com/microsoft/mxc/issues/1854> |
| Issue | #1859 | [IsolationSession] Add compile-time flag for the GA runtime, including OS-support detection | open | daamenik | <https://github.com/microsoft/mxc/issues/1859> |
| Issue | #1858 | [IsolationSession] Fork availability checks, error handling, and process-option building into Preview and GA paths | open | daamenik | <https://github.com/microsoft/mxc/issues/1858> |
| Issue | #1857 | [IsolationSession] Abstract StartedProcess into a trait, add Preview and GA implementations | open | daamenik | <https://github.com/microsoft/mxc/issues/1857> |
| Issue | #1851 | MicroVM executor config test expects outdated missing-bundle error text | open | esaurez | <https://github.com/microsoft/mxc/issues/1851> |
| Issue | #1844 | PSEC: children of packaged processes get invalid `LOCALAPPDATA`, `TEMP`, and `TMP` | open | reflectronic | <https://github.com/microsoft/mxc/issues/1844> |
| Issue | #1678 | [IsolationSession] The stdin relay does not close the workload's stdin when its source ends | closed | adpa-ms | <https://github.com/microsoft/mxc/issues/1678> |
| Issue | #1783 | Bubblewrap via the SDK: bwrap inherits the host process environment, readable from inside the sandbox | closed | laurentftech | <https://github.com/microsoft/mxc/issues/1783> |
