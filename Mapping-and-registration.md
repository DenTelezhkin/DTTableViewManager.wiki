`DTTableViewManager` allows to register mapping between data models and UITableViewCells, headers or footers. It also takes care of registering xibs. For example, following code:

```swift
    manager.registerCellClass(CellClass)
```

will automatically check, if Cell.xib exists in a project. And if it does, it will automatically be registered for UITableView. `DTTableViewManager` uses Swift reflection API. So, for this example, Cell.xib will be registered with "Cell" reuseIdentifier. 

### Storyboards

When using storyboard prototype cells, you need to specifically set cell reuseIdentifier. It should be the same as your cell class name. So, if you have PostCell class, reuseIdentifier needs to be "PostCell". 

### Foundation and Swift types

`DTTableViewManager` has support for some Foundation types used as models for mapping. For example, you could register String as a model for UITableView header.

Supported Foundation and UIKit types:
* NSString / NSMutableString
* NSAttributedString / NSMutableAttributedString
* NSNumber
* NSArray / NSMutableArray
* NSDictionary / NSMutableDictionary
* NSSet / NSMutableSet/ NSOrderedSet / NSMutableOrderedSet
* NSDate
* UIColor

Keep in mind, that similar types get merged together, so for example NSString and NSMutableString are considered a same type, and stored as NSString by DTTableViewManager.

Nearly all Swift types are supported, including classes, structs, enums and tuples. 