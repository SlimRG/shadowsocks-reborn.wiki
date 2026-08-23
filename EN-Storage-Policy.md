# Storage policy

The release directory is immutable. Product builds contain only `Shadowsocks.exe`; application state, managed components, plugins, caches and logs are never read from or written beside the executable.

## Normal mode

The normal per-user root is:

```text
%LOCALAPPDATA%\Shadowsocks
```

Application-owned persistent/runtime state is stored below that root:

```text
settings.json
settings.backup.json
Cache\PAC\...
Cache\GeoSite\...
Data\PAC\...
Plugins\<plugin-id>\...
Components\DNSCryptProxy\...
Logs\shadowsocks.log
Runtime\WinDivert\...
Runtime\DNSCryptProxy\...
Startup\Shadowsocks.exe
Temp\NetworkService\...
Temp\Updates\DNSCryptProxy\...
Temp\StartupLogs\...
Temp\Working\...
```

`settings.json` is the persistent settings backend through `ISettingsStore` / `JsonFileSettingsStore`. Writes use a temporary file plus replacement and `settings.backup.json` keeps the previous durable document. Old application Registry configuration and executable-side configuration files are not imported.

## SIP003 plugin packages

The Plugins page installs managed packages below `Plugins\<plugin-id>` in the active storage root. Built-in catalog entries download a Windows x64 release archive and keep `.plugin.json` provenance containing repository, release tag, selected asset, automatic-update preference and last successful check time. Manual installation accepts ZIP and TAR.GZ packages but never opts into background updates. Update extraction uses transient `.plugin-stage-*` and `.plugin-backup-*` directories under the same storage root; an orphaned backup from an interrupted directory swap is restored on the next storage read, and stale transient directories are pruned best-effort. Server configuration stores the managed plugin id and runtime resolution is exclusively through `PluginManager`. Arbitrary executable-directory, absolute-path, PATH and free-form repository fallbacks are not part of the runtime contract.

## DNSCrypt

The verified component is stored under `Components\DNSCryptProxy`, while runtime state and update staging use `Runtime\DNSCryptProxy` and `Temp\Updates\DNSCryptProxy`. The signed resolver catalog cache is the authenticated pair `Runtime\DNSCryptProxy\public-resolvers.md` plus `.minisig`. Resolver-catalog maintenance refreshes that pair through Cloudflare DoH over Shadowsocks with Google DoH fallback and verifies the pinned DNSCrypt Minisign key before replacement. `dnscrypt-proxy` consumes only this local pair with `urls = []`; no remote resolver-list URL is stored in its generated catalog profile. Clean Mode places the same layout under the session root.

## Localization

Localization has one source of truth: the `i18n.csv` embedded in `Shadowsocks.exe`. No external localization catalog is extracted, loaded or migrated.

## Clean Mode

Clean Mode uses the Rufus-style executable suffix convention: the executable name without `.exe` must end in `p` (case-insensitive), for example `Shadowsocksp.exe` or `Shadowsocks-5.2p.exe`. Each launch gets a unique root:

```text
%TEMP%\Shadowsocks\Clean\<timestamp>-<pid>-<guid>\
```

The normal logical storage tree is recreated below that directory. Clean Mode does not read normal `%LOCALAPPDATA%\Shadowsocks` settings, does not perform old-file migration and does not enable Start with Windows. On Quit, controller/helpers and logging stop, the session lock is released and the session tree is removed best-effort; stale abandoned sessions are pruned later.

## Start with Windows

Normal mode keeps a SHA-256-verified startup copy at:

```text
%LOCALAPPDATA%\Shadowsocks\Startup\Shadowsocks.exe
```

The HKCU Run entry points to that stable copy with `--start-hidden` and an internal startup-origin argument containing the primary product EXE path. The origin lets automatic self-update compare against and replace the primary product EXE even when the current process was launched from an older LocalAppData startup copy. The effective installed version is the higher of the running copy and primary EXE FileVersion, and updater mode refuses a payload that is not strictly newer than the target FileVersion. When the canonical entry is present, `AutoStartup` removes stale Run values targeting the same product/startup executable and migrates an older direct-product command to the stable copy. A process-wide named gate prevents the startup copy and original EXE from both starting a controller. After the updated primary copy starts, `AutoStartup` refreshes the stable startup copy. Registry use here is Windows shell integration, not application-settings storage.

## Application self-update transactions

Application self-update is intentionally outside `StorageRoot` and outside a Clean Mode session:

```text
%TEMP%\Shadowsocks\Updates\<transaction>\
  Shadowsocks-win-x64.zip
  Shadowsocks-win-x64.zip.sha256
  Shadowsocks.Update.exe
```

This location must survive shutdown/cleanup of the running application while `Shadowsocks.Update.exe` waits for the old PID and replaces the product EXE. Before handoff the staged updater is SHA-256 hashed and held open without write/delete sharing across process creation/UAC; the expected digest is carried as an internal argument and the staged updater re-verifies its own image before replacement. The installed new copy receives internal cleanup arguments, waits for the temporary updater to exit, and deletes the transaction. Stale transactions are pruned best-effort. DNSCrypt/component update staging remains below the active storage root (`Temp\Updates\...`) because it is runtime component state rather than application self-replacement.

## Registry boundary

Application state must not be stored in the Registry. Registry access is limited to Windows-owned integration scenarios that inherently require it, including Start with Windows, explicit `ss://` protocol association, WinINet/system proxy integration, and read-only launcher/game discovery.

## Product-directory invariant

Product code must not create, update or migrate mutable sidecars beside `Shadowsocks.exe`. The executable directory is used only for the running/replacement product binary itself. Release validation enforces a one-file distribution and rejects retired executable-side configuration/migration paths.
