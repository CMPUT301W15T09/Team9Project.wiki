### 1. Expense Claims
#### 1.1. Create Expense Claim

**Participating Actors:** Claimant  
**Goal:** Claimant creates an expense claim that records their name, starting date of travel, and ending date of travel.  
**Trigger:** Claimant chooses the "Add Claim" option from the main menu.  
**Precondition:** Claimant knows name, starting date of travel, and ending date of travel. The ending date of travel must be equal to or later than than the starting date of travel.  
**Postcondition:** On success, the claimant is returned to the main listing of expense claims and the newly created expense claim will be displayed in the list.  
**User Stories Referenced:** US01.01.01

   |    Basic Flow      
---|---------------------
1  | Application displays an **empty** field for the name and fields for the starting date and ending date with the **current date already filled** for both.
2  | Claimant taps the name field and enters the name.
3  | Claimant taps the start date and/or end date fields to open the date picker dialog and select new date(s), if the date(s) differ from the current date.
4  | Claimant taps the Done button to confirm the creation of the expense claim.
5  | Application returns to the main expenses list, which now contains the newly created expense claim.

    |    Exceptions
----|---------------------
4   | If claimant taps Cancel button instead of Done button
4.1 | Application returns to main expenses list without adding the new expense claim.

```java
Some java code here
```

#### 1.2. List Expense Claims

**Participating Actors:** Claimant  
**Goal:** Claimant sees a list of expense claims ordered by starting date in ascending order, each of which shows the starting date of travel, destination(s) of travel, status, tags, and total currency amounts.  
**Trigger:** Claimant opens the application.  
**Precondition:** Claimant has added at least one expense claim.  
**Postcondition:** List of expense claims is displayed.  
**User Stories Referenced:** US02.01.01, US02.02.01  

   |    Basic Flow      
---|---------------------
1  | Claimant opens the application.
2  | Claimant sees a list of expense claims.

    |    Exceptions      
----|---------------------
2   | If claimant has no expense claims
2.1 | Placeholder message is displayed indicating that the user should add an expense claim.
2.2 | User adds an expense claim (Use Case 1.1)
2.2 | Application returns to step 2.

```java
Some java code here
```

#### 1.3. View Details for an Expense Claim

**Participating Actors:** Claimant  
**Goal:** Claimant sees detailed and complete information for an expense claim. This includes starting and ending dates of travel, destination(s) of travel, status, tags, a listing of expense items, total currency amounts, and comments from an approver if the claim was approved or returned.
**Trigger:** Claimant taps on an expense claim from the expense claims list.  
**Precondition:** None.  
**Postcondition:** Detailed information for the expense claim is displayed.  
**User Stories Referenced:** US01.03.01  

   |    Basic Flow      
---|---------------------
1  | Claimant taps on an expense claim from the expense claims list.
2  | Detailed information for the expense claim is displayed.

```java
Some java code here
```

#### 1.4. Edit an Expense Claim

**Participating Actors:** Claimant  
**Goal:** Claimant can edit an expense claim, including:

* Changing the starting/ending travel dates
* Adding/editing/deleting expense items
* Adding/editing/deleting tags
* Adding/editing/deleting destinations
* Changing the status

**Trigger:** Claimant taps on an expense claim from the expense claims list.  
**Precondition:** Claim is editable (i.e. the claim is in progress or has been returned)  
**Postcondition:** Detailed information for the claim is displayed and the user can make changes to that information.  
**User Stories Referenced:** US01.04.01, US03.02.01, US04.01.01, US04.06.01, US04.07.01, US07.01.01  

   |    Basic Flow      
---|---------------------
1  | Claimant taps on an editable expense claim from the expense claims list.
2  | Detailed information for the expense claim is displayed.
3  | User makes changes to the information.
4  | Application persists the changes.

```java
Some java code here
```

#### 1.5. Delete an Expense Claim

**Participating Actors:** Claimant  
**Goal:** Claimant can delete an expense claim.  
**Trigger:** Claimant taps and holds on an expense claim from the list and taps the delete button from the contextual action bar.  
**Precondition:** None.  
**Postcondition:** Claim is removed from the list, and does not appear on subsequent launches of the application (i.e. the deletion is persisted)  
**User Stories Referenced:** US01.05.01  

   |    Basic Flow      
