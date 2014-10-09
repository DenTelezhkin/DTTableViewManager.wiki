DTTableViewManager adds several methods to DTMemoryStorage, that are specific to UITableView. 

## Header and footer models

You can set header and footer models in one batch, like so:
```objective-c
- (void)setSectionHeaderModels:(NSArray *)headerModels;
- (void)setSectionFooterModels:(NSArray *)footerModels;
```

UITableView will not be reloaded after calling these methods, you need to update UI yourself. Or, set header/footer models before, and cell models afterwards, then UITableView will be automatically reloaded.

## Setting items for a section

Sometimes you want to replace current table items with a new one without any animations. Good example would be pull-to-refresh. You can do this by calling
```objective-c
- (void)setItems:(NSArray *)items forSectionIndex:(NSUInteger)sectionNumber;
```
UITableView will be automatically reloaded after calling this method.

## Moving sections and items

Two methods are provided 
```objective-c
- (void)moveTableItemAtIndexPath:(NSIndexPath *)sourceIndexPath toIndexPath:(NSIndexPath *)destinationIndexPath;
- (void)moveTableViewSection:(NSInteger)indexFrom toSection:(NSInteger)indexTo;
```

Changes will be animated, using default UITableView methods(moveRowAtIndexPath:toIndexPath: and moveSection:toSection:).

## Reordering items

DTTableViewController implements tableView:moveRowAtIndexPath:toIndexPath: for you, so there's nothing you need to do here, reordering automatically works.
