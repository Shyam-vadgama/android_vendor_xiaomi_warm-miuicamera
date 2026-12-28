# MiuiCamera (AOSP-ready prebuilt module for Redmi A4 5G / POCO C75 5G / warm)

Source dump: `OS3.0.303.0.WGVINXM` (`Shyam07/android_dump_Xiaomi_mivendor`)

## Patches Applied in `MiuiCamera.apk`
1. `smali_classes2/a4/i.smali`: Normalized `warm_*` (e.g. `warm_global`) -> `warm` so `com.mi.device.Warm` loads on AOSP builds where `ro.product.device=warm_global`.
2. `smali_classes2/com/android/camera/log/LogUtil.smali`: Stopped `DEBUG_OS` from defaulting to `true` when `Build.VERSION.INCREMENTAL` is not an official MIUI/HyperOS version string.
3. `smali_classes2/com/android/camera2/compat/theme/custom/mm/manually/ManualWorkspaceItem.smali`: Guarded `getValueDisplayString()` resource lookups (`<= 0`) to prevent Pro-mode crashes (`66700000`).
4. `smali_classes3/c7/e.smali`: Graceful fallback in `hookActivityResources()` when ResGuard reflection fails.
5. `smali_classes3/g6/d.smali` + `smali/z/B.smali`: Defaulted `ro.miui.build.region` to `global` and suppressed `MIVILutSaver` message `0xd` (`权限受限，请联系研发` Chinese toast).
6. `smali_classes3/叞...smali` + `smali_classes3/杖...smali` + `smali_classes4/com/xiaomi/engine/MiCameraAlgo.smali` + `smali_classes2/k3/{d,e}.smali` + `smali/F1/m.smali` + `smali/y1/c.smali`: Standard Qualcomm CamX HAL path (`r3()=false`, `shotType=0`, `operatingMode=0x0` fallback for Portrait/Night, `UnsatisfiedLinkError` guards) — live-verified across Photo, Video, Ultra HD 50MP, Pro, Portrait, Night, and Time-lapse on `warm`.

## ROM Build Integration
1. Copy `warm-miuicamera/` to `vendor/xiaomi/warm-miuicamera/` in your LineageOS / LunarisOS source tree.
   *(If using another path, update `PRODUCT_SOONG_NAMESPACES` inside `miuicamera.mk`.)*
2. Add this single line to `device/xiaomi/warm/device.mk`:
   ```makefile
   $(call inherit-product-if-exists, vendor/xiaomi/warm-miuicamera/miuicamera.mk)
   ```
3. Build normally (`m MiuiCamera` or full ROM build).

## Phone Test Cleanup (Optional)
While testing on live LunarisOS before flashing the new ROM build, temporary global hidden-API exemptions were enabled. To revert them after uninstalling the test APK:
```bash
adb uninstall com.android.camera
adb shell settings delete global hidden_api_policy
adb shell settings delete global hidden_api_blacklist_exemptions
```
