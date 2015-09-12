Storage classes on `DTTableViewManager` are easily switchable. This allows to dramatically improve data handling by subclassing storage and providing custom logic.

For example, you can move all your networking logic to `MemoryStorage` subclass. Because storage automatically updates it's delegate with new data, there's no need for controller to know, how many items storage contains, and how it gets it. From controller standpoint, it can look as simple as this:

```swift
    manager.startManagingWithDelegate(self)
    manager.registerCellClass(ItemClass)
    let itemStorage = ItemStorage()
    manager.storage = itemStorage
    itemStorage.refresh()
```

And that's it! All networking logic can be embedded in `MemoryStorage` subclass. This includes pull-to-refresh, load more, and custom filtering logic.

Another great usage for switching storages can be if you need to change your interfaces dynamically. For example, you have a connections screen with UISegmentedControl, that switches between Following and Followers tab. The structure of both is the same, it's the same `UITableView`, the only thing that is different, is data. 

To solve this, you can have two storage classes - followingStorage and followersStorage. And then switching between tabs becomes as simple as this:

```swift
@IBAction func segmentedControlValueChanged(sender: UISegmentedControl)
{
    if sender.selectedSegmentIndex == 0 {
        self.storage = followingStorage
    } else {
        self.storage = followersStorage
    }
    self.storageNeedsReload()
}
```

This is actually production code, extracted from one of my apps.

Overall moving your logic to storage classes can make your view controller very lightweight and improve your code base as a whole. I believe there are a lot more stuff that can be done with storages, and this article is just an example of what is possible.