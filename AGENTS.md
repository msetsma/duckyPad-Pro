# duckyPad Pro firmware fork: agent rules

This is fork `msetsma/duckyPad-Pro` (ESP32-S3, ESP-IDF). The plan for every fork change, the capability bytes and the version scheme is [`doc/fork_plan.md`](doc/fork_plan.md); read it before you change firmware. The roadmap and the F/B IDs live in the Configurator: [`docs/roadmap.md`](https://github.com/msetsma/duckyPad-Configurator/blob/master/docs/roadmap.md) and [`docs/tech-debt.md`](https://github.com/msetsma/duckyPad-Configurator/blob/master/docs/tech-debt.md).

## Fork rules

- Push to `origin` only. Never push to `upstream`, and never open PRs or issues on `dekuNukem/duckyPad-Pro`.
- The `gh` default repo is `msetsma/duckyPad-Pro`. Still pass `--repo msetsma/duckyPad-Pro` to `gh pr create`.
- Most of the tree is upstream's. Keep fork changes small and list each one in `doc/fork_plan.md`, so a rebase onto upstream stays cheap.
- Sync with upstream only when upstream moves.
- Cite the Configurator's F/B IDs (for example F14, F3, F17) in commits and PRs.

## Version and build

- Version (owner decision 2026-12-10, revised; fork_plan section 3): the fork numbers its own versions and does not follow upstream's. The first build that sets the fork API byte (host byte 21) is 1.0.0. Never add a suffix: the version is three bytes on the wire (`fw_version_*` in `firmware/dpp_fw/main/main.c`).
- Bump the patch for every fork build that ships, the minor for a new capability bit, the major only with a new fork API version. The Configurator tells a fork build by byte 21, not by its version (`fw_window.check_device`), so its window (`fw_window.FW_WINDOWS`) does not apply to it. A build that leaves byte 21 at 0 must keep a version inside that window (3.0.0 to 3.10.0). Raising byte 21 needs a Configurator PR that raises `fw_window.FORK_API_MAX`.
- Build with `espressif/idf:v5.3` as fork_plan section 2 says. Name the image `DPP_FW_<major>.<minor>.<patch>_<crc32>.bin`, as `firmware/make_fw.py` does.

## Contracts with other repos

Cite other repos by GitHub URL and branch, never by local path.

- **HID protocol** with [msetsma/duckyPad-Configurator](https://github.com/msetsma/duckyPad-Configurator) `master`: the opcode numbers in `firmware/dpp_fw/main/hid_task.h`, the info-reply byte layout (`hid_task.c`), capability bits (host byte 20) and fork API version (host byte 21).
  - A change here needs a matching Configurator PR (its `hid_common` / `hid_op` and their tests).
  - Stock firmware (bytes 20-21 = 0) must keep working in the Configurator.
  - The firmware side lands first.
- **Bytecode VM** (`ds_vm.c` / `ds_vm.h`: opcode defines, instruction lengths, memory map; `dsvm_version` in `main.c`) with the compiler [msetsma/DuckStack](https://github.com/msetsma/DuckStack) branch `release/2.0`.
  - The VM leads. Its opcode tables must equal the compiler's generated C tables.
  - The fork plan does not touch the VM. Keep it that way unless the task says otherwise.
- **Firmware file name and SD card layout** (`DPP_FW_*.bin`, `DPP_FW_AUTO`, read by `fw_update_check` in `shared.c`) with the Configurator's `flash` command ([`docs/firmware-update.md`](https://github.com/msetsma/duckyPad-Configurator/blob/master/docs/firmware-update.md)).

## Hardware

- Never flash a pad from this repo, and never run upstream's `firmware/flash_fw.py` (it hard-codes another machine's paths).
- Flash only through the Configurator CLI: `uv run python -m dpconfig.entrypoints.cli flash --file <bin>`. It takes the shared one-core lock. `--dry-run` is free.
- Never flash or reboot the owner's Pro unless the task says so.
