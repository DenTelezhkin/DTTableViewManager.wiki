DTTableViewManager 2.0 is a major update to the framework, introducing big changes to the architecture and bringing several powerful features. It also adds new concepts, that change the way framework works. First and most important concept is data storage.

# Data storage

DTTableViewManager 1.x stored all data models as simple array of arrays. That was fine, however it allowed very small customization capability, and disallowed working with CoreData/NSFetchedResultsController. Which is why, in 2.0 data storage has been moved to separate classes and [separate repo](https://github.com/DenHeadless/DTModelStorage). Two implementations of data storage are provided:

* `DTTableViewMemoryStorage`
* `DTCoreDataStorage`

### DTTableViewMemoryStorage

Previously all method to manipulate table items(add/delete/reload etc.), were called on `DTTableViewController` instance, now all these methods have been moved to `DTTableViewMemoryStorage`, which is used by default. There's also convenient method to access memory storage. 

So, here's what adding new table items looked on 1.x:
```objective-c
[self addTableItems:@[model1, model2]];
```

And here's how it will look like in 2.0:
```objective-c
[[self memoryStorage] addItems:@[model1, model2]];
```

### DTCoreDataStorage

`DTCoreDataStorage` is brand new class, that allows easily present CoreData models, using NSFetchedResultsController. Workflow for doing that would be as follows:

* Create NSFetchedResultsController instance 
* Create `DTCoreDataStorage` instance and assign it to `DTTableViewController` subclass `dataStorage` property

```objective-c
    NSFetchedResultsController * controller = ...;
    self.dataStorage = [DTCoreDataStorage storageWithFetchResultsController:controller];
```

`DTCoreDataStorage` will automatically track all changes, that are reported by NSFetchedResultsController, and will transfer information about updates to `DTTableViewController` subclass to properly update UITableView.

# Search

Previously, in 1.x all table models were queried with method

```objective-c
- (BOOL)shouldShowInSearchResultsForSearchString:(NSString*)searchString
                                    inScopeIndex:(int)scope;
```

to determine, whether they should show in current search results. 

#### DTTableViewMemoryStorage

Starting with [2.2](https://github.com/DenHeadless/DTTableViewManager/releases/tag/2.2.0), `DTModelSearching` protocol is deprecated. Please use memoryStorage setSearchingBlock:forModelClass: method.

```objective-c
[self.memoryStorage setSearchingBlock:^BOOL(id model, NSString *searchString, NSInteger searchScope, DTSectionModel *section) 
	{
        Example * example  = model;
        if ([example.text rangeOfString:searchString].location == NSNotFound)
        {
            return NO;
        }
        return YES;
    } forModelClass:[Example class]];
``` 
#### DTCoreDataStorage

For `DTCoreDataStorage`, you will need to subclass it, and implement optional `DTStorage` protocol method.

```objective-c
- (instancetype)searchingStorageForSearchString:(NSString *)searchString
                                  inSearchScope:(NSInteger)searchScope;
```

You will need to create new NSFetchedResultsController with NSPredicate, that properly filters data models, based on searchString and searchScope. Take a look at example application, which does exactly that.

# Section styles

UITableView has basically two styles of displaying section headers and section footers. First style is to use section titles, second one - is to have custom views. `DTTableViewController` now has two new properties, that define the style of header and footer presentation on current UITableView: `sectionHeaderStyle` and `sectionFooterStyle`. Two possible values are `DTTableViewSectionStyleTitle` and `DTTableViewSectionStyleView`. `DTTableViewSectionStyleTitle` is used by default.

`DTTableViewMemoryStorage` now has two methods to set section models:

```objective-c
-(void)setSectionHeaderModels:(NSArray *)headerModels;
-(void)setSectionFooterModels:(NSArray *)footerModels;
```

You can also set header and footer models manually by retrieving `DTTableViewSectionModel` object.

```objective-c
DTSectionModel * section = [[self memoryStorage] sectionAtIndex:0];
section.headerModel = <headerModel>;
```

# Animations

Due to architectural change, `DTTableViewMemoryStorage` does not have any methods, that have animation options in them. Which is why, `DTTableViewController` now adds several properties to customize default animations for any action in UITableView.

```objective-c
@property (nonatomic, assign) UITableViewRowAnimation insertSectionAnimation;
@property (nonatomic, assign) UITableViewRowAnimation deleteSectionAnimation;
@property (nonatomic, assign) UITableViewRowAnimation reloadSectionAnimation;

@property (nonatomic, assign) UITableViewRowAnimation insertRowAnimation;
@property (nonatomic, assign) UITableViewRowAnimation deleteRowAnimation;
@property (nonatomic, assign) UITableViewRowAnimation reloadRowAnimation;
```

If you wish to customize animations more, you can use `<DTDataStorageUpdating>` protocol and in particular, it's method

```objective-c
- (void)performAnimation:(void(^)(UITableView *))animationBlock;
```

Keep in mind, however, that in this case, management of datasource needs to be also handled manually.

# Examples

All examples in example project have been updated to new architecture and two new examples have been added to illustrate usage of `DTCoreDataStorage` API. If you are unsure of something, feel free to contact me or create issue on github. Thanks for reading!