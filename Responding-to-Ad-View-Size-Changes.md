## Responding to ad view size changes
Adform ad view is shown only when advertisemnt is loaded. If no ad is loaded it is hidden. Transitions between these states are automatically animated, so you should reposition your applications content accordingly. To do so you must implement `AFAdViewDelegate` protocol methods: `adViewWillShow:` and `adViewWillHide`. The example code provided below shows you how to reposition UITextView to prevent its content from being hidden by the ad view. You should not rely on the ad view `frame` property to determen its size and instead use `adSize` property.

	- (void)adViewWillShow:(AFAdView *)adView {

    	UIEdgeInsets insets = _textView.contentInset;
   		insets.bottom += adView.adSize.height;
    	UIEdgeInsets scrollInsets = _textView.contentInset;
    	scrollInsets.bottom += adView.adSize.height;
    	[UIView animateWithDuration:kBannerAnimationDuration
                     	animations:^{
                         	_textView.contentInset = insets;
                         	_textView.scrollIndicatorInsets = scrollInsets;
                     	}];
	}

	- (void)adViewWillHide:(AFAdView *)adView {
    
        UIEdgeInsets insets = _textView.contentInset;
       	insets.bottom -= adView.adSize.height;
       	UIEdgeInsets scrollInsets = _textView.contentInset;
       	scrollInsets.bottom -= adView.adSize.height;
       	[UIView animateWithDuration:kBannerAnimationDuration
                       	animations:^{
                           	_textView.contentInset = insets;
                           	_textView.scrollIndicatorInsets = scrollInsets;
                       	}];
	}
	
![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/resize.png)