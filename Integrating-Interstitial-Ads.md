## Displaying interstitial ads

It is very easy to display interstitial ads with Adform Advertising SDK. You just need to intitialize `AFInterstitialAdView` and display it.  To display interstitial ad you have two options:

1. You can just call `showFromViewController:animated:` method on `AFInterstitialAdView` object and it will handle everything, first it will load the ad and then display it to the user. If you pass `animated` parameter as `TRUE` to this method the interstitial ad view will be presented/hidden with fade in/out animations, if you pass `FALSE` - ad view presentation and dismissal won't be animated;
2. If you want more control over ad display (show on precise time) you can preload the ad first and then show it manually.

The example code provided below shows you how to display interstitial ad using the second display method.

	...
	
	//First, you must create property or ivar to retain the AFInterstitialAdView object (so that arc won't release it before we display it):
	@property (nonatomic, strong) AFInterstitialAdView *interstitialAdView;
	
	...
	
	- (void)viewDidLoad {
	
		[super viewDidLoad];
		
		//Second, initialize interstitialAdView and set its delegate:
		self.interstitialAdView = [[AFInterstitialAdView alloc] initWithMasterTagID:MasterTagID];
   		self.interstitialAdView.delegate = self;

		//Third, start ad loading:
		[self.interstitialAdView preloadAd];
	}
		
	//Finaly, wait until the ad is loaded and then you can call show to display the interstitial ad:
	- (void)interstitialAdViewDidLoadAd:(AFInterstitialAdView *)interstitialAdView {
    	
    	[self showInterstitial];
	}
	
 	- (void)showInterstitial {
 	
 		//You can check if AFInterstitialAdView is loaded by checking its isLoaded property
 		if (self.interstitialAdView.isLoaded) {
 			[self.interstitialAdView showFromViewController:self animated:TRUE];
 		}
 	}
 		
![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/interstitial.png)