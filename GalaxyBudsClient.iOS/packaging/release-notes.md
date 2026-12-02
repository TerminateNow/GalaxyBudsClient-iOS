iOS build of Galaxy Buds Client for jailbroken iPhones.

## Downloads
- **GalaxyBudsManager_…_jailbreak.ipa**: the app. Install it with TrollStore Lite.
- **com.galaxybudsclient.budsrfcomm_…_iphoneos-arm64.deb**: BudsBridge, the Bluetooth bridge the app needs (background service plus a `bluetoothd` tweak).
- **com.galaxybudsclient.noisecc_…_iphoneos-arm64.deb**: optional. A Control Center noise control module, the connection popup and the battery notification.

## Requirements
- A rootless jailbreak (Dopamine) with ElleKit.
- **iOS 15.8.8 (19H422) only.** The BudsBridge tweak is hardcoded for that `bluetoothd` build and refuses to load on any other.
- The Control Center module needs CCSupport.
