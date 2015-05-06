## Basic AFAdView implementation

It is very easy to use Adform Advertising SDK to place ad banners in your application. The example code provided below shows you how to add an ad view to your view controller. You just need a Master Tag Id and you can display ads in your application.

	#import "ViewController.h"
	#import <AdformAdvertising/AdformAdvertising.h>

	@implementation ViewController

	- (void)viewDidLoad
	{
		[super viewDidLoad];
    
   		//Create a new ad view with Master tag id and position
    	AFAdView *adView = [[AFAdView alloc] initWithMasterTagId:mtag position:AFAdViewPositionBottom];
    	
    	//Set presenting viewController
    	adView.presentingViewController = self;
    	
    	//Add the newly created ad view as a subview to view controllers view
    	[self.view addSubview:adView];
    
    	//Iniate ad loading
    	[adView loadAd];
	}

	@end
	
![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/basic.png)

Thats it! You are ready to go.