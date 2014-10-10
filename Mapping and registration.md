DTTableViewManager allows to register mapping between data models and UITableViewCells, headers or footers. It also takes care of registering xibs. For example, following code:

```objective-c
[self registerCellClass:[Cell class] forModelClass:[Model class]];
```

will automatically check, if Cell.xib exists in a project. And if it does, it will automatically be registered for UITableView. DTTableViewManager uses NSStringFromClass to make a reuseIdentifier from cell class. So, for this example, Cell.xib will be registered with "Cell" reuseIdentifier. 

### Swift

When using NSStringFromClass method in Swift, we get module prefixed name with the following pattern: ModuleName.ClassName. DTTableViewManager uses only second part of classname, dropping ModuleName. So, for example, if you had Swift cell subclass called PostCell, you would use PostCell reuseIdentifier, despite NSSStringFromClass would give you "YourTargetModule.PostCell".

### Storyboards

When using storyboard prototype cells, you need to specifically set cell reuseIdentifier. It should be the same as your cell class name. So, if you have PostCell class, reuseIdentifier needs to be "PostCell". 

### Registering custom XIB

DTTableViewController provides methods to register custom xibs for cells, headers or footers. 

```objective-c
[self registerNibNamed:@"Foo" forHeaderClass:[HeaderView class] forModelClass:[HeaderModel class]];
```

### Foundation and Swift types

DTTableViewManager has support for some Foundation and Swift classes used as models for mapping. For example, you could register NSString as a model for Header.

```objective-c
[self registerHeaderClass:[HeaderView class] forModelClass:[NSString class]];
```

Supported Foundation types:
* NSString / NSMutableString
* NSNumber
* NSArray / NSMutableArray
* NSDictionary / NSMutableDictionary
* NSDate

Supported Swift types:
* String
* Array
* Dictionary
* Any NSNumber counterpart, like Int, Double, Float, etc. 

Keep in mind, that similar types get merged together, so for example String, NSString and NSMutableString are considered a same type, and stored as NSString by DTTableViewManager. 