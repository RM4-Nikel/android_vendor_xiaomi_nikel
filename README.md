# Nikel vendor files

The cm-13.0 branch tracks the proprietary files and generated build rules.
The file list is maintained in device/xiaomi/nikel/proprietary-blobs.txt.

To add or replace files manually, edit the list, place the files under
proprietary/ at the matching paths, and run the following from the CM13 root.

    device/xiaomi/nikel/setup-makefiles.sh

This regenerates build rules while preserving the proprietary file contents.
Review and commit changes in both the device and vendor repositories.

To refresh from an unpacked stock dump, run the following. Listed files are
replaced by their stock versions.

    device/xiaomi/nikel/extract-files.sh /path/to/stock-dump

To verify an unmodified stock import, run the following.

    python3 device/xiaomi/nikel/tools/audit-vendor.py /path/to/stock-dump

The hash audit reports intentional binary modifications as differences.
