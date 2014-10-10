Implementing search differs slightly depending on your data source and your needs. In all cases you will need to connect UISearchBar outlet to your DTTableViewController instance. 

The first case is when you have all data models in memory. We'll use `DTMemoryStorage` for that.

### DTMemoryStorage 

Call memoryStorage `setSearchingBlock:forModelClass:` to determine, whether model of passed class should show for current search criteria. This method can be called as many times as you need.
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

Searching data storage will be created automatically for current search, and it will be used as a datasource for UITableView. 

### DTCoreDataStorage

In this case, you have CoreData database, and you want search using NSPredicate. The simplest way to implement such search is to subclass `DTCoreDataStorage`, and implement `searchingStorageForSearchString:inSearchScope:` method. You can take a look at example project and BanksCoreDataStorage class, that does exactly that.

### Loading models from network

In this scenario you don't have models to filter, and you can't fetch them from a local database, you need to go and load models from the server. Good example would be loading a list of suggestions while you type your query. In this case you need to bypass built-in DTTableViewManager search system. Doing so is simple, you override UISearchBarDelegate method `searchBar:textDidChange:`. After you loaded suggestions, updating UITableView is easy, simply call

```objective-c
[self.memoryStorage setItems:suggestions forSectionIndex:0];
```

### Reacting to changes 

3.0 release introduces DTTableViewControllerEvents protocol, that helps you to react to storage changes. It's particularly important with search, since you might be wanting to display a message, if your search does not return anything, or hide UITableView with results. To do that, implement

```objective-c
- (void)tableControllerDidEndSearch;
```