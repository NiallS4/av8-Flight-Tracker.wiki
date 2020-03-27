# av8 - Flight Tracking App

A flight tracking app for Android. This was primarily developed from January to March 2020 by myself and Karl Finnerty for our DCU Computer Applications 3rd Year Project.

### App features

* Map which displays all aircraft within 180 km of the user's current location or a location of their choosing. Details on each plane are shown in an expandable infobox.
* Augmented Reality (AR) feature which renders all nearby aircraft as markers on the user's phone camera, relative to the angle and orientation of the phone.
* Filtering system to only show aircraft based on airline, aircraft type or country of registration.
* Heat maps which colour aircraft based on altitude or speed.
* Search aircraft by registration.
* View all military aircraft positions in the world.

Detailed explanations of the app's features are included in the user manual.

av8 Map                    |  av8 AR
:-------------------------:|:-------------------------:
![alt text](https://github.com/NiallS4/av8-Flight-Tracker/blob/master/user_manual/images/expanded_infobox.png?raw=true "av8 Map with Expanded Inbfobox")  |  ![alt text](https://github.com/NiallS4/av8-Flight-Tracker/blob/master/user_manual/images/ar1.png?raw=true "av8 AR Feature")

### Requirements

* Android device running at least Android 7.0 (“Nougat”).
* Google Play Services for AR (ARCore) must be installed to use the AR component. A list of compatible devices is available here: https://developers.google.com/ar/discover/supported-devices
* An **ADS-B Exchange API Key is required**. Keys are available on [RapidAPI](https://rapidapi.com/adsbx/api/adsbexchange-com1/) and cost $9.99 USD per month.

### Installation Guide

1. It is necessary to add your ADS-B Exchange API key to the *strings.xml* file. This is located at *code/av8/app/src/main/res/values*. Add your API key to the string resource *adsb_api_key*.

2. Open Android Studio, click *Build* -> *Build Bundle(s) / APK(s)* -> *Build APK(s)*.

3. Copy the file *app-debug.apk* to your Android device. Click *locate* when the APK has been built, otherwise navigate to *code/av8/app/build/outputs/apk/debug*.

4. Before installing the app, first ensure that installing apps from unknown sources is enabled. It should be possible to find this option in the device settings by searching for it. Otherwise a web search with your device and/or Android OS version should tell you where to find this setting.

5. Select the APK file on your Android device and choose “install” when prompted.

It is necessary to grant location and camera access to make use of the app’s full functionality (including the AR).
