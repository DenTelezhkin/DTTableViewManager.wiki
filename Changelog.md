## 0.1.3

* fixed bug with adding the same item several times.
* removed setObjectMappingDictionary method.

## 0.1.2

* Added ability to install from cocoapods.

## 0.1.1

* Moar tests!
* Removed NSObject protocol inheritance from DTTableViewModelTransfer protocol.
* Added console warning for the case of nil delegate passed to DTTableViewManager.

## 0.1.0

* Added documentation, available to view online or install locally
* Refactor some protocols, class names. 
* Fix minor bugs

## 0.0.6

* Added ARC-support.
* Now using much cleaner GCD singleton. 

## 0.0.5

* Simplified mapping for custom NIB's. Now only one method required.
* Refactored mapping methods for ease of use
* Added better logging for DTTableViewManager initializer

## 0.0.4

* Added human readable logging and some exceptions to warn programmer ahead of problems
* Added MIT license

## 0.0.3

* Added option to disable reusing table view cells
* Added support for creating cells from custom NIB. I use registerNib method to do that. 
* You can now use DTTableViewManager as a property on your UIViewController. This way you can move away from subclassing. ExampleTableViewController does just that.
* Added some neat examples =)