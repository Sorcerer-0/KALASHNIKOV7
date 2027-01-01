# Kalashnikov Kernel (Infinix Hot 30 / x6831)

Mainline Linux porting and CI build repository for **Infinix Hot 30 (`x6831` / MT6768 / MT6769H)**.

## Structure
- `.github/workflows/` — GitHub Actions CI workflows (`kalashnikov-kv74.yml`, `kalashnikov-kv73.yml`)
- `configs/` — Kernel Kconfig fragments for `x6831` pre-boot builds
- `dts/` — Custom `x6831` Device Tree overlays/files (applied on top of upstream)
- `patches/` — Ordered `.patch` files for MT6768 / `x6831` bring-up

## Upstream Source
- `mt6768-mainline/linux` (`cleanup` branch — Linux `7.4.0-rc7`)

## Safety Notes
- `boot_a` partition limit is strictly **32.00 MiB (`33,554,432` bytes)**.
- Early mainline bring-up builds are for **testing only** (verify display, storage, USB, and thermals before daily use).
