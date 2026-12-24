## 26.3.15
* Updated dependencies

## 26.3.14
* Updated dependencies

## 26.3.13
* Updated dependencies
* Added errorBuilder in [WelcomeWidget] Called when an error occurs while loading the network image.

## 26.3.12

* Updated `easy_ads_flutter` to v26.3.12

### ⚠️ Breaking Changes

- Ad network support has changed in this release:
  - **Only AdMob ads are supported** in this version.
  - To use **both Facebook and AdMob**, use the branch `admob-fb-master`.
  - To use **all ad networks supported by previous versions**, use the branch `all-ads-master`.


## 26.0.0
* Updated dependencies

## 1.6.0

* Updated dependencies

## 1.5.1

* Fixed double show of UMP Dialog
* Updated dependencies

## 1.5.0

* Fixed GDPR issues
* Fixed Tracking transparency issues
* Updated dependencies

## 1.4.1

* Updated all the dependencies
* Added `autoDone` flag, If auto done is false, after loading a start button will be displayed, otherwise it will automatically call `onDone` and move to next route

## 1.4.0

* Updated dependencies
* `easy_ads_flutter: ^2.5.0`
* `url_launcher: ^6.3.0`
* `app_tracking_transparency: ^2.0.6`
* `unity_ads_plugin: ^0.3.20`
* `flutter_local_notifications: ^17.2.2`
* `timezone: ^0.9.4`
* Fix `AppLovinMAX.targetingData` issue with applovin max
* Add parameter `segments` in `EasyServicesManager.instance.initialize()` for applovin max. For
  details,
  see [here](https://developers.applovin.com/en/flutter/overview/data-and-keyword-passing/#segment-targeting)

## 1.3.3

* Updated dependencies
* `url_launcher: ^6.2.6`
* `in_app_review: ^2.0.9`
* `shared_preferences: ^2.2.3`
* `easy_ads_flutter: ^2.4.4`
* `app_tracking_transparency: ^2.0.5`
* `unity_ads_plugin: ^0.3.16`
* `flutter_local_notifications: ^17.1.2`
* `timezone: ^0.9.3`

## 1.3.2

* Update dependencies

## 1.3.1

* Export `AppInfo` model

## 1.3.0

* Updates dependencies

## 1.2.8

* Updates dependencies
* Update `easy_ads_flutter: ^2.3.6`

## 1.2.7

* Update Dependencies

## 1.2.6

* Update Dependencies
* Add `isShowAppOpenOnAppStateChange` check on initialization

## 1.2.5

* Plugin updates
* Adds android approving check for ads
* Adds debugger button for admob inspector in settings

## 1.2.4

* Plugin updates

## 1.2.3

* Fixes rate us message

## 1.2.2

* Fixes app open ad in welcome screen
* Adds delayInDone to manage the delay showing after initialization
* Fixes version string placement

## 1.2.1

* Update `easy-ads-flutter` to latest version

## 1.2.0

* Adds support for welcome screen
* Adds support for directly showing native dialog
* Fixes app open ad for static access

## 1.1.2

* Add support for Banner Ad size
* Add support for App Open Ad

## 1.1.1

* Add support
  for [flutter_local_notifications](https://pub.dev/packages/flutter_local_notifications)

## 1.1.0

* Add support for [easy_ads_flutter](https://pub.dev/packages/easy_ads_flutter)
* Add support for server settings and json data like wallpapers etc
* Fix url launcher error

## 1.0.0

* Initial release.
* More Settings support
* In App Review support
* Rating system support
