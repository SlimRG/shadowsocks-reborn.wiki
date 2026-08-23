# Уведомления сторонних компонентов

Здесь перечислены основные сторонние компоненты Shadowsocks Reborn 5.2.31. Названия лицензий и юридические условия сохраняются в оригинале; эта страница не заменяет upstream license files.

## Runtime-зависимости

| Компонент | Версия | Лицензия / условия | Назначение |
| --- | ---: | --- | --- |
| BouncyCastle.Cryptography | 2.7.0 | Bouncy Castle License / MIT-style | Minisign/Ed25519 verification для DNSCrypt assets |
| Google.Protobuf | 3.35.1 | BSD-3-Clause | GeoSite/protobuf |
| Newtonsoft.Json | 13.0.4 | MIT | JSON/config/update parsing |
| NLog | 6.2.0 | BSD-3-Clause | logging |
| WinUIEx | 2.9.3 | MIT | WinUI window/tray integration |
| ZXing.Net | 0.16.11 | Apache-2.0 | QR |
| System.Management | 10.0.11 | MIT (.NET Runtime) | Windows management |
| System.Drawing.Common | 10.0.11 | MIT (.NET Runtime) | Windows graphics compatibility |
| .NET 10 runtime | servicing baseline 10.0.11 | MIT + runtime notices | self-contained runtime |
| Windows App SDK | 2.4.0 | Microsoft package terms | WinUI runtime |
| Microsoft.WindowsAppSDK.WinUI | 2.3.6 | Microsoft package terms | WinUI 3 |

Точные package versions фиксируются в `.csproj`.

## Код, производный от сторонних проектов

### ByteCircularBuffer

`Shadowsocks.Core/Encryption/CircularBuffer/ByteCircularBuffer.cs` содержит BSD-licensed code. Оригинальное copyright/license notice сохраняется в source file.

### ABP/EasyList network grammar

`Shadowsocks.Core/Routing/FilterEngine.cs` реализует необходимый network-routing subset грамматики Adblock Plus/Eyeo и исторической Shadowsocks PAC adaptation. Local routing теперь выполняется managed C# engine; `abp.js` и compiled-PAC compatibility backend удалены.

## Компоненты, скачиваемые по требованию

### dnscrypt-proxy

- upstream: https://github.com/DNSCrypt/dnscrypt-proxy
- license: ISC
- не встраивается в release ZIP;
- официальный Windows x64 artifact проверяется перед активацией.

### WinDivert

- upstream: https://github.com/basil00/WinDivert
- version: 2.2.2
- license: LGPL-3.0 или GPL-2.0 по условиям upstream
- `WinDivert.dll` и `WinDivert64.sys` не входят в release ZIP;
- приложение принимает только pinned artifact с ожидаемым SHA-256.

## Build-time dependencies

| Компонент | Версия | Роль |
| --- | ---: | --- |
| Fody | 6.9.3 | IL weaving infrastructure |
| Caseless.Fody | 1.9.1 | weaving plugin |
| Microsoft.Windows.SDK.BuildTools | 10.0.28000.2526 | Windows SDK build tooling |
| MSTest / Microsoft.NET.Test.Sdk | версия из project files | tests only |

## Исходники

Основной репозиторий:

https://github.com/SlimRG/shadowsocks-reborn

Ссылки upstream выше указывают на corresponding source сторонних компонентов.

## Юридическая оговорка

Торговые марки принадлежат их владельцам. Наличие компонента не означает endorsement. Для каждого компонента authoritative являются его собственные copyright/license files.
