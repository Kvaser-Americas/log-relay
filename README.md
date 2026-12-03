# Log-Relay for Kvaser Edge

**Kvaser Americas · Example application · 0.4.3 beta · Development build**

Capture CAN traffic on Kvaser Edge, convert completed logs locally, and relay finished files to a remote server when connectivity is available. Use the browser dashboard to configure logging, monitor storage and uploads, and view CAN and network status.

[![Download Log-Relay 0.4.3 beta](assets/download-log-relay.svg)](https://github.com/Kvaser-Americas/log-relay/releases/download/v0.4.3-beta/log-relay-0.4.3-beta.zip)

**Download the beta container bundle**, then extract the ZIP on your computer. This is an Edge application image, not a CanKing extension. The download is approximately 624 MB (595 MiB).

> **Development beta — bench testing only**
>
> The supplied image declares `EDGE_BUILD_PROFILE=dev`. Its hardware configuration files set a default root password, and its included documentation states that development builds enable root SSH login. Provision it only on an isolated, trusted test setup. A beta label does not make a development image suitable for field deployment. Build and validate a release-profile image before distributing it for field use.

> **Example software — provided as-is**
>
> This application is provided **as-is, as an example**, without warranty or guaranteed technical support, updates, or bug fixes. You are responsible for evaluation, installation, configuration, testing, maintenance, and determining suitability for your use. Back up device configuration and logs before installation.

## Screenshot

![Log-Relay dashboard showing recording status, device time, LED indicators, disk usage, logfile conversion and upload counters, CAN bus status, and network connections.](assets/log-relay.png)

*Illustrative dashboard screenshot supplied by the Kvaser Americas team; it is not evidence of validation of this beta image.*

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
- A compatible Kvaser Edge OS installation. An exact minimum KEOS version was not established from the supplied folder.
- Correct CAN wiring and logger settings for your test network.
- Network connectivity and destination credentials if you configure remote file relay.

## Installation overview

**Factory reset erases user data, including the installed container. Back up first.** Follow the current [official Kvaser Edge onboarding guide](https://kvaser.com/keos-webhelp/latest/guides/getting_started/) for your hardware and KEOS version.

1. Download and extract `log-relay-0.4.3-beta.zip`. Keep `rootfs.tar.xz` and `meta.tar.xz` compressed; do not unpack or repack them.
2. Select your hardware configuration in the extracted folder:
   - WL400S: run `_create_WL400S.bat`, or copy `container-config - WL400S.yaml` over `container-config.yaml`.
   - WL420S: use the corresponding WL420S helper or configuration.
   - WL830S: use the corresponding WL830S helper or configuration.
3. Review the resulting YAML and change the supplied default root password before installing. This does not turn the development image into a release build or disable root SSH login.
4. Put the Edge into initialization/USB mass-storage mode using the official procedure.
5. Copy files to these locations on the Edge’s mounted storage:

   ```text
   container/
       container-config.yaml
       meta.tar.xz
       rootfs.tar.xz
   host/
       host-config.yaml
   ```

6. Use the included `host-config.yaml`, which selects `can_driver: "linuxcan"`. Do not substitute a SocketCAN configuration for this build.
7. Safely eject the storage and power-cycle the device. Allow container installation to complete.
8. Connect your computer directly to the configuration Ethernet port. The included application guide specifies device address `192.168.10.100/24`; an example computer address is `192.168.10.10/24`.
9. Open **http://192.168.10.100:8080/**. Follow the first-access admin-password setup. This browser password is separate from the container root password.
10. Complete hotspot setup if prompted, then configure logger channels and relay destination for your test.
11. Make a short capture and verify that a completed log is created, converts successfully, and reaches the intended relay destination before relying on the workflow.

Do not install this image through CanKing’s Extensions menu. Installation and runtime behavior have not been tested during preparation of this distribution kit.

## Using the dashboard

- **Overview:** Inspect application state, storage, CAN/network status, and conversion/upload counters.
- **Logger:** Configure and control the logging workflow.
- **Interfaces / Connectivity:** Review the available connections and configure the required network access.
- **Mode / System:** Use the controls available in this beta to inspect and configure the device.

The supplied screenshot shows these tabs. Individual controls and capabilities must be confirmed on the installed image. Treat uploaded-file counters as status information; verify the actual files at the destination.

## Beta limitations and troubleshooting

**Device does not install:** Check the exact file placement, chosen hardware configuration, available storage, and KEOS compatibility. Review installation logs on the mass-storage device.

**Dashboard is unreachable:** Check the configuration Ethernet port, your computer’s subnet, device startup, and the HTTP address above.

**No CAN capture:** Check channel settings, wiring, bus traffic, and the LinuxCAN host-driver configuration.

**Files are not relayed:** Check conversion status, connectivity, destination details, credentials, and destination permissions. Confirm operation with a short test log.

The image inspection tool reported an unreadable/empty archive-entry warning while reading the supplied root filesystem. Selected documentation could be read, but this inspection does not establish archive integrity or installability. Validate the original image on a test device before deployment; the supplied archives have not been repaired or modified.

## Feedback and product support

Where enabled, use this repository’s Issues tab for feedback, including hardware model, KEOS version, beta version, and reproduction steps. A response or fix is not guaranteed. Do not post credentials, confidential logs, device configuration exports, or customer data publicly.

For general Kvaser product information, visit [kvaser.com](https://kvaser.com). This does not imply support for this example application.

## License and attribution

The application’s included [LICENSE](LICENSE) identifies its source code as MIT-licensed, Copyright (c) 2026 Kvaser AB. The included [NOTICE](NOTICE) preserves component attributions and separate terms for Kvaser trademarks and brand assets. These files are copied unchanged from the image.

The full container includes operating-system packages and other components with their own terms; the application’s MIT license does not apply to the entire container image. Preserve the included notices when redistributing. The [global Edge Log-Relay repository](https://github.com/Kvaser/edge-log-relay) provides related source and documentation, but its current contents are not verified as the exact source revision of this beta image.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
