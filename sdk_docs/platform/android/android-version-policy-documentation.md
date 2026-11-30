---
title: "Android Version Policy"
sidebar_position: 3
slug: 'android_version_details'
---

## Android Versions - An overview

| Platform Version | API Level | VERSION_CODE |
| --- | --- | --- |
| Android 16 | 36 | BAKLAVA |
| Android 15 | 35 | VANILLA_ICE_CREAM |
| Android 14 | 34 | UPSIDE_DOWN_CAKE |
| Android 13 | 33 | TIRAMISU |
| Android 12 | 32 | S_V2 |
| | 31 | S |
| Android 11 | 30 | R |
| Android 10 | 29 | Q |
| Android 9 | 28 | P |
| Android 8.1 | 27 | O_MR1 |
| Android 8.0 | 26 | O |
| Android 7.1.1, Android 7.1 | 25 | N_MR1 |
| Android 7.0 | 24 | N |
| Android 6.0 | 23 | M |
| Android 5.1 | 22 | LOLLIPOP_MR1 |
| Android 5.0 | 21 | LOLLIPOP |

## Frequently Asked Questions

### What does the *target android version* mean?

- Every new Android version introduces changes that bring security and performance improvements and enhance the Android user experience.
- Some of these changes only apply to apps that explicitly declare support through their `targetSdkVersion` manifest attribute (also known as the target API level).
- Configuring the app to target a recent API level ensures that users can benefit from these improvements, while your app can still run on older Android versions.
- It is the **Android version the app was designed and tested on.** This is more like a certification or sign-off you are giving the Android OS as a hint to how it should handle your app in terms of OS features.

### Which is Sharpsell’s target a*ndroid version?*

- [Android 15 / API 35+](https://developer.android.com/about/versions/15) and the target SDK version is **36**

### My app’s target android version is different from that of sharpsell. How do I integrate sharpsell SDK?

- We would recommend you update the target android version and compile SDK version of your application in the same as the sharpsell SDK versions, by doing this it will be easy to the compilation as well as target API-level features will be effective in both sharpsell SDK and your application.
- To integrate Sharpsell SDK please follow the Android setup guide in this documentation.

## What is `API Level`?

API Level is an integer value that uniquely identifies the framework API revision offered by a version of the Android platform, There is an image on the top for you to take a look at.

```
<uses-sdk android:minSdkVersion="integer"
          android:targetSdkVersion="integer"
          android:maxSdkVersion="integer" />
```

Applications can use a manifest element provided by the framework API — `<uses-sdk>` — to describe the minimum and maximum API Levels under which they are able to run, as well as the preferred API Level that they are designed to support. The element offers three key attributes:

- `android:minSdkVersion` — Specifies the minimum API Level on which the application is able to run. The default value is "1".
- `android:targetSdkVersion` — Specifies the API Level on which the application is designed to run. In some cases, this allows the application to use manifest elements or behaviours defined in the target API Level, rather than being restricted to using only those defined for the minimum API Level.
- `android:maxSdkVersion` — Specifies the maximum API Level on which the application is able to run. Declaring this attribute is **not recommended.** Please read the `[<uses-sdk>](https://developer.android.com/guide/topics/manifest/uses-sdk-element)` documentation before using this attribute.

**Caution**:

If you do not declare this attribute, the system assumes a default value of "1", which indicates that your application is compatible with all versions of Android. If your application is *not*
compatible with all versions and you have not declared the proper **`minSdkVersion`**, then when installed on a system, the application will crash during runtime when attempting to access the unavailable APIs.

### Sharpsell Sdk’s minimum and target version.

| Minimum Sdk Version | 28 |
| --- | --- |
| Target Sdk Version | 36 |
| Compile Sdk Version | 36 |
| Max Sdk Version | Not defined. |

### Compatibility check for target version

| Android version of the user’s device | Sharpsell UX and behaviour |
| --- | --- |
| Higher than Sharpsell’s target version | It will run without a problem and also have the feature's effects.
For example, setting this value to "11" or higher allows the system to apply a new default theme (Holo) to your app when running on Android 3.0 or higher… |
| Same as  Sharpsell’s target version | It will run without a problem and also have the feature's effects. |
| Lower than Sharpsell’s target version | It will run the application without any problem, but if any features are specifically developed or supported in a higher version, they may not be available on older versions. |

### Compatibility check for minimum supported version

| Android version of the user’s device | Sharpsell UX and behaviour |
| --- | --- |
| Higher than Sharpsell’s minimum supported version | The application has no problem in both compile time and run time. |
| Lower than Sharpsell’s minimum supported version | The application will not be installed. |