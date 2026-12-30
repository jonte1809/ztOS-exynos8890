# AGENTS.md — ztOS port for the Galaxy S7 edge (SM-G935F, hero2lte)

Working notes for agents working in this repository (`/mnt/hdd/Projects/ztOSS7E`).
Keep this file short, current and useful: **update it after every user message
and every change that alters state, commands, paths or findings.**

The user switches between AI agents (Antigravity, OpenCode) and does not want to
start from scratch, so this file must stay **self-contained and tool-agnostic**:
record state, verified facts, exact commands, environment paths and next steps
here rather than relying on one agent's chat memory.

## Handoff — resume here (last updated 2026-12-30)

- **Goal:** verified ztOS port for Galaxy S7 edge (SM-G935F, Exynos `hero2lte`)
  in this repo, based on `jonte1809/ztOS` branch `samsung-hero2lte`, plus
  improvements; commit and push when verified.
- **Done and verified:**
  - Kernel + boot image built from scratch with 49 patches (2026-12-30 patch
    0049 flashed + live-verified) and stock `G935FXXU8EVH3` DTBH:
    `out/ztos-hero2lte-boot.img` 31,787,008 B, sha256
    `129f8b1258ffa68b244d3c95dc9f7c6f09caed972613eed9553a038d56a576cf`
    (details below).
  - New cleanup patch `0036` (untracked, removes reverted VPP code, fixes
    warnings); docs updated (`README.md`, device `README.md`, `installer/README.md`,
    `build-boot.sh`); herolte blog findings added to device `README.md`.
  - Tools/caches migrated from volatile `/tmp/opencode` to persistent
    `/mnt/hdd/tmp/opencode`; builds in `/mnt/hdd/ztos-cache`.
  - Git/gh logged in as `jonte1809`; local git identity set; origin
    `https://github.com/jonte1809/ztOS.git`.
- **System image build: verified.** `installer/ztos build --target hero2lte`
  exited 0 on 2026-12-27 (18.5+ min in qemu chroot; log
  `/mnt/hdd/ztos-cache/ztos-system-build.log` ends with `EXIT=0`; result
  `/mnt/hdd/ztos-cache/ztos-work/hero2lte/root.img` ~5.3 GB ext4, modules at
  `root/usr/lib/modules/7.3.0-ztos-hero2lte`, systemd present). Built with the
  pre-move `/tmp/opencode` wrapper; do not need to re-run unless changing inputs.
- **TWRP zip: verified.** `make-zip.sh` exited 0 on 2026-12-27 (log
  `/mnt/hdd/ztos-cache/make-zip.log`) -> `out/ztOS-hero2lte-0.2.3-BETA-1.3-20261227.zip`,
  1,562,588,266 bytes (1,490 MiB), sha256
  `128199afbf42ed6966540bbab51859cd72fab4eda1ef154e031afc19df50bc9f` (also
  `.sha256`). Verified with Python `zipfile` (`testzip()` None, 8 stored
  non-ZIP64 entries): `META-INF/.../update-binary` + `updater-script`,
  `ztos/boot.img` (31,787,008 B, sha256 `64323ac1...` matching
  `out/ztos-hero2lte-boot.img`), `ztos/build-info`
  (`ZTOS_VERSION="0.2.3-BETA-1.3"`, `BUILD_DATE=20261227`,
  `KERNEL_VERSION="7.3.0-ztos-hero2lte"`, `ZTOS_USER="ztos"`), `ztos/busybox`,
  `ztos/caps.txt` (4 files with capabilities), `ztos/rootfs.tar.xz`
  (1,529,678,692 B, sha256
  `079b61ab98693829f87e5d3a30abc719015016a95bd1cde9a5d0c0551332b3b8`),
  `ztos/sha256sums`. `out/` is git-ignored (artifacts stay local).
- **Cleanup done:** old `/tmp/opencode` copy deleted; all tools now only under
  `/mnt/hdd/tmp/opencode`. `AGENTS.md` and docs updated with the verified
  system/zip results. Work committed and pushed to `origin/samsung-hero2lte`
  (see git log for the exact commit).
- **Physical phone attached (2026-12-27):** a hero2lte (adb serial
  `988627464c444d585a`, TWRP, `product:Galaxy_S7_Edge device:hero2lte`) is in
  **sideload mode** (`adb devices` shows `sideload usb:3-3`) — superseded below:
  flashing succeeded 2026-12-27/28 (see "Flashed + booted successfully"). User asked to
  flash the built zip: `adb sideload out/ztOS-hero2lte-0.2.3-BETA-1.3-20261227.zip`
  (installer formats USERDATA, flashes BOOT, leaves RECOVERY/EFS; then Reboot ->
  System). Record flash result and any boot/ssh/touch/GPU observations here.
  After flashing, the phone can be reached over USB NCM at `172.16.42.1` (user
  `ztos`, password `ztos`, ssh key `/mnt/hdd/tmp/opencode/ztos-test-key`).
