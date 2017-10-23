# Android API informations related to xprivacy

## API Level limitations coming from xposed
Currently rovo89 is [providing xposed](http://dl-xda.xposed.info/framework/) for the API levels 21 to 25.

Additionally we need to set the xposedminversion to 88 in the AndroidManifest.xml to ensure the right xposed version for Nougat. 

 --> min SDK Version: 21

 --> target SDK version: 25

## Baseline [original xprivacy](https://github.com/M66B/XPrivacy)
According to the [documentation](https://github.com/M66B/XPrivacy#features) of the original xprivacy, it should work with the Android versions 4.0.3 - 6.0.1 aka Ice Cream Sandwich, Jelly Bean, KitKat, Lollipop, Marshmallow. This **could** mean that the API levels 15 to 23 are already covered by the original xposed hooks.
**Needs to be clarified directly with M66B.**

## API changes from 15 to 16 , ICS to Jelly Bean, 4.0.3 to 4.1.2
[List of changes](https://developer.android.com/sdk/api_diff/16/changes.html)

Hooks to be removed from xprivacy (because API is not longer maintained by rovo89 and the xprivay fork):
low prio

## API changes from 16 to 17 , inside Jelly Bean, 4.1.2 to 4.2.2
[List of changes](https://developer.android.com/sdk/api_diff/17/changes.html)

Hooks to be removed from xprivacy:
low prio

## API changes from 17 to 18 , inside Jelly Bean, 4.2.2 to 4.3.1
[List of changes](https://developer.android.com/sdk/api_diff/18/changes.html)

Hooks to be removed from xprivacy:
low prio

## API changes from 18 to 19 , Jelly Bean to KitKat, 4.3.1 to 4.4.4
[List of changes](https://developer.android.com/sdk/api_diff/19/changes.html)

Hooks to be removed from xprivacy:
low prio

## API changes from 19 to 20 , KitKat Wear, 4.4.4 to 4.4W
[List of changes](https://developer.android.com/sdk/api_diff/20/changes.html)

Hooks to be removed from xprivacy:
low prio

## API changes from 20 to 21 , KitKat to Lollipop, 4.4W to 5.0.2
[List of changes](https://developer.android.com/sdk/api_diff/21/changes.html)

Hooks to be removed from xprivacy:
low prio

## API changes from 21 to 22 , inside Lollipop, 5.0.2 to 5.1.1
[List of changes](https://developer.android.com/sdk/api_diff/22/changes.html)

Nothing to do.

## API changes from 22 to 23 , Lollipop to Marshmallow, 5.1.1 to 6.0.1
[List of changes](https://developer.android.com/sdk/api_diff/23/changes.html)

Nothing to do.

## API changes from 23 to 24 , Marshmallow to Nougat, 6.0.1 to 7.0
[List of changes](https://developer.android.com/sdk/api_diff/24/changes.html)

Hooks to be added to xprivacy:

## API changes from 24 to 25 , inside Nougat, 7.0 to 7.1.2
[List of changes](https://developer.android.com/sdk/api_diff/25/changes.html)

Hooks to be added to xprivacy:

## API changes from 25 to 26 , Nougat to Oreo, 7.1.2 to 8.0
[List of changes](https://developer.android.com/sdk/api_diff/26/changes.html)

Not yet relevant, there is no xposed for Oreo available.