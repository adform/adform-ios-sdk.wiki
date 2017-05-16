Search word targeting functionality allows publishers to pass search words to Adform PPAS via placement tags and target them within Line Items. In order to pass search words to PPAS following configuration needs to be added to the placement:

```objc
adView.searchWords = @[AFKeyValue(@"category": @"books"), AFKeyValue(@"product": @"the book")];

```

or you can use a helper function to convert an NSDictionary with key values to search words like this:

```objc
NSDictionary *searchWords = @{@"category": @"books", @"product": @"the book"};
adView.searchWords = AFKeyValuesFromNSDictionary(searchWords);

```