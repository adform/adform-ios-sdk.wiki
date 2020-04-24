# Getting Started

## IOS 9 Support

### App Transport Security

As you may be aware, with the upcoming introduction of iOS 9, Apple will be urging application developers towards greater security. This is a program called App Transport Security (ATS) and is documented in more detail in an [Apple tech note](https://developer.apple.com/library/prerelease/ios/technotes/App-Transport-Security-Technote/).

Applications built for iOS 9 will be asked to choose one of the following four security models for external resources:
* ATS for all resources (the default)
* ATS for all, with exceptions: the app will allow insecure http requests to a limited set of whitelisted domains.
* ATS disabled, with exceptions: the app will allow insecure http requests to all domains, *except* for a set of listed domains for which https is required
* ATS fully disabled

Adform Advertising SDK is fully compatible with Apple security requirements and supports ATS, so no additional changes required for that. 

### Query schemes

In iOS 9 you must whitelist any URL schemes that your App wants to query. Our sdk uses "sms" and "tel" URL schemes to determine if device can send sms and make phone calls. Therefore, to avoid possible problems on IOS9 we recommend you to add "sms" and "tel" schemes to the white-list. To do so, developers should add the following to their plist:

```
    <key>LSApplicationQueriesSchemes</key>  
    <array>  
         <string>sms</string>  
         <string>tel</string>  
    </array>  
```

## 1. General Info

The use of Adform SDK requires the following:

* Xcode 9.0 or later.
* Requires deployment target 8.0 or later

SDK is Automatic Reference Counting (ARC) compliant. 

## 2. How to import Adform Advertising SDK to your iOS project?
### 2.1. Using CocoaPods

Adform Advertising SDK is available via [CocoaPods](https://cocoapods.org/). To integrate SDK using CocoaPods, you need to edit `Podfile` and specify the `AdformAdvertising` pod.

```
pod 'AdformAdvertising', '~> 2.13.4'
```

For more information about CocoaPods visit [CocoaPods site](http://cocoapods.org/about).

### 2.2. Using Carthage

Adform Advertising SDK is available via Carthage. 

* To integrate SDK using Carthage, you need to specify it in `Cartfile`.

```
binary "https://raw.githubusercontent.com/adform/adform-ios-sdk/master/AdformAdvertising.json" ~> 2.13.4
```

* Adform Advertising SDK is distributed as a static framework. Therefore, you should not add it as input/output files in Carthage copy-frameworks Build Phase.

For more information about Carthage visit [Carthage site](https://github.com/Carthage/Carthage).

### 2.3. Manually

* Download the latest build version of Adform Advertising SDK.
* Drag **AdformAdvertising.framework** to your project.

![alt tag](Screenshots/drag_and_drop.png)

* When asked select **Copy items into destination group's folder**.

![alt tag](Screenshots/copy.png)

* Then select **AdformTracking.framework** in the project navigator, go to file inspector, and add it to your application's target (Target Membership).

* Finally import **AdformAdvertising.h** and you are ready to use Adform mobile banners:
```objc
@import AdformAdvertising;
```

### 2.4. Troubleshooting

* If you get a `missing symbols error`, it may mean that automatic framework linking has failed, in this case try to add these dependencies explicitly to your project:
  - `UIKit.framework`;
  - `CoreGraphics.framework`;
  - `QuartzCore.framework`;
  - `SystemConfiguration.framework`;
  - `MediaPlayer.framework`;
  - `AdSupport.framework`;
  - `CoreTelephony.framework`;
  - `CoreLocation.framework`;
  - `CoreMedia.framework`;
  - `AVFoundation.framework`;
  - `SafariServices.framework`;
  - `WebKit.framework`;

* If you get a `bundle format unrecognized, invalid, or unsutable` error while integrating the SDK, it probably means one of two problems:

  - That you are integrating SDK with Carthage and have added AdformAdvertising.framework and to input/output files in Carthage copy-frameworks Build Phase. You should not add this framework to copy-frameworks Build Phase.
  - You have selected `Embed` in Framework and Libraries project configuration. This configuration should be selected to `Do Not Embed`.

* To start coding check [basic AdInline integration guide](Integrating-Inline-Ad).