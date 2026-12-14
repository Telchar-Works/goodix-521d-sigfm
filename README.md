# Goodix 521d SIGFM for Linux

Experimental `libfprint` variant for Goodix USB ID `27c6:521d`. It replaces swipe matching with still-finger capture and SIGFM matching. It does not modify device firmware or keys.

## Build on Arch Linux

```sh
cd packaging-sigfm
makepkg -s
```

The package replaces `libfprint` or `libfprint-goodix-521d`. Check your reader with `lsusb -d 27c6:521d` before installing. Keep password access and a copy of your previous package. Existing fingerprints may need re-enrollment. To roll back, reinstall the previous package and re-enroll if needed.

## Privacy and limitations

Fingerprint enrollment data stays on the machine, in the fingerprint service's state directory when using `fprintd`. Treat enrollment and calibration files as sensitive. This build does not include raw capture dumps or log device key values. Do not publish enrollment files, calibration data, or authentication logs.

This driver is experimental. Its false-accept rate has not been independently validated. See [LICENSE](LICENSE).
