创建超链接的富文本属性必须使用系统字体，否则无法点击
NSDictionary *attributes = @{NSForegroundColorAttributeName: RGBHex(0x999999), NSFontAttributeName: [UIFont systemFontOfSize:13]};
label.attributedText = [[NSAttributedString alloc]initWithString:fullStr attributes:attributes];
