## AFAdViewDelegate and AFInterstitialViewDelegate protocols
You can use `AFAdViewDelegate` and `AFInterstitialViewDelegate` protocols to get callbacks when ad view states change or events occure. By using these protocols you can track ad view load state, get callbacks about their visibility changes ant be informed about various events such as when ad view opens an internal web browser or a modal view. An example below shows you how to track ad view loading state, analogous code can be used with interstitial ad views.

	...
	//We must define that our view conntroller conforms to AFAdViewDelegate protocol
	@interface ViewController () <AFAdViewDelegate>

	...
	
	- (void)viewDidLoad
	{
   		[super viewDidLoad];
		// Do any additional setup after loading the view, typically from a nib.
    
    	//Create an AFAdView object
    	AFAdView *adView = [[AFAdView alloc] initWithMasterTagId:444444 position:AFBannerPositionBottom];

		//Set a delegate to the newly created AFAdView object
    	adView.delegate = self;

		//Add it to view hieararchy and start loading
    	[self.view addSubview:adView];        
    	[adView loadAd];
	} 

	...
	
	//Finaly we must define two methods which will get called when our ad view either finishes loading or fails to load
	
	- (void)adViewDidLoadAd:(AFAdView *)adView {
    	
    	//This method gets called when an ad view finishes loading a new ad
	}

	- (void)adViewDidFailToLoadAd:(AFAdView *)adView withError:(NSError *)error {
    
    	//This method gets called when an ad view fails to load an ad
    	//An error object describes what went wrong
	}

If our ad view fails to load, you can use `adViewDidFailToLoadAd:withError:` method to add any backup logic, such as loading an ad view from another SDK, but dont forget that AFAdView autorefreshes. The default refresh interval for a banner is 30 seconds if it is not set differently by the ad publisher. If ad request was successfull but no ad was received from the server an error with code -997 will be passed to this method.

The most common case to replace SDK with fallback image in case of failure:

	- (void)bannerViewDidFailToLoadAd:(AFBannerView *)bannerView withError:(NSError *)error {
	    
	    NSLog(@"Your message here");
	    
	    UIImageView *imageView = [[UIImageView alloc] initWithImage:[UIImage imageNamed:@"banner_fallback.png"]];
	    
	    imageView.frame = CGRectMake((self.view.bounds.size.width - imageView.bounds.size.width) / 2, (self.view.bounds.size.height - imageView.bounds.size.height), imageView.bounds.size.width, imageView.bounds.size.height);
	    imageView.autoresizingMask = (UIViewAutoresizingFlexibleLeftMargin | UIViewAutoresizingFlexibleRightMargin | UIViewAutoresizingFlexibleTopMargin);
	    
	    [self.view addSubview:imageView];
	    
	}
	
![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/fallback.png)

And the result will be image fallback:

![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/fallback_2.png)