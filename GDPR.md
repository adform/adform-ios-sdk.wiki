By default, Adform Advertising SDK will check CMP settings and use that information. More information about this [here](https://github.com/InteractiveAdvertisingBureau/GDPR-Transparency-and-Consent-Framework/blob/master/Mobile%20In-App%20Consent%20APIs%20v1.0%20Final.md)

It is possible to set GDPR and GDPR consent manually. You need to use `setGdpr:` and `setGDPRConsent:` methods. For Gdpr consent, you need to set a base64-encoded string.

Example:

Swift

```swift
AdformSDK.setGDPR(true)

let gdprConsent = "GgdprConsent".data(using: .utf8)?.base64EncodedString()
AdformSDK.setGDPRConsent(gdprConsent)
```

<details>
  <summary>Objective-C</summary>

```objc
[AdformSDK setGDPR:@(true)];

NSString *encodedGDPRConsent = [[@"GgdprConsent" dataUsingEncoding:NSUTF8StringEncoding] base64EncodedStringWithOptions:0];
[AdformSDK setGDPRConsent:encodedGDPRConsent];
```

</details>