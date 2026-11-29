## 🍎 iCloud3 v3.8.2-b1 (11/29/2026)

<ha-alert alert-type="error">
<b>This repository (gcobb321/icloud3_v3) is deprecated. This is its last release, it will not be updated again.</b><br>
Install this update and restart Home Assistant. iCloud3 then moves your HACS/Marketplace installation to the iCloud3 repository (gcobb321/icloud3) by itself. Nothing is reinstalled and your iCloud3 configuration is not changed.
</ha-alert>

## ⛔ What happens after you install this update

1. Install this update and restart Home Assistant.
2. A few minutes after Home Assistant finishes starting, iCloud3 switches your installation from the *iCloud3 Beta* repository to *iCloud3 Apple Device Tracker* (gcobb321/icloud3).
3. A notice is shown in **Settings > Repairs**: *iCloud3 > Switched to the iCloud3 Repository*. Read it and select **Submit** to dismiss it.

When it is done:
- *iCloud3 Beta* is no longer listed in HACS/Marketplace. *iCloud3 Apple Device Tracker* is listed as installed, with this version.
- Future updates come from the iCloud3 repository.
- Beta versions are offered as **pre-release** versions of iCloud3. To stop getting them, go to **iCloud3 Configure > Tools > iCloud3 Beta Version**, or turn off the iCloud3 *Pre-release* switch on the HACS/Marketplace iCloud3 device.

## If the switch could not be done

If iCloud3 could not make the change itself, a Repairs issue is shown instead: **iCloud3: Beta Versions are moving to the iCloud3 Repo**. Open it and select **Submit**. The reason it could not be done is in the `icloud3.log` file.

If you do not use HACS or Marketplace (you installed iCloud3 manually), download future versions from https://github.com/gcobb321/icloud3/releases.

## Why

Home Assistant 2026.11 replaced HACS with the built-in Marketplace. HACS let two repositories (icloud3 and icloud3_v3) install the same `icloud3` integration. Marketplace allows only one, so beta versions are now published as pre-releases in the iCloud3 repository.

-----

### 🎉 New and Improved Items
1. **Event Log > Apple Account Traffic** - All data requests and errors are now posted to the Event Log as a hidden item and only visible when _Action > Show Apple Rawdata Traffic_ is selected. Exporting the Event Log includes these records and can be used to help troubleshoot problems related to Apple accounts without turning on Rawdata logging.
2. **Export Event Log** - Changed the device filter to use the one selected for Log Level=Rawdata. Also added the Apple Rawdata Traffic items to the log.
3. **Stale Location Data** - Changed how a stale location is determined to decrease the sensitivity and increase the time used to determine if the data is stale.

### 🐞 Bug Fixes
1. **MacBooks and iMacs** - Fixed a problem where *MacBook*, *MacBook Pro*, *MacBook Air* and *iMac* devices were assigned an *iPhone* device type. They were set up as *Tracked* instead of *Monitored* devices, which caused extra location requests when the Mac was asleep. Existing configurations are corrected when iCloud3 starts. You may want to change these devices to *Monitored* on the *Update Device* screen.
2. **Disabled MobApp devices** - The Configure Devices List and the Mobile App device selection list now show *Disabled in HA* instead of *Unknown MobApp Entity* for disabled Mobile App devices.
3. **Alert Error** - Fixed a timing problem setting up Apple Accounts where an error was adding a message to the Alerts List before it was completely set up.