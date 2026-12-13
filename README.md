# BanG Dream! Girls Band Party — 120 FPS unlock (Switch) Indev 20161213A

A game-side **120 fps mod** for *バンドリ！ ガールズバンドパーティ！ for Nintendo Switch*
(`010070D01483A000`, Unity 2019.4.26f1 IL2CPP / NVN), packaged for:

* **nx2android** — Mods field (`--mod`) or a `.zip`
* **nxnative** — `DM_PATCHES_EXTRA` / profile `patches.py`
* **Atmosphère** — `exefs_patches` IPS32, for real hardware

It was built from the two NSPs on this machine:

| Version | main build ID (IL2CPP module ID) | NSP |
|---|---|---|
| 1.0.0 | `b4db178a1026ca4782b5c26b236174b6` | `bandori1.0.0.nsp` |
| 2.0.0 (update) | `a66884ce807873458c12a128e60fea6f` | `bandori2.0.0.nsp` |

---
## 0. Non-AI Paragraph
Made with Deepseek v4.1-flash and it did cost me for about 4RMB 
I've tested it with nx2android and  2.0.0, and it works. But for nxnative or atmosphere users, 
the applicable patches are untested and have the possibility to not be working.
Switch Bandori FPS Unlocker © 2026 Anonymous
These game patch and this text are licenced under CC BY-NC-SA 4.0 (https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en)
For nx2android users, go to section 3
For Nxnative users, go to section 4
For Atmosphere users, go to section 5
## 1. What the mod changes

The game calls `UnityEngine.Application.targetFrameRate = 60` in exactly three
managed methods. In AArch64 each site is `mov w0, #0x3c` (`0x52800780`) followed
by a call to `UnityEngine.Application::set_targetFrameRate`:

| Version | Address (`main+`) | Method |
|---|---|---|
| 1.0.0 | `0x1FB5EE4` | `FPSDemo::Start` |
| 1.0.0 | `0x201D128` | `MenuContoller::Awake` |
| 1.0.0 | `0x26EA184` | `InGameDirector::Awake` |
| 2.0.0 | `0x207B0F4` | `FPSDemo::Start` |
| 2.0.0 | `0x22F3FA4` | `InGameDirector::Awake` |
| 2.0.0 | `0x26A5D78` | `MenuContoller::Awake` |

The mod rewrites that instruction to `mov w0, #0x78` (`0x52800F00`), i.e. the
game now requests **120** instead of 60. These are the only call sites of the
setter in the whole binary (found by scanning every `BL` to the IL2CPP wrapper),
so nothing else in the game asks for 60 afterwards.

## 2. Read this before you expect 120: the host's frame clock

nxnative / nx2android *simulate the Switch display*. Their virtual present clock
is **60 Hz by default**, and that clock — not the game — is what paces frames:

* `dm/gfx/nvn/hle_nvn.c` → `present_cfg()`: `g_hz = getenv("DM_PRESENT_HZ") ? atoi(...) : 60;`
* `dm/android/gfx_vk_present.c`: `int mtl_display_hz(void) { return 60; }`
* `present_period()` = `1 / g_hz`; `nvnWindowAcquireTexture` blocks until
  `display slot + present_period`.

There are **two** host clocks, and both default to 60 Hz:

* `DM_PRESENT_HZ` — the present thread / swapchain slot clock (`hle_nvn.c`);
* `DM_VSYNC_HZ` — the `nn::vi::GetDisplayVsyncEvent` clock that Unity's main loop
  actually waits on (`hle_sdk16.c`: `hz = getenv("DM_VSYNC_HZ") ? … : 60`).

So **on a stock Android port (and by default on the Apple host too) the game is
held at 60 fps even with the mod, because Unity blocks on a 60 Hz vsync event.**
You must raise **both** clocks to 120, and turn off the Android adaptive governor
that would step back down to 60:

```
DM_PRESENT_HZ=120
DM_VSYNC_HZ=120
DM_ADAPTIVE_FPS=0
```

Put those three lines in the app's `env.txt` (see §3). The host reads them at
start-up (`front_android.c` → `env_file()`), and the log then prints:

```
env.txt: 3 rows: DM_PRESENT_HZ=120 DM_VSYNC_HZ=120 DM_ADAPTIVE_FPS=0
[nvn] present tick 120 Hz, interval mode ...
vi::GetDisplayVsyncEvent: … signalled by the host at 60 Hz
```

(The last line is a fixed string; the real rate is the `DM_VSYNC_HZ` value.)

If you cannot change `env.txt`, 120 fps is not reachable on that host build;
report it upstream rather than expecting a game patch to bypass it.

### Why the optional `vsync-off` mod exists

Unity ignores `Application.targetFrameRate` while `QualitySettings.vSyncCount != 0`.
This game ships `vSyncCount = 1` in its serialized `QualitySettings`, so on a host
that honours that vsync the game follows the host present clock (which is why §2
matters), and the `targetFrameRate` patch alone may be a no-op there.

