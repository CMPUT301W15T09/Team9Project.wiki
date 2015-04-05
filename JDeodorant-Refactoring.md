## Done

### Extract Method (Long Method)
**`ExpenseItemAddActivity.getResultIntent()`**

![Extract Method](https://raw.githubusercontent.com/CMPUT301W15T09/Team9Project/master/doc/jdeodorant/done1.png)

This refactoring was implemented because there were clearly two distinct tasks that were being implemented in the same method. The first task was constructing the new `ExpenseItem` instance, and the second task was to construct the `Intent` that would be passed to the `ExpenseClaimDetailActivity`. Separating the construction of the `ExpenseItem` made this code cleaner because now the `getResultIntent()` method has a single, clearly defined purpose.

**[Commit (da8c91766fb17c9032ad32e188aaf23ca08b0ccb)](https://github.com/CMPUT301W15T09/Team9Project/commit/da8c91766fb17c9032ad32e188aaf23ca08b0ccb)**

### Move Method (Feature Envy)
**`ElasticSearchAPIClient.constructDocumentURL(ElasticSearchDocumentID)`**

![Move Method](https://raw.githubusercontent.com/CMPUT301W15T09/Team9Project/master/doc/jdeodorant/done2.png)

This refactoring was implemented because most of the data that this method relied on was inside `ElasticSearchDocumentID`. Therefore, it made sense to make this a method inside `ElasticSearchDocumentID` instead of `ElasticSearchAPIClient` and just pass the one parameter (`baseURL`) that was necessary from `ElasticSearchAPIClient`.

## Not Done

### Replace Type Code With State/Strategy
**`ExpenseClaimDetailActivity.startDeleteAlertDialog(ExpenseClaimDetailController.DetailItem.ItemType)`**

![Replace Type Code](https://raw.githubusercontent.com/CMPUT301W15T09/Team9Project/master/doc/jdeodorant/not-done1.png)

This refactoring was not implemented because the code that the `switch` statement was conditionalizing was relevant to a particular piece of UI in the `ExpenseClaimDetailActivity` and nothing else. It would not have made sense to change this `enum` into an object and implement getters for the `openDialog` title inside the specialized subclasses because that information is not useful outside of this particular context. If the code being conditionalized was of general use throughout the application, it would have made sense to convert this `enum` into an abstract class and specialized subclasses in order to adopt a more object-oriented design pattern.

**[Commit (d8967d15d50ec817524374627b2776bc2832a221)](https://github.com/CMPUT301W15T09/Team9Project/commit/d8967d15d50ec817524374627b2776bc2832a221)**

### Extract Class (God Class)
**`NetworkStateListener.getNetworkState()`**

![Extract Class](https://raw.githubusercontent.com/CMPUT301W15T09/Team9Project/master/doc/jdeodorant/not-done2.png)

This refactoring was not implemented because the entire purpose of the `NetworkStateListener` class is to abstract the process of retrieving the current network state and notifying observers of any changes. Extracting this code into a separate class would not make this design better, because it is separating code that is used for a common and well scoped purpose.