# Motorlogik installers

Windows installers for Motorlogik, free map editors for Bosch engine computers in VAG cars. One app per ECU family:

| App | For | Release |
|---|---|---|
| Motorlogik EDC15 | Bosch EDC15 TDI (EDC15P/P+, EDC15V/VM) | [edc15-v0.1.0](https://github.com/pedrogbranco/motorlogik-releases/releases/tag/edc15-v0.1.0) |
| Motorlogik M3.8 | Bosch Motronic M3.8.x and M5.x petrol | [m38-v0.1.0](https://github.com/pedrogbranco/motorlogik-releases/releases/tag/m38-v0.1.0) |
| Motorlogik EDC16 | Bosch EDC16 TDI (U1, U31, U34, CP34) | [edc16-v0.1.0](https://github.com/pedrogbranco/motorlogik-releases/releases/tag/edc16-v0.1.0) |
| Motorlogik MED9 | Bosch MED9.1 and MED9.5 TFSI/FSI petrol | [med9-v0.1.0](https://github.com/pedrogbranco/motorlogik-releases/releases/tag/med9-v0.1.0) |
| ME7 AI | Bosch ME7.5 petrol | [me7-ai-releases](https://github.com/pedrogbranco/me7-ai-releases/releases) |

Site: https://me7ai.pedrobranco.pt

**Test versions. Use them at your own risk.** Tuning can damage an engine. Keep a full read of your original, try changes on a bench ECU first, and check every file in a second tool before you flash it. Only ME7 fixes checksums; the other apps save files with their old checksums, so correct them with a checksum tool for that ECU before flashing. Emissions changes can make a car illegal on public roads.

Windows 10 and 11, 64-bit. The installers aren't code-signed yet, so Windows SmartScreen asks once: choose More info, then Run anyway.

Free software under the GNU GPL 3.0, with no warranty. Source code: https://github.com/pedrogbranco/motorlogik Not affiliated with Bosch, Audi, Volkswagen or Porsche.
