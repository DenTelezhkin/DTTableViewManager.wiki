## API quickstart

<table>
<tr><th colspan=2 style="text-align:center;">Key classes</th></tr>
	<tr>
	<td> DTTableViewController </td>
	<td>Your UIViewController, that presents tableView, needs to subclass* this class. This class implements all UITableViewDatasource methods.</td>
	</tr>
	<tr>
	<td>DTMemoryStorage</td>
	<td>Class responsible for holding tableView models. It is used as a default storage by DTTableViewManager.</td>
	</tr>
	<tr>
	<td>DTCoreDataStorage</td>
	<td>Class used to display data, using `NSFetchedResultsController`.</td>
	</tr>
	<tr>
	<td>DTSectionModel</td>
	<td> Object, representing section in UITableView. Basically has three properties - array of objects, headerModel and footerModel.</td>
	</tr>
<tr><th colspan=2 style="text-align:center;">Protocols</th></tr>
	<tr>
	<td>DTModelTransfer</td>
	<td> Protocol, which methods are used to transfer model to UITableViewCell subclass, that will be representing it.</td>
	</tr>
	<tr>
	<td>DTTableViewControllerEvents</td>
	<td> Protocol, that is adopted by DTTableViewController and allows to react to different DTTableViewController events.</td>
	</tr>
<tr><th colspan=2 style="text-align:center;">Convenience classes (optional)</th></tr>
	<tr>
	<td>DTTableViewCell</td>
	<td> UITableViewCell subclass, conforming to `DTModelTransfer` protocol. </td>
	</tr>
</table>

* If you need your view controller to be subclassed from something else than DTTableViewController, it's good practice to use [UIViewController containment API](http://www.objc.io/issue-1/containment-view-controller.html), and embed DTTableViewController subclass as a child inside inside parent controller.