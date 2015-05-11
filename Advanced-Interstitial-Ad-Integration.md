### Controlling ads display with AFPageViewControllerMediator

`AFPageViewControllerMediator` can display ads at a certain frequency or at the specific pages. To show ads with frequency, you just have to use convenience initializer `initWithMasterTagId:adFrequency:debugMode:pageViewController:` and set desired ad frequency. The mediator will ensure that ads are displayed as often as specified by the frequency.

```objc
// To display ads every 5-th page, pass 5 as ad frequency.
self.mediator = [[AFPageViewControllerMediator alloc] initWithMasterTagId:MsterTagId
    	                                                      adFrequency:5
        	                                                    debugMode:NO
            	                                       pageViewController:self.pageViewController];
```

To display ads at certain pages you have to implement `AFPageViewControllerMediatorDelegate` protocol. This protocol has two methods which ask if ad should be displayed after (`pageViewControllerMediator:shouldShowAdAfterViewController:`) and before (`pageViewControllerMediator:shouldShowAdBeforeViewController:`) specific view controller. You can implement these methods to decide when to display ads. The first method decides if ads should be displayed when user is scrolling forward and the other one when the user is scrolling back.

```objc
- (BOOL)pageViewControllerMediator:(AFPageViewControllerMediator *)mediator shouldShowAdAfterViewController:(UIViewController *)viewController {

	// Here you decide if ad should be displayed after the view controller.
    return TRUE;
}

- (BOOL)pageViewControllerMediator:(AFPageViewControllerMediator *)mediator shouldShowAdBeforeViewController:(UIViewController *)viewController {

	// Here you decide if ad should be displayed before the view controller.
    return TRUE;
}
```

### Controlling ads display with AFCollectionViewMediator

Mediator can display ads at a certain frequency or at the specific pages. To show ads with frequency, you just have to use convenience initializer `initWithMasterTagId:adFrequency:debugMode:collectionView:presentingViewController:` and set desired ad frequency. The mediator will ensure that ads are displayed as often as specified by frequency.

```objc
// To display ads every 5-th page, pass 5 as ad frequency.
self.mediator = [[AFPageViewControllerMediator alloc] initWithMasterTagId:MsterTagId
                                                              adFrequency:5
   	                                                            debugMode:NO
      	                                                   collectionView:self.collectionView
       	                                         presentingViewController:self;
```

To display ads at certain pages you have to implement `AFCollectionViewMediatorDelegate` protocol. This protocol has one method which ask if ad should be displayed at index path (`collectionViewMediator:shouldShowAdAtIndexPath:`). You can implement this method to decide when to display ads.

```objc
- (BOOL )collectionViewMediator:(AFCollectionViewMediator *)mediator shouldShowAdAtIndexPath:(NSIndexPath *)indexPath {

	// Here you decide if ad should be displayed at the index path.
    return YES;
}
```

### Accessing UICollectionView cells directly while using AFCollectionViewMediator

`AFCollectionViewMediator` uses different internal index paths to communicate with the collection view. Therefore, if you want to access collection view cells or index paths directly from collection view, e.g. use methods `indexPathsForSelectedItems:` `indexPathsForVisibleItems`, `selectItemAtIndexPath:` or `cellForItemAtIndexPath:` you should first convert the index paths you have to the inner index paths (used by mediator to communicate to collection view) or outer index paths (outer index path, used by mediator to communicate with datasource provided by you). Only then use the index paths to interact directly to collection view. For index path conversion use `AFCollectionViewMediator` methods: `indexPathFromOuterIndexPath:`, `outerIndexPathFromIndexPath`.