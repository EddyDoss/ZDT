# ZDT

> Android-based Zebra printer configuration and multi-printer USB deployment using ZPL commands.

**Repository status:** Public project showcase · Documentation only

## Overview

ZDT is a native Android application for staging, configuring and maintaining compatible Zebra Link-OS printers from an Android USB host. Inspired by Zebra Setup Utilities workflows, it supports a technician working with one printer or several printers connected at the same time. The deployment coordinator processes targets **sequentially** and records a separate outcome for each printer; simultaneous connection does not mean parallel command transmission.

## Implemented application workflows

These capabilities are present in the inspected ZDT application source. Their presence does not establish a tested compatibility matrix for every device and printer.

- **Single and Deployment modes:** select one printer or multiple connected printers, with no fixed printer-count limit in the application model.
- **USB discovery and permission:** enumerate compatible Zebra USB devices, monitor attachment and removal, check Android USB permission and request it when needed. Plugging in a printer does not automatically launch the app.
- **Target confirmation:** display and confirm printer serial numbers before communication; revalidate the selected USB device and serial number before each printer operation so a newly attached or replaced device cannot silently join a deployment.
- **Bidirectional command sender:** send raw command bytes or send and wait for an actual printer response with explicit timeouts. Results and failures are shown per target. ZPL is the primary workflow; other command languages depend on printer support and require validation.
- **Quick Config:** discover available settings, metadata and valid values through Zebra SettingsProvider; apply settings and read back values where the printer exposes that capability. The interface also includes calibration and label-feed actions.
- **Network configuration:** prepare Ethernet or Wi-Fi settings when the printer exposes them, including DHCP and static IPv4. Static-IP plans can be matched to printer serial numbers, generated as a sequence, or imported from CSV. Plans reject missing or duplicate serial numbers and duplicate or invalid addresses before application.
- **Reusable profiles:** import .zpl or .txt through Android's document picker, preserve original bytes when no transformation is requested, preview the exact payload to be sent, and optionally replace existing RTC date/time values.
- **Firmware workflow:** import firmware into private app storage and invoke the Link-OS firmware updater, with progress and per-printer outcomes. A batch advances one printer at a time.
- **Local history and diagnostics:** record operation results without storing command payloads or Wi-Fi passwords.

## How it works

The app is written in Kotlin with Jetpack Compose and Material 3. Coroutines and StateFlow keep a live list of connected printers. The UI selects printer IDs from that list; domain services coordinate commands, profiles, settings, network plans and firmware operations; Android USB and Zebra Link-OS adapters perform device access. There is no single global “current printer” connection.

Android UsbManager supplies discovery and the standard permission dialog. Zebra Link-OS SDK 2.16.5518 supplies USB printer connections and specialized printer APIs, including SettingsProvider and the firmware updater. The command sender uses USB write or send-and-receive with a bounded response wait. Printer-specific capabilities determine which settings are offered; the app does not infer them from a hard-coded model list.

The application targets Android API 35 with a minimum API level of 26. The primary field-validation target is the Zebra TC22 on Android 13 and 14; other Android USB-host devices are evaluated by runtime capability and printer compatibility.

~~~mermaid
flowchart LR
    UI[Compose: Single or Deployment mode] --> Domain[Per-printer operation coordinator]
    Domain --> USB[Android USB permission and Link-OS adapter]
    USB --> P1[USB printer A]
    USB --> P2[USB printer B]
~~~

## Engineering problem and approach

Multi-printer staging needs each operation to reach the intended physical printer. ZDT identifies deployment targets by serial number, confirms the selection, and checks for USB replacement or disconnection before calls. It validates personalized network plans before sending them. Readback is used where the printer API permits it; an unavailable or mismatched readback is not reported as a verified success. Sequential execution keeps progress and failures attributable to individual printers.

## Validation and limits

The inspected source and local development notes document application implementation, JVM tests and Android build checks. They do **not** document a completed printer-hardware qualification campaign for the TC22, specific printer/firmware combinations, network resets or firmware updates. The public repository therefore makes no universal compatibility, throughput or zero-popup USB claim.

USB Host/OTG support, suitable cabling or a powered hub, Android permission, printer firmware and exposed Link-OS settings determine what works on a given setup. Vendor-specific USB permission pre-grant through Zebra MX/StageNow is an optional provisioning path and is not required by the core Android USB workflow; it has not been validated as a zero-popup capability here. Firmware completion and post-reboot reconnection must be verified on real hardware. A send-only success confirms the transport operation, not the physical effect of a command.

## Use cases and operational value

- Stage several compatible printers with a shared command sequence while retaining individual results.
- Prepare serial-number-specific network settings before deployment.
- Reuse profiles for maintenance and technical support from an Android device.

See the [workflow and operational impact case study](docs/BUSINESS-IMPACT.md) for a representative process and evaluation criteria. Screenshots and demonstrations may be added when available.

## Project status and availability

**Functional Android application; hardware coverage is still being documented.** This public repository is a documentation showcase, not a software distribution. It contains no application source code, installers or downloadable builds. No software license or permission to use the underlying application is granted by this showcase. ZDT is an independent utility, not an official Zebra product.

## Author

Developed by [EddyDoss](https://github.com/EddyDoss).
