# Fork plan: firmware changes for the duckyPad Configurator

This fork (`msetsma/duckyPad-Pro`, forked from `dekuNukem/duckyPad-Pro` at `a2d6c4e`, firmware 3.3.5) holds the firmware work that the [duckyPad Configurator fork](https://github.com/msetsma/duckyPad-Configurator) needs. The owner maintains the fork and may later offer changes upstream as a pull request; link that pull request here when it exists.

The Configurator's own side of each change (what the app sends, how it detects support) stays in its [roadmap](https://github.com/msetsma/duckyPad-Configurator/blob/master/docs/roadmap.md), rows F14, F3 and F17. This page holds everything that changes the firmware.

Status: plan written 2026-12-10. Only change 1 has code (a draft branch). Nothing from this fork has run on a pad yet.

## 1. Why

Measured on the owner's Pro (Windows 11, firmware 3.3.5, 2026-12-10) with the Configurator's headless `push`:

| Run | Time |
|---|---|
| Two runs, timed start to finish | 21.0 s, 20.7 s |
| Three runs, from the restart command to "Done!" | 19.2 s, 19.5 s, 20.8 s |
| The card already mounted as a drive | 8.2 s |

Of a 20 s run, about 13 s is the wait for the USB drive after the restart into storage mode, 1.3 to 2.2 s the eject, 3 to 4 s the restart back and the profile switch, and under 1 s the compile, plan, backup and copy. The owner finds 20 s too slow (2026-12-10). Every Save restarts the Pro twice because the stock firmware has no HID file commands and cannot reload profiles at runtime. Changes 3 and 4 remove both restarts and the drive wait.

## 2. Building

- **Toolchain:** ESP-IDF v5.3 (the version `firmware/dpp_fw/dependencies.lock` names), free. The simplest route is Espressif's Docker image:

  ```
  docker run --rm -v <fork>/firmware/dpp_fw:/project -w /project espressif/idf:v5.3 idf.py build
  ```

  The app image is `firmware/dpp_fw/build/tusb_hid.bin`. The stock tree builds unchanged (2026-12-10: 864,496 bytes).
- **Windows checkout:** clone with `git config core.autocrlf false`. A CRLF checkout of `managed_components` fails the component manager's hash check ("Some components (espressif/tinyusb) in the managed_components directory were modified"). If that happens, delete the three untracked `managed_components/*/.component_hash` files and build again.
- **File name:** the pad installs only `DPP_FW_<major>.<minor>.<patch>_<crc32>.bin`, where `<crc32>` is the zlib CRC32 of the whole file in lowercase hex without leading zeros (upstream's `firmware/make_fw.py` does this). For example:

  ```
  python -c "import zlib,sys; b=open(sys.argv[1],'rb').read(); print('DPP_FW_3.3.101_%x.bin' % zlib.crc32(b))" build/tusb_hid.bin
  ```

- **Check before flashing:** from the Configurator's `src`, `uv run python -m dpconfig.entrypoints.cli flash --file <path>/DPP_FW_<v>_<crc>.bin --to-card <empty folder> --dry-run --yes` runs every image check (size, ESP32-S3 header, app description, CRC in the name) and writes nothing.
- **Flash:** `... cli flash --file <path> --yes` copies the file to the pad's card over USB storage and restarts it. On stock firmware someone must press a key at "Firmware Found" (change 1 removes that for later installs).
- **Recovery:** the Configurator's `docs/firmware-update.md` section 4 (CRC error, failed install, ROM download mode with `esptool`).

## 3. Version scheme

Owner decision 2026-12-10: keep upstream's major and minor version and count fork builds in the patch number from 101 (`fw_version_patch` in `main/main.c`).

- The first fork build is **3.3.101**, then 3.3.102 and so on. The count never resets. After a rebase onto an upstream 3.4.x the fork goes on as 3.4.101.
- The firmware stores the version as three bytes (0 to 255 each), so a suffix such as `-fork.1` is impossible. A patch of 101 or more marks a fork build, since upstream's patch numbers are small.
- Each build has a new version, so after a flash the info reply proves which build runs.
- 3.3.101 lies inside the Configurator's firmware window for the Pro (3.0.0 to 3.10.0), so the app accepts it with no change.
- Side effects: the Configurator's update check sees 3.3.101 as newer than an upstream 3.3.6, so it offers no upstream update while a fork build runs. Going back to upstream firmware asks "Older firmware" in `flash` (`--yes` accepts).
- Change 2 adds a fork marker to the info reply, so the patch number then only has to count builds.

## 4. Change 1: install a firmware file without the key press

**Problem (from the stock source).** `app_main` (`main/main.c`) calls `fw_update_check()` before `mount_hid_only()`. While the pad shows "Firmware Found" (or "FW File CRC ERROR") its USB is not up at all, and `block_until_anykey` (`main/keypress_task.c`) reads only `switch_event_queue`, which only the key scan fills. No host can answer the prompt, and a pad left at it has no keyboard and no HID until a person presses a key.

**Change.** An empty file `DPP_FW_AUTO` at the card root makes one boot install without the key press:

- `fw_update_check` opens and deletes `/sdcard/DPP_FW_AUTO` first, before it looks for a firmware file, so a stale flag never survives a boot.
- With the flag, "Firmware Found" shows for 3 s and the install starts. Without it, the stock key press is unchanged.
- With the flag, a file whose CRC does not match is shown for 3 s and then deleted, so the next boot does not stop at the CRC prompt.
- `DPP_FW_AUTO` starts with `DPP_FW_` but does not end in `.bin`, so `is_fw_filename` never takes it for firmware.

**Status:** draft on branch [`f17-unattended-install`](https://github.com/msetsma/duckyPad-Pro/tree/f17-unattended-install) (`edd2208`, `main/shared.c` only). It builds; it has not run on a pad. The first install of any fork build still needs one key press, by the owner.

**Configurator side (later):** `flash` writes `DPP_FW_AUTO` next to the firmware file when the pad reports change 2's auto-install bit, or when asked to.

## 5. Change 2: capability bits and a fork marker in the info reply

The info reply (opcode 0, `hid_task.c`) fills bytes 0 to 19 as the host sees them, with the report ID at 0: status 2, version 3 to 5, hardware revision 24 at 6, UUID 7 to 10, current profile 11, sleeping 12, RTC valid 13, UTC offset 14 and 15, time 16 to 19. The firmware's own comment and `hid_tx_buf` indexes count one lower (no report ID), so host byte 20 is `hid_tx_buf[19]`. Bytes 20 to 63 are zero on stock firmware.

Proposal, shared with the 2020 fork ([msetsma/duckyPad `firmware/fork_plan.md`](https://github.com/msetsma/duckyPad/blob/master/firmware/fork_plan.md)), host byte numbers:

| Byte | Meaning |
|---|---|
| 20 | Capability bits. Bit 0: HID file opcodes (change 3). Bit 1: `RELOAD_PROFILES` (change 4). Bit 2: unattended install (change 1). Bit 3: SD listing with MD5 (change 5). Bit 4: LED control (section 9). Bit 5: run a key's macro (section 9). Other bits 0. |
| 21 | Fork API version, 1 for the first fork build that sets byte 20. 0 on stock firmware. |

Stock firmware answers 0 in both, so the Configurator keeps today's USB storage path for it. Pick the layout before change 3 ships, since the app's detection depends on it.

## 6. Change 3: HID file opcodes on the Pro

Give the Pro the 2020's file opcodes with the 2020's report layout, so the Configurator's existing 2020 HID Save path (`sync_exec.apply_ops_hid`, `hid_op.do_hid_fileop`, `hid_op.hid_write_file`) works for the Pro unchanged. Byte numbers as the host sees them, report ID at 0. The 2020 reference is `dekuNukem/duckyPad` `firmware/evo/Src/hid_task.c` (3.0.4).

| Opcode | Name | Request | Reply |
|---|---|---|---|
| 11 | `READ_FILE` | `[2]=11` | `[1]` FatFs result (0 OK), `[2]` chunk length (at most 61; 0 with `[1]=0` is end of file), data at `[3..]` |
| 14 | `OPEN_FILE_FOR_WRITING` | `[2]=14`, `[3..]` path, NUL-terminated | `[2]` result, 0 OK |
| 15 | `WRITE_FILE` | `[1]` length (at most 60), `[2]=15`, `[3..62]` data | `[2]` result |
| 16 | `CLOSE_FILE` | `[2]=16` | `[2]` result |
| 17 | `DELETE_FILE` | `[2]=17`, path | `[2]` result (the 2020 always answers OK) |
| 18 | `CREATE_DIR` | `[2]=18`, path | `[2]` result |
| 19 | `DELETE_DIR` | `[2]=19`, path; recursive | `[2]` result |
| 33 | `OPEN_FILE_FOR_READING` | `[2]=33`, path | `[2]` FatFs result: 0 opened, 4 or 5 no file or path |

Pro specifics to decide in the code:

- **Paths:** the host sends card paths such as `/profile_Main/key1.txt`; the Pro opens them through the VFS under `/sdcard`. Refuse a path with `..`, and a path longer than the report allows.
- **When:** refuse with BUSY while a macro runs (`is_busy`), as the other commands do. File commands must also work before profiles are loaded (`is_profile_load_complete == 0`, which today answers `NO_PROFILE`), so a card with broken profiles can still be fixed.
- **Keys while writing:** the 2020 enters File Access Mode and runs no keys until a reset. The Pro should stop running keys from the first file command until `RELOAD_PROFILES` (change 4) or a reset, so a key press never runs a half-written script.
- **One file open at a time.** Check how the 2020 treats an open while a file is open, and match it.
- **Speed:** 60 bytes per report. Measure a full Save of the owner's card (191 files, mostly small) over HID against the 20 s above; the 2020 path also skips files whose MD5 matches (change 5).

## 7. Change 4: `RELOAD_PROFILES`

A new opcode, proposed 27 (`0x1B`, unused by the Pro's `hid_task.h` at `a2d6c4e`; upstream took 26 for the RTC, so check both upstream firmwares before you fix the number).

- Request `[2]=27`, `[3..]` optional profile name, NUL-terminated (empty: stay on the current profile number if it still exists, else the first).
- The firmware ends File Access Mode, re-reads the settings a Save can change (check which ones `load_settings` reads), rescans the profiles (`scan_profiles`), clears the bytecode cache (`dsb_cache`, `DSB_CACHE_ENTRIES_SIZE` entries keyed by profile and key index, so stale entries would run old bytecode), reloads the keymap and goes to the profile (`goto_profile`), with no restart.
- Reply `[2]`: 0 done, 4 `NO_PROFILE` (no profile on the card), 5 `INVALID_ARG` (no profile with that name).
- Then a Configurator Save on a fork Pro is: the file opcodes for the changed files, then one `RELOAD_PROFILES`. No restart, no USB storage mode, no eject.

## 8. Change 5 (optional): card listing with MD5s

The 2020's `DUMP_SD` (32) streams the card's folders and each file's MD5, so Connect reads only files it does not already hold in a backup. The Configurator already parses it (`dp20_dumpsd`, its `docs/device-protocol.md` section 5). The same opcode on the Pro would let Connect skip USB storage mode too. Lower priority than changes 3 and 4: Connect is less frequent than Save.

## 9. Host-to-pad control (Configurator F3)

Asks from the Configurator's F3 row (a Claude Code hook lights or flashes a key while it waits for the user). Stock state on the Pro: opcode 4 sets one LED until the next background redraw; nothing flashes an LED or runs a macro; a running script can read a global variable the host wrote with opcode 25.

- An LED command that stays until cleared (or for a given time), per key, and a blink pattern.
- A "run the macro of key N in the current profile" command, refused while another runs.
- The 2020's side is in its own fork: [msetsma/duckyPad `firmware/fork_plan.md`](https://github.com/msetsma/duckyPad/blob/master/firmware/fork_plan.md). Use the same opcodes and layouts on both pads.

## 10. Notes from reading the stock source

- `update_firmware` (`main/shared.c`) does not close the file when `esp_ota_end` or `esp_ota_set_boot_partition` fails, and ignores every `esp_ota_write` error but the last. A fix candidate if change 1 touches that code.
- App rollback is off (`CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE` not set): a fork build that does not start needs the ROM download mode to recover. Test a new build on a pad whose card is backed up.
- Bytecode compatibility: `dsvm_version` is 2. The Configurator's compiler pin must keep producing bytecode this firmware runs; none of these changes touch the VM.
- The build's app description holds a git description (`3.1.0-235-g79d93959-dirty` upstream; `1` in a Docker build without the git metadata). Only the file name carries the firmware version.
