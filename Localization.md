Adform SDK allows publishers to localize texts used in ad views. These texts may be localized using two methods:

1. By setting localized texts through AdformSDK shared instance. This method is convenient when application uses custom localization and allows user to select language in app. In this case you should set localized texts on application launch and every time when user changes app language.
```ObjC
[AdformSDK setLocalizedString:@"your_localized_text" forKey:AFSkipLocalizationKey];
```

2. By using default app localization through Localizable.strings and `NSLocalizedString` macro. You can just add strings used by SDK to your localized strings files and SDK will use them automatically. 

At the moment SDK provides these texts for translation:
```
"AFSkipLocalizationKey" = "Skip";
"AFSkipInLocalizationKey" = "Skip in";
```