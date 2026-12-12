# ZDT — Workflow and Operational Impact

[Back to project overview](../README.md)

## Problem statement

Industrial printer staging can require the same configuration on several devices, alongside printer-specific values such as static IP addresses. Repeating the work manually for each printer increases handling and makes it harder to associate a result with the correct physical unit.

## Representative workflow

This is an illustrative process, not a record of a customer deployment or a measured performance result.

1. Connect compatible Zebra printers to an Android device with USB Host support and grant Android USB access where requested.
2. Select Single mode for one printer or Deployment mode for several. Confirm the selected serial numbers before communicating.
3. Prepare a ZPL command, reusable profile, settings change or network plan. For printer-specific network values, validate the serial-number mapping and preview each target.
4. Execute the operation **one printer at a time**. Keep an individual result for each target; a failure does not automatically erase earlier results or prevent the coordinator from recording later outcomes.
5. Read back settings where supported and check the physical printer before operational use.

## Process comparison

### Repeated manual handling

~~~mermaid
flowchart LR
    B0["Connect one printer"] --> B1["Apply configuration"]
    B1 --> B2["Record result"]
    B2 --> B3["Repeat for the next printer"]
~~~

### Application-assisted handling

~~~mermaid
flowchart LR
    A0["Connect and identify printers"] --> A1["Confirm serial numbers"]
    A1 --> A2["Prepare and validate plan"]
    A2 --> A3["Execute sequentially"]
    A3 --> A4["Review each result and verify"]
~~~

## Operational value

- Reuse a common command sequence or profile across selected compatible printers.
- Associate personalized network settings and outcomes with printer serial numbers.
- Carry out preparation and deployment from an Android host rather than requiring a workstation for every step.
- Surface permission, disconnect, response timeout and readback problems per target instead of treating a group as one opaque result.

These are workflow benefits, not quantified time savings or guaranteed outcomes.

## Implemented scope and validation boundary

The inspected ZDT source implements USB discovery, target confirmation, bidirectional command transport, capability-based settings, profiles, network planning and a sequential firmware workflow. Local software tests exercise domain behavior with fakes; they do not prove printer compatibility.

Real-device validation remains specific to the Android host, USB hub and cables, printer model and firmware, exposed settings and command language. The inspected development record does not establish a completed TC22/printer validation matrix or verified firmware and network-reset outcomes. Optional Zebra MX provisioning for USB permission pre-grant is separate from the standard Android permission flow and should be evaluated on the target terminal before making a zero-popup claim.

## Evaluation criteria

These are proposed checks, not published test results.

- Device discovery, USB permission and serial-number confirmation on a representative Android host.
- Actual printer responses and resulting configuration for representative commands.
- Per-printer outcomes with multiple printers connected through the intended hub.
- Readback after settings or network changes when the printer supports it.
- Firmware progress, reboot behavior and reconnection on specific supported printer/firmware combinations.

## Publication scope

This case study is documentation only. No source code, customer information, internal configuration data or executable builds are included.
