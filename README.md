# Motorlogik installers

> **Moved.** New releases are published with the source code, at **https://github.com/pedrogbranco/motorlogik/releases**. Get the newest Motorlogik Setup there. This repo is archived: its files stay here, so older downloads and Setup 0.1.3 keep working.

Windows installers and Mac apps for Motorlogik, free map editors for Bosch engine computers in VAG cars.

**Easiest: [Motorlogik Setup](https://github.com/pedrogbranco/motorlogik-releases/releases/download/setup-v0.1.3/Motorlogik-Setup-0.1.3.exe)** (200 KB). Tick the tools you want; it downloads each one from here, checks its SHA-256 and installs it.

Or download one app per ECU family:

| App | For | Release |
|---|---|---|
| Motorlogik ME7 | Bosch ME7.5 petrol | [me7-v0.1.8](https://github.com/pedrogbranco/motorlogik-releases/releases/tag/me7-v0.1.8) |
| Motorlogik EDC15 | Bosch EDC15 TDI (EDC15P/P+, EDC15V/VM) | [edc15-v0.1.2](https://github.com/pedrogbranco/motorlogik-releases/releases/tag/edc15-v0.1.2) |
| Motorlogik M3.8 | Bosch Motronic M3.8.x and M5.x petrol | [m38-v0.1.2](https://github.com/pedrogbranco/motorlogik-releases/releases/tag/m38-v0.1.2) |
| Motorlogik EDC16 | Bosch EDC16 TDI (U1, U31, U34, CP34) | [edc16-v0.1.2](https://github.com/pedrogbranco/motorlogik-releases/releases/tag/edc16-v0.1.2) |
| Motorlogik MED9 | Bosch MED9.1 and MED9.5 TFSI/FSI petrol | [med9-v0.1.2](https://github.com/pedrogbranco/motorlogik-releases/releases/tag/med9-v0.1.2) |

Site: https://motorlogik.pedrobranco.pt

Maps for more software: [community definitions](https://github.com/pedrogbranco/motorlogik-definitions), shared by users and never checked. Share your own from the app (Share this definition) or with an AI (the prepare_definition MCP tool).

**Test versions. Use them at your own risk.** Tuning can damage an engine. Keep a full read of your original, try changes on a bench ECU first, and check every file in a second tool before you flash it. Only ME7 fixes checksums; the other apps save files with their old checksums, so correct them with a checksum tool for that ECU before flashing. Emissions changes can make a car illegal on public roads.

Windows 10 and 11, 64-bit. The installers aren't code-signed yet, so Windows SmartScreen asks once: choose More info, then Run anyway. On a Mac with Apple silicon (M1 or newer), download the tool's .dmg from its release, open it and drag the app to Applications; the apps aren't signed by Apple yet, so the first time choose Open Anyway in System Settings, Privacy & Security. Setup is for Windows only.

Free software under the GNU GPL 3.0, with no warranty. Source code: https://github.com/pedrogbranco/motorlogik Not affiliated with Bosch, Audi, Volkswagen or Porsche.
