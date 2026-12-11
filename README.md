# Xiaomi Redmi Note 4 (Nikel) vendor

Proprietary files for LineageOS 13.0 / Android 6.0.1 on MediaTek MT6797.

Checkout at `vendor/xiaomi/nikel`, branch `cm-13.0`.
The matching device tree maintains `proprietary-blobs.txt` and the extraction
scripts. To refresh from an unpacked stock image, run from the Android root:

```sh
device/xiaomi/nikel/extract-files.sh /path/to/stock-dump
device/xiaomi/nikel/setup-makefiles.sh
```

Keep both ABI variants and the matching stock audio/camera tuning files.
Development reports and experiments are maintained on `cm13-test`.