---|---------------------
1  | Claimant taps and holds on an expense claim from the list.
2  | Application shows the contextual action bar.
3  | User taps on the delete button from the contextual action bar.
4  | Claim is removed from the list.

**note: I started numbering the following use cases according to the user stories, they should be edited later**

```java
Some java code here
```

### 3. Tags
#### 3.1. Create alphanumeric tags to an expense claim

**Participating Actors:** Claimant    
**Goal:** Claimant gives a expense claim one more more alphanumeric tags to be organized in groups.    
**Trigger:** Claimant chooses the "Add to group” option from the expense.    
**Precondition:** Claimant already has expense claim and  may or may not have a tag name already created and a claim group that they want to add to.    
**Postcondition:** On success, the claimant is returned to the main listing of expense claims with the tag added, and tags shown and group shown.    
**User Stories Referenced:** US03.01.01

   |    Basic Flow      
---|---------------------     
1  | Application displays **empty** field to add a new group name.    
2  | Claimant taps the field and enters the name of the group.    
3  | Claimant taps OK button to confirm selection of the name.    
4  | Application returns to the view of the expense.     

    |    Exceptions        
----|---------------------     
1   | If claimant wishes to add a new group claimant taps ‘Add to Existing Group’ Button.     
1.1 | Application displays existing groups to select from.     
1.2 | Claimant taps the group to add to.     
1.4 | Application returns to view of the expense.     
3   | Claimant taps Cancel button.     
3.1 | Application to returns to view of the expense.     

```java
Some java code here
```

#### 3.2.1 Adding a tag

**Participating Actors:** Claimant    
**Goal:** Claimant can add a tag to expense.      
**Trigger:** Claimant chooses the “Manage tags” option from the expense.     
**Precondition:** Claimant has tags they want to add.       
**Postcondition:** On success, tags are shown on the expense.    
**User Stories Referenced:** US03.02.01
    
   |    Basic Flow       
---|---------------------      
1  | Claimant chooses “Add a New Tag” Option.      
2  | Application displays an **empty** field for tag.      
3  | Claimant taps the tags field and enters the tag name.      
4  | Claimant taps the OK button to confirm the addition of the tag.      
5  | Application returns to the view of tags.      

    |    Exceptions      
----|---------------------      
4   | If claimant taps Cancel button instead of OK button.     
4.1 | Application returns to view of expense without adding a tag.     

```java
Some java code here
```

#### 3.2.2 Renaming a tag

**Participating Actors:** Claimant    
**Goal:** Claimant can rename a tag.   
**Trigger:** Claimant chooses the “Manage tags” option from the expense.    
**Precondition:** Claimant has tags they want to rename.    
**Postcondition:** On success, tags are shown on the expense.    
**User Stories Referenced:** US03.02.01    

   |    Basic Flow      
---|---------------------      
1  | Claimant chooses “Rename Tag” option on a tag.     
2  | Application displays the existing field for tag.      
3  | Claimant taps the tags field and edits the tag name.     
4  | Claimant taps the OK button to confirm the renaming of the tag.      
5  | Application returns to the view of tags.     

    |    Exceptions       
----|---------------------      
4   | If claimant taps Cancel button instead of OK button.     
4.1 | Application returns to view of tags without renaming a tag.     

```java
Some java code here
```
 
#### 3.2.1 Deleting a tag

**Participating Actors:** Claimant    
**Goal:** Claimant can delete a tag.    
**Trigger:** Claimant chooses the “Manage tags” option from the expense.    
**Precondition:** Claimant has a tag they want to delete.       
**Postcondition:** On success, tags are shown on the expense.    
**User Stories Referenced:** US03.02.01
   |    Basic Flow       
---|---------------------      
1  | Claimant chooses “Delete tag” option on a tag.       
2  | Application displays confirmation dialog box to confirm deletion of tag.      
3  | Claimant taps the OK button to confirm the deletion of the tag.        
5  | Application returns to the view of tags.      

    |    Exceptions       