- **Possible next work (not requested yet):**
  - **Flashed + booted successfully 2026-12-27/28 (physical SM-G935F, serial
    `988627464c444d585a`):** `adb sideload
    out/ztOS-hero2lte-0.2.3-BETA-1.3-20261227.zip` exited 0 (~2x transfer, host
    log `/mnt/hdd/ztos-cache/flash.log`); TWRP `/tmp/recovery.log`: ztOS
    0.2.3-BETA-1.3, built 20261227, kernel 7.3.0-ztos-hero2lte; formatted
    `/dev/block/sda18` (USERDATA) -> ext4 `LABEL="ztos-root"`, restored 4/4
    capabilities, flashed BOOT, `Updater process ended with RC=0`, install took
    513 s. Then `adb reboot` -> system booted cleanly. Verified over SSH:
    - kernel `7.3.0-ztos-hero2lte #1 SMP PREEMPT_DYNAMIC Sun Dec 27 23:30:48 CET 2026 aarch64`,
      cmdline `console=tty0 loglevel=7 panic=10 pstore.compress=none log_buf_len=4M clk_ignore_unused pd_ignore_unused regulator_ignore_unused`
    - initramfs log: MUIC on i2c-0 id 0xb5, `control1 0x00 -> 0x09`, `control2 0x3b -> 0x3e`,
      S-Boot boot mode `none`, root `/dev/sda18`, switched to it
    - simpledrm `e2a00000.framebuffer` -> `card0` fb0 `simpledrmdrmfb`
      1440x2560; panfrost `14ac0000.gpu` mali-t880 `clock rate = 240000000`
      (card1/renderD128); input: `gpio-keys` (event0) and `s6sa552` (event1)
    - `usb0` 172.16.42.1/24, sshd up, `greetd` running ztmetro session as
      `ztos` (`/usr/local/bin/ztmetro`, ztoscoru, zrn-pushd, ztos-iald,
      waydroid-container all active); 0 failed systemd units; battery
      max17042 reports 97%, status Unknown (no charger driver).
    - Known log noise (not blocking): `exynos-clkout` probe -22,
      `pstore: no decompression method initialized!`, `ztos-waydroid-images.service`
      failed (image not included), systemd warns no watchdog device, wireplumber
      complains about missing UPower/BlueZ; ztoscoru sudo entry for
      `ztos-waydroid-recover display off` asks for a password.
  - **Host-side USB network setup needed after plugging in:**
    the phone does not run a DHCP server. Create/activate a NetworkManager
    profile once: `nmcli con add type ethernet ifname enp42s0f3u3 con-name
    ztos-usb ipv4.method manual ipv4.addresses 172.16.42.2/24` then `nmcli con up
    ztos-usb` (interface name may change; host gets 172.16.42.2). SSH:
    `ssh -i /mnt/hdd/tmp/opencode/ztos-test-key -o BatchMode=yes -o StrictHostKeyChecking=no
    -o UserKnownHostsFile=/dev/null ztos@172.16.42.1`. The profile `ztos-usb`
    (bound to `enp42s0f3u3`, the phone gadget) exists in NetworkManager.
    **Never guess the ifname:** on 2026-12-28 a `ztos-usb2` profile was
    created for `enp39s0` assuming it was the phone — it is the user's real
    LAN ethernet (DHCP 192.168.5.108/23 via "Kabelgebundene Verbindung 1").
    It was deleted and the original profile re-activated same day; phone
    reachability + LAN gateway verified. Identify the phone iface by USB
    VID/PID or MAC (enp42s0f3u3*) before binding any profile.
  - **Hardware issue (2026-12-28, physical SM-G935F):** boots but shows white
    horizontal artifacts at top of screen, then ~30 s after boot artifacts worsen
    and panel freezes (SSH stays alive; ztmetro/greetd still running). User
    confirmed reproducible after reboot ("exactly the same artifacting"); screen
    can remain frozen on one frame for 15+ min while system stays responsive over SSH.
    - **Timing:** kernel `[31.82s] exynos8890-decon-vclk ... VCLK 42000000 Hz, 6 frames in 100 ms`
      matches `samsung,switch-delay-ms = <30000>` in hero2lte DT. DECON/DSIM keep
      running (60 frames/s, line counter wraps) and panel watchdog does NOT trip
      (it watches DECON frame ID). No panic/oops.
    - **Live register state (after freeze, via `/dev/mem` tools on phone):**
      DSIM `INTSRC=0x01080000` (bit24 FRAME_DONE + bit19 HSYNC_TOUT; bit19 stays
      after clearing FRAME_DONE) and DECON `INT_PENDING=0x01001100` includes bit8
      (FIFO_LEVEL/underrun). `HW_SW_TRIG_CONTROL=0x1010`, `DISPIF_CONTROL=0x01000017`
      (FREE_RUN_EN), VCLK mux chain reports 42 MHz.
    - **Scanout RAM is clean:** dumped `/dev/mem` physical `0xe2a00000` (1440x2560
      ARGB8888, 14,745,600 B) to `/mnt/hdd/tmp/opencode/scanout1.bin` and rendered
      `scanout1_small.png` — image is clean, no white bars. => artifacts/freeze are
      DECON/DSIM/panel transmission/timing issues, not panfrost/simpledrm rendering.
    - **Downstream refs checked (cloned sparse under `/mnt/hdd/tmp/opencode/refs/`):**
      `boloaimer/HeroGrace-kernel` (3.18, `drivers/video/fbdev/exynos/decon_8890`,
      `drivers/bts`, clk/dts) and `lvd3767/android_kernel_samsung_universal8890` (4.4).
      Downstream programs DECON internal VCLK/ECLK dividers, porch/underrun scheme,
      freerun/update_req, and sets clocks (dpll/vclk_leaf/eclk 42/42/168, DISP DFS 400);
      trigger uses HW_TRIG_EN bit4 path (mainline currently `0x1010` has bit12+bit4).
      Downstream VPP/IDMA exists (`vpp/`) but our simpledrm copies into S-Boot scanout.
    - **Debug/fix plan (historical, superseded by tests A–F below):** (A) build test boot with `samsung,switch-delay-ms`
      set very large to confirm freeze is tied to live VCLK mux switch vs artifacts at 30 Hz;
      (B) if tied to switch, align DECON/clock init with downstream (internal dividers,
      underrun scheme, porch, proper stop/reset/clock ordering around switch, trigger bits)
      and/or avoid live mux switch; (C) if artifacts persist, implement proper double
      buffering (DECON window base update / VPP shadow) instead of in-place copy.
    - **User context (2026-12-28):** friend Eylem U made Eylem ROM v1.0 (S23 FE / One UI
      8.5 B2 port for S7/S7E/N7/N7FE): https://xdaforums.com/t/eylem-rom-v1-0-s23-fe-port-one-ui-8-5-b2-for-galaxy-s7-s7e-n7-n7fe.4808790/
      — reports using CPU freqs M1 quad 2392,2496,2600,2704,2808,2912,3016 MHz and
      A53 little 1690,1794,1898,1976 MHz (downstream/overclock reference, not applied here).
  - Potential follow-ups: hardware test real display/GPU rendering, touch,
    screen off/brightness; try GPU intermediate rates/voltage or OPP/DVFS;
    BCM4359 Wi-Fi would need Exynos 8890 PCIe host + brcmfmac; real DECON
    display driver; charger driver; serial-console debugging aid.
- **Open limitation:** builds and basic flash/boot/ssh are now hardware-verified
  on this SM-G935F; other hardware claims still need checking on the phone.
- **Remaining artifacts after test L:** top-of-screen motion artifacts are more
  transparent at ~50-60 Hz but still present. GPU has been at 650 MHz / 800 mV BUCK6
  since test B; downclocking to 240 MHz (stock) or adjusting BUCK6 voltage may
  further reduce these FIFO-under-run–style artifacts. Debugfs and devicetree
  write access are permission‑denied on the running phone; a new kernel build
  with the GPU clock set via `cmu_g3d` clock-controller would be required to test
  this hypothesis.

## What this is

- ztOS port for the Exynos 8890 Galaxy S7 edge (`hero2lte`, SM-G935F; SM-G935FD
  probably identical, untested). Snapdragon S7 edge models (SM-G935U/V/T, G9350)
  are **excluded** and cannot use any of this.
- Based on `jonte1809/ztOS` branch `samsung-hero2lte` (base commit `2e4b414`),
  which merges `homecharlygit/ztOS` S8+ (`dream2lte`) tooling/tree and upstream
  `Zerone-Laboratories/ztOS`.
- Repo documentation:
  - `devices/samsung-hero2lte/README.md` — device layer, all 49 patches, build/install steps, hardware state.
  - `README.md` — top-level ztOS README, has a Galaxy S7 edge section.
  - `installer/README.md` — installer/build documentation incl. hero2lte.
- No physical S7 edge is attached to this machine. Never claim hardware
  verification from a build. Hardware behaviour described in docs/README comes
  from the earlier fork work; only the build outputs below are verified here.

## Rules / conventions

