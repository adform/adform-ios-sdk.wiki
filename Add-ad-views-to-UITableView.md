## Adding ad views to UITableView

Adform ad view can be added to a table view contaners. It can be added as a table view section's header or footer and inside table view cells also. When adding ad view to table view you should ensure that you are properly reusing views to avoid performance issues. The example code provided below shows you how to add ad views to tablew view as section footers.

	- (CGFloat )tableView:(UITableView *)tableView heightForFooterInSection:(NSInteger)section {
	
		return [AFAdView defaultAdSize].height; //Returns default ad view size 320x50 for iPhone and 728x90 for iPad, you should use some kind of constant defining the size of your ad placement
	}

	- (UIView *)tableView:(UITableView *)tableView viewForFooterInSection:(NSInteger)section {
    
    	UITableViewHeaderFooterView *footerView = [tableView dequeueReusableHeaderFooterViewWithIdentifier:@"AdViewFooterIdentifier"];
    
        if (!footerView) {
            footerView = [[UITableViewHeaderFooterView alloc] initWithReuseIdentifier:@"AdViewFooterIdentifier"];
            
			AFAdView *adView = [[AFAdView alloc] initWithMasterTagId:mtag position:AFAdViewPositionBottom];
            adView.presentingViewController = self;
            [footerView.contentView addSubview:adView];
            [adView loadAd];
    	}     
    
    	return footerView;
	}

![alt tag](https://github.com/adform/adform-ios-sdk/blob/master/Screenshots/table_view.png)
