# SDK build provenance

The library, public headers and memory configuration correspond to Pogobot
source commit `13ee974429c857bb6809ece38a0b7b05876d8d8d`. The matching source must be available in the checkout
before rebuilding. This is the firmware source revision, independent of this
generated SDK repository's own commit.

| Build setting | Value |
|---|---|
| Platform | Pogobot v3, 2 MiB flash |
| CPU | VexRiscv Lite, rv32im / ilp32, 21 MHz |
| SRAM | 128 KiB |
| Program linker allowance | 96 KiB |
| Raw user-data region | 5,888 pages of 256 bytes, 1,472 KiB |
| Pogolib release identifier | v2.7.1 |
| Compiler | SiFive GCC 10.1.0-2020.08.2 |
| LiteX | `3ab7eaa5f7afb4d432b5641d7761813d3274d25f` |
| Library options | `LTO=0`, `-Os -ffunction-sections -fdata-sections` |

The refreshed archive is `libs/libpogobot.a`. Its SHA-256 is:

```text
04ab8009310968208e39dc6f15b9fed2cebb05b1c3b822ab90bbb2560b9211d4
```

`includes/version.h` and the generated `git.h` identify the source revision.
The archive uses the SDK's existing v3 hardware headers and memory map.
Link tests used the distributed `libc.a` and `libcompiler_rt.a`.

The versioned IR uploader first appears in Pogobot commit
`382b09e8204ea1e9c3e30566292224d5bc4ac551`. Its two modules are packaged together.

PFFS public headers are under `includes/pffs` and portable implementations are
under `src/pffs`. Hardware applications link the archive; native consumers
compile those sources with the documented simulator adapter. The firmware's
BIOS commands are separate from the SDK library and host tools.

Use a separate worktree of the pinned Pogobot source with its dependencies
installed. Build the v3 configuration, rebuild Pogolib, and package the SDK.

```sh
cd Software
./pogosoc.py --target=pogobotv3 --cpu-variant=lite --build
make -B -C pogolib TARGET=pogobotv3 LTO=0
make -C sdk clean all TARGET=pogobotv3
```

`-B` forces all Pogolib objects to be rebuilt with `LTO=0`. SDK generation
copies the resulting archive into `Software/sdk/build_sdk`. A matching v3
build directory can also supply the generated files for a software-only rebuild.

The archive contains RISC-V machine code and retains all 208 SDK exports.
Applications can keep `-flto` on their own compile and link steps. All 32 SDK
examples built with GCC 10.1.0, and `magnetometer_calibration` built with
application LTO enabled under GCC 10.1.0 and GCC 13.2.0. Debug paths and
generated timestamps can affect the archive hash.

A 96 KiB linker allowance is not a 96 KiB free-SRAM guarantee. Actual code,
initialized/static data and stack must fit the robot's 128 KiB SRAM. The raw
user-flash region is storage, not additional RAM.

No FPGA bitstream, flashable BIOS or installation script is included here.
Install a matching firmware release separately. Actual peripheral timing,
persistence and boot behavior still require hardware validation.