1. **Maintain `AGENTS.md` after every user message** (and after work that
   changes the repo/build state): update status, paths, commands, findings.
2. **Never rewrite existing kernel patches.** The series in
   `devices/samsung-hero2lte/kernel/patches/` is append-only in spirit; fixes
   go into a new numbered patch (e.g. `0036-...patch`). `build-boot.sh` hashes
   `patches/*.patch` into `$BUILD_DIR/linux.stamp` and refuses to reuse a tree
   built from a different series — delete `$BUILD_DIR/linux` (and `out`/`modules`)
   or use a fresh `BUILD_DIR` when the series changes.
3. Patch authorship is kept (original 36: 13 Ivaylo Ivanov / 23 homecharlygit;
   0036 is homecharlygit cleanup of 0032–0035; 0037–0048 added locally
   2026-12-28, 0049 added 2026-12-30, total 49). Base is mainline
   `a804c5742bff224d4cb4d25dd383554d598be32b` (Linux 7.3, start of 7.4 merge
   window; same base as dream2lte).
4. When changing the patch series or build, update: `devices/samsung-hero2lte/README.md`
   (patch list + counts), `README.md` (section/highlights), `installer/README.md`
   (patch count summary), this file, and the `Note that was re-run...` paragraphs
   only with facts from an actual run.
5. Do not edit `build-boot.sh` while it is executing: bash reads scripts by
   byte offset and edited lines corrupt the running script (this caused a bogus
   `sk: Kommando nicht gefunden` once).
6. Nothing in `build-boot.sh` / `make-zip.sh` flashes a phone. Do not attempt
   to flash anything.
7. Keep repo `out/` artifacts unless explicitly told otherwise; they are the
   verified deliverables.

## Current status (2026-12-27)

- Branch `samsung-hero2lte` pushed to `origin/samsung-hero2lte` (`bc479b1`,
  `412725b` contain the 0036 patch + docs/build-script updates + AGENTS notes).
  (This file is updated after every user message/change; check `git status`.)
- **Kernel/boot image build: verified.** Full `build-boot.sh --dev-recovery`
  with 48 patches (series was 48 at the time; now 49) + stock `G935FXXU8EVH3` boot image succeeded from scratch
  (Linux 7.3.0-ztos-hero2lte, GSI kernel contract passed, zero warnings in
  device files; `-Wmissing-prototypes` warnings fixed by 0036).
  - `out/ztos-hero2lte-boot.img`: 31,787,008 bytes (<= 40 MiB BOOT limit),
    sha256 `64323ac13afb1800ba4b09c3308250a890de01d4ca017946a20e49f0d152064b`
    (also in `.sha256`). `ANDROID!` boot image, page 2048, kernel 31,394,304 B,
    ramdisk 512 B, dt 387,072 B. Its DTBH table is byte-identical to the stock
    `G935FXXU8EVH3` table.
  - Built tree: `/mnt/hdd/ztos-cache/build-hero2lte/linux` (HEAD `591e369a0` = 0042 applied,
    0036 applied via `git am`), `.../out`, `.../modules`, shim build
    `.../shim/shim.bin`; build trace `/mnt/hdd/ztos-cache/xtrace.log`.
- **System build + TWRP zip:** verified (see above); artifacts in `out/` (git-ignored).
- **Hardware:** flashed/booted on real SM-G935F (serial `988627464c444d585a`); SSH over USB NCM works. Display has reproducible artifacts+freeze ~30s after boot (see "Hardware issue").
- **Debug tools on phone** (copied to `/home/ztos/`): `memrw` (r/w /dev/mem), `dsimprobe`, `eintprobe`, `vkey`, `vtouch` (sources in `/mnt/hdd/tmp/opencode/`). Scanout dump: `/mnt/hdd/tmp/opencode/scanout1.bin` (+ rendered png).
- **Reference kernels:** sparse clones at `/mnt/hdd/tmp/opencode/refs/HeroGrace-kernel` (3.18) and `/mnt/hdd/tmp/opencode/refs/android_kernel_samsung_universal8890` (4.4).
- **Test boot A result (2026-12-28, flashed & booted):** NO freeze after 30s+ (system stayed responsive; user confirmed "doesnt freeze anymore"). Artifacts remain: "a bar of artifacts under the status bar".
  Evidence on test A (no mux switch, VCLK still 26 MHz from S-Boot, DISP_PLL 42 MHz unused):
  DSIM `INTSRC=0x01080000` still shows HSYNC_TOUT (bit19) sticky; DECON `INT_PENDING=0x01001000` (VSTATUS+FRAME_DONE) but NO FIFO_LEVEL underrun bit8 (unlike post-switch freeze which had bit8). 30 frames/500ms = 60fps. Clk summary: `mout_disp0_sclk_disp0_decon0_vclk0`/`gout_...` = 26 MHz, `fout_disp_pll` 42 MHz not muxed.
  => **Freeze was caused by the live VCLK mux switch in `exynos8890-decon-vclk.c`.** Baseline artifacts likely from 26 MHz VCLK being too slow for 60 Hz panel timing (HSYNC_TOUT), plus DECON internal dividers/porch/underrun not programmed like downstream.
- **Test boot B (built 2026-12-28, patch 0037):** gated DECON `HW_TRIG_EN` around VCLK mux switch + set GPU to 650 MHz. Flashed/tested: **still froze around ~30 s** (VCLK switch logged at 31.8s, SSH stayed alive). So trigger-gating alone did not make the live mux switch safe; GPU 650 MHz at 800 mV BUCK6 was also suspect (user reported freeze confirms 800 mV too low for 650 MHz on this bin).
- **Test boot B2 (built 2026-12-28, patch 0038):** raised S2MPS16 BUCK6 (VDD_G3D) from 800 mV (0x50) to 900 mV (0x60) in `s2mps11.c` (fixed voltage; no GPU OPP table wired in DT). BUCK6 DT `regulator-max-microvolt` is already 1000000 uV. Artifact: `out/ztos-hero2lte-boot-testB2-buck6-900mv-gpu650.img` (sha256 `8a16fa197a3550f1ad1926fddb08df3e6662c10deb3261764a248161b4078072`). Superseded by test D before flashing (0037+0038 included in D).
- **Test boot C (built 2026-12-28, patch 0039):** does the 42 MHz VCLK mux switch during a panel sleep cycle (display off, sleep in, switch, sleep out, display on) instead of gating HW trigger. GPU 650 MHz / BUCK6 900 mV. Artifact: `out/ztos-hero2lte-boot-testC-sleep-switch-gpu650.img` (sha256 `3f6ad40b17993439f189357d84532e70d49134250db550829abfc8265668d8c4`). **Flashed/tested 2026-12-28: screen goes BLACK at ~30s switch (no longer freezes on a frame) — sleep-cycle switch also fails to recover the panel at 42 MHz. SSH stays alive.**
- **Artifact photo (2026-12-28, test D, user-supplied):** lock screen (wallpaper "07 Monday") renders correctly except a full-width strip of colorful static noise over roughly the first ~70 lines at the very top; below that the image is clean. Random-noise (not shifted/teared image) over the first lines points to FIFO underrun / DSC corruption at frame start (DECON INTPEND bit8 FIFO_LEVEL is indeed set live) and/or the in-place copy racing the scan. Test E (double buffering) is the next experiment; if artifacts persist on E, next suspects are BTS QoS effectiveness under GPU load, PCLK 133 vs downstream 66 MHz, and frame-start VPP/DECON timing (porch vfp=3).
  - **User clarification (2026-12-28): artifacts appear ONLY when something moves at the top; idle screen has no artifacts.** That ties them to top damage-rect copies (status-bar frost strip updates) racing the scan — precisely what test E's double buffering addresses. It also rules out steady-state timing/porch causes (idle frame is clean at the same clocks).
