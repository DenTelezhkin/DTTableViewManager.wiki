## Swift support
3.0 release introduces full Swift support. Automatic nib registration, swift cells, headers or footers - all this stuff just works as before. There's also support for using some Swift classes and structs as models. These include Array, String, Dictionary, and every NSNumber equivalent Swift provides, such as Int, Double, etc.

## Updating datasource
DTTableViewManager automatically animates all changes you make to storage objects. But sometimes you just need to update your datasource without any animations. Perfect example would be pull-to-refresh, using which you just want to replace contents of the current section. Now you can do this with one line of code:

```objective-c
[self.memoryStorage setItems:items forSectionIndex:0];
``` 

The contents of section will be replaced and the table view will be reloaded automatically.

## Reacting to events

When you are using DTTableViewManager, there are actually a lot of events happenning under the hood. And sometimes you might want to react to them. For example, if your tableView does not contain any items, you might want to hide it, and display some meaningful message. 3.0 release introduces new protocol, DTTableViewControllerEvents, that lets you do that. It is adopted by DTTableViewController. All methods of this protocol are optional, here's a list of them

```objective-c
- (void)tableControllerWillUpdateContent;
- (void)tableControllerDidUpdateContent;

- (void)tableControllerWillBeginSearch;
- (void)tableControllerDidEndSearch;
- (void)tableControllerDidCancelSearch;
``` 

For example above, you would probably want to implement tableControllerDidUpdateContent method on your DTTableViewController subclass and check out how many items does your storage contain.

## Developer convenience

I've always tried to make DTTableViewManager easy to use. Sometimes changes are small, but i believe every detail matters. Here are some improvements in this area
* Datasource and delegate properties are set automatically, you only need to wire up tableView outlet
* When you register header or footer class, sectionHeaderStyle or sectionFooterStyle will be automatically set to DTTableViewSectionStyleView(instead of default DTTableViewSectionStyleTitle)

## Documentation 

The 3.0 release is by far the most documented release of a framework. Check out [wiki page](https://github.com/DenHeadless/DTTableViewManager/wiki) for lots of information on DTTableViewManager internals and best practices.

## Road to 3.0
DTTableViewManager is constantly evolving project, and jump from 2.0 to 3.0 was not immediate. Here are some of the things you might have missed from 2.0 to 3.0 release.

* Implementing search with DTTableViewManager is easy, just call setSearchingBlock:forModelClass: method on self.memoryStorage.
* You can choose, whether table view headers and footers should be shown on a section, that does not contain any items. See displayHeaderOnEmptySection and displayFooterOnEmptySection properties
* Reuse identifiers are identical to cell, header or footer class(in both Objective-C and Swift)