----|---------------------       
3   | If claimant taps Cancel button instead of OK button.     
3.1 | Application returns to view of tags without deleting a tag.     

```java
Some java code here
```

#### 3.3. Filter expense claims by tags

**Participating Actors:** Claimant    
**Goal:** Claimant wants to display different expense claims depending on filter.     
**Trigger:** Claimant chooses the “Filter expenses” from the expense menu.    
**Precondition:** Claimant already has expenses with tags added and knows what tags they want to filter for.      
**Postcondition:** On success, the claimant is returned with the list of expenses with the tags they wanted.      
**User Stories Referenced:** US03.03.01

   |    Basic Flow      
---|---------------------       
1  | Application displays **empty** field to filter expenses.      
2  | Claimant taps the field and enters the tag wanted.      
3  | Claimant taps OK button to confirm selection.     
4  | Application returns to view of expenses with the selected tag.     

    |    Exceptions      
----|---------------------      
3   | If claimant taps Cancel button instead of OK button.     
3.1 | Application returns to view of expenses without being filtered.     

```java
Some java code here
```

### 4. Expense Items
#### 4.1 Create Expense Item

**Participating Actors:** Claimant
**Goal:** Claimant creates an expense item that records the expense category, a textual description, amount spent, unit of currency, incompleteness indicator, the date that the expense was incurred, and an optional photographic receipt.  
**Trigger:** Claimant chooses the "Add Item" option from the expense menu.  
**Precondition:** Claim item already exists.  
**Postcondition:** On success, the claimant is returned to the claim item and the newly created expense item will be created and displayed in the list of expense items.  
**User Stories Referenced:** US04.01.01, US04.02.01, US04.03.01, US06.01.01, US06.04.01  

   |    Basic Flow      
---|---------------------
1  | Application displays an **empty** field for the name and description and a date with the **current date already filled** for both.
2  | Claimant taps the name field and enters the name; the same applies for the description.
3  | Claimant taps the category spinner and selects a category from the drop-down menu.
4  | Claimant taps the amount field and enters the cost of the expense, and also selects a unit of currency from the drop-down menu.
5  | Claimant taps the date field to open the date picker dialog and select a new date, if the date differs from the current date.
6  | Claimant may optionally check off the incomplete box to indicate that the expense item is incomplete.
7  | Claimant may optionally tap the photographic receipt field to take a photo of a receipt.
8  | Claimant taps the Done button to confirm the creation of the expense item.
9  | Application returns to the claim item summary, which now contains the newly created expense item.

     |    Exceptions
-----|---------------------
7a   | If the photo is not successfully taken by the camera app
7a.1 | Application returns to the expense detail view without saving the photo.
7b   | If the photo is greater than 65535 bytes in size.
7b.1 | A visual message is displayed, informing the user that the file is too large and was not saved.
7b.2 | Application returns to the expense detail view without saving the photo.
8    | If claimant taps Cancel button instead of Done button
8.1  | Application returns to claim summary without adding the new expense item.

```java
Test 4_1
```

#### 4.2. List Expense Items

**Participating Actors:** Claimant  
**Goal:** Claimant sees a list of expense items for a claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, and incompleteness indicator.  
**Trigger:** Claimant taps on an expense claim from the expense claims list.  
**Precondition:** Claimant has added at least one expense item.  
**Postcondition:** List of expense items is displayed.  
**User Stories Referenced:** US05.01.01  

   |    Basic Flow      
---|---------------------
1  | Claimant taps on an expense claim from the expense claim list.  
2  | Claimant sees a list of expense claims.  

    |    Exceptions      
----|---------------------
2   | If claimant has no expense claims  
2.1 | No expense items are listed.  
2.2 | User adds an expense item (Use Case 4.1)  
2.2 | Application returns to step 2.  

```java
Test 4_2, Test 4_3, Test 4_4
```

#### 4.3. View Details for an Expense Item

