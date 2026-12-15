# Installing Nectar

Nectar isn't on the App Store — it's distributed as an unsigned `.ipa` that you sideload yourself.

> Nectar is not affiliated with AltStore, SideStore, Apple, or Archive of Our Own. See the [README](https://github.com/kyrielie/nectar#readme) for details on privacy and what Nectar does with your data.

## Requirements

- An iPhone or iPad running **iOS / iPadOS 16 or later**.
- An Apple ID (free or paid developer account).
  - With a **free Apple ID**, sideloaded apps expire after **7 days** and are capped at **3 sideloaded apps** (10 App IDs per 7 days). Nectar + Widgets uses **2 App IDs**.
  - A **paid Apple Developer account** extends signing to 1 year and removes the 3-app cap.

---

## Option 1: AltStore / SideStore (Recommended)

1. Install [AltStore](https://altstore.io) or [SideStore](https://sidestore.io) and pair it with your Apple ID.
2. Add Nectar's source in the **Browse** (or **Sources**) tab:

   ```
   https://kyrielie.github.io/nectar/source.json
   ```

3. Find **Nectar** and tap **Install** (or **Get**).
4. When prompted about app extensions, choose **Keep App Extensions** so **Home Screen & Lock Screen Widgets** work.
5. On first launch, if iOS shows **"Unable to Verify App"**, go to **Settings → General → VPN & Device Management**, tap your Apple ID under *Developer App*, and tap **Trust**.

### Keeping it signed
- Open AltStore/SideStore at least once every 7 days (while online) to refresh the signature.
- SideStore + LocalDevVPN with a weekly Apple Shortcut is the most hands-free setup.
- If you hit the 3-app limit, consider [LiveContainer](https://github.com/LiveContainer/LiveContainer).

---

## Option 2: Sideloadly

1. Download `Nectar-unsigned.ipa` from the [Latest Release](https://github.com/kyrielie/nectar/releases/latest).
2. Install [Sideloadly](https://sideloadly.io) and connect your device.
3. Drag the `.ipa` into Sideloadly, sign in with your Apple ID, and click **Start**.
4. Every ~7 days (free Apple ID), reinstall the same `.ipa` through Sideloadly when it stops opening.

---

## Option 3: Building from Source

Building from `main` requires Xcode (iOS 17+ SDK) and `xcodegen`:

```bash
git clone --recursive https://github.com/kyrielie/nectar.git
cd nectar
brew install xcodegen
xcodegen generate
open NetNewsWire.xcodeproj
```

If you are archiving with a **free Apple ID (Personal Team)**, create `../SharedXcodeSettings/DeveloperSettings.xcconfig` (in the parent folder of `nectar/`) with:

```
DEVELOPER_ENTITLEMENTS = -dev
DEVELOPMENT_TEAM = <your Team ID>
```

Then archive (`Product → Archive`) with **Any iOS Device (arm64)** selected, reveal the `.xcarchive` in Finder, package `Products/Applications/Nectar.app` into a `Payload/` zip as `Nectar.ipa`, and install via Sideloadly.

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Source won't add | Check that `https://kyrielie.github.io/nectar/source.json` has no trailing spaces. |
| "Unable to Verify App" | Trust your certificate in **Settings → General → VPN & Device Management**. |
| App won't open after ~7 days | Its signature expired. Refresh in AltStore/SideStore or re-install via Sideloadly. |
| "Maximum app limit reached" | Free Apple IDs allow 3 sideloaded apps. Remove one or use LiveContainer. |
