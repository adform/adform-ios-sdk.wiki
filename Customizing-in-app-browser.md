## Customizing in-app browser

It is possible to customize in-app browser used by the SDK to open banner clicks. You can do so by adopting ad view delegate protocols `AFAdInlineDelegate`, `AFAdOverlayDelegate`, `AFVideoPlayerDelegate` and implementing apropriate `... willOpenSafariViewController:` and `... willOpenInternalBrowser:` methods. On iOS 9+ links are opened in SFSafariViewController therefore you need to implement only `... willOpenSafariViewController:` method, if your app supports earlier versions of iOS you will need to implement `... willOpenInternalBrowser:` method also. On older iOS versions a custom in-app browser view controller is used.

An example bellow demonstrates how set in-app browsers bar tint color for AdInline ad view.

```obj-c

- (void)videoPlayer:(AFVideoPlayerController *)videoPlayer willOpenSafariViewController:(SFSafariViewController *)safariViewController {
    safariViewController.preferredBarTintColor = UIColor.redColor;
}

- (void)adInline:(AFAdInline *)adInline willOpenInternalBrowser:(AFBrowserViewController *)browserViewController {
    browserViewController.toolBar.barTintColor = UIColor.redColor;
}

```