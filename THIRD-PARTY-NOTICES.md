# Third party notices

The TAOM tools were made by Coodsz and are maintained by the TAOM team. They are under the GNU General
Public License version 3 (LICENSE.txt). They include code from the projects below. Each one keeps its own
license. This file ships in every release zip.

## CoopKeep

- Project: https://github.com/Aderimo/bannerlord-coopkeep
- Copyright (c) 2026 aderimo
- License: MIT

Parts of CoopKeep were ported into the Coodsz tools and changed to fit them. Every
ported file keeps the copyright line and the license notice in its header. The ported
parts are:

- `src/BannerlordCoopLauncher.Core/Server/`: the `@DS@` event parser (DsEvent,
  DsEventParser), the server phases (ServerPhase), the exit codes (ServerExit), the
  restart after a crash rules (CrashRestartPolicy), the known console lines
  (KnownLogLines), the server console allow list (ServerCommand), the SteamID64
  check with the ban list written through a temporary file (SteamBanFile), the clamped
  coop.debug command builders (AdminCommand) and the CPU and memory of the server
  process tree (ServerResourceMonitor).
- `src/BannerlordCoopLauncher.Core/Saves/`: the automatic save backups (BackupService)
  and the save name check (SaveSet).
- `src/BannerlordCoopLauncher.Core/Configuration/`: the in place JSONC editor (JsoncEditor), the
  mod-config.json settings list (ModSettingsCatalog), the mod-config.json store (ModConfigStore)
  and the settings kept per campaign save (WorldProfileStore).
- `src/BannerlordCoopLauncher.Core/Modules/ModCompatDatabase.cs`: the community mod list reader. The
  list itself (`compat-list/mods.json`) was seeded from CoopKeep's `compat/mods.json`, and the issue
  form, the tally script and its workflow in `.github/` were adapted from CoopKeep's.
- `src/BannerlordCoopLauncher.Core/Keep/`: the coodsz.* command builders (ToolsCommand), the server
  tools answer reader (ToolsParser), the item categories, search and sort (ItemCatalog), the skill
  sheet layout (SkillLayout), the save .json player list (KeepRoster), the admin log (AuditLog) and
  the Encyclopedia sections, entries, facts and links (Encyclopedia), after CoopKeep's encyclopedia,
  and the live map's layers, names by zoom, party activity and kingdom labels (LiveMap), after
  CoopKeep's map page.
- `compat/CoodszServerTools/`: the Coodsz Server Tools module (DedicatedServer.CoodszTools), whose
  command registration, item commands, hero development, equipment and roster commands come from
  CoopKeep's `src/CoopKeep.ServerTools`; its world command follows CoopKeep's encyclopedia sections
  and its map command CoopKeep's party and owner commands.
- `compat/CoodszImageExporter/`: the Coodsz Image Exporter game module (Build pictures), from
  CoopKeep's `src/CoopKeep.ImageExporter` (the thumbnail export, the PNG writer and the red/blue fix).
- The matching tests in `tests/BannerlordCoopLauncher.Tests/`.

