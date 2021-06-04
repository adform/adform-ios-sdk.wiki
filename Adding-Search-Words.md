## Adding search words to ad views

Search word targeting functionality allows publishers to pass search words to Adform PPAS via placement tags and target them within Line Items. In order to pass search words to PPAS following configuration needs to be added to the placement:

Swift

```swift
adView.searchWords = [AFKeyValue(key: "category", value: "books"), AFKeyValue(key: "product", value: "the book")]
```

<details>
  <summary>Objective-C</summary>

```objc
adView.searchWords = @[AFKeyValue(@"category": @"books"), AFKeyValue(@"product": @"the book")];
```

</details>

or you can use a helper function to convert an NSDictionary with key values to search words like this:

Swift

```swift
let searchWords = ["category": "books", "product": "the book"]
adView.searchWords = AFKeyValuesFromNSDictionary(searchWords)
```

<details>
  <summary>Objective-C</summary>

```objc
NSDictionary *searchWords = @{@"category": @"books", @"product": @"the book"};
adView.searchWords = AFKeyValuesFromNSDictionary(searchWords);
```

</details>