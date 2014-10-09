## API quickstart

<table>
<tr><th colspan=2 style="text-align:center;">Key classes</th></tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTTableViewManager/wiki/API-quickstart#dttableviewcontroller">DTTableViewController</a></td>
	<td>Your UIViewController, that presents tableView, needs to subclass* this class. This class implements all UITableViewDatasource methods.</td>
	</tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTTableViewManager/wiki/API-quickstart#dtmemorystorage">DTMemoryStorage</a></td>
	<td>Class responsible for holding tableView models. It is used as a default storage by DTTableViewManager.</td>
	</tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTTableViewManager/wiki/API-quickstart#dtcoredatastorage">DTCoreDataStorage</a></td>
	<td>Storage class used to display data, using `NSFetchedResultsController`.</td>
	</tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTTableViewManager/wiki/API-quickstart#dtsectionmodel">DTSectionModel</a></td>
	<td> Object, representing section in UITableView. Basically has three properties - array of objects, headerModel and footerModel.</td>
	</tr>
<tr><th colspan=2 style="text-align:center;">Protocols</th></tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTTableViewManager/wiki/API-quickstart#dtmodeltransfer">DTModelTransfer</a></td>
	<td> Protocol, which methods are used to transfer model to UITableViewCell subclass, that will be representing it.</td>
	</tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTTableViewManager/wiki/API-quickstart#dttableviewcontrollerevents">DTTableViewControllerEvents</a></td>
	<td> Protocol, that is adopted by DTTableViewController and allows to react to different DTTableViewController events.</td>
	</tr>
<tr><th colspan=2 style="text-align:center;">Convenience classes (optional)</th></tr>
	<tr>
	<td><a href="https://github.com/DenHeadless/DTTableViewManager/wiki/API-quickstart#dttableviewcell">DTTableViewCell</a></td>
	<td> UITableViewCell subclass, conforming to `DTModelTransfer` protocol. </td>
	</tr>
</table>

## Classes

#### DTTableViewController

DTTableViewController is responsible for implementing all UITableView datasource methods. You call all mapping methods on it to set a relationship between models and cells. It also contains properties to manage animations and presentation styles for UITableView. It also implements some of the UISearchBarDelegate methods for you to implement search easily.

Your table view controllers are required to subclass from DTTableViewController. While it may sometimes seem inconvenient, it's actually makes sense, if you think about responsibilities of your view controller. It should only be responsible for displaying content and reacting to user events. If your view controller contains more than just a table, it's a good idea to use UIViewController containment to achieve lighter view controllers. You can read more about this concept on [objc.io](http://www.objc.io/issue-1/containment-view-controller.html).

#### DTMemoryStorage
DTMemoryStorage is the default storage for UITableView models, provided by DTTableViewManager. It automatically manages all your data models in a structure that is similar to array of sections, each containing array of items. You can modify items in storage however you want - add, remove, replace, move or filter. All changes to memory storage will be automatically transferred to DTTableViewController, that will update UI accordingly. You can read about all memory storage methods in [DTModelStorage repo](https://github.com/DenHeadless/DTModelStorage/blob/master/README.md#adding-items)

#### DTCoreDataStorage
DTCoreDataStorage provides a convenient way to display table models, fetched by NSFetchedResultsController. All changes in NSFetchedResultsController are automatically collected and transferred to DTTableViewController. 

#### DTSectionModel

Your UITableView in a nutshell is an array of sections, each containing array of section items. Section can also have header model and footer model. You might be storing your models in a simple array, or array of arrays. DTSectionModel is an abstraction over this. It contains headerModel, footerModel properties and array of items. DTSectionModel is used by DTMemoryStorage to store table items

## Protocols

#### DTModelTransfer

You register cell, header or footer mapping in DTTableViewController. When storage class receives a model to display, DTTableViewController instantiates a cell, and provides a cell with a model to display. DTModelTransfer is a protocol, that is adopted by any UITableViewCell subclass, that will receive model from DTTableViewController. It contains only one required method updateWithModel:. 

#### DTTableViewControllerEvents

This protocol is adopted by DTTableViewController. Your subclasses can take advantage of this protocol methods to react, when table view contents change. For example, you might want to hide table view, if it does not contain any items. 

## Convenience

#### DTTableViewCell

DTTableViewCell is a UITableViewCell subclass, that adopts DTModelTransfer protocol. That's literally what it does, you are not required to subclass from it, but it's just convenient, you get DTModelTransfer autocomplete right away =)