`nx2android/vsync-off-1.0.0` and `nx2android/vsync-off-2.0.0` additionally replace
`Data/globalgamemanagers` with a copy whose `QualitySettings.vSyncCount` is 0 for
the active quality level (`Fastest`, and `Good`). With vsync off Unity uses
`targetFrameRate = 120` as the limiter, so the game can reach 120 on a 120 Hz host
even if it would otherwise be display-locked. Only those 4-byte fields differ; the
rest of the file was verified identical by re-reading the typetree.

---

## 3. Install — nx2android

1. Port (or re-port) the game with the mod:

   ```bat
   nx2android.exe -m porter port "C:\path\to\game folder" -k "C:\path\to\prod.keys" ^
       --mod "C:\...\120fps_mod\nx2android\120fps" --experimental
   ```

   or in the GUI: **Port → Mods** → point at `nx2android\120fps` (or at
   `120fps-nx2android.zip`), then **Port**.

   The folder holds one `.pchtxt` per build; the porter keeps the one matching the
   version you pack and ignores the other with a note. If your update is packed,
   the 2.0.0 file is used automatically.

2. On the device, edit (create if missing):

   ```
   /sdcard/Android/data/org.nx2a.t010070d01483a000/files/env.txt
   ```

   ```
   DM_PRESENT_HZ=120
   DM_VSYNC_HZ=120
   DM_ADAPTIVE_FPS=0
   ```

   With adb:

   ```bat
   adb shell "mkdir -p /sdcard/Android/data/org.nx2a.t010070d01483a000/files"
   adb shell "printf 'DM_PRESENT_HZ=120\nDM_VSYNC_HZ=120\nDM_ADAPTIVE_FPS=0\n' >> /sdcard/Android/data/org.nx2a.t010070d01483a000/files/env.txt"
   ```

   The package is the one the port created (`org.nx2a.t…`); older ports of this
   title may use a different suffix, check `Android/data/`.

3. Launch, then **pause menu → Game → Show FPS**. Expect ~120 on a 120 Hz panel.
   Check `log.txt` in the same `files/` folder for the lines quoted above.

4. Only if it still shows a hard 60 while the log says `present tick 120 Hz`,
   add the matching vsync-off mod as a second `--mod`:

   ```bat
   --mod "...\nx2android\120fps" --mod "...\nx2android\vsync-off-1.0.0"
   ```

   (use `vsync-off-2.0.0` for the 2.0.0 update — the file must match the packed
   version).

## 4. Install — nxnative (iPhone / iPad / Mac)

nxnative has no runtime mod folder; code patches are folded in at rewrite time.
Either:

```bash
export DM_PATCHES_EXTRA=/path/to/nxnative_120fps.py
python3 scripts/build_ipa_from_nsp.py /path/to/game/folder
```

or copy the `CUTS` table from `nxnative/nxnative_120fps.py` into the provisional
profile's `patches.py` (`<title ID>_build/profile/010070D01483A000/patches.py`)
and build again.

For the display side, add the same three lines to the app's `Documents/env.txt`
(`DM_PRESENT_HZ=120`, `DM_VSYNC_HZ=120`, `DM_ADAPTIVE_FPS=0`) — on ProMotion
devices this lets the host tick at 120 Hz.

## 5. Install — Atmosphère / real hardware

Copy `atmosphere/` to the SD card root:

```
atmosphere/exefs_patches/BanG Dream 120fps/<build ID>.ips
```

Atmosphère matches the file name to the loaded `main` build ID and applies the
IPS32 patch at boot. On a Switch 1 the panel is 60 Hz, so this changes nothing
visible; it matters on hardware/modes that output 120 Hz (e.g. Switch 2 120 Hz
output) and on emulators with an unlocked frame rate.

## 6. Files

```
120fps_mod/
├─ nx2android/
│  ├─ 120fps/                      code patch only (recommended first try)
│  │  └─ exefs/
│  │     ├─ b4db178a1026ca4782b5c26b236174b6.pchtxt   (1.0.0)
│  │     └─ a66884ce807873458c12a128e60fea6f.pchtxt   (2.0.0)
│  ├─ vsync-off-1.0.0/romfs/Data/globalgamemanagers    (optional, 1.0.0)
│  └─ vsync-off-2.0.0/romfs/Data/globalgamemanagers    (optional, 2.0.0)
├─ atmosphere/exefs_patches/BanG Dream 120fps/*.ips   (IPS32, both builds)
├─ nxnative/nxnative_120fps.py                        (CUTS, both builds)
├─ 120fps-nx2android.zip                              (same as nx2android/120fps)
└─ 120fps-atmosphere.zip                              (same as atmosphere/)
```

