# linux-cachyos-lfbmq-ivybridge

Experimental GitHub Actions build of **CachyOS Linux `7.4.0` (`cachyos-7.4.0-5`)** with:
- Forward-port of Alfred Chen's **LFBMQ** (`linux-7.1.y-lfbmq`) onto CachyOS's **`7.4-prjc`** patchset (`0001-prjc-cachy-lfbmq-7.4.patch`).
- **Ivy Bridge** compiler tuning (`-march=ivybridge -mtune=ivybridge` + Rust `-Ctarget-cpu=ivybridge`) via `0002-ivybridge.patch`.
- **GCC `-O3`**, `1000 Hz`, `NO_HZ_FULL`, `PREEMPT`, THP `always`, BBR3 module + `bbr` default, **full kernel modules**, **no NVIDIA/ZFS/r8125/debug**.
- Separate package names: **`linux-cachyos-lfbmq`** and **`linux-cachyos-lfbmq-headers`** (does not replace `linux-cachyos` or `linux-cachyos-bore-vram`).

## Caveats
- Upstream `7.1.x` LFBMQ has an open stability issue ([linux-prjc#122](https://gitlab.com/alfredchen/linux-prjc/-/work_items/122)) reporting random hangs and suspend failures, and this is an untested forward-port onto `7.4`.
- `CONFIG_SCHED_CLASS_EXT` (`sched_ext` / `scx_lavd`) is disabled under `SCHED_ALT`.
- Built specifically for **Ivy Bridge** (`i7-3770` etc.) — do **not** install on older CPUs lacking `fsgsbase`/`rdrnd`/`f16c`/`avx`.
- You can delete this repository anytime under **Settings → Danger Zone → Delete this repository**.

## Install
```bash
sudo pacman -U linux-cachyos-lfbmq-*.pkg.tar.zst
```
