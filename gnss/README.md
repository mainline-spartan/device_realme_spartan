# Mainline Qualcomm GNSS (QMI LOC over QRTR)

QMI LOC helper (`kona-gnss`) and Android GNSS AIDL HAL
(`android.hardware.gnss-service.kona`) talking to Qualcomm modems over QRTR
via `libqmi-glib` and `libqrtr-glib`.

## Packaging

Add `kona-gnss` and `android.hardware.gnss-service.kona` to `PRODUCT_PACKAGES`
(with `hardware/mainline/qcom-experimental` in `PRODUCT_SOONG_NAMESPACES`).
