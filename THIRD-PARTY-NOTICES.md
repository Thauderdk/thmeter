# Third-party notices

## Aion DPS Meter (SkeeveAN/Aion-DPS-Meter) — MIT

`src/AION2.Companion.Capture/Upstream/` and the data files in `src/AION2.Companion.Capture/assets/aion2/` are taken from
<https://github.com/SkeeveAN/Aion-DPS-Meter> (commit `5c5bc290b1129fc66a2a6273d0ce73c25b58651d`, 2026-12-07). They cover the Npcap capture, the TCP reassembly, the AION 2 frame decoder and the game data tables. TH Meter changes:

* only the parts needed for capture and decoding are included;
* the files `NetworkReport.cs`, `StatRecording.cs` and `Aion2PacketCombatSource.cs` are removed;
* `TH-Shims.cs` replaces the upstream settings, version and localization classes.

Newer copies of the data tables (`Client/assets/**/*.json` of the same repository, same MIT license) can be downloaded at runtime by the game data updater (`Aion2DataUpdater`).

The full license text is in `src/AION2.Companion.Capture/Upstream/LICENSE-SkeeveAN.txt`:

> MIT License — Copyright (c) 2026 SkeeveTV
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software. THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.

Some upstream data files carry their own `*.NOTICE.txt`. Those files say the data is derived from further MIT-licensed meters (Waffle-ens/waffle_meter, HappNJLand/Aion2-Dps-Meter-Packet-Process). The notices are kept next to the data.

## SharpPcap / PacketDotNet

These libraries are used through NuGet. SharpPcap is licensed under MIT and PacketDotNet under MPL-2.0.

## Npcap

TH Meter does not bundle Npcap. You install it yourself from <https://npcap.com> under the Npcap license.