**Participating Actors:** Claimant  
**Goal:** Claimant sees detailed and complete information for an expense item. This includes starting and ending date the expense was incurred, a category, a textual description, category, incompleteness indicator amount spent, unit of currency, and an optional photographic receipt.  
**Trigger:** Claimant taps on an expense item from the expense items list.  
**Precondition:** The expense item exists.  
**Postcondition:** Detailed information for the expense item is displayed.  
**User Stories Referenced:** US04.05.01  

   |    Basic Flow      
---|---------------------
1  | Claimant taps on an expense item from the expense items list.
2  | Detailed information for the expense item is displayed.

```java
Test 4_5, Test 5_1
```

#### 4.4. Edit an Expense Item

**Participating Actors:** Claimant  
**Goal:** Claimant can edit an expense item, including:

* Changing the name and textual description
* Changing the expense category
* Changing the date incurred
* Changing the amount spent and unit of currency
* Add/Edit/Delete any attached photographic receipt

**Trigger:** Claimant taps on an expense item from the expense items list.  
**Precondition:** Claim is editable (i.e. the claim is in progress or has been returned) and the expense item exists.  
**Postcondition:** Detailed information for the item is displayed and the user can make changes to that information.  
**User Stories Referenced:** US01.04.01, US04.01.01, US04.06.01, US04.07.01, US06.01.01, US06.02.01, US06.03.01, US06.04.01, US07.01.01  

   |    Basic Flow      
---|---------------------
1  | Claimant taps on an editable expense item from the expense items list.
2  | Detailed information for the expense item is displayed.
3  | User makes changes to the information.
4  | Application persists the changes.

    |    Exceptions
----|---------------------
3   | If the claimant tries to take/change the photographic receipt that is greater than 65535 bytes in size
3.1 | A visual message is displayed, informing the user that the file is too large and was not saved.
3.2 | Application returns to the expense detail view without making changes.

```java
Test 4_6
```

#### 4.5. Delete an Expense Item

**Participating Actors:** Claimant  
**Goal:** Claimant can delete an expense item.  
**Trigger:** Claimant taps and holds on an expense item from the list and taps the delete button from the contextual action bar.  
**Precondition:** Claim is editable (i.e. the claim is in progress or has been returned) and the expense item exists.  
**Postcondition:** Expense is removed from the list, and does not appear on subsequent launches of the application (i.e. the deletion is persisted)  
**User Stories Referenced:** US01.04.01, US04.07.01  

   |    Basic Flow      
---|---------------------
1  | Claimant taps and holds on an expense item from the list.
2  | Application shows the contextual action bar.
3  | User taps on the delete button from the contextual action bar.
4  | Expense is removed from the list.

```java
Test 4_7
```

##7 Claim Statuses
###7.1 Submit Claim 
**Participating Actors:** Claimant   
**Goal:** Claimant submits a claim for approval.  
**Trigger:** Claimant taps and holds on a claim from the list and taps the submit button from the contextual action bar.  
**Precondition:** Claim is complete.  
**Postcondition:** On success, the claim is sent for approval and claim is denoted as submitted.  
**User Stories Referenced:** US07.01.01, US07.02.01  

   |    Basic Flow      
---|---------------------
1  | Claimant taps and holds on a claim item from the list.
2  | Application shows the contextual action bar.
3  | User taps on the submit button from the contextual action bar.
4  | Claim is submitted for approval and denoted as such.

     |    Exceptions
-----|---------------------
4a   | If the claimant tries to submit an incomplete claim.
4.1a | A visual message is displayed, informing the user that the claim is incomplete.
4.2a | Application returns to the claims view without submitting.
4b   | The claimant tries to submit a claim with incomplete expense items
4.1b | A visual message is displayed, informing the user that expense items are incomplete.
4.2b | Application opens to the expense items view without submitting.

