# Handoff: Web Flasher support for the Waveshare ESP32-C5-Zero

**Status:** not started — this document is the plan.
**Prerequisite (merged or under review):** the C5-Zero board variant itself — draft PR [kaack/SlapRF#3](https://github.com/kaack/SlapRF/pull/3) from `kyoukaya:feat/esp32-c5-zero` (squashed commit adds `firmware/components/slaprf_board/`, `-Board c5-zero` build support, docs). Land or base this follow-up on top of it.

## Goal

Make the browser WebSerial flasher (and the images embedded in the desktop / Android / iOS clients) able to flash the Waveshare ESP32-C5-Zero, next to the XIAO. Today the flasher is XIAO-only.

**Non-goals:** firmware changes (`firmware/` needs nothing — both ESP32-C5 boards run identical chip-level images, and the `SLAPRF02` patching flow in Go and TS is board-agnostic); CI building new firmware kinds beyond the two existing c5-zero images.

## How image serving works today (verified)

- `internal/firmware/firmware.go` defines the image names: `ImageName = "slaprf-xiao-c5.bin"`, `BLEImageName = "slaprf-xiao-c5-ble.bin"`, `PoEBridgeImageName = "slaprf-p4-poe-bridge.bin"`, and a slice (≈ line 57) enumerating them.
- `cmd/build-web/main.go` (≈ lines 44-75) copies each image into the site's `firmware/` dir:
  - USB image: required — falls back to a synthetic placeholder (`firmware.SyntheticBase()`) so a clean checkout compiles.
  - BLE + PoE images: **optional** — copied only when built; the UI disables the option when a `HEAD` probe fails.
- The web flasher (`web/src/services/esp_flasher.ts`) hardcodes the XIAO names: `FIRMWARE_IMAGE_URL` / `FIRMWARE_IMAGE_NAME` (≈ line 95-101) and `FIRMWARE_BLE_IMAGE_NAME`; entry point `flashXiaoC5OverWebSerial`. It fetches the image, reads/patches the 160-byte `SLAPRF02` block (keeps the board's fingerprint if it answers), recomputes checksum + SHA-256, flashes at `0x10000`.
- `web/src/widgets/TimerFlasher.ts` renders the flash options; it already handles the "BLE image missing" case via the `HEAD` probe.
- Desktop (`cmd/slaprf/site`), Android (`cmd/slaprf-android/site`), and iOS (`cmd/slaprf-ios/site`) embed the built site, so anything `cmd/build-web` copies ships in all clients automatically.

## Work items

1. **`internal/firmware/firmware.go`** — add `C5ZeroImageName = "slaprf-c5-zero.bin"` and `C5ZeroBLEImageName = "slaprf-c5-zero-ble.bin"`; extend the image-name slice. Keep XIAO names untouched.
2. **`cmd/build-web/main.go`** — copy the two c5-zero images with the same optional pattern as BLE/PoE (log "not built" when absent; no placeholder).
3. **`web/src/services/esp_flasher.ts`** — parameterize the image URL/name by a board id (`"xiao-c5" | "c5-zero"`; default `xiao-c5`). Naming: prefer a rename away from `flashXiaoC5OverWebSerial` (e.g. `flashOverWebSerial(board, ...)`) or a small `firmwareImageFor(board, link)` helper.
4. **`web/src/widgets/TimerFlasher.ts`** — board picker (XIAO default, C5-Zero), persisted like the other flasher selections; run the existing `HEAD` availability probe per selected board and disable missing images with the existing tooltip pattern.
5. **Tests** — `web/src/__tests__/flasher_hub_link.test.ts` asserts the XIAO names/URLs; `persistence_and_services.test.ts` builds a flashed filename. Extend for the board dimension (xiao expectations must not change).
6. **CI**:
   - `.github/workflows/firmware.yml`: also build both c5-zero images (the projects are the same `firmware/slaprf` + `firmware/slaprf_ble`; configure with `idf.py -DSLAPRF_BOARD=c5-zero -B build-c5-zero`, merge to `slaprf-c5-zero.bin` / `slaprf-c5-zero-ble.bin`) and upload artifacts `firmware-c5-zero` / `firmware-c5-zero-ble`.
   - `.github/workflows/pages.yml` (≈ lines 51-66): download those artifacts into `web/firmware/` alongside the others so the published flasher carries them.
7. **`.gitignore`** — `web/firmware/*.bin` is ignored; only `slaprf-xiao-c5.bin` is force-tracked. Do **not** force-track the c5-zero bins (CI-built, large); keep them out of git.
8. **Docs** — `firmware/README.md` (Supported Boards / board-variant section) and the `esp32c5-firmware-build` skill's Supported Boards table both currently say "not in CI or the web flasher" — update both. Check whether the docs-site flashing page duplicates the image list.

## Guardrails (repo-wide, see AGENTS.md)

- Running `cmd/build-web` (directly or via `cmd/build-portable`) stamps a build timestamp into `internal/api/generated/version.json` — revert that file before committing unless the version really changed: `git checkout -- internal/api/generated/version.json`.
- Never delete `cmd/slaprf{,-android,-ios}/site/.keep` (the `//go:embed all:site` placeholder).
- Conventional Commits; compile + `go test ./...` (and the web tests) locally before pushing; stage explicit paths.

## Bench environment (this machine, Windows)

- ESP-IDF v5.5.1 at `C:\esp\esp-idf`, tools at `C:\esp\tools` (`idf5.5_py3.12_env`); firmware build/flash: `firmware\tools\build_local.ps1 -Board c5-zero -FlashPort COM17` (BLE: `build_local_ble.ps1`). The scripts unset `MSYSTEM` (its presence makes `idf.py` a silent no-op).
- A real Waveshare ESP32-C5-Zero rev 1.0 is on the desk (COM17, MAC `38:44:BE:0D:43:0C`), currently running the BLE Hub image, paired to the Windows client; reflash to the USB image with the command above. On weak USB ports it resets in a brownout loop once the radio TXs at +20 dBm — use a strong port (by design, not a firmware bug).
- Android toolchain installed at `~/.slaprf/android-toolchain` (JDK 17, SDK 35, NDK 27.2); `go run ./cmd/build-android` produces `dist/slaprf-android.apk`.

## Acceptance criteria

- The flasher page offers XIAO (default) and C5-Zero; selecting C5-Zero flashes `slaprf-c5-zero[-ble].bin` end-to-end from the browser with the board's fingerprint preserved.
- XIAO flow byte-identical to today (names, URLs, behavior); web tests updated and green.
- CI green: firmware.yml builds all four esp32c5 images; the published site serves them.
- Desktop/Android clients still compile with the larger embedded site; `go test ./...` green.
