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