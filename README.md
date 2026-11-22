# Vendor Configuration for Lenovo Z5 (`jd2018`)

This repository contains the proprietary blob recipes, packaging makefiles, and configuration files for the **Lenovo Z5** (`jd2018`), supporting **Android 14** and **Android 16** (crDroid 10/12, LineageOS 21/23).

---

## Obtaining Proprietary Blobs

In compliance with open-source licensing and copyright conventions, closed-source proprietary binaries are not committed directly to this git repository.

To obtain the required blobs for compilation:

### Option 1: Download from GitHub Releases (Recommended)
1. Go to the [Releases](https://github.com/nanyi123/android_vendor_lenovo_jd2018/releases) page.
2. Download `vendor_lenovo_jd2018_proprietary_blobs.tar.gz`.
3. Extract the archive inside this repository directory:
   ```bash
   tar -xzf vendor_lenovo_jd2018_proprietary_blobs.tar.gz
   ```
   This will populate the `proprietary/` directory with all required HAL libraries, firmware, and services.

### Option 2: Extract from Stock Firmware or Device
Run the extraction script from the device tree:
```bash
cd device/lenovo/jd2018
./extract-files.sh /path/to/extracted/stock/vendor
```

---

## Related Repositories

- **Device Tree**: [android_device_lenovo_jd2018](https://github.com/nanyi123/android_device_lenovo_jd2018)
- **Kernel Source**: [android_kernel_lenovo_jd2018](https://github.com/nanyi123/android_kernel_lenovo_jd2018)
