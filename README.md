# Aika Online - clean Delphi server

Clean Delphi source tree of an Aika Online game server (`AikaServer`) with its
data files, precompiled DCUs and example configuration.

## Layout

- `AikaServer.dpr` / `AikaServer.dproj` - game server
- `Src/` - Delphi units (connections, packet handlers, data, forms)
- `Data/` - server data (items, skills, quests, dialogs, NPCs)
- `DCUs64/` - precompiled units (Win64)
- `AikaServer.ini` - example configuration

## Build

Open `AikaServer.dproj` in RAD Studio (Win64 target).

## Configuration

Copy `AikaServer.ini` and fill in your MySQL credentials. In this published copy
the original database passwords, payment-gateway tokens and workstation names
were replaced with `CHANGE_ME` / `WORKSTATION`.

## Notes

- The original `mycert.pem` private key was deliberately excluded.
- `Data/Dialog.bin` (53.8 MB) and `AikaServer.rsm` (46 MB) are stored with
  Git LFS. Run `git lfs install` before cloning, or download them from the
  GitHub web interface.

## License / provenance

Based on the upstream project
[rootIV/AikaServer-Delphi](https://github.com/rootIV/AikaServer-Delphi).
No license was declared by the original authors; this copy is redistributed
for reference only. See [NOTICE.md](NOTICE.md).