- **Known-good fallback:** test A image (`out/ztos-hero2lte-boot-testA-noswitch-delay.img`, sha256 `864e5c406d5af3580f9d5b7c2b625ae771fb80347381e9e1e6f98eca8e9c1a66`) — 26 MHz VCLK, no switch, no freeze, only top-bar artifacts. Re-flash this if screen is black.
- **Test boot E (built 2026-12-28, patch 0041):** double buffering via VPP base-address flip (live-verified mechanism: writing VPP plane0 base 0x13952074 to fb+15MB made panel go black, restoring brought image back). simpledrm syncs front→back, blits damage into back, flips at transfer end. Artifact: `out/ztos-hero2lte-boot-testE-doublebuffer-gpu650.img` (sha256 `2881f356428f7d128d90fbead434e110f29c0647791a48a22e44e4d0f2fd87a9`). Built only; superseded by F before flashing.
- **Test D panic (2026-12-28, pstore-verified):** at 399 s uptime, while user was interacting ("screen doing weird shit", then reboot to TWRP): `Kernel panic - not syncing: Asynchronous SError Interrupt`, pc=`dsim_dcs` ← `decon_vclk_watch` (kworker). The pre-existing panel watchdog sleep-cycled the panel when the DECON frame counter stalled — including when DECON was off — and DCS writes to the powered-down DSIM raised SError. BOOT still test D after incident (sha verified). Log saved: `/mnt/hdd/tmp/opencode/pstore-dmesg.txt`.
- **Test boot F (built 2026-12-28, patch 0042 = E + watchdog fix):** watchdog only sleep-cycles when DECON line counter shows it is scanning. Artifact: `out/ztos-hero2lte-boot-testF-doublebuffer-watchdogfix-gpu650.img` (sha256 `a096bd6cf2dbb9b7f67ab84ec6a3ae0cc8836992c71bb20ed97e0adfe4070bac`). **Flashed/tested 2026-12-28 from TWRP: booted OK, dmesg `double buffer 14745600 bytes at 0xee500000 (front 0xe2a00000)`, 42 MHz switch clean at 31.7 s, no panic/watchdog spam in first minute. VPP base still read front (0xe2a00000) at idle check (no commits/flips yet?). Artifact verdict pending: user to animate something at top of screen.**
  - **F flaw found (2026-12-28):** VPP base never flipped (`0x13952074` stayed `0xe2a00000` after vkey/vtouch-triggered commits) — the stock-DTB simplefb is I/O-mapped (`fb_addr.is_iomem`), so the plain-memcpy guard fell back to single buffering every commit. Also F rebooted once shortly after (cause unconfirmed; previous-boot pstore tail only showed post-switch line).
- **Test boot G (built 2026-12-28, patch 0043 = F + iomem pre-copy fix):** `memcpy_fromio` front→back sync. Artifact: `out/ztos-hero2lte-boot-testG-doublebuffer-iomemfix.img` (sha256 `379f952576a23dbe8e5d0a17753c0a043f4e5eaa89bb70e544a5d29bfa87dcd0`). **Flashed/tested 2026-12-28: booted OK; VPP base toggles `ee500000`<->`e2a00000` on vkey/vtouch-triggered commits (double buffering active). Artifact verdict pending: user motion test at top of screen.**
  - **G flaw found (2026-12-28):** screen flickered between ztOS frame and the stale S-Boot logo in the scanout buffer on alternate commits (phone itself booted/usable, NOT a reboot loop — user clarified). Cause: back-buffer helper always returned the coherent buffer; when it was displayed, the next frame was written over it and the stale scanout was flipped to.
- **Test boot H (built 2026-12-28, patch 0044 = G + inactive-buffer fix):** copy into whichever buffer is inactive (scanout WC-remapped by DECON driver); pre-copy from the active plain vaddr. Artifact: `out/ztos-hero2lte-boot-testH-doublebuffer-fix2.img` (sha256 `db59289f317ff6ba4c3d1e42597393d9b3f807f14bdd07c9d4755ffc180f19d6`). **Flashed/tested 2026-12-28: booted OK (double buffer alloc + clean switch in dmesg) but UI "super laggy" (user) — full-frame pre-copy through WC mapping + serialized transfer-end wait every commit.**
- **Test boot I (built 2026-12-28, patch 0045 = H + fast sync):** skip pre-copy rows covered by full-width damage; flip without transfer-end wait (VPP pingpong latch). Artifact: `out/ztos-hero2lte-boot-testI-doublebuffer-fast.img` (sha256 `7a03b432d49e3a4e33891e42941574fffb3093bbd999131ed927596eb21c1b02`). **Flashed/tested 2026-12-28: lag better but ~36-45 Hz (user), top artifacts STILL there on motion. "Went black" was idle screen-off (ztmetro log), not a crash. Progress proven insufficient: double buffering alone does not fix artifacts. RAM dump of displayed buffer during animation (scanout-anim.bin, top300 png) is perfectly clean -> transmission-side FIFO starvation at frame start under copy/GPU bursts.**
- **Test boot J (built 2026-12-28, patch 0046 = I + synced buffers):** after each flip, copy damage rects to the other buffer so steady-state commits need no pre-copy. Artifact: `out/ztos-hero2lte-boot-testJ-synced-fast.img` (sha256 `830e0a0c24d7950e55e20328712b393dfb475aab3bb6a3bc92c03b5988bd5720`). **Flashed/tested 2026-12-28: booted OK. Later found black-screen-after-wake bug: after screen off/on cycle DECON halts waiting for panel TE (frame counter frozen, watchdog idle-logging every 544 ms) and J's scanning-guard refused recovery; recovered by reboot. (Earlier "black" reports on I/J were mostly idle screen-off.)**
- **Test boot K (built 2026-12-28, patch 0047 = J + screen-state watchdog):** simpledrm reports connector on/off; watchdog sleep-cycles only while on. Artifact: `out/ztos-hero2lte-boot-testK-screenstate.img` (sha256 `1157e2ae6f40337075c5840dd757adfefa1526a1939f2284450bc2068eaa5e34`). **Flashed/tested 2026-12-28: booted OK; manual POWER toggle off/on via SSH vkey survived (DECON 60 fps after on, no panic/watchdog spam). Lag + top-artifact verdicts from user: ~50 Hz feel, top artifacts STILL on motion, on/off cycle works.**
  - **K-era diagnostics:** porch/VPP QoS/burst/FIFO-size live regs all match downstream exactly; BTS QoS active (disp prio 8/MO/timeout, GPU prio 4). RAM dump during animation clean. Remaining suspect: flip latching mid-scan (wait removed in I).
