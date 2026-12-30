# Native HyperHDR driver

A HyperHDR LED driver that talks to the monitor directly, so no bridge process is needed.
It appears in **LED hardware** as **`ambiglow`**, under the USB/Serial group.

Built and verified against **HyperHDR v22.0.0** on Arch Linux and Windows 11, driving a 34M2C8600.

## Why this exists

The `udpraw` bridge in the repo root works fine, but it means a second process, a systemd
unit, and USB permissions arranged separately from HyperHDR. This moves all of that inside
HyperHDR.

## Design

libusb is **loaded at runtime** with `dlopen` / `LoadLibrary`, not linked at build time.
That mirrors what HyperHDR already does for libftdi in `ProviderSpiLibFtdi`, and means:

- no new build dependency, and no CMake changes at all
- works on Windows via `libusb-1.0.dll`, where HyperHDR does not link libusb
- `libusb-1.0` is already declared in HyperHDR's runtime package dependencies

Driver files live in `led-drivers/other/`, which CMake globs automatically.

## Applying it

```bash
git clone --recursive --branch v22.0.0.0 https://github.com/awawa-dev/HyperHDR
cd HyperHDR
git apply /path/to/0001-ambiglow-led-driver.patch
cmake -B build -S . -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
sudo cmake --install build --prefix /usr/local
sudo mkdir -p /usr/local/share/hyperhdr/web
sudo cp build/lib/web_resources.rcc /usr/local/share/hyperhdr/web/
```

The web resources step is needed because `cmake --install` does not place
`web_resources.rcc`, and without it the web UI will not start.

On a 12700K the whole build takes well under a minute.

## Windows

Tested and working on Windows 11 with HyperHDR v22.0.0.

The MCU is a WCID device advertising compatible ID `WINUSB`, so Windows binds `winusb.sys`
from the device's own descriptors - no Zadig and no driver replacement. libusb's Windows
backend is WinUSB, so the same code runs unchanged.

Notes:

- **You must supply `libusb-1.0.dll`.** HyperHDR's Windows build does not ship it (its FTDI
  path uses `ftd2xx` instead), so the driver's `LoadLibrary` will fail unless the DLL is on
  `PATH` or next to `hyperhdr.exe`. Grab it from libusb's releases.
- Close **Evnia Precision Center** first. It drives the same WinUSB interface, and two
  processes cannot hold it at once.
- The code has been kept MSVC-friendly: standard headers declared explicitly rather than
  relying on the precompiled header, `windows.h` guarded with `WIN32_LEAN_AND_MEAN` and
  `NOMINMAX`, and the libusb function pointers declared `__cdecl`. Those were real defects
  in the first version that only compiled by luck on GCC.

## Configuration

**LED hardware -> ambiglow**, LED count to match your panel (46 on the 34M2C8600).
Everything else is optional and expert-level: `vendorId` (0x0CF2), `productId` (0xA201),
`address` (0xC450), `interface` (0). Monitors that use product ID 0xB201 (49M2C8900L) are
found automatically.

Generate the LED layout with `../hyperhdr-layout.py` exactly as with the bridge.

The monitor's OSD must still be set to **Static Mode** — the driver logs a reminder when
it starts.

## Upstream

Proposed in [awawa-dev/HyperHDR#1598](https://github.com/awawa-dev/HyperHDR/issues/1598).
The current version is the `ambiglow-driver` branch of
[grigosback/HyperHDR](https://github.com/grigosback/HyperHDR/tree/ambiglow-driver).