```
MIT License

Copyright (c) 2026 aderimo

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## ModderLords

- Project: https://github.com/PlueRyvius/ModderLords
- Copyright: PlueRyvius (Ryvius, @PlueRyvius)
- License: Ryvius relicensed the parts below under the GNU General Public License version 3 for the
  Coodsz tools, the same license as the rest of these tools. ModderLords itself is under the
  PolyForm Noncommercial License 1.0.0 (https://polyformproject.org/licenses/noncommercial/1.0.0).

Ryvius gave permission for his settings sync and server rules code to be reused in the Coodsz tools. Parts of it
were adapted to fit them, and every file that reuses it says so in its header. The adapted parts
are:

- `compat/CoodszSettingsSync/`: the settings sync the server module (DedicatedServer.CoodszTools)
  and the client add on (DedicatedServer.CoodszJoinPassword) load. The MCM reflection and the
  capture and apply of values (McmSettings), the value text (SettingsWire), the request and snapshot
  messages (SettingsSyncMessages), the Coop probe and the loader (CoopProbe), the server and client
  handlers (ServerSync, ClientSync), the live settings folder with host overrides (LiveChannel) and
  the reading of the players keep their own list (SettingsFiles) follow his ModderLords.CompatSync
  and ModderLords.CompatSync.Coop. The players keep their own settings list is his recipes.json
  `PlayersOwnSettings`, in his file shape.
- `src/CoodszHost/Services/ModSettingsLive.cs`, `McmKeepOwn.cs` and `MainWindow.ModSettings.cs`: the
  Mod settings area, after his live settings client, host overrides store and Mod settings tab.
- The matching tests in `tests/BannerlordCoopLauncher.Tests/SettingsSyncTests.cs`.
- `compat/CoodszServerTools/src/ServerRules.cs` and `ServerRulesRules.cs`: the offline XP freeze
  (a HeroDeveloper.AddSkillXp prefix for the heroes of offline players, the offline set rebuilt from
  Coop's player manager, and the pass for host edits) follows his OfflineFreeze in
  ModderLords.CompatSync.Coop. His gold prefix is not used.
- `compat/CoodszServerTools/src/KingdomProtection.cs` and the kingdom protection rule in
  `ServerRulesRules.cs`: the Always choice of player kingdom protection (a ConsiderWar prefix and a
  GetRandomWarDecision postfix on KingdomDecisionProposalBehavior, and the player kingdoms rebuilt from
  Coop's player manager) follows his PlayerKingdomProtection in ModderLords.CompatSync.Coop. His peace
  backstop is not used. The matching tests are in `tests/BannerlordCoopLauncher.Tests/ServerRulesTests.cs`.

He also gave permission to use his compat record format and his curated compatibility data, with
credit:

- Data source: the tools download his curated `src/ModderLords.Core/compat-db.json`
  (https://raw.githubusercontent.com/PlueRyvius/ModderLords/main/src/ModderLords.Core/compat-db.json)
  and show its verdicts on the Mods pages, marked "From ModderLords by Ryvius". Coodsz Host stages
  its `DefaultSettings` as host defaults. The reader is `src/BannerlordCoopLauncher.Core/Modules/CompatRecords.cs`.
- Format: `.github/scripts/compat-records.mjs` writes the Coodsz community results in his compat
  record format (`compat-list/compat-records.json`), and `.github/scripts/compat-record.schema.json`
  is a copy of his `docs/compat-record.schema.json`, used by `compat-records.test.mjs`.

Nothing was taken from his TAOM folder.

```
Required Notice: Copyright PlueRyvius (https://github.com/PlueRyvius/ModderLords)
```

## Bannerlord.UIExtenderEx 2.13.3 (Coodsz Burning Empires Server Tool only)

- Project: https://github.com/BUTR/Bannerlord.UIExtenderEx
- Copyright: BUTR (Bannerlord's Unofficial Tools & Resources)
- License: GNU Lesser General Public License v3.0, https://www.gnu.org/licenses/lgpl-3.0.html

Coodsz Burning Empires Server Tool carries the unchanged official `Bannerlord.UIExtenderEx.dll`
2.13.3 from https://github.com/BUTR/Bannerlord.UIExtenderEx/releases/tag/v2.13.3 inside the exe and
writes it out to `%LOCALAPPDATA%\Coodsz\BurningEmpires\payload\<version>\ServerAddOns\UIExtenderEx-2.13.3`,
next to the LGPL v3 text (`LICENSE-UIExtenderEx.txt`), the GPL v3
text it refers to (`GPL-3.0.txt`) and a link to the source (`SOURCE.txt`). The source code is at
https://github.com/BUTR/Bannerlord.UIExtenderEx/tree/v2.13.3. The tool does not link to it; it only
copies the file into the dedicated server's `Modules\BurningEmpires\bin\Win64_Shipping_Server`, because
Burning Empires 2.0.2 is built against that version. You may put your own build of the same version
from that source in its place. The repository copy is in
`compat/BurningEmpiresCoopCompat/server-extra/UIExtenderEx-2.13.3`.

## Barlow Condensed, Cormorant Garamond and Inter (Coodsz Coop Client Launcher only)

- Barlow Condensed: https://github.com/jpt/barlow, Copyright 2017 The Barlow Project Authors
- Cormorant Garamond: https://github.com/CatharsisFonts/Cormorant, Copyright 2015 The Cormorant Project Authors
- Inter: https://github.com/rsms/inter, Copyright 2016 The Inter Project Authors
- License: SIL Open Font License 1.1, https://openfontlicense.org

Coodsz Coop Client Launcher carries the unchanged font files `BarlowCondensed-Medium.ttf`,
`BarlowCondensed-SemiBold.ttf`, `CormorantGaramond-SemiBold.ttf`, `CormorantGaramond-Bold.ttf`,
`Inter_24pt-Regular.ttf` and `Inter_24pt-SemiBold.ttf` inside the exe, for the look of the Coop
Dedicated Server Manager. The name table of each file carries its copyright line, the line "This Font
Software is licensed under the SIL Open Font License, Version 1.1" and the link to the license
(http://scripts.sil.org/OFL for Barlow Condensed, https://openfontlicense.org for Cormorant Garamond and
Inter). The full license text is below; this file is inside every exe and in every release zip. The
repository copies are in `src/BannerlordCoopLauncher/ManagerLook/Fonts`. Inter is a trademark of rsms. The
fonts are not sold on their own.

```
Copyright 2017 The Barlow Project Authors (https://github.com/jpt/barlow)
Copyright 2015 The Cormorant Project Authors (github.com/CatharsisFonts/Cormorant)
Copyright 2016 The Inter Project Authors (https://github.com/rsms/inter)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

## Bannerlord Coop logo (Coodsz Coop Client Launcher only)

- The logo at the top of the sidebar is the Bannerlord Coop logo and belongs to the Bannerlord Coop team.