- **Test boot L (flashed 2026-12-28):** `out/ztos-hero2lte-boot-testL-flipwait.img` (sha256 `ab0ff28e0f02507d40fa8341c511a4a6a2470693021b87f4dd4bfa1f5713d4eb`). **Flashed/tested 2026-12-28: feels like 50-60 Hz, top artifacts are a bit less and more transparent but still there on motion. On/off cycle works.** Lag improved toward 60 Hz; artifacts reduced in visibility but remain during top-area motion, indicating the flip-timing fix helped but a remaining factor (likely GPU bus contention at 650 MHz) still contributes.
- **Live-switch conclusion so far:** three attempts at the 42 MHz switch all break the panel (plain switch = freeze, HW-trigger-gated = freeze/black, sleep-cycle = black). Next attempt must NOT switch blindly again: program DECON/DSIM registers like downstream `decon_reg_init_probe` (internal VCLK/ECLK dividers, underrun scheme, DISPIF porch, `update_req_global`, DSIM HSYNC timeout) and/or verify the correct mux node (`_VCLK0_USER` vs leaf `VCLK0`) before flashing.
  - Live-reg check (test C phone): porch/underrun/freerun/SRAM-share/DSIM-timeout already match downstream (timing0=0x000f0003, ctrl 0x80=0x01000017, DSIM timeout1=0x3f). **Differences:** internal divider regs 0xf4/0xf8 = 0 (downstream writes 0x00030001/0x00010001), trigger 0x70=0x1010, PCLK 133 MHz (downstream table 66 MHz, but downstream `decon_f_set_clocks` has PCLK/ACLK as TODO, so not touched in D). Mux node verified: leaf `CLK_MOUT_DISP0_SCLK_DISP0_DECON0_VCLK0` rate goes 26->42 MHz on switch, correct node.
- **Test boot D (built 2026-12-28, patch 0040):** gated switch + downstream register programming (internal dividers, HOLD_ONLY, freerun, SRAM off, DSIM HSYNC timeout/clear, global shadow updates around mux). Artifact: `out/ztos-hero2lte-boot-testD-regs-gpu650.img` (sha256 `8c84592f57f5d7a22d889948539e3c27499903a9221e0f23afea5b90f7500613`). **Flashed/tested 2026-12-28: switch logged clean (`vclk=00030001 eclk=00010001`), DECON runs 60 fps after switch. Later: user photo showed top-line artifacts on motion (above), and the kernel panicked at 399 s in the watchdog (see F entry).**
- **ztsettings device-info bug (fixed 2026-12-28, source + deployed binary):** Settings showed "1440x2960" and "Exynos 9810" because `ztmetro/settings/ztsettings.c` hardcoded starlte strings. Fixed with runtime detection: SoC name from `/sys/devices/soc0/soc_id` (EXYNOS8890->"Samsung Exynos 8890 (14nm LPP)", 9810 fallback), resolution from `/sys/class/graphics/fb0/virtual_size` (actual 1440x2560 @60 on hero2lte). Rebuilt aarch64 `ztsettings` against system sysroot, deployed to phone `/usr/local/bin/ztsettings` (backup `.bak-s9`) and into `ztos-work/hero2lte/root/usr/local/bin/`. Follow-up same day: fixed the remaining S9 strings too — GPU (Mali-T880 MP12 Midgard, steps 260/338/419/546/650), clusters (Cortex-A53 / M1 Mongoose, freq ranges from cpufreq policy files w/ 8890 stock fallbacks 1690/2600), RAM hub entry (computed from sysinfo, ~4.0 GB), LPDDR4 (not 4X), UFS 2.0, fuel gauge MAX17050, battery info from `charge_full_design`+`health` (3503 mAh, Good on this phone). All via cached `soc_is_exynos8890()` helper; 9810 branches retained for starlte. Rebuilt + redeployed to phone and system root.

## Host build environment (this machine; persistent scratch under `/mnt/hdd/tmp`)

**User preference (set 2026-12-27): never keep temporary/tool files under
`/tmp` — the host `/tmp` is a 16 GB tmpfs wiped on reboot and the user reboots
often. Use `/mnt/hdd/tmp` (tools/caches in `/mnt/hdd/tmp/opencode`, large
builds/caches in `/mnt/hdd/ztos-cache`) so nothing is lost on reboot.**
The tools were migrated from `/tmp/opencode` to `/mnt/hdd/tmp/opencode` (2.6 GB,
copied); the old `/tmp/opencode` copy was left in place only while the
already-running system build (started before the move) used it and should be
deleted once that build finishes. No sudo/nix/docker/podman; unprivileged user
namespaces are available (`/etc/subuid`/`subgid`: `100000:65536`).

Prepared caches/tools (re-create if `/mnt/hdd/tmp/opencode` was wiped):

| What | Path |
|---|---|
| Cross toolchain (aarch64 GCC 14.3.rel1) | `/mnt/hdd/tmp/opencode/toolchain/arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-` |
| Static busybox (aarch64, Alpine 1.36.1) | `/mnt/hdd/tmp/opencode/bbapk/bin/busybox.static` |
| dream2lte-mainline (shim + boot tools, pinned `01355fe5e10c2be963154aeddc28d20fef0e9e12`) | `/mnt/hdd/tmp/opencode/dream2lte-mainline` |
| dtc/fdtput/fdtdump + libfdt | `/mnt/hdd/tmp/opencode/tools/x_dtc/bin` + `LD_LIBRARY_PATH=/mnt/hdd/tmp/opencode/tools/x_dtc/bin` |
| bc | host `bc` (3.x available) |
| mtools + dosfstools (`mcopy`, `mkfs.fat`) | `/mnt/hdd/tmp/opencode/tools/x_apps/usr/bin` |
| qemu-user-static (`qemu-aarch64-static`) | `/mnt/hdd/tmp/opencode/tools/x_qemu-user-static/usr/bin` |
| Stock G935F DBT AP firmware (`G935FXXU8EVH3`/`G935FOXJ8EVH3`) | `/mnt/hdd/ztos-cache/stock-g935f/AP_G935FXXU8EVH3_CL17096628_QB54752625_REV00_user_low_ship_meta.tar.md5`; decompressed BOOT image at `.../BOOT.img` (38,050,080 B) |
| Already downloaded Arch Linux ARM tarball (~790 MB) | `/mnt/hdd/ztos-cache/ztos-work/alarm.tar.gz` |
| Kernel build dir / outputs | `/mnt/hdd/ztos-cache/build-hero2lte` (`linux/`, `out/`, `modules/`, `shim/`) |
| Full-system work dir | `/mnt/hdd/ztos-cache/ztos-work` (`hero2lte/root`, `stage`, `build.log`) |
| Test SSH public key for `--ssh-key` | `/mnt/hdd/tmp/opencode/ztos-test-key.pub` |
| samloader-rs (stock firmware downloads) | `/mnt/hdd/tmp/opencode/samloader-rs/samloader` |
| Wrapper for full system build | `/mnt/hdd/tmp/opencode/run-ztos-system-build.sh` |

