## Setting US Privacy

By default Adform Advertising SDK will check CMP settings to get US Privacy value. More information about this can be found here:

* [IAB Tech Lab U.S. Privacy String](https://github.com/InteractiveAdvertisingBureau/USPrivacy/blob/master/CCPA/US%20Privacy%20String.md)

* [IAB Tech Lab U.S. Privacy User Signal API](https://github.com/InteractiveAdvertisingBureau/USPrivacy/blob/master/CCPA/USP%20API.md)

It is also possible to set US Privacy value manually. You can do this using  `setUSPrivacy:` method.

Example:

Swift

```swift
AdformSDK.setUSPrivacy("US_PRIVACY")
```

<details>
  <summary>Objective-C</summary>

```objc
[AdformSDK setUSPrivacy:@"US_PRIVACY"];
```

</details>