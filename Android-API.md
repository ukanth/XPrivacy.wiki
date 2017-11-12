# Android API informations related to xprivacy

## API Level limitations coming from xposed
Currently rovo89 is [providing xposed](http://dl-xda.xposed.info/framework/) for the API levels 21 to 25.

Additionally we need to set the xposedminversion to 88 in the AndroidManifest.xml to ensure the right xposed version for Nougat. 

 --> min SDK Version: 21

 --> target SDK version: 25

## Baseline [original xprivacy](https://github.com/M66B/XPrivacy)
According to the [documentation](https://github.com/M66B/XPrivacy#features) of the original xprivacy, it should work with the Android versions 4.0.3 - 6.0.1 aka Ice Cream Sandwich, Jelly Bean, KitKat, Lollipop, Marshmallow. 

Lollipop was the last version [XPrivacy](https://github.com/ukanth/XPrivacy/issues/1) was really updated for.

## API changes from 15 to 16 , ICS to Jelly Bean, 4.0.3 to 4.1.2
[List of changes](https://developer.android.com/sdk/api_diff/16/changes.html)

Added:

[NsdManager](https://developer.android.com/reference/android/net/nsd/NsdManager.html) could be used to find other devices at the same network offering a certain service.

## API changes from 16 to 17 , inside Jelly Bean, 4.1.2 to 4.2.2
[List of changes](https://developer.android.com/sdk/api_diff/17/changes.html)

Nothing relevant added.

## API changes from 17 to 18 , inside Jelly Bean, 4.2.2 to 4.3.1
[List of changes](https://developer.android.com/sdk/api_diff/18/changes.html)

Added:

**android.hardware.location** Package. There is no Google documentation because it is removed again with SDK21.

## API changes from 18 to 19 , Jelly Bean to KitKat, 4.3.1 to 4.4.4
[List of changes](https://developer.android.com/sdk/api_diff/19/changes.html)

Added:

[**android.nfc.cardemulation**](https://developer.android.com/reference/android/nfc/cardemulation/package-summary.html) This allows any Android application to emulate a card and talk directly to the NFC reader.

## API changes from 19 to 20 , KitKat Wear, 4.4.4 to 4.4W
[List of changes](https://developer.android.com/sdk/api_diff/20/changes.html)

Nothing added, just changes on existing elements.

## API changes from 20 to 21 , KitKat to Lollipop, 4.4W to 5.0.2
[List of changes](https://developer.android.com/sdk/api_diff/21/changes.html)

Removed:
**android.hardware.location**

Added:

[**android.app.usage**](https://developer.android.com/reference/android/app/usage/package-summary.html) 

[**android.hardware.camera2**](https://developer.android.com/reference/android/hardware/camera2/package-summary.html) The android.hardware.camera2 package provides an interface to individual camera devices connected to an Android device. It replaces the deprecated Camera class.

[**android.media.projection**](https://developer.android.com/reference/android/media/projection/package-summary.html) A token granting applications the ability to capture screen contents and/or record system audio. 

[**android.service.voice**](https://developer.android.com/reference/android/service/voice/package-summary.html) Is a basic element for voice detection and interaction.

[**android.system**](https://developer.android.com/reference/android/system/package-summary.html) Access to low-level system functionality. Most of these are system calls. Most users will want to use higher-level APIs where available, but this class provides access to the underlying primitives used to implement the higher-level APIs.

[**android.telecom**](https://developer.android.com/reference/android/telecom/package-summary.html) The Android Telecom framework is responsible for managing calls on an Android device.

## API changes from 21 to 22 , inside Lollipop, 5.0.2 to 5.1.1
[List of changes](https://developer.android.com/sdk/api_diff/22/changes.html)

Added:

[**android.service.carrier**](https://developer.android.com/reference/android/service/carrier/package-summary.html) android.service.carrier.CarrierMessagingService A service that receives calls from the system when new SMS and MMS are sent or received.

## API changes from 22 to 23 , Lollipop to Marshmallow, 5.1.1 to 6.0.1
[List of changes](https://developer.android.com/sdk/api_diff/23/changes.html)

Added:

[**android.hardware.fingerprint**](https://developer.android.com/reference/android/hardware/fingerprint/package-summary.html) A class that coordinates access to the fingerprint hardware.

[**android.service.chooser**](https://developer.android.com/reference/android/service/chooser/package-summary.html) A chooser target represents a specific deep link target into an application exposed for selection by the user. This might be a frequently emailed contact, a recently active group messaging conversation, a folder in a cloud storage app, a collection of related items published on a social media service or any other contextually relevant grouping of target app + relevant metadata.

## API changes from 23 to 24 , Marshmallow to Nougat, 6.0.1 to 7.0
[List of changes](https://developer.android.com/sdk/api_diff/24/changes.html)

Added:

[**android.os.health**](https://developer.android.com/reference/android/os/health/package-summary.html) The android.os.health package contains a set of classes to provide data to track the system resources of applications. 

[**android.service.vr**](https://developer.android.com/reference/android/service/vr/package-summary.html) A service that is bound from the system while running in virtual reality (VR) mode. 

## API changes from 24 to 25 , inside Nougat, 7.0 to 7.1.2
[List of changes](https://developer.android.com/sdk/api_diff/25/changes.html)

Nothing added, just changes on existing elements.

## API changes from 25 to 26 , Nougat to Oreo, 7.1.2 to 8.0
[List of changes](https://developer.android.com/sdk/api_diff/26/changes.html)

Added:

[**android.companion**](https://developer.android.com/reference/android/companion/package-summary.html) On devices running Android 8.0 (API level 26) and higher, you can customize the pairing request dialog when trying to pair with [companion devices](https://developer.android.com/guide/topics/connectivity/companion-device-pairing.html) over Bluetooth, BLE, and Wi-Fi. 

[**android.net.wifi.aware**](https://developer.android.com/reference/android/net/wifi/aware/package-summary.html) Using the Wi-Fi Aware APIs, applications can advertise services, discover peers which are advertising services, and connect to them. Wi-Fi Aware is independent of Wi-Fi infrastructure (i.e. a device may or may not be associated with an AP concurrent to using Wi-Fi Aware). 

[**android.net.wifi.hotspot2**](https://developer.android.com/reference/android/net/wifi/hotspot2/package-summary.html), [**android.net.wifi.hotspot2.omadm**](https://developer.android.com/reference/android/net/wifi/hotspot2/omadm/package-summary.html), [**android.net.wifi.hotspot2.pps**](https://developer.android.com/reference/android/net/wifi/hotspot2/pps/package-summary.html) Are classes for the [hotspot 2.0](https://en.wikipedia.org/wiki/Hotspot_(Wi-Fi)#Hotspot_2.0) infrastructure.

[**android.service.autofill**](https://developer.android.com/reference/android/service/autofill/package-summary.html), [**android.view.autofill**](https://developer.android.com/reference/android/view/autofill/package-summary.html) Are classes for the [Autofill Framework](https://developer.android.com/guide/topics/text/autofill.html)
.
## API changes from 26 to 27 , Oreo inside, 8.0 to 8.1
[List of changes](https://developer.android.com/sdk/api_diff/27/changes.html)

Nothing added, just changes on existing elements.