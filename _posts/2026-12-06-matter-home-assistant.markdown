---
title:  "Troubleshooting Matter in Home Assistant: Govee and IKEA KAJPLATS0"
date:   2026-12-06 17:00:00 +0000
categories: tech tutorial HomeLab Home Assistant Matter Thread
toc: true
toc_label: "Contents"
---


Adding Matter devices to Home Assistant should be straightforward. However, I recently encountered commissioning issues with four Govee lights (Matter over Wi-Fi) and IKEA KAJPLATS bulbs (Matter over Thread).

Both presented similar symptoms but required different solutions.

## Environment

| Component | Version / Model |
|---|---|
| Home Assistant Core | 2026.9.4 |
| Home Assistant OS | 18.3 |
| Supervisor | 2026.12.0 |
| Thread Border Router | Home Assistant Connect ZBT-2 |
| OpenThread Agent | 0.3.0-76fb21d6 |
| Thread | 1.4.0 |
| Smartphone | iPhone 15 Pro |
| Network | TP-Link Deco Mesh |

No Apple HomePod, Apple TV or IKEA DIRIGERA hub was used.

## Govee — Matter over Wi-Fi

### Problem

The four Govee lights could not be commissioned directly through Home Assistant. The Govee application reported that Matter was already configured, and factory resets did not resolve the commissioning issues.

### Solution

The workaround was to commission the devices through Apple Home first and then share them with Home Assistant using Matter Multi-Admin.

1. Add the light to Apple Home using its Matter QR code.
2. Enable pairing mode in the accessory settings.
3. Copy the newly generated Matter pairing code.
4. Add the device to Home Assistant as an already commissioned Matter accessory.

The first light took longer to connect, but the remaining three were added quickly. All four are now working in Home Assistant.

The underlying cause of the original commissioning failure remains unknown.

## IKEA KAJPLATS — Matter over Thread

### Problem

Despite having a working ZBT-2, an active Thread network and synchronized Thread credentials on my iPhone, commissioning the IKEA KAJPLATS repeatedly failed.

The bulb could be added to Apple Home, but sharing it with Home Assistant did not work either.

The Matter Server logs repeatedly reported:

```
Commission failed: discovery of node with
discriminator 10 failed:
No commissionable device was discovered
```

The OpenThread Border Router was operational, but the bulb was not visible in its Thread network topology.

### Solution

The problem was **missing Thread credentials in the Matter Server itself**.

Although the Thread integration and iPhone had the correct credentials, the Matter Server dashboard showed that Thread credentials were not configured.

The solution was to open:

**Settings → Apps → Matter Server → Web Interface → Network Credentials → Thread**

I manually configured the credentials from my existing Home Assistant Thread network and attempted commissioning again.

The KAJPLATS successfully connected to Home Assistant.

No additional hardware, firmware updates or network infrastructure changes were required.

## What Didn't Work

- Repeated factory resets.
- Direct commissioning through the Home Assistant Companion app before correcting the configuration.
- Removing and re-adding the Govee devices in their manufacturer application.
- Using Apple Home Multi-Admin for the IKEA KAJPLATS.
- Repeatedly synchronizing Thread credentials with the iPhone.
- Cleaning up old Nanoleaf and duplicate Thread credentials from the Apple Keychain.
- Restarting the iPhone.
- Attempting to update the IKEA bulb firmware through Apple Home without an Apple Home Hub.

The main takeaway is that having a correctly configured Thread integration does not necessarily mean that the Matter Server has the required Thread credentials. Checking both can save a considerable amount of troubleshooting time.

## Further Reading

- [Home Assistant — Matter Integration](https://www.home-assistant.io/integrations/matter/)
- [Home Assistant — Thread Integration](https://www.home-assistant.io/integrations/thread/)
- [Home Assistant Connect ZBT-2](https://www.home-assistant.io/connect/zbt-2/)
- [GitHub — Home Assistant Issue #178522](https://github.com/home-assistant/core/issues/178522)
- [Apple — Pair and manage Matter accessories](https://support.apple.com/102135)
- [IKEA — Matter Firmware Release Notes](https://releases.homesmart.ikea.com/matter)
