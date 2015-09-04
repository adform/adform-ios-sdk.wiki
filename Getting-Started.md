# Getting Started

## IOS 9 Support

## 1. General Info

The use of Adform SDK requires the following:

* Xcode 6.0 or later.
* iOS SDK 8.0 or later.
* Requires deployment target 6.0 or later

SDK is Automatic Reference Counting (ARC) compliant. 


![alt tag](Screenshots/general_info.png)

## 2. How to import Adform Advertising SDK to your iOS project?
### 2.1. Using CocoaPods

Adform Advertising SDK is now available via CocoaPods. CocoaPods is a very popular Objective-C dependency management tool. 

* To use CocoaPods, you should first install the CocoaPods Ruby Gem (CocoaPods is built with Ruby):

```
$ sudo gem install cocoapods
```

* Next, you need to create a `Podfile`, which describes what dependencies you project has. This file should be placed in your project directory. 

```
$ pod init
```

* Next, edit `Podfile` and add the platform identifier and the list of libraries you want to use in the project.

```
platform :ios, '8.0'

target :test do

	pod 'AdformAdvertising'

end
```

* Finally, you have to install the selected libraries.

```
pod install
```

Thats it! 

**Just dont forget that after installing cocoapods you have to open your project through App.xcworkspace.**

For more information about CocoaPods visit [CocoaPods site](http://cocoapods.org/about).


### 2.2. Manually

* Download the latest build version of Adform Advertising SDK.
* Drag **AdformAdvertising.framework** to your project.

![alt tag](Screenshots/drag_and_drop.png)

* When asked select **Copy items into destination group's folder**.

![alt tag](Screenshots/copy.png)

* Go to your application targets configuration > General > Linked Frameworks and Libraries section and add these frameworks to your project:
   * **AdSupport.framework**
   * **EventKit.framework**
   * **EventKitUI.framework**
   * **MediaPlayer.framework**
   * **CoreTelephony.framework**
   * **SystemConfiguration.framework**
   * **CoreLocation.framework**
   
![alt tag](Screenshots/framework.png)

* Finally import **AdformAdvertising.h** and you are ready to use Adform mobile banners:
```objc
	#import <AdformAdvertising/AdformAdvertising.h>
```
		
![alt tag](Screenshots/import.png)		

* To start coding check [basic AdInline integration guide](Integrating-Inline-Ad).