## Adding keywords to ad views

To add key-value pairs which will be used for targeting purposes please use the example below:

Swift

```swift
 adView.keyValues = [AFKeyValue(key: "gender", value: "male"), AFKeyValue(key: "age", value: "20-30")]
```

<details>
  <summary>Objective-C</summary>

```objc
 adView.keyValues = @[AFKeyValue(@"gender", @"male"), AFKeyValue(@"age", @"20")];
```

</details>

If you were previously setting a dictionary to the "keyValues" property (SDK versions older than 2.7.2), you can use a convenience function to transform dictionary to key values array automatically:

Swift

```swift
 adView.keyValues = AFKeyValuesFromNSDictionary(["gender": "male", "age": "20"])
```

<details>
  <summary>Objective-C</summary>

```objc
 adView.keyValues = AFKeyValuesFromNSDictionary(@{@"gender": @"male", @"age": @"20"});
```

</details>

***Important, both key and value have a 200 character limit.***