Host tools present: `newuidmap`, `bsdtar`, `sfdisk`, `xz`, `python3`,
`mke2fs`, `ssh-keygen`, `unshare`. Missing from default PATH: `bc`, `dtc`,
`fdtput`, `mcopy`, `mkfs.fat` — add the x_* bins (and `LD_LIBRARY_PATH` above)
when invoking scripts.

### Kernel / boot image build

```bash
cd /mnt/hdd/Projects/ztOSS7E
export PATH=/mnt/hdd/tmp/opencode/toolchain/arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu/bin:/mnt/hdd/tmp/opencode/tools/x_apps/usr/bin:/mnt/hdd/tmp/opencode/tools/x_dtc/bin:$PATH
export LD_LIBRARY_PATH=/mnt/hdd/tmp/opencode/tools/x_dtc/bin
BUILD_DIR=/mnt/hdd/ztos-cache/build-hero2lte \
BUSYBOX=/mnt/hdd/tmp/opencode/bbapk/bin/busybox.static \
D2L_SRC=/mnt/hdd/tmp/opencode/dream2lte-mainline \
STOCK_BOOT=/mnt/hdd/ztos-cache/stock-g935f/BOOT.img \
CROSS_COMPILE=/mnt/hdd/tmp/opencode/toolchain/arm-gnu-toolchain-14.3.rel1-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu- \
devices/samsung-hero2lte/kernel/build-boot.sh --dev-recovery
```

Produces `out/ztos-hero2lte-boot.img` (+ `.sha256`). Knock-on scripts:
`layer.sh` reads `HERO2LTE_BUILD=/mnt/hdd/ztos-cache/build-hero2lte` to copy
modules into the built root; `make-zip.sh` checks the boot image's `Linux
version` string matches `root/usr/lib/modules/<kver>`.

### Full system build (qemu-aarch64 chroot inside unprivileged user namespaces)

This host has no aarch64 hardware/binfmt in the host namespace, so the build
runs in nested user namespaces with `binfmt_misc` registered for qemu:

- Wrapper: `/mnt/hdd/tmp/opencode/run-ztos-system-build.sh` -> log
  `/mnt/hdd/ztos-cache/ztos-system-build.log`.
- Outer namespace **must** be `/usr/bin/unshare --map-auto --map-root-user --mount`
  (single-uid `-r` fails to unpack the Arch tarball: "Can't set user=1000").
- Inside: mount `binfmt_misc` on `/mnt/hdd/tmp/opencode/binfmt-build`, write register
  line `:qemu-aarch64:M::\x7fELF...:/mnt/hdd/tmp/opencode/tools/x_qemu-user-static/usr/bin/qemu-aarch64-static:OCF`,
  bind-mount it over `/proc/sys/fs/binfmt_misc`, then run
  `./installer/ztos build --target hero2lte --ssh-key /mnt/hdd/tmp/opencode/ztos-test-key.pub`.
- `/mnt/hdd/tmp/opencode/shim-bin/unshare` sits first in PATH and strips `--map-auto`/
  `--map-root-user` for nested `unshare --mount --fork --pid` calls inside the
  build (already root there); all other flags go to `/usr/bin/unshare`.
- PATH includes toolchain, qemu-user-static, x_mtools, x_dosfstools, x_dtc,
  x_bc, shim-bin; env: `ZTOS_WORK=/mnt/hdd/ztos-cache/ztos-work`,
  `HERO2LTE_BUILD=/mnt/hdd/ztos-cache/build-hero2lte`.
- Re-running the wrapper reuses `ztos-work/alarm.tar.gz` and the pacman cache;
  the chroot's package installation/compilation under qemu is slow (tens of
  minutes).
- If the wrapper fails, read the wrapper + `ztos-work/hero2lte/build.log` tail;
  do not mistake `unshare` shim for the outer call (use `/usr/bin/unshare` for
  the outer one).

### TWRP flashable zip

```bash
cd /mnt/hdd/Projects/ztOSS7E
BUSYBOX=/mnt/hdd/tmp/opencode/bbapk/bin/busybox.static \
ZTOS_WORK=/mnt/hdd/ztos-cache/ztos-work \
PATH=/mnt/hdd/tmp/opencode/tools/x_apps/usr/bin:$PATH \
devices/samsung-hero2lte/twrp/make-zip.sh
# -> out/ztOS-hero2lte-<version>-<date>.zip (+ .sha256)
```

Staging happens in `ztos-work/hero2lte/twrp-zip`; the root tarball is > 1.5 GB.
`update-binary` checks the phone is SM-G935F, formats USERDATA, unpacks root there,
flashes BOOT and verifies. Installation docs: TWRP -> Install zip; keep TWRP in
RECOVERY.

## Kernel patch series quick reference (49 patches on mainline 7.3)

Patches live in `devices/samsung-hero2lte/kernel/patches/`. Read the device
README for the full table. Key ones:

- 0001–0013: Ivaylo Ivanov's Exynos 8890 / herolte upstream work from
  patchwork (pinctrl, CMU clocks/PLLs, USB DRD PHY, S2MPS16 MFD/regulators/clk/RTC,
  MCT, device trees; rebased to 7.3; bindings dropped where superseded).
- 0014–0029: ztOS/hero2lte bring-up: S2MPS16 RTC IRQ, regulator node matching,
  hsi2c_1 (MAX77854 MUIC), UFS host/PHY, S6SA552 touchscreen driver,
  simpledrm straight copy + early flip event, hsi2c 400 kHz config, DECON VCLK
  42 MHz + BTS QoS, hero2lte DTS, MAX77854 fuel gauge (max17050 @0x36 hsi2c_1),
  GPU 240 MHz PLL rate (herolte uses 455 MHz).
- 0030: GPU BUCK6 800 mV (B6CTRL3 = 0x50; reset 650 mV);
- 0031: `wmb()` after fb copy;
- 0032–0035: tearing experiments — final state is in-place copy, wait for DECON
  transfer end (line counter `0x13960000 + 0x8c` returns to 0), `wmb()`; EINT
  TE wait removed (black screen); VPP double-buffer reverted;
- 0036 (new, cleanup): drops leftover VPP double-buffering code and dead fields
  from `exynos8890-decon-vclk.c`, `drm_sysfb_helper.h`, `drm_sysfb_modeset.c`,
  `simpledrm.c`; removes unused `vpp` resource/16 MB DMA alloc; caches DECON
  mapping for `exynos8890_decon_wait_transfer_end()`; restores 0031 comment;
  fixes `-Wmissing-prototypes`.
- 0037–0048: display/DECON experiments and fixes (GPU 650 MHz, BUCK6 900 mV,
  VCLK mux switch variants, double buffering via VPP base flip, watchdog
  screen-on/off tracking, flip wait restore). See device README.
- 0049 (2026-12-30, built + flashed + verified): clears both double buffers + resets VPP base in
  `exynos8890_decon_screen_off()` called from `atomic_disable`; panel watchdog
  only recovers a real stall (2x500 ms below 3 frames) instead of sleep-cycling
  healthy 36 fps panels after a wake and leaving them at 0 fps (black).

Patchwork series numbers: 1002186, 1002209, 1012973, 1002211, 1002166.

## Hardware / bring-up facts and leads

- Working per README (from earlier fork work, not testable here): 4x Cortex-A53,
  4 GB RAM, simpledrm on S-Boot framebuffer `0xe2a00000` (1440x2560 ARGB8888,
  60 Hz vblank timer pacing), DECON VCLK 42 MHz (60 Hz after ~30 s settle delay,
  sleep-cycle watchdog), Mali-T880 MP12 via panfrost (GLES 3.1, Mesa 26.3, fixed
  240 MHz, BUCK6 800 mV, no DVFS), S6SA552 touchscreen on hsi2c_7 @0x48 (new
  driver, 400 kHz), S2MPS16 PMIC/RTC, MAX77854 fuel gauge (MAX17050 @0x36 on
  hsi2c_1), keys, microSD, UFS (Toshiba THGBF7G8K4LBATRA 32 GB, HS-G3 rate B,
  one lane), USB gadget after initramfs closes MAX77854 MUIC (id 0xb5, i2c 0x25,
  regs 0x0c/0x0d), reboot to TWRP via PMU INFORM3 `0x105c080c`, ramoops
  `0x92000000`, USB NCM/shell 172.16.42.1 port 23.
- Boot shim retarget (dream2lte-mainline shim copied by `build-boot.sh`):
  `DECON_F_HW_SW_TRIG 0x13960070`, `DECON_TRIG_VAL 0x1010` (= BIT(12)
  TRIG_AUTO_MASK | BIT(4) HW_TRIG_EN for 8890, per Ivaylo's Barebox board
  support), PMU_INFORM2/3 `0x105c0808`/`0x105c080c`; kernel loaded at
  `0x80080000`; BOOT max 40 MiB. Stock DTBH is required by S-Boot (board rev 9).
- Missing: real DECON display driver (brightness/screen off), Wi-Fi, Bluetooth,
  audio, modem, sensors, charger (MAX77854), CPUfreq, GPU DVFS, big cores,
  camera, GPS, NFC, fingerprint, suspend.
- Notes from herolte write-ups (see README section "Notes from the herolte
  (S7 flat) bring-up"): serial console via MAX77854 MUIC with 619 kOhm ID-GND,
  `earlycon=exynos4210,0x14c50000`, console `ttySAC4` (`serial_4` 0x14c50000);
  Mongoose M1 TLB conflict erratum (even at EL2); model string
  `Samsung UNIVERSAL8890`; Barebox second-stage option; herolte GPU 455 MHz
  works there but artifacts on hero2lte -> 240 MHz/800 mV here; Wi-Fi is
  Broadcom BCM4359 on PCIe (`pcie0` 0x157A0000, `pcie1` 0x157B0000,
  `gate_pciewifi0/1`), downstream `bcmdhd4359`, mainline would need Exynos 8890
  PCIe host + brcmfmac.
- Blog sources: https://blog.polynom.me/mainline-hero/ (herolte MUIC/serial,
  DT, BCM4359 downstream) and https://ivoszbg.xyz/blog/linux-random-arm/
  (herolte mainline: Barebox, DECON trigger, TLB erratum, clocks, pinctrl,
  S2MPS16, MMC/SD, S6SA552, GPU).

## Git / upstream references

- **Git/gh auth (set 2026-12-27):** this machine is logged in to GitHub as
  `jonte1809` (`gh auth status` OK). Local identity
  `jonte1809 <135534909+jonte1809@users.noreply.github.com>`.
  Remotes: `origin` = `https://github.com/jonte1809/ztOS.git` (original fork),
  `exynos8890` = `https://github.com/jonte1809/ztOS-exynos8890.git` (published 2026-12-28).
  Current branch `samsung-hero2lte` tracks `exynos8890/samsung-hero2lte`.
