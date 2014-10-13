DTTableViewManager adds several methods to DTMemoryStorage, that are specific to UITableView. 

## Moving sections and items

Two methods are provided 
```objective-c
- (void)moveTableItemAtIndexPath:(NSIndexPath *)sourceIndexPath toIndexPath:(NSIndexPath *)destinationIndexPath;
- (void)moveTableViewSection:(NSInteger)indexFrom toSection:(NSInteger)indexTo;
```

Changes will be animated, using default UITableView methods(moveRowAtIndexPath:toIndexPath: and moveSection:toSection:).

## Reordering items

DTTableViewController implements tableView:moveRowAtIndexPath:toIndexPath: for you, so there's nothing you need to do here, reordering automatically works.
