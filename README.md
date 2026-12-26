# NERV kernel CI for Snapdragon 778G devices

Build scripts and GitHub Actions CI for the Snapdragon 778G devices (Galaxy A52s 5G, Galaxy A73 5G, Galaxy M52 5G) default kernel of (NEO)NERV.

The kernel source lives on the `seventeen` branch of this repository.

## CI

Run the **Build kernel** workflow from the Actions tab:

- `kernel_ref`: kernel branch/tag/commit to build (default: `seventeen`)
- `release`: upload the images to a new GitHub Release
- `changelog`: optional release notes

Release assets, per target:

| File | Content |
| --- | --- |
| `Image-<target>` | Kernel image |
| `dtbo-<target>.img` | DTBO image |
| `dtb-<target>` | SoC base DTB (vendor_boot) |
| `modules-<target>.tar.gz` | Stripped kernel modules |
| `sha256sums-<target>.txt` | Checksums |

## Local build

```sh
git clone -b seventeen https://github.com/NEONERV/kernel_samsung_sm7325 kernel
./build.sh <a52sxq|a73xq|m52xq>
```

Output is placed in `dist/`. `KERNEL_DIR`, `LLVM_DIR`, `OUT_DIR` and `DIST_DIR` can be overridden through the environment.