`pchtxt` offsets are `main` virtual addresses (`@flag offset_shift 0x100`), which
is exactly how nx2android and IPSwitch tools interpret them; the `.ips` records
are the same addresses `+ 0x100` (NSO header), in IPS32 form because these
addresses exceed 24-bit.

## 7. How it was made / verified

1. Decrypted the NSPs with the supplied `prod.keys`, extracted ExeFS and the
   Program NCA's RomFS partition (`nstool`).
2. Decompressed `main` (NSO0, LZ4 segments) and parsed the IL2CPP metadata
   (`global-metadata.dat`, v24.4) plus the `Il2CppCodeGenModule` table to get
   method name → address for all 108 129 methods.
3. Found `UnityEngine.Application::set_targetFrameRate` and every `BL` to it:
   three sites per build, all `mov w0, #0x3c`.
4. Checked the instruction words before patching (`52800780` at all six sites) and
   after (`52800f00`), for both builds — the generator refuses to emit a patch if
   any original byte differs.
5. `globalgamemanagers`: parsed with UnityPy, located `vSyncCount` in the
   serialized `QualitySettings` struct at `entry + 4 + align4(name) + 68`, changed
   1 → 0, then re-read the file and asserted the *only* typetree differences are
   those two `vSyncCount` fields.

## 8. Caveats

* **Frame rate ≠ speed.** BanG Dream's note timing is driven by audio time, so the
  game should stay in sync; but UI tweens and any frame-counted effect will run
  at the displayed rate. If you see menus animating too fast, that is the game's
  own logic, not the patch.
* 120 fps roughly doubles GPU/CPU work. If the phone cannot hold 8.3 ms frames,
  the host governor (or the game) will show 60–100 fps with uneven pacing; turn
  `DM_ADAPTIVE_FPS` back on to get a stable lower rate.
* Heat/battery at 120 fps on a rhythm game is significant.
* The mod is version-locked on purpose: 2.0.0 changed `main`, so 1.0.0 addresses
  would corrupt it. The porter picks the right file by build ID.
* Audio crackle at 120 fps usually means the CPU is missing the 8.3 ms deadline;
  lower the resolution/docked mode or keep 60.

## 9. Uninstall

* nx2android: re-port without `--mod` (or remove the mod path) and delete the
  `env.txt` lines.
* nxnative: rebuild without `DM_PATCHES_EXTRA`.
* Atmosphère: delete `atmosphere/exefs_patches/BanG Dream 120fps/`.

---

### 中文摘要

这是《BanG Dream！少女乐团派对！》Switch 版（Unity IL2CPP）的 120 帧补丁：把游戏里三处
`Application.targetFrameRate = 60` 改成 120（1.0.0 与 2.0.0 各自对应 build ID）。

注意：nxnative / nx2android 模拟的 Switch 显示有两个时钟，默认都是 60 Hz，这是硬上限；只打补丁仍会是
60 帧。需要在 `Android/data/org.nx2a.t010070d01483a000/files/env.txt` 里加：

```
DM_PRESENT_HZ=120
DM_VSYNC_HZ=120
DM_ADAPTIVE_FPS=0
```

若仍然锁 60，再叠加对应版本的 `vsync-off` 模组（把 QualitySettings.vSyncCount 改为 0，
让 Unity 使用 targetFrameRate）。真机 Atmosphère 用 `atmosphere/` 目录（IPS32）；nxnative 用
`DM_PATCHES_EXTRA` 指向 `nxnative/nxnative_120fps.py`。(人手测试之下，似乎一定要安装垂直同步模组)

### English Briefing (By Google Translate)
This is a 120 FPS patch for the Switch version of *BanG Dream! Girls Band Party!* (Unity IL2CPP). 
It changes three instances of `Application.targetFrameRate = 60` within the game code to 120 
(specific to the build IDs for versions 1.0.0 and 2.0.0).

Note: When running via the `nxnative` / `nx2android` Switch emulator, 
the display operates on two clock settings—both defaulting to 60 Hz—which act as a hard cap. 
Applying this patch alone will still result in a 60 FPS limit. You must add the following lines 
to `Android/data/org.nx2a.t010070d01483a000/files/env.txt`:

```
DM_PRESENT_HZ=120
DM_VSYNC_HZ=120
DM_ADAPTIVE_FPS=0
```

If the frame rate remains locked at 60, you should 
also apply the corresponding `vsync-off` mod (which sets `QualitySettings.vSyncCount` to 0, 
allowing Unity to utilize the `targetFrameRate` setting). For actual Switch hardware running 
Atmosphère, use the `atmosphere/` directory (IPS32 format); for `nxnative`, configure `DM_PATCHES_EXTRA` 
to point to `nxnative/nxnative_120fps.py`. (Based on manual testing, installing the V-Sync mod appears to 
be mandatory.)
