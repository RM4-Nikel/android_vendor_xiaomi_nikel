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

## Validated device state — 2026-12-08

The matching full LineageOS 13 ZIP was installed through TWRP without wiping
Data. Wi-Fi at 5 GHz, internet, LTE registration and two-way voice audio were
confirmed on the phone without a post-call hang. Device-side logs confirm the
DSP/modem speech on/off acknowledgements and no modem reset in the capture.
See the device repository `validation/2026-12-08-installed-zip.md` for scope.

Keep the complete speech bundle: stock audio HAL, libaudio_param_parser,
libaudiosetting, libfvaudio_call (ARM32 and ARM64), aurisys_param (default and
b6a), audio_em.xml and audio_param tables. The device tree additionally selects
stock speech support libraries, SPM firmware/loader and IPI/property permissions.
The GSM/C2K mux, RIL and proxy files must match their device init/socket policy.
Never distribute private factory NVRAM, NVDATA, IMEI or subscriber logs.

Русский: полный ZIP проверен на телефоне после установки без очистки Data:
Wi-Fi 5 ГГц, интернет, LTE и звонки со звуком в обе стороны работают.
Сохранять полный стоковый аудиокомплект и соответствующие init/SELinux правила
из device. Слот 2, входящие/экстренные вызовы, Bluetooth/headset и чистая
установка отдельно не проверялись.

## Offline charging components — 2026-12-08

Added unmodified stock ARM32 kpoc_charger, fuelgauged and libshowlogo.so.
The matching device change copies executable entrypoints into the Boot ramdisk
and starts them only in charger mode with separate enforcing SELinux domains.
Keep the System copies and matching device init, fstab and policy together.
The user confirmed the offline battery display, normal startup and charging.
This change is not yet included in a newly built full ZIP. See device
`validation/2026-12-08-offline-charging.md` for hashes and test limits.

Русский: добавлены неизменённые стоковые компоненты офлайн-зарядки MTK.
Нужны соответствующие изменения device (ramdisk, init, fstab и SELinux).
Пользователь подтвердил экран батареи, обычную загрузку и зарядку.
Новый полный ZIP с этим исправлением пока не собирался.