```java

public void testSubmit(){
		ExpenseClaim claim = new ExpenseClaim("Test Claim","Test",new Date(), new Date(), ExpenseClaim.Status.IN_PROGRESS);
		submitClaim(claim);
		ExpenseClaimDetailActivity activity = loadClaim(claim);
		assertEquals("Claim submitted?", activity.findViewById(R.id.tv_status).toString(), ExpenseClaim.Status.SUBMITTED);
	}
	public void testSubmitEmpty(){
		ExpenseClaim claim = new ExpenseClaim();
		submitClaim(claim);
		ExpenseClaimDetailActivity activity = loadClaim(claim);
		assertEquals("Claim not submitted?", activity.findViewById(R.id.tv_status), ExpenseClaim.Status.IN_PROGRESS);
	}
	
	public void testExpenses(){
		Boolean complete = true;
		ExpenseClaim claim = new ExpenseClaim("Test Claim","Test",new Date(), new Date(), ExpenseClaim.Status.IN_PROGRESS);
		List<ExpenseItem> list = claim.getItems();
		submitClaim(claim);
		ExpenseClaimDetailActivity activity = loadClaim(claim);
		for(int x=0;x<list.size();x++){
			if(!list.get(x).getComplete()){
				complete = false;
			}
		}
		if(complete){
			assertEquals("Claim submitted?", activity.findViewById(R.id.tv_status), ExpenseClaim.Status.SUBMITTED);
		} else {
			assertEquals("Claim submitted?", activity.findViewById(R.id.tv_status), ExpenseClaim.Status.IN_PROGRESS);
		}
	}

private ExpenseClaimDetailActivity loadClaim(ExpenseClaim claim){
		Intent intent = new Intent();
		intent.putExtra(ExpenseClaimDetailActivity.EXTRA_EXPENSE_CLAIM, claim);
		setActivityIntent(intent);
		return (ExpenseClaimDetailActivity) getActivity();
		
	}
	
	private void submitClaim(ExpenseClaim claim){
		assertNotNull(activity.findViewById(com.indragie.cmput301as1.R.id.action_email));
		((Button) activity.findViewById(com.indragie.cmput301as1.R.id.action_email)).performClick();
	}
```

###7.2 View Approval Details
**Participating Actors:** Claimant  
**Goal:** View the details returned by the approver from a submitted claim.  
**Trigger:** Claimant taps and holds on a claim from the list and taps the details button from the contextual action bar.  
**Precondition:** Claim has been returned from submission.  
**Postcondition:** On success, the details view of claim is shown with completed fields for approver name and any comments by the approver  
**User Stories Referenced:** US07.05.01, US01.03.01 

   |    Basic Flow      
---|---------------------
1  | Claimant taps and holds on a claim item from the list.
2  | Application shows the contextual action bar.
3  | User taps on the details button from the contextual action bar.
4  | Claim details screen is displayed with completed info.

    |    Exceptions
----|---------------------
4   | Claim has not been returned from approver yet.
4.1 | Claim details screen is displayed.
4.2 | No info present for approver name or comments.

```java
public void testDetails(){
		String name = "Joe";
		String comment = "Try again";
		ExpenseClaim claim = new ExpenseClaim("Test Claim","Test",new Date(), new Date(), ExpenseClaim.Status.IN_PROGRESS);
		claim.setApproverName(name); //to be implemented
		claim.setComment(comment); //to be implemented
		ExpenseClaimDetailActivity activity = loadClaim(claim);
		assertEquals("Name complete?", activity.findViewById(R.id.tv_ApproverName), name);
		assertEquals("Comments complete?", activity.findViewById(R.id.tv_comments), name);
		
	}
	
	private ExpenseClaimDetailActivity loadClaim(ExpenseClaim claim){
		Intent intent = new Intent();
		intent.putExtra(ExpenseClaimDetailActivity.EXTRA_EXPENSE_CLAIM, claim);
		setActivityIntent(intent);
		return (ExpenseClaimDetailActivity) getActivity();
		
```

##8 Expense Claims/ Approval
###8.1 List all expense claims submitted.
**Use Case Name:** ListSubmittedExpenseClaims.  
**Participating Actors:** Approver.  
**Goal:** List all expense claims submitted and their details. Details includes: status, claimant name, starting date of travel, destination(s) of travel, claim status, total currency amounts, approver's name.  
**Trigger:** Click button that lists all expense claims.   
**Precondition:** There are submitted valid expense claims.  
**Postcondition:** On success, Approver sees a list of all expense claims that contains all information about it as well.  
**User Stories Referenced:** US08.01.01,  US08.03.01  

   |    Basic Flow      
