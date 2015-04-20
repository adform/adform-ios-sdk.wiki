## What does ad view position mean?
When creating an ad view you can provide three ad view positions:

1. **`AFAdViewPositionTop`** - ad view is automatically positioned at the top of its container view, horizontaly centered in it. You should not set its frame manualy because it may result in unexpected ad view behavior.
2. **`AFAdViewPositionBottom`** - ad view is automatically positioned at the bottom of its container view, horizontaly centered in it. You should not set its frame manualy because it may result in unexpected ad view behavior.
3. **`AFAdViewPositionCustom`** - when using this position, you must manually position the ad view in its container view by setting frame.origin property. The example code provided below shows you how to position an ad view manually. You should use this position type only if you want to add an ad view inside your applications content, eg. place it inside scroll view together with other application content.

		//Create new ad view with position AFAdViewPositionCustom
		AFAdView *adView = [[AFAdView alloc] initWithMasterTagId:mtag position:AFAdViewPositionCustom];
		
		//Set presenting viewController
    	adView.presentingViewController = self;

		//Get ad view frame property
    	CGRect frame = adView.frame;

		//Calculate ad view origin to place banner bellow label, horizontally centered in scrollView
    	frame.origin = CGPointMake((self.scrollView.frame.size.width - adView.frame.size.width) / 2, self.label.frame.origin.y + self.label.frame.size.height);

		//Set new, calculated ad view frame
    	adView.frame = frame;

		//Add ad view to scrollView
    	[self.scrollView addSubview:adView];

		//Initiate ad loading
    	[adView loadAd];

![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/custom_size.png)