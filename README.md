# kc110-mipi-shim

Buildroot package that builds `libfixmipi.so` — an `LD_PRELOAD` shim for OpenIPC's `majestic` streaming daemon on HiSilicon Hi3518EV200 (cv200 family) cameras with an OV2735 MIPI sensor.

## The bug

Upstream majestic builds two ioctl structs wrong for MIPI sensors on cv200:

| ioctl | Wrong value | Correct value |
|---|---|---|
| `HI_MIPI_SET_DEV_ATTR` (`0x41306d01`, `_IOW('m', 1, combo_dev_attr_t)`) | `mipi_dev_attr.raw_data_type = 0` (uninitialized); `lane_id[]` = zeros | `raw_data_type = 2` (RAW10); `lane_id = [0, 1, -1, -1, -1, -1, -1, -1]` for OV2735 2-lane |
| `VIU_DEV_ATTR_SET` (`0x40804900`) | `enIntfMode != VI_MODE_MIPI`; `au32CompMask[0]` wrong | `enIntfMode = 5` (`VI_MODE_MIPI`); `au32CompMask[0] = 0xfff00000` (RAW10 bits 12-21) |

Kernel rejects `raw_data_type=0` with `invalid raw_data_type, must be in [2,5)` (valid: RAW10=2, RAW12=3, RAW14=4). The MIPI RX block never gets configured → no frames reach VI → majestic logs the familiar `Timeout from venc channel 0` / `ERR_ISP_?` cascade.

Tracked upstream as **[OpenIPC/majestic#278](https://github.com/OpenIPC/majestic/issues/278)**. This shim exists as a workaround until that lands.

`combo_dev_attr_t` layout (32-bit ARM):

```
offset 0..3   : u32 input_mode_t input_mode
offset 4..7   : u32 mipi_dev_attr_t.raw_data_type    <-- patch this
offset 8..23  : s16 mipi_dev_attr_t.lane_id[8]       <-- and these
```

## How the shim works

`libfixmipi.so` intercepts `ioctl()` via `LD_PRELOAD` + `RTLD_NEXT`. When it sees `HI_MIPI_SET_DEV_ATTR` with `input_mode == 0` (MIPI), it overwrites `raw_data_type` and `lane_id[]` with the correct values, then calls the real `ioctl()`. Same for `VIU_DEV_ATTR_SET`. Logs a one-liner to stderr on first patch so you can see it firing in `dmesg` / `logread`.

Source: [`src/libfixmipi.c`](src/libfixmipi.c) — ~70 lines.

## Activation

The shim must be wired in by exporting `LD_PRELOAD=/usr/lib/libfixmipi.so` from `/etc/init.d/S95majestic` before majestic starts:

```sh
export LD_PRELOAD=/usr/lib/libfixmipi.so
```

This package ships only the `.so`. The activation lives in your firmware overlay's `S95majestic` (a 7-line addition on top of the upstream version).

## Building (downstream OpenIPC firmware)

1. Drop this package under `general/package/kc110-mipi-shim/` in your `OpenIPC/firmware` checkout.
2. Add `source "$BR2_EXTERNAL_GENERAL_PATH/package/kc110-mipi-shim/Config.in"` to `general/package/Config.in`.
3. Add `BR2_PACKAGE_KC110_MIPI_SHIM=y` to your board's `_defconfig`.
4. Build as usual (`make BOARD=<your-board>`).

Cross-compiled with the OpenIPC musl toolchain (`arm-openipc-linux-musleabi-gcc -O2 -fPIC -shared -ldl`). The resulting `libfixmipi.so` is ~5 KB stripped.

## Hardware tested

- **TP-Link Kasa KC110** — Hi3518EV200 + OV2735 (MIPI 2-lane, RAW10) + RTL8188FU. Builder device entry at [OpenIPC/builder#99](https://github.com/OpenIPC/builder/pull/99).

Probably also affects any other cv200 board using a MIPI sensor with majestic, but only KC110 verified.

## Dependencies (other related work)

- **[OpenIPC/firmware#2154](https://github.com/OpenIPC/firmware/pull/2154)** — cv200 `load_hisilicon` OV2735 case. Without this, vendor modules don't load on `sensor=ov2735`.
- **[OpenIPC/firmware#2155](https://github.com/OpenIPC/firmware/pull/2155)** — cv200 `ov2735_i2c_1080p.ini` (`input_mode=4`→`0` MIPI, `lane_id` 4-lane→2-lane). Without this, ISP driver can't even attempt MIPI config.

If both #2154 and #2155 land but #278 doesn't, you still need this shim. If #278 lands, you can drop the shim entirely (provided your .ini values are correct, i.e. #2155 landed too).

## Long-term plan

Once [OpenIPC/majestic#278](https://github.com/OpenIPC/majestic/issues/278) is fixed:

1. Drop `BR2_PACKAGE_KC110_MIPI_SHIM=y` from your defconfig.
2. Remove the `LD_PRELOAD` export from `S95majestic`.
3. Verify majestic starts without the shim.
4. Delete this package.

## License

MIT.
