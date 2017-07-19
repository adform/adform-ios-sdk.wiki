## Changing ADX Domain

It is possible to change ad exchange server by specifying a server domain that should be used by SDK. To do so you need to use `setDomain:` method on `AdformSDK` class. There are three standard ADX domain values:
1. `kAFAdxDomainEUR` - an ADX server located in Eurupe;
2. `kAFAdxDomainUSA` - an ADX server located in USA;
3. `kAFAdxDomainDefault` - a default ADX server, at the moment this value is equal `kAFAdxDomainEUR`.

You can also set another custom ADX domain provided to you by Adform.

It is important that you set ADX domain before loading any ads. The best place to set this configuration is `application:didFinishLaunchingWithOptions:` app delegate method.

An example bellow shows you how to change ADX domain used by SDK:

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions

	// Set one of the standard ADX domains:
	[AdformSDK setDomain: kAFAdxDomainUSA];

	// Set a custom ADX domain:
	[AdformSDK setDomain: @"adxXXX.adform.net"];

	...
}
```

For more information feel free to contact support.