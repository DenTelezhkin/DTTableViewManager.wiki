Most of the time the best approach to data models would be to have custom data model class. However sometimes you just want simpler objects. For example, if you have nothing but titles in your section headers, you'll likely want NSString data models.

Unfortunately, there's a little problem with that. Many of foundation classes in Cocoa are [class clusters](http://developer.apple.com/library/ios/#documentation/Cocoa/Conceptual/CocoaFundamentals/CocoaObjects/CocoaObjects.html#//apple_ref/doc/uid/TP40002974-CH4-SW34) - number of private concrete subclasses under a public abstract superclass. For example - any instance of NSString class will be of class __NSCFString or __NSCFConstantString. 

DTTableViewManager relies on class names when managing mapping, which is why this case needs to be resolved in a special way.

[1.3.0 release](https://github.com/DenHeadless/DTTableViewManager/tree/1.2.0) introduces support for data models of following classes:
* NSString 
* NSMutableString
* NSNumber
* NSDictionary
* NSMutableDictionary
* NSArray 
* NSMutableArray 
* NSDate

Keep in mind, however, that all these classes are treated like their immutable variants while mapping.

For example:

```objective-c
[self registerCellClass:[Cell class] forModelClass:[NSString class]]
```
and

```objective-c
[self registerCellClass:[Cell class] forModelClass:[NSMutableString class]]
```
will have the same effect. 

You can still pass NSMutableString as data model, even if you registered only NSString, but you can't have different cell mappings for NSString and NSMutableString.