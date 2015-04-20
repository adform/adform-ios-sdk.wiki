# Getting Started

Adform brings brand advertising to the programmatic era at scale, making display advertising simple, relevant and rewarding!

## 1. General Info

The use of Adform SDK requires the following:

* Xcode 5.0 or later.
* iOS SDK 7.0 or later.
* Requires deployment target 6.0 or later

SDK is Automatic Reference Counting (ARC) compliant. 


![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/general_info.png)

## 2. How to import Adform Advertising SDK to your iOS project?
### 2.1. Using CocoaPods

Adform Advertising SDK is now available via CocoaPods. CocoaPods is a very popular Objective-C dependency management tool. 

* To use CocoaPods, you should first install the CocoaPods Ruby Gem (CocoaPods is built with Ruby):

````
$ sudo gem install cocoapods
````

* Next, you need to create a `Podfile`, which describes what dependencies you project has. This file should be placed in your project directory. 

````
$ pod init
````

* Next, edit `Podfile` and add the platform identifier and the list of libraries you want to use in the project.

````
platform: ios

pod 'AdformAdvertising'
````

* Finally, you have to install the selected libraries.

````
pod install
````
Thats it!

For more information about CocoaPods visit [CocoaPods site](http://cocoapods.org/about).


### 2.2. Manually

* Download the latest build version of Adform Advertising SDK.
* Drag **AdformAdvertising.framework** to your project.

![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/drag_and_drop.png)

* When asked select **Copy items into destination group's folder**.

![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/copy.png)

* Go to your application target’s configuration > General > Linked Frameworks and Libraries section and add these frameworks to your project:
   * **AdSupport.framework**
   * **EventKit.framework**
   * **EventKitUI.framework**
   * **MediaPlayer.framework**
   * **CoreTelephony.framework**
   * **SystemConfiguration.framework**
   
![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/framework.png)

* Go to your application target’s configuration > Build settings > Linking > Other Linker Flags, and set **-ObjC** flag.

![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/flag.png)

* Finaly import **AdformAdvertising.h** and you are ready to use Adform banners:
    
		#import <AdformAdvertising/AdformAdvertising.h>
		
![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/import.png)