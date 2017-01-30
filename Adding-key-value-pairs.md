To add key value pairs which will be used for targeting purposes please use example below:

```objc
 adView.keyValues = @[AFKeyValue(@"gender", @"male"), AFKeyValue(@"age", @"20")];

```

If you were previously setting a dictionary to the "keyValues" property (sdk versions older than 2.7.2), you can use a convenience function to transform dictionary to key values array automatically:

```objc
 adView.keyValues = AFKeyValuesFromNSDictionary(@{@"gender": @"male", @"age": @"20"});

```

***Important, both key and value have a 200 character limit.***