---|---------------------
1  | User logs in as an approver
2  | User presses button to go view submitted user expense claims list
3  | System shows a list of expense claims
4  | User chooses an expense claim to view
5  | System shows all details of chosen expense claim

    |    Exceptions
----|---------------------
4   | No claims have been submitted

###8.2 Sort the viewing order of expense claims.
**Use Case Name:** ChangeExpenseClaimListOrder.  
**Participating Actors:** Approver.  
**Goal:** Approver can change the listing order of expense claims by date of travel or order of entry. From there it can be further sorted into more recent or oldest.   
**Trigger:** Approver taps sort button in the list of expense claims.   
**Precondition:** Valid dates on existing expense claims.  
**Postcondition:** The expense claims list changes the order to Approver's choice.  
**User Stories Referenced:** US08.02.01, US08.04.01  

   |    Basic Flow      
---|---------------------
1  | User opens the list of all expense claims
2  | User opens the sort menu
3  | System shows menu asking what to sort
4  | User chooses by travel dates
4.1 | User chooses by entry date
5  | System shows two buttons, most recent and oldest
6  | User chooses most recent
6.1 | User chooses oldest
7  | System sorts the expense claims based on user's choice

    |    Exceptions
----|---------------------
4   | Invalid travel dates

###8.3 Edit comments and receipts of expense claims.
**Use Case Name:**	AddToExpenseClaim  
**Participating Actors:**	Approver  
**Goal:**	A photographic receipt or comment is added to a expense claim  
**Trigger:**	The approver taps the add button and chooses to add a photo or comment   
**Precondition:**	The expense claim is not approved yet.    
**Postcondition:**	A photographic receipt or comment is successfully attached to the expense claim.  
**User Stories Referenced:**	US08.05.01, US08.07.01  

    |    Basic Flow
----|---------------------
1   |User selects an expense claim from the list
2   |System opens up the expense claim and its details
3   |User taps add button
4   |System spawns a menu with two buttons saying "photo reciept" and "comment"
5.1  |User chooses photo reciept
6.1  |System opens photo stream library
7.1  |User chooses picture and confirms
8.1  |System attaches the photo to the expense claim
5.2  |User chooses comment
6.2  |System opens up a text field for the user
7.2  |User types their comment confirms their comment


###8.4 Decide the fate of the expense claim  by approving or disapproving it.
**Use Case Name:**	ChangeExpenseClaimStatus  
**Participating Actors:**	Approver  
**Goal:**	Change the submitted expense claim status to either approved or unapproved. Afterwards, the approver's name is signed to the expense claim automatically.
**Trigger:**	Approver selects an expense claim which opens up a menu to approve or not approve    
**Precondition:**	The expense claim is valid and not already approved.  
**Postcondition:**	The status of the expense claim changes from submitted to approved or not approved. The approver's name is signed tot he expense claim.  
**User Stories Referenced:**	US08.07.01, US08.08.01  

    |    Basic Flow
----|---------------------
1   |	User selects an expense claim
2   |	User opens a menu to decide approved or not approved
3   |  System changes the status of the expense claim to the user's choice and signing the current approver's name to the expense claim.

##9 Expense Claims/ Offline
###9.1 Add/edit expense claims offline. When connected with the internet again, have the updated details pushed.
**Use Case Name:**	WorkOffline  
**Participating Actors:**	Claimant  
**Goal:**	Create and change expense claims while offlile. Push changes once connected to internet  
**Trigger:**	When connectivity to the internet is available.  
**Precondition:**	User's device is not connected to the internet. Changes to expense claims are made.  
**Postcondition:**	Claimant's changes are successfully pushed after connecting to the internet  
**User Stories Referenced:**	US09.01.01

    |    Basic Flow
----|---------------------
1   |	User adds or makes changes to expense claims while offline
2   |	System saves changes locally
3   |  System pushes changes once internet conenctivity is established