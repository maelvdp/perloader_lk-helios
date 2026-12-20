# Helios LK source-port roadmap
## Goal
Build a functional Helios LK from the pinned MT8167 LK source
`third party/perloader_lk-bbkedu-mt8167`, instead of continuing to patch the
opaque stock LK binary. Preserve the stock Preloader and BL31. This phase is a
board/source port only.
The new target must boot the normal stock LK path far enough to initialize the
Helios platform, read the configured storage, initialize the observed display
path, and preserve the existing Android/recovery behavior. The custom POST
engine, custom FDT intent producer, custom U-Boot handoff, custom shell, and
quiet-output policy are explicitly out of scope for this phase.
## Source and target identity
The source is this Helios fork of the pinned XiKoTaSu MT8167 LK fork:
`https://github.com/maelvdp/perloader_lk-helios`, branch `helios-port`, based
on commit `3a45710a2e337d1452838ee0c219dba4f604708c`. It remains a same-SoC
comparator and buildable LK source, not an independently proven Helios source
tree.
Do not modify the existing `H5000` target in place. Add a separate Helios
target in the fork:
```text
project/helios.mk
target/helios/
```
The H5000 target is not reused as a board identity. In particular, its WXGA
panel configuration and board-specific DCT values do not describe Helios.
## Scope
### Included
- ARM32 LK build and target packaging.
- Helios target configuration and linker placement.
- UART and early diagnostic output.
- inherited DRAM/CPU/watchdog assumptions required by LK entry.
- MT8167 GPT/timer.
- eMMC/MSDC and read-only GPT/partition discovery.
- Helios volume-key input:
  - VOL-: GPIO40, active low;
  - VOL+: GPIO42, active low.
- Helios display path:
  - `st7701_wvga`;
  - 480x800;
  - DSI0;
  - two lanes;
  - RGB888;
  - GPIO66 reset candidate;
  - existing LK DISP_PWM/backlight path.
- stock Android/recovery image loading and existing LK boot behavior.
- source build, static inspection, controlled ARM execution, and owner-run RAM
  validation.
### Excluded
- custom POST engine or menu replacement;
- custom FDT intent properties;
- custom quiet-output policy;
- custom finalization guard;
- custom LK shell;
- U-Boot policy or custom LK-to-U-Boot handoff;
- Preloader, BL31, SPL, Android OTA, flashing, or automatic device changes.
## Known Helios facts
The RE dossier provides the following implementation inputs:
| Area | Current evidence |
|---|---|
| LK entry | `0x56000000`, AArch32, CPSR `0x1d3` observed |
| BootArg | `r4 = 0x42180f40`, size `r5 = 0x5998` observed |
| Panel | `st7701_wvga`, 480x800, two DSI lanes, RGB888, video mode |
| Panel ID | `b1 ff b1` reported by both normal and recovery logs |
| DSI0 | `0x14012000` |
| MIPI TX/PHY | `0x14018000` |
| Panel reset | GPIO66 candidate, sequence `1 -> 0 -> 1` |
| Backlight | LK DISP_PWM callback at `0x1100f000`, mode 6, 8-bit to 10-bit |
| VOL- | GPIO40, active low |
| VOL+ | GPIO42, active low |
| GPT4 | counter at `0x10008048`; 13,000 ticks/ms conversion observed live |
| eMMC | Helios DT declares MSDC0 at `0x11120000`, non-removable, 8-bit |
| PMIC | MT6392; VGP1/VMCH are display-rail candidates |
These facts are sufficient to define the target-port work. They do not prove
that every source default or every readback value is correct for Helios.
## Architecture
```text
stock Preloader
      |
stock BL31
      |
      v
Helios LK source build
  UART / timer / watchdog
  GPIO keys
  eMMC / GPT / partitions
  ST7701 / DSI / framebuffer
  stock Android/recovery loader
      |
      v
existing stock boot continuation
```
The source port must not silently change ownership. BCB, ENV, security state,
watchdog service, memory handoff, and recovery behavior remain stock-compatible
until separately reviewed.
## Target implementation
### Target configuration
Create `project/helios.mk` and `target/helios/` by copying only generic build
structure from H5000. Replace, rather than inherit blindly:
- board name and DCT;
- memory base, size, scratch and linker layout;
- panel name and logo geometry;
- key definitions;
- UART and pinmux;
- PMIC and battery configuration;
- eMMC timing/pad configuration;
- security and image options;
- target tools and LK header values.
Every copied value must be classified as Helios evidence, same-SoC comparator,
or unresolved. Same-SoC comparator values cannot be promoted merely because
the address matches.
### Display
Use the Helios RE as the initial source-port recipe, not an unverified donor
panel table. Port the source DSI/PHY/pipeline code and configure the Helios
ST7701 descriptor with the observed geometry, lane count, format, and reset
sequence. Preserve the existing source LK display lifecycle.
The first build may stop at a diagnostic boundary if the full DSI/PHY/UFOE
sequence or PMIC readback cannot be established. It must not replace unknown
register reads with zeros or copy H5000 panel timings.
### Keys
Configure GPIO40 and GPIO42 as active-low inputs using the source MT8167 GPIO
framework. Keep the existing source key/menu behavior in this phase. Do not
add the custom POST controller. Record the sampled key values and restore
the expected mux state before the normal continuation.
### Storage
Use the source MT8167 MSDC/eMMC implementation with Helios-specific base and
pad/timing data. Reads are initially read-only. Validate the backup GPT and
partition entries before enabling image reads. Do not repair the truncated
primary capture in place or infer missing partition extents.
### Boot contract
Package the output in the LK container format expected by the stock Preloader.
Validate:
- header and payload size;
- payload destination `0x56000000`;
- entry state;
- BootArg consumption through the observed range;
- `lk`/`lk2` behavior;
- normal/recovery image selection;
- watchdog and cache/CPU transfer behavior.
No target acceptance is claimed until the owner-run image reaches the expected
stock continuation.
## Validation sequence
1. Build the Helios target with reproducible toolchain metadata.
2. Inspect ELF, map, symbols, section sizes, entry and LK container.
3. Run host/source tests for target configuration and image packaging.
4. Run controlled ARM execution with Unicorn:
   - candidate hash pinned;
   - entry registers explicit;
   - unknown MMIO fail-closed;
   - no synthetic value promoted to profile evidence.
5. Run an owner-approved RAM-only device trial.
6. Compare UART, display initialization, keys, GPT, eMMC reads and normal/
   recovery continuation against the canonical RE records.
A host build or Unicorn trace is not a hardware qualification. No flash follows
from this design.
## Open blockers
1. The source tree is same-SoC/other-board provenance, not exact Helios source.
2. The complete Helios DSI/PHY/UFOE cold-init sequence and readback values are
   not fully established.
3. Physical display reset, rail and backlight routing are not independently
   qualified.
4. The complete BL31-to-LK register/cache/MMU contract is not captured.
5. The active LK payload identity is not proven by a device readback.
6. The exact Helios eMMC pad/timing values and complete current GPT occupancy
   remain partly unresolved.
7. LK image signing/verification requirements for a newly built image must be
   confirmed before any device trial.
8. The target's exact memory reservation and safe source-build placement must
   be measured rather than copied from H5000.
These blockers do not prevent source-port preparation or a build-only bring-up.
They prevent claiming a faithful or hardware-qualified replacement until the
corresponding evidence is obtained.
## Success criteria
This phase succeeds when a reproducible Helios target build:
- compiles and packages as a valid LK image;
- reaches the documented entry contract;
- initializes UART, timer, watchdog, keys, eMMC and the Helios display path;
- preserves normal and recovery stock behavior;
- produces an owner-reviewed RAM-only device trace;
- records all remaining failures as explicit, bounded blockers.
It does not include the later custom POST/U-Boot architecture.
