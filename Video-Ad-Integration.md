## Basic Video Ad Integration

It is very ease to display video ads with Adform Advertising SDK, just setup an Inline or AdHesion ad view (as described in ["Integrating Inline Ad"](Integrating-Inline-Ad), ["Integrating AdHesion Ad"](Integrating-AdHesion-Ad)) and set its ad `adContentType` property to `AFVideoBanners`. Thats it!

```objc
	
	// Create a new ad inline object with Master tag id.
	AFAdInline *banner = [[AFAdInline alloc] initWithMasterTagId:4032894 presentingViewController:self];
	
	// Set ad views adContentType to video ads.
	banner.adContentType = AFVideoBanners;
	
	// Ad the newly created ad view to the view hierarchy.
	[self.view addSubview:banner];
	
	// Load the ad.
	[banner loadAd];
```

### Video settings

Ad views have a property called `videoSettings`, this property can be used to configure how video ads are displayed. There you can set `closeButtonBehavior`, `initialyMuted`, `autoClose` and `controlsStyle` settings.

`closeButtonBehavior` - defines when the close button should be visible to the user, available values:

* `AFVideoAdCloseButtonBehaviorNoButton` - the ad doesn't show a close button. This is a default value for `closeButtonBehavior`.
* `AFVideoAdCloseButtonBehaviorWhenFinished` - the close button appears when the ad has finished playing.
* `AFVideoAdCloseButtonBehaviorAllways` - the close button is visible all the time.

`initialyMuted` - as the name of the property suggests, it allows you to initialy mute the video ad, later user can unmute it by pressing the mute/unmute button on the ad. By default this property is true.

`autoClose` - this property defines if banner should automatically close when the video ad has finished playing. Default value of this property is false.

`controlsStyle` - this property specifies what video controls visual style video player should use. You can choose from default and minimal styles.

### Preloading video ads

It is posible to preload video ads before displaying them. To do so, you have to set ad view property `showAdAutomatically` to false and call `showAd` method manually when the ad has finished loading. The code snippet bellow shows you how to do that:

```objc

- (void)viewDidLoad
{
	[super viewDidLoad];
    
   	// Create a new ad inline object with Master tag id.
    AFAdInline *banner = [[AFAdInline alloc] initWithMasterTagId:mtag presentingViewController:self];
    
    // Set ad views adContentType to video ads.
	banner.adContentType = AFVideoBanners;
    
    // Set the delagte, to be informed when the ad will finish loading.
    banner.delegate = self;
    
    // Disable the ad auto show function.
    banner.showAdAutomatically = NO;
    	
    // Add the newly created ad view as a subview to your view controllers view.
    [self.view addSubview:banner];
    
    // Iniate ad loading.
    [banner loadAd];
}

// Implement the delegate method.
- (void)adInlineDidLoadAd:(AFAdInline *)adInline {

	// Display the ad manually.
	[adInline showAd];
}

```

### Responding to video ad callbacks

Video ads have three aditional callbacks in `AFAdInlineDelegate`, which allow you to respond to video ad state changes. It has `adInlineSartedVideoPlayback:muted:`, `adInlineFinishedVideoPlayback:` and `adInline:videoAdMuted:` delegate methods. The example below shows you how these methods can be used to silence a background music playing in the app while the ads are playing with audio.

```objc

- (void)viewDidLoad
{
	[super viewDidLoad];
    
	// First setup a new ad view and load it. 
    AFAdInline *banner = [[AFAdInline alloc] initWithMasterTagId:mtag presentingViewController:self];
	
	banner.adContentType = AFVideoBanners;
    banner.delegate = self;    	

    [self.view addSubview:banner];
    
    [banner loadAd];
}

- (void)adInlineSartedVideoPlayback:(AFAdInline *)adInline muted:(BOOL )muted {
	
	// Check if video ad is muted, if not pause the background music.
	if (muted == false) {
		[self.backgroundMusicPlayer pause];
	}
}

- (void)adInlineFinishedVideoPlayback:(AFAdInline *)adInline {
	
	// When ad has finished playing we resume the background music player.
	[self.backgroundMusicPlayer resume];
}

- (void)adInline:(AFAdInline *)adInline videoAdMuted:(BOOL )muted {
	
	if (muted) {
		// If video ad was muted by the user, we resume background music player.
		[self.backgroundMusicPlayer resume];
	} else {
		// If video ad was unmuted by the user, we pause the background music player.
		[self.backgroundMusicPlayer pause];
	}
}

``` 

### Video ads fallback

Video banners can be configured to display fallback HTML ads. In order to enable this feature, you need to set fallback master tag for the placement displaying video ads. Example bellow shows you how to do it.

```objc

	adView.videoSettings.fallbackMasterTagId = kYourMasterTagId;

```

### Sample code:
For a complete example of how to integrate Adform video ads into your application, check out the [sample app](https://github.com/adform/adform-ios-sdk/tree/master/sample).