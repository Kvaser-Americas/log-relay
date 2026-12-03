# Log-Relay for Kvaser Edge

**Kvaser Americas · Example application · 0.4.3 beta · Development build**

Capture CAN traffic on Kvaser Edge, convert completed logs locally, and relay finished files to a remote server when connectivity is available. Use the browser dashboard to configure logging, monitor storage and uploads, and view CAN and network status.

[![Download Log-Relay 0.4.3 beta](assets/download-log-relay.svg)](https://github.com/Kvaser-Americas/log-relay/releases/download/v0.4.3-beta/log-relay-0.4.3-beta.zip)

**Download the beta container bundle**, then extract the ZIP on your computer. The download is approximately 624 MB.


> **Example software — provided as-is**
>
> This application is provided **as-is, as an example**, without warranty or guaranteed technical support, updates, or bug fixes. You are responsible for evaluation, installation, configuration, testing, maintenance, and determining suitability for your use. Back up device configuration and logs before installation.

## Screenshot

![Log-Relay dashboard showing recording status, device time, LED indicators, disk usage, logfile conversion and upload counters, CAN bus status, and network connections.](assets/log-relay.png)

*Illustrative dashboard screenshot supplied by the Kvaser Americas team

## What is included

- `rootfs.tar.xz`: prebuilt Debian arm64 container image containing the application.
- `meta.tar.xz`: container metadata.
- `container-config.yaml`: default configuration, matching the supplied WL400S variant.
- Hardware-specific configurations for **WL400S**, **WL420S**, and **WL830S**.
- `_create_WL400S.bat`, `_create_WL420S.bat`, and `_create_WL830S.bat`: Windows helpers that copy the corresponding hardware configuration to `container-config.yaml`.
- `host-config.yaml`: selects the **LinuxCAN** host driver for this image.
- Application `LICENSE` and `NOTICE`, installation notes, and SHA-256 checksums.

The beta designation comes from the supplied `0.4.3 beta` release folder. No separate version-specific changelog was supplied. The embedded application README describes CAN capture using Kvaser CANlib/LinuxCAN, local conversion with kvlclib, relay services, and a browser manager.

## Requirements

- A Kvaser Edge unit matching one of the supplied hardware configuration variants; actual compatibility must be verified on your device.
- Suitable power, USB connection for onboarding, and a computer able to copy files to USB mass storage.
- A direct Ethernet connection for administration, with your computer on the device configuration subnet.
- A compatible Kvaser Edge OS installation.
- Network connectivity and destination credentials if you configure remote file relay.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
