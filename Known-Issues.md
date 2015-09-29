##### This page lists all known but unsolved issues for FRHyperLabel. Ideas and pull requests are always welcomed.


***


#### 1. Multiple Lines Issue.
`FRHyperLabel` seems not working correctly when texts are wrapped to multiple lines automatically. I haven't found out a proper way to solve way.

However, there is a work around to make everything work: try to include an explicit font setting in the attributes of the initial NSAttributedString, for example:

##### Instead of doing these:
```objc
NSString *string = @"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Pellentesque quis blandit eros, sit amet vehicula justo. Nam at urna neque. Maecenas ac sem eu sem porta dictum nec vel tellus.";

hyperLabel.text = string;
```

##### do this:
```objc
NSString *string = @"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Pellentesque quis blandit eros, sit amet vehicula justo. Nam at urna neque. Maecenas ac sem eu sem porta dictum nec vel tellus.";

NSDictionary *attributes = @{NSFontAttributeName: [UIFont preferredFontForTextStyle:UIFontTextStyleHeadline]};
hyperLabel.attributedText = [[NSAttributedString alloc]initWithString:string attributes:attributes];
```

Hopefully this would solve the issue in most cases, let me know if you find that this is not working for you either.