- Fork/branch: `jonte1809/ztOS` `samsung-hero2lte` (base `2e4b414`).
- Upstream ztOS: https://github.com/homecharlygit/ztOS/ and
  https://github.com/Zerone-Laboratories/ztOS.
- Published kernel tree: https://github.com/homecharlygit/samsung-hero2lte-mainline.
- dream2lte-mainline (boot shim/tools):
  https://github.com/proshiv85-byte/dream2lte-mainline pinned at
  `01355fe5e10c2be963154aeddc28d20fef0e9e12`.
- Stock firmware download: `/mnt/hdd/tmp/opencode/samloader-rs/samloader download -m
  SM-G935F -r DBT -s ap -d <dir>` (legacy python samloader 403s; samfw.com is
  Cloudflare-blocked).

## Display/DECON analysis (2026-12-30)

Deep-dive performed on the scanout path (simpledrm + exynos8890-decon-vclk).
Key conclusions:

- Artifacts are NOT in framebuffer content (RAM dumps during animation are
  clean); they are DECON FIFO underrun at frame start caused by bus contention
  from memory copies (post-flip damage sync copy / pre-copy) racing DECON's
  early scan of the top lines, plus GPU bus traffic at 650 MHz.
- All downstream-matching settings verified live: BTS QoS (disp prio 8/MO 0x10/
  timeout 0x40, GPU prio 4), porch (timing0 0x000f0003, ctrl 0x80 0x01000017),
  DSIM HSYNC timeout 0x3f, internal dividers 0x00030001/0x00010001. Timing is
  not the cause; contention is.
- Strongest single test: downclock GPU 650 -> 240 MHz (revert 0037's
  assigned-clock-rates) in a new boot image. Also consider deferring/removing
  the post-flip sync copy in drm_sysfb_modeset.c.
- Code risks: `sysfb_buffers_synced` static with no locking; watchdog relies on
  simpledrm reporting connector state (DPMS paths may not); 100 ms busy-wait in
  decon_wait_transfer_end blocks the DRM commit thread.

### Screen off / on symptom (2026-12-30, test-L phone) — fixed in 0049, flashed + verified

User: "the screen doesnt wanna turn off. I press power and it turns off after
30 seconds then doesnt turn back on."

Live-phone evidence (same boot, USB NCM `enp42s0f3u4`, SSH to 172.16.42.1):
- `journalctl` screen timeline: on 00:24:18 → off 00:24:48.8 → on 00:24:51 →
  off 00:25:29.8 → on 00:25:33.6 → off 00:26:33.0 → on 00:26:34.0.
- Kernel dmesg at uptime 162.4 s (00:26:38, 4 s after that wake):
  `panel at 36 frames/s: sleep in and out (1)`, then `0 frames/s` recoveries
  (2)–(8) at ~0.8 s spacing; DECON frame counter stayed 0 and the panel remained
  black. Root cause: `WATCH_MIN_FRAMES = 20` per 500 ms (=40 fps) treated a
  healthy ~36 fps panel as stalled and sleep-cycled it; after the sleep cycle
  it never came back (0 fps) until reboot.
- `ztmetro.log` shows `Waydroid did not confirm screen-off freeze` immediately
  followed by `Turning off` / `screen off` (~20 ms later), because
  `/usr/local/libexec/ztos-waydroid-recover` is absent on hero2lte (layer.sh
  only installs `power.sh`); `power.sh` calls `sudo -n ... recover` and fails
  fast, so the 30 s block is only a theoretical `flock -w 30` risk, not the
  observed cause, but it should still be bounded.
- Screen-off clear bug confirmed by code: `drm_sysfb_plane_helper_atomic_disable`
  only makes sure `sysfb->fb_addr` (S-Boot scanout 0xe2a00000) is black, which
  misses the coherent back buffer when DECON scans it (`front_is_back == true`).

Implemented 2026-12-30 (committed locally; NOT pushed/built/flashed here —
no toolchain or `/mnt/hdd/ztos-cache` in this session):
- `devices/samsung-hero2lte/kernel/patches/0049-...patch`:
  - `exynos8890_decon_screen_off()` clears both `front_buf`/`back_buf`, flips
    VPP base back to `front_dma` (`front_is_back=false`) and updates shadow
    registers; called from `drm_sysfb_plane_helper_atomic_disable`.
  - watchdog: `WATCH_MIN_FRAMES` 20→3, recovers only after 2 consecutive slow
    500 ms checks (`WATCH_STALL_CHECKS`), resets on good frames or screen off.
- `ztmetro/ztmetro.c`: new `run_bounded()` waits max 2 s for
  `ztos-waydroid-power screen-off` (kill process group on timeout) instead of
  synchronous `system()` blocking the compositor up to `flock -w 30`.
- `android/waydroid/power.sh`: exits 0 early when
  `/usr/local/libexec/ztos-waydroid-recover` is not executable (no hero2lte
  Waydroid payload; stops sudo error spam).
- Docs updated: device README patch list/count 49, top-level README, installer
  README, AGENTS.

**2026-12-30 rebuild + flash + live verification (kernel 0049):**
- Rebuilt toolchain/deps from scratch on host: ARM GNU 14.3.rel1 in
  `/mnt/hdd/tmp/opencode/toolchain/...`, static busybox 1.36.1 from Alpine apk
  at `/mnt/hdd/tmp/opencode/bbapk/bin/busybox.static`, dtc/fdtput in
  `/mnt/hdd/tmp/opencode/tools/x_dtc/bin` (+ `LD_LIBRARY_PATH` same dir),
  dosfstools/mtools in `/mnt/hdd/tmp/opencode/tools/x_apps/usr/bin`,
  dream2lte-mainline clone at pinned commit, stock `G935FXXU8EVH3` AP
  downloaded via samloader-rs -> `/mnt/hdd/ztos-cache/stock-g935f/BOOT.img`.
- `build-boot.sh --dev-recovery` with 49 patches, exit 0: boot image 31,787,008 B,
  sha256 `129f8b1258ffa68b244d3c95dc9f7c6f09caed972613eed9553a038d56a576cf`
  (`out/ztos-hero2lte-boot.img`), kernel `7.3.0-ztos-hero2lte`.
- Flashed by writing image directly to `/dev/disk/by-partlabel/BOOT` over SSH
  (phone was running test L) with `dd ... conv=fsync`, readback sha256 matched,
  rebooted (`systemctl reboot`). Booted `#1 SMP PREEMPT_DYNAMIC Wed Dec 30
  01:55:44 CET 2026`; dmesg shows double buffer + `post-switch div vclk=00030001
  eclk=00010001 ctrl=01000017 trig=00001010`, VCLK 42 MHz.
- Verified 3 consecutive POWER off/on cycles via `vkey` (KEY_POWER=116):
  DPMS Off/On + `enabled` transitions, both buffers cleared to 0 at off
  (`memrw rd 0xe2a00000` / `0xee500000`) and restored at on, DECON frame counter
  advances (~23 frames/s idle after wake), ztmetro logs `Turning off`/`screen off`/
  `Modesetting`/`screen on`; `dmesg | grep -c "panel at"` stayed 0 (no watchdog
  sleep-cycle).
- System image rebuilt: first run failed at `pacman -Syu` because
  `linux-firmware-nvidia-20261224-1-any.pkg.tar.xz` download from
  `mirror.archlinuxarm.org` was truncated (96 MB missing). Fixed by fetching
  that package from `https://mirrors.tuna.tsinghua.edu.cn/archlinuxarm/` into
  `/mnt/hdd/ztos-cache/ztos-work/pkg-cache` and setting the chroot
  `/etc/pacman.d/mirrorlist` to Tsinghua / Waterloo / ca.us / mirror.archlinuxarm;
  re-run succeeded in 19.2 min (`STAGE-OK`,
  `/mnt/hdd/ztos-cache/ztos-work/hero2lte/root.img` 10,737,418,240 B).
- Deployed updated `/usr/local/bin/ztmetro` (sha256
  `24879eb25445f978becfb0474ad024e7bf25f4b3a60c39535440b60e090b6c29`) and
  `/usr/local/bin/ztos-waydroid-power` (sha256
  `5ededdcbddc9d35b0b6a2a33b1b4fc461d89dc276b50dfa3dfdc095c6c3f6c63`) to the
  phone via SSH atomic install, rebooted; running ztmetro `/proc/<pid>/exe`
  hash matches, `bash -n` OK. Verified 2 more off/on cycles after the 31.8 s
  VCLK switch: DPMS Off/On, `ztmetro.log` `Waydroid screen-off policy completed`
  then `Turning off` within ~0.45 s, `screen off` 54 ms later, `panel at` log
  count 0.
- Rebuilt TWRP zip (`make-zip.sh`, exit 0): `out/ztOS-hero2lte-0.2.3-BETA-1.3-20261230.zip`,
  1,562,757,722 B, sha256
  `b1cbddcba5719b9a8a584c9c1061fee4b36ef85fd22854541f5ac6d0955d89e8`;
  zip checked with Python: `ztos/boot.img` 31,787,008 B sha256
  `129f8b12...76cf` matches `out/ztos-hero2lte-boot.img`,
  `ztos/rootfs.tar.xz` 1,529,848,604 B sha256
  `724e71fe87bd7e01d7a42516b0b64675b93d3802f7c8f2c96aaab974a9b8e89c`,
  `build-info` `BUILD_DATE=20261230`, 4 capability files.

Host phone network uses NM profile `ztos-usb` on `enp42s0f3u4` (host
172.16.42.2/24); phone reachable with password `ztos`
(`/mnt/hdd/tmp/opencode/askpass.sh` + `setsid -w env SSH_ASKPASS=...`).
