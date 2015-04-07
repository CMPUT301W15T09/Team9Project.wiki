**NOTE**: The use cases below are numbered separately from the user stories because there isn't a 1:1 correspondence between use cases and user stories (some use cases encompass multiple user stories). 

### Table of Contents

- [1. Expense Claims](#1-expense-claims)
  - [1.1. Create Expense Claim](#11-create-expense-claim)
  - [1.2. List Expense Claims](#12-list-expense-claims)
  - [1.3. View Details for an Expense Claim](#13-view-details-for-an-expense-claim)
  - [1.4. Edit an Expense Claim](#14-edit-an-expense-claim)
    - [1.4.1. Change Travel Dates](#141-change-travel-dates)
    - [1.4.2. Add/Edit/Delete Expense Items](#142-addeditdelete-expense-items)
    - [1.4.3. Add Tags](#143-add-tags)
    - [1.4.4. Delete Tags](#144-delete-tags)
    - [1.4.5. Add Destinations](#145-add-destinations)
    - [1.4.6. Delete Destinations](#146-delete-destinations)
    - [1.4.7. Attach Geolocation to destination](#147-attach-geolocation-to-destination)
  - [1.5. Delete an Expense Claim](#15-delete-an-expense-claim)
  - [1.6. Persist Expense Claim Data](#16-persist-expense-claim-data)
- [2. Tags](#2-tags)
  - [2.1. Listing Tags](#21-listing-tags)
  - [2.2. Adding a Tag](#22-adding-a-tag)
  - [2.3. Renaming a Tag](#23-renaming-a-tag)
  - [2.4. Deleting a Tag](#24-deleting-a-tag)
  - [2.5. Filter Expense Claims by Tags](#25-filter-expense-claims-by-tags)
- [3. Expense Items](#3-expense-items)
  - [3.1. Create Expense Item](#31-create-expense-item)
  - [3.2. List Expense Items](#32-list-expense-items)
  - [3.3. View Details for an Expense Item](#33-view-details-for-an-expense-item)
  - [3.4. Edit an Expense Item](#34-edit-an-expense-item)
    - [3.4.1 Attach Geolocation to Expense Item](#341-attach-geolocation-to-expense-item)
  - [3.5. Delete an Expense Item](#35-delete-an-expense-item)
- [4. Claim Statuses](#4-claim-statuses)
  - [4.1. Submit Claim](#41-submit-claim)
  - [4.2. View Approval Details](#42-view-approval-details)
- [5. Expense Claims/ Approval](#5-expense-claims-approval)
  - [5.1. List All Submitted Expense Claims](#51-list-all-submitted-expense-claims)
  - [5.2. Sort the Viewing Order of Expense Claims](#52-sort-the-viewing-order-of-expense-claims)
  - [5.3. View Receipt on an Expense Item] (#53-view-receipt-on-an-expense-item)  
  - [5.4. Edit Comments of Expense Claims](#54-edit-comments-of-expense-claims)  
  - [5.5. Approve or Return an Expense Claim](#54-approve-or-return-an-expense-claim)
  - [5.6. Prevent Users from Approving their Own Expense Claims](#55-prevent-users-from-approving-their-own-expense-claims)
- [6. Expense Claims/ Offline](#6-expense-claims-offline)
  - [6.1 Add/Edit Expense Claims Offline](#61-addedit-expense-claims-offline)
- [7. Geolocation] (#7-geolocation)
  - [7.1 View Attached Geolocations in a Map](#71-view-attached-geolocations-in-a-map)
  - [7.2 Set a Home Geolocation for the User](#72-set-a-home-geolocation-for-the-user)

### 1. Expense Claims
#### 1.1. Create Expense Claim

**Participating Actors:** Claimant  
**Goal:** Claimant creates an expense claim that records their name, starting date of travel, and ending date of travel.  
**Trigger:** Claimant chooses the "Add Claim" option from the main menu.  
**Precondition:** Claimant knows name, starting date of travel, and ending date of travel. The ending date of travel must be equal to or later than than the starting date of travel.  
**Postcondition:** On success, the claimant is returned to the main listing of expense claims and the newly created expense claim will be displayed in the list.  
**User Stories Referenced:** US01.01.01, US01.02.01  
**Tests Referenced:** ExpenseClaimTests - Test 1.1  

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

#### 1.2. List Expense Claims

**Participating Actors:** Claimant  
**Goal:** Claimant sees a list of expense claims ordered by starting date in ascending order, each of which shows the starting date of travel, destination(s) of travel, status, tags, total currency amounts, and colour coded claims based off the distance of the first destination geolocation to the home geolocation.
**Trigger:** Claimant opens the application.    
**Precondition:** Claimant has added at least one expense claim.  
**Postcondition:** List of expense claims is displayed.  
**User Stories Referenced:** US02.01.01, US02.02.01, US02.03.01  
**Tests Referenced:** ExpenseClaimTests - Test 1.2 

   |    Basic Flow      
---|---------------------
1  | Claimant opens the application.
2  | Claimant sees a list of expense claims.

    |    Exceptions      
----|---------------------
2   | If claimant has no expense claims
2.1 | Placeholder message is displayed indicating that the user should add an expense claim.
2.2 | Claimant adds an expense claim (Use Case 1.1)
2.2 | Application returns to step 2.


#### 1.3. View Details for an Expense Claim

**Participating Actors:** Claimant  
**Goal:** Claimant sees detailed and complete information for an expense claim. This includes starting and ending dates of travel, destination(s) of travel, status, tags, a listing of expense items, total currency amounts, and comments from an approver if the claim was approved or returned.  
**Trigger:** Claimant taps on an expense claim from the expense claims list.  
**Precondition:** None.  
**Postcondition:** Detailed information for the expense claim is displayed.  
**User Stories Referenced:** US01.03.01  
**Tests Referenced:** ExpenseClaimTests - Test 1.3 

   |    Basic Flow      
---|---------------------
1  | Claimant taps on an expense claim from the expense claims list.
2  | Detailed information for the expense claim is displayed.

#### 1.4. Edit an Expense Claim

**Participating Actors:** Claimant  
**Goal:** Claimant can edit an expense claim, including:

* Changing the starting/ending travel dates
* Adding/editing/deleting expense items
* Adding/deleting tags
* Adding/deleting destinations

**Trigger:** Claimant taps on an expense claim from the expense claims list.  
**Precondition:** Claim is editable (i.e. the claim is in progress or has been returned)  
**Postcondition:** Detailed information for the claim is displayed and the user can make changes to that information.  
**User Stories Referenced:** US01.04.01, US03.01.01, US04.01.01, US04.06.01, US04.07.01, US07.01.01  

   |    Basic Flow      
---|---------------------
1  | Claimant taps on an editable expense claim from the expense claims list.
2  | Detailed information for the expense claim is displayed.
3  | Claimant makes changes to the information.
4  | Application persists the changes.

##### 1.4.1. Change Travel Dates

**Participating Actors:** Claimant  
**Goal:** Claimant can change the starting/ending travel dates of an expense claim.  
**Trigger:** Claimant taps on a date field.  
**Precondition:** Claim is editable (i.e. the claim is in progress or has been returned)  
**Postcondition:** Date field is updated with the new date.    
**User Stories Referenced:** US04.06.01  
**Tests Referenced:** ExpenseClaimTests - Test 1.4.1 

   |    Basic Flow      
---|---------------------
1  | Claimant taps on a date field.
2  | The date picker dialog opens.
3  | Claimant selects a new date from the date picker.
4  | Claimant taps the "Done" button.
5  | Date picker dialog closes, and the date is updated in the date field.

##### 1.4.2. Add/Edit/Delete Expense Items

This is covered in detail in [Section 3](#3-expense-items).

##### 1.4.3. Add Tags

**Participating Actors:** Claimant  
**Goal:** Claimant can add tags to an expense claim.    
**Trigger:** Claimant taps on the "Add Tag" button.  
**Precondition:** Claim is editable (i.e. the claim is in progress or has been returned)  
**Postcondition:** New tag is added to the list of tags for the expense claim.      
**User Stories Referenced:** US04.06.01, US03.01.01  
**Tests Referenced:** ExpenseClaimTests - Test 1.4.3 

   |    Basic Flow      
---|---------------------
1  | Claimant taps on the "Add Tag" button.
2  | Toast dialog opens containing a text field for the claimant to enter the tag name.
3  | Claimant enters a tag name.
4  | Claimant taps the "Done" button.
5  | Toast dialog closes, and the tag is added to the list of tags for the expense claim.

    |    Exceptions      
----|---------------------
4   | If the expense claim has already been tagged with the specified tag name
4.1 | Application alerts the user that the tag name they enter already exists.
4.2 | Return to step 3.

##### 1.4.4. Delete Tags 

**Participating Actors:** Claimant  
**Goal:** Claimant can delete a tag assigned to an expense claim.  
**Trigger:** Claimant taps and holds on a tag from the list and taps the delete button from the contextual action bar.  
**Precondition:** None.  
**Postcondition:** Tag is removed from the list, and does not appear on subsequent launches of the application (i.e. the deletion is persisted)  
**User Stories Referenced:** US04.06.01  
**Tests Referenced:** ExpenseClaimTests - Test 1.4.4 

   |    Basic Flow      
---|---------------------
1  | Claimant taps and holds on a tag from the list.
2  | Application shows the contextual action bar.
3  | Claimant taps on the delete button from the contextual action bar.
4  | Tag is removed from the list.

##### 1.4.5. Add Destinations

**Participating Actors:** Claimant  
**Goal:** Claimant can adddestinations to an expense claim.    
**Trigger:** Claimant taps on the "Add Destination" button.  
**Precondition:** Claim is editable (i.e. the claim is in progress or has been returned)  
**Postcondition:** New destination is added to the list of tags for the expense claim.      
**User Stories Referenced:** US04.06.01  
**Tests Referenced:** ExpenseClaimTests - Test 1.4.5 

   |    Basic Flow      
---|---------------------
1  | Claimant taps on the "Add Destination" button.
2  | Toast dialog opens containing a text field for the claimant to enter the destination name.
3  | Claimant enters a destination name.
4  | Claimant taps the "Done" button.
5  | Toast dialog closes, and the destination is added to the list of destinations for the expense claim.

    |    Exceptions      
----|---------------------
4   | If the expense claim already has a destination with the specified name
4.1 | Application alerts the user that the destination name they entered already exists.
4.2 | Return to step 3.

##### 1.4.6. Delete Destinations

**Participating Actors:** Claimant  
**Goal:** Claimant can delete a destination from an expense claim.  
**Trigger:** Claimant taps and holds on a destination from the list and taps the delete button from the contextual action bar.  
**Precondition:** None.  
**Postcondition:** Destination is removed from the list, and does not appear on subsequent launches of the application (i.e. the deletion is persisted)  
**User Stories Referenced:** US04.06.01  
**Tests Referenced:** ExpenseClaimTests - Test 1.4.6 

   |    Basic Flow      
---|---------------------
1  | Claimant taps and holds on a destination from the list.
2  | Application shows the contextual action bar.
3  | Claimant taps on the delete button from the contextual action bar.
4  | Destination is removed from the list.

##### 1.4.7. Attach Geolocation to destination

**Participating Actors:** Claimant  
**Goal:** Attach a geolocation on a destination by specifying by a mobile device (GPS) or map.  
**Trigger:** User   
**Precondition:** User's device has GPS functionality and a expense claim preexists.    
**Postcondition:** Claimant's geolocation successfully attached to their destination.       
**User Stories Referenced:** US01.07.01, US10.02.01   
**Tests Referenced:** GeolocationTests - Test 1.4.7  

    |    Basic Flow
----|---------------------
1   | User is adding a destination (see 1.4.5 use case)
2   | System opens a toast dialog to add a destination. It also contains a geolocation button.
3   | User taps the **geolocation button**
4   | System opens up a Google Maps
5.1 | User chooses Current location
6.1 | System selects the user's current location v.i.a GPS
5.2 | User chooses **Manually by maps**
6.2 | System takes the user to Google Maps app
7.2 | User uses maps to find the location they wish to attach to the destination and confirms their selection
8.2 | System takes the user back to the expense tracker app
9   | User confirms their destination and attaches it to the destination

    |    Exceptions      
----|---------------------
5.2 | User selects Current location but does not have GPS functionality
5.2 | System tells the user "GPS is unavailable. Select manually?"
5.3a| User chooses **Yes**
5.3b| User chooses **Cancel**
5.4a| System takes user to Google Maps
5.4b| System returns to the add destination dialog
7   | User confirms their destination that does not have a geolocation set
7.1 | System sends a toast saying "Geolocation must be set before adding"
7.1 | User selects a geolocation and confirms their destination again

#### 1.5. Delete an Expense Claim

**Participating Actors:** Claimant  
**Goal:** Claimant can delete an expense claim.  
**Trigger:** Claimant taps and holds on an expense claim from the list and taps the delete button from the contextual action bar.  
**Precondition:** None.  
**Postcondition:** Claim is removed from the list, and does not appear on subsequent launches of the application (i.e. the deletion is persisted)  
**User Stories Referenced:** US01.05.01  
**Tests Referenced:** ExpenseClaimTests - Test 1.5 

   |    Basic Flow      
---|---------------------
1  | Claimant taps and holds on an expense claim from the list.
2  | Application shows the contextual action bar.
3  | Claimant taps on the delete button from the contextual action bar.
4  | Claim is removed from the list.

#### 1.6. Persist Expense Claim Data

**Participating Actors:** Claimant  
**Goal:** Claimant can quit the application without losing any data.
**Trigger:** Claimant quits the application.
**Precondition:** None.  
**Postcondition:** When the application is launched again, all of the data will be remembered.
**User Stories Referenced:** US01.06.01  
**Tests Referenced:** ExpenseClaimTests - Test 1.6 

   |    Basic Flow      
---|---------------------
1  | Claimant enters some data.
2  | Claimant quits the application
3  | Claimant opens the application.
4  | The entered data is still remembered.

### 2. Tags

#### 2.1. Listing Tags

**Participating Actors:** Claimant    
**Goal:** Claimant sees a list of global tags used by expense claims.  
**Trigger:** Claimant chooses the “Manage Tags” option from the expense claim list options menu.        
**Precondition:** None.       
**Postcondition:** Application shows a list of global tags.  
**User Stories Referenced:** US03.02.01  
**Tests Referenced:** ClaimTagsTests - Test 2.1 
    
   |    Basic Flow      
---|---------------------
1  | Claimant chooses the “Manage Tags” option from the expense claim list options menu.
2  | Claimant sees a list of tags.

    |    Exceptions      
----|---------------------
2   | If claimant has no tags.
2.1 | Placeholder message is displayed indicating that the user should add a tag.
2.2 | Claimant adds a tag (Use Case 2.2)
2.2 | Application returns to step 2.

#### 2.2. Adding a Tag

**Participating Actors:** Claimant    
**Goal:** Claimant can add a tag to the global list of tags.    
**Trigger:** Claimant taps "Add Tag" button in the list of global tags.       
**Precondition:** Claimant knows the tag they want to add.       
**Postcondition:** On success, the newly added tag is displayed in the list.  
**User Stories Referenced:** US03.02.01  
**Tests Referenced:** ClaimTagsTests - Test 2.2 
    
   |    Basic Flow      
---|---------------------
1  | Claimant taps on the "Add Tag" button from the "Manage Tags" screen.
2  | Toast dialog opens containing a text field for the claimant to enter the tag name.
3  | Claimant enters a tag name.
4  | Claimant taps the "Done" button.
5  | Toast dialog closes, and the tag is added to the list of tags for the expense claim.

    |    Exceptions      
----|---------------------
4   | If the specified tag name already exists
4.1 | Application alerts the user that the tag name they enter already exists.
4.2 | Return to step 3.  

#### 2.3. Renaming a Tag

**Participating Actors:** Claimant    
**Goal:** Claimant can rename a tag in the list of global tags.   
**Trigger:** Claimant taps and holds on a tag from the list and taps the rename button from the contextual action bar.  
**Precondition:** Claimant knows the new name they want for the tag.    
**Postcondition:** Tag name is updated in the list.  
**User Stories Referenced:** US03.02.01  
**Tests Referenced:** ClaimTagsTests - Test 2.3   

   |    Basic Flow      
---|---------------------
1  | Claimant taps and holds on a tag from the list.
2  | Application shows the contextual action bar.
3  | Claimant taps on the rename button from the contextual action bar.
4  | Toast dialog opens containing a text field for the claimant to enter the tag name. The field is already filled with the existing tag name.
5  | Claimant enters a tag name.
6  | Claimant taps the "Done" button.
7  | Toast dialog closes, and the tag name is updated.

    |    Exceptions      
----|---------------------
6   | If the specified tag name already exists
6.1 | Application alerts the user that the tag name they enter already exists.
6.2 | Return to step 5.  

#### 2.4. Deleting a Tag

**Participating Actors:** Claimant    
**Goal:** Claimant can delete a tag from the global list of tags.    
**Trigger:** Claimant taps and holds on a tag from the list and taps the delete button from the contextual action bar.  
**Precondition:** None.  
**Postcondition:** Tag is removed from the list, and does not appear on subsequent launches of the application (i.e. the deletion is persisted)  
**User Stories Referenced:** US03.02.01  
**Tests Referenced:** ClaimTagsTests - Test 2.4 

   |    Basic Flow      
---|---------------------
1  | Claimant taps and holds on a tag from the list.
2  | Application shows the contextual action bar.
3  | Claimant taps on the delete button from the contextual action bar.
4  | Tag is removed from the list.

#### 2.5. Filter Expense Claims by Tags

**Participating Actors:** Claimant    
**Goal:** Claimant sees expense claims grouped by a selected set of tags.  
**Trigger:** Claimant chooses the “Filter” option from the expense claim list options menu.  
**Precondition:** Claimant knows the tags to filter by.       
**Postcondition:** The expense claims list is filtered using the chosen tags.  
**User Stories Referenced:** US03.03.01  
**Tests Referenced:** ClaimTagsTests - Test 2.5 

   |    Basic Flow      
---|---------------------       
1  | Claimant chooses the “Filter” option from the expense claim list options menu.      
2  | Claimant taps on the tags they want to filter by to "check" them.
3  | Claimant taps Done button to confirm the filtering options. 
4  | Application returns to expense claims list filtered by the chosen tags.  

### 3. Expense Items
#### 3.1. Create Expense Item

**Participating Actors:** Claimant  
**Goal:** Claimant creates an expense item that records the expense category, a textual description, amount spent, unit of currency, incompleteness indicator, the date that the expense was incurred, and an optional photographic receipt.    
**Trigger:** Claimant taps the "Add Expense Item" button from the expense claim detail screen.  
**Precondition:** Expense item already exists.  
**Postcondition:** On success, the claimant is returned to the expense item and the newly created expense item will be created and displayed in the list of expense items.  
**User Stories Referenced:** US04.01.01, US04.02.01, US04.03.01, US04.08.01, US06.01.01, US06.04.01  
**Tests Referenced:** ExpenseItemTests - Test 3.1  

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

#### 3.2. List Expense Items

**Participating Actors:** Claimant  
**Goal:** Claimant sees a list of expense items for a claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, whether there is an attached geolocation, and incompleteness indicator.  
**Trigger:** Claimant taps on an expense claim from the expense claims list.  
**Precondition:** Claimant has added at least one expense item.  
**Postcondition:** List of expense items is displayed.  
**User Stories Referenced:** US05.01.01  
**Tests Referenced:** ExpenseItemTests - Test 3.2, 3.3, 3.4  

   |    Basic Flow      
---|---------------------
1  | Claimant taps on an expense claim from the expense claim list.  
2  | Claimant sees a list of expense claims.  

    |    Exceptions      
----|---------------------
2   | If claimant has no expense claims  
2.1 | No expense items are listed.  
2.2 | Claimant adds an expense item (Use Case 4.1)  
2.2 | Application returns to step 2.  

#### 3.3. View Details for an Expense Item

**Participating Actors:** Claimant  
**Goal:** Claimant sees detailed and complete information for an expense item. This includes starting and ending date the expense was incurred, a category, a textual description, category, incompleteness indicator amount spent, unit of currency, and an optional photographic receipt.  
**Trigger:** Claimant taps on an expense item from the expense items list in the expense claim detail screen.  
**Precondition:** The expense item exists.  
**Postcondition:** Detailed information for the expense item is displayed.  
**User Stories Referenced:** US04.05.01, US06.02.01  
**Tests Referenced:** ExpenseItemTests - Test 3.5, ClaimStatusTests - Test 4.1  

   |    Basic Flow      
---|---------------------
1  | Claimant taps on an expense item from the expense items list.
2  | Detailed information for the expense item is displayed.

#### 3.4. Edit an Expense Item

**Participating Actors:** Claimant  
**Goal:** Claimant can edit an expense item, including:

* Changing the name and textual description
* Changing the expense category
* Changing the date incurred
* Changing the amount spent and unit of currency
* Add/Edit/Delete any attached photographic receipt
* Attach a Geolocation by GPS or map

**Trigger:** Claimant taps on an expense item from the expense items list in the expense claim detail screen.  
**Precondition:** Claim is editable (i.e. the claim is in progress or has been returned) and the expense item exists.  
**Postcondition:** Detailed information for the item is displayed and the user can make changes to that information.  
**User Stories Referenced:** US01.04.01, US04.01.01, US04.06.01, US04.09.01, US04.07.01, US06.01.01, US06.03.01, US06.04.01, US07.01.01  
**Tests Referenced:** ExpenseItemTests - Test 3.6  

   |    Basic Flow      
---|---------------------
1  | Claimant taps on an editable expense item from the expense items list.
2  | Detailed information for the expense item is displayed.
3  | Claimant makes changes to the information.
4  | Application persists the changes.

    |    Exceptions
----|---------------------
3   | If the claimant tries to take/change the photographic receipt that is greater than 65535 bytes in size
3.1 | A visual message is displayed, informing the user that the file is too large and was not saved.
3.2 | Application returns to the expense detail view without making changes.

##### 3.4.1 Attach Geolocation to Expense Item

**Participating Actors:** Claimant  
**Goal:** Set a geolocation by specifying by a mobile device (GPS) or map.  
**Trigger:** User   
**Precondition:** User's device has GPS functionality, also that expense claims and items preexist.   
**Postcondition:** Claimant's geolocation successfully attached to their expense item.     
**User Stories Referenced:** US04.09.01,  US10.02.01  
**Tests Referenced:** GeolocationTests - Test 3.6.1  

    |    Basic Flow
----|---------------------
1   | User adds a new expense item or opens up an existing expense item. 
2   | User opens up the top right drop down menu
3   | User taps the **Attach Geolocation** button
4   | System opens up a dialog with 2 options: **Current location | Manually by maps**
5.1 | User chooses Current location
6.1 | System selects the user's current location v.i.a GPS
5.2 | User chooses **Manually by maps**
6.2 | System takes the user to Google Maps app
7.2 | User uses maps to find the location they wish to attach to the expense item and confirms their selection
8.2 | System takes the user back to the expense tracker app
9   | User confirms their destination and attaches it to the expense item

#### 3.5. Delete an Expense Item

**Participating Actors:** Claimant  
**Goal:** Claimant can delete an expense item.  
**Trigger:** Claimant taps and holds on an expense item from the list and taps the delete button from the contextual action bar.  
**Precondition:** Claim is editable (i.e. the claim is in progress or has been returned) and the expense item exists.  
**Postcondition:** Expense item is removed from the list, and does not appear on subsequent launches of the application (i.e. the deletion is persisted)  
**User Stories Referenced:** US01.04.01, US04.07.01  
**Tests Referenced:** ExpenseItemTests - Test 3.7  

   |    Basic Flow      
---|---------------------
1  | Claimant taps and holds on an expense item from the list.
2  | Application shows the contextual action bar.
3  | Claimant taps on the delete button from the contextual action bar.
4  | Expense is removed from the list.

### 4. Claim Statuses
#### 4.1. Submit Claim 

**Participating Actors:** Claimant   
**Goal:** Claimant submits a claim for approval.  
**Trigger:** Claimant taps and holds on a claim from the list and taps the submit button from the contextual action bar.  
**Precondition:** Claim is complete.  
**Postcondition:** On success, the claim is sent for approval and claim is denoted as submitted.  
**User Stories Referenced:** US07.01.01, US07.02.01  
**Tests Referenced:** ClaimStatusTests - Test 4.1   

   |    Basic Flow      
---|---------------------
1  | Claimant taps and holds on a claim item from the list.
2  | Application shows the contextual action bar.
3  | Claimant taps on the submit button from the contextual action bar.
4  | Claim is submitted for approval and denoted as such.

     |    Exceptions
-----|---------------------
4a   | If the claimant tries to submit an incomplete claim.
4.1a | A visual message is displayed, informing the user that the claim is incomplete.
4.2a | Application returns to the claims view without submitting.
4b   | The claimant tries to submit a claim with incomplete expense items
4.1b | A visual message is displayed, informing the user that expense items are incomplete.
4.2b | Application opens to the expense items view without submitting.

#### 4.2. View Approval Details

**Participating Actors:** Claimant  
**Goal:** View the details returned by the approver from a submitted claim.  
**Trigger:** Claimant taps on an expense claim from the expense claims list.  
**Precondition:** Claim has been returned from submission and the approver has added comments.    
**Postcondition:** The details view of claim is shown with completed fields for approver name and any comments by the approver ordered by most recent first  
**User Stories Referenced:** US07.05.01, US01.03.01  
**Tests Referenced:** ClaimStatusTests - Test 4.2  

   |    Basic Flow      
---|---------------------
1  | Claimant taps on an expense claim from the expense claims list.
2  | Claim details screen is displayed with approver name and comments ordered by most recent first.

    |    Exceptions
----|---------------------
2   | Claim has not been returned from approver yet.
2.1 | Claim details screen is displayed.
2.2 | No info present for approver name or comments.

### 5. Expense Claims/ Approval
#### 5.1. List All Submitted Expense Claims

**Participating Actors:** Approver.  
**Goal:** List all submitted expense claims and their details. Details includes: status, claimant name, starting date of travel, destination(s) of travel, claim status, total currency amounts, approver's name.  
**Trigger:** Approver selects "View Submitted Claims" option from the expense claims list menu  
**Precondition:** There are submitted valid expense claims.  
**Postcondition:** On success, Approver sees a list of all submitted expense claims.  
**User Stories Referenced:** US08.01.01, US08.03.01  
**Tests Referenced:** ApprovalTests - Test 5.1  

   |    Basic Flow      
---|---------------------
1  | Approver logs in as an approver
2  | Approver presses button to go view submitted user expense claims list
3  | Application shows a list of expense claims
4  | Approver chooses an expense claim to view
5  | Application shows all details of chosen expense claim

    |    Exceptions      
----|---------------------
4   | If there are no expense claims
4.1 | Placeholder message is displayed indicating that there are no submitted expense claims.
4.2 | Claimant adds and submits an expense claim (Use Case 1.1, 4.1)
4.2 | Application returns to step 2.

#### 5.2. Sort the Viewing Order of Expense Claims

**Participating Actors:** Approver.  
**Goal:** Approver can change the listing order of expense claims by date of travel or order of entry and change the order of sorting between descending and ascending.  
**Trigger:** Approver taps sort button in the list of expense claims.   
**Precondition:** Valid dates on existing expense claims.  
**Postcondition:** The expense claims list changes the order to Approver's choice.  
**User Stories Referenced:** US08.02.01, US08.04.01  
**Tests Referenced:** ApprovalTests - Test 5.2.1, 5.2.2  

   |    Basic Flow      
---|---------------------
1  | Approver opens the application
2  | Approver taps the "Sort" button in the action bar for the expense claims list
3  | Application shows menu containing sorting options
4  | Approver chooses **Date of Travel** or **Order of Entry**
4.1 | Approver chooses **Order of Entry**
5  | Application shows another menu with the options **Ascending** and **Descending**
6  | Approver chooses **Ascending**
6.1 | Approver chooses **Descending**
7  | Application sorts the expense claims based on user's choice

#### 5.3. View Receipt on an Expense Item   

**Participating Actors:** Approver    
**Goal:** Receipts on expense items can be viewed by an approver.   
**Trigger:** Approver selects "view receipt" from the contextual menu.   
**Precondition:** The expense claim is marked as "submitted."   
**Postcondition:** The attached receipt is opened for viewing.   
**User Stories Referenced:** US08.05.01    
**Tests Referenced:** ApprovalTests - Test 5.3.2   

   |    Basic Flow       
---|---------------------   
1  | Approver taps on an Expense Item   
2  | Approver long-presses the receipt image and selects "view receipt" from the contextual pop-up menu.   
3  | A large view of the receipt is displayed on screen for close viewing.   

#### 5.4. Edit Comments of Expense Claims   

**Participating Actors:** Approver   
**Goal:** Comments can be made to a submitted expense claim by an approver.   
**Trigger:** Approver taps in the comment field of the expense claim.    
**Precondition:** The expense claim is marked as "submitted."   
**Postcondition:** Approver comments are successfully attached to the expense claim.   
**User Stories Referenced:** US08.06.01    
**Tests Referenced:** ApprovalTests - Test 5.3.1   

   |    Basic Flow   
---|---------------------   
1  | Approver selects an expense claim from the list.   
2  | Application opens up the expense claim and its details.   
3  | Approver taps in the comment field at the bottom of the screen and adds or edits their comment.   

#### 5.5. Approve or Return an Expense Claim   

**Participating Actors:** Approver  
**Goal:** Change the submitted expense claim status to either approved or returned. Afterwards, the approver's name is signed to the expense claim automatically.           
**Trigger:** Approver taps the "Approve" or "Return" buttons in the detail screen for the expense claim.  
**Precondition:** The expense claim is valid and not already approved.  
**Postcondition:** The status of the expense claim changes from submitted to approved or returned. The approver's name is signed to the expense claim.  
**User Stories Referenced:** US08.07.01, US08.08.01, US07.03.01, US07.04.01   
**Tests Referenced:** ApprovalTests - Test 5.4.1, 5.4.2  

    |    Basic Flow
----|---------------------
1   | Approver selects an expense claim from the list to open the detail screen.
2   | Approver taps the "Approve" or "Return" button to approve or return the claim.
3   | System changes the status of the expense claim based on the option selected and signs the current approver's name to the expense claim.

#### 5.6. Prevent Users from Approving their Own Expense Claims
   
**Participating Actors:** Approver	  
**Goal:** Prevent an approver from returning or approving their own expense claims  
**Trigger:** Approver attempts to approve their own expense claim they made as a claimant  
**Precondition:** The approver has submitted an existing expense claim made by them and it has not been approved yet  
**Postcondition:** The approver is declined the permission to approve their own claim  
**User Stories Referenced:** US08.09.01  
**Tests Referenced:** ApprovalTests - Test 5.5  

    |    Basic Flow
----|---------------------
1   | Claimant creates an expense claim
2   | Claimant switches to an Approver
3   | Claimant attempts to approve their own expense claim
4   | Application rejects the users action and displays a box saying “You cannot approve your own claims”

### 6. Expense Claims/ Offline
#### 6.1 Add/Edit Expense Claims Offline

**Participating Actors:** Claimant  
**Goal:** Create and change expense claims while offline. Push changes once connected to internet  
**Trigger:** When connectivity to the internet is available.  
**Precondition:** User's device is not connected to the internet. Changes to expense claims are made.  
**Postcondition:** Claimant's changes are successfully pushed after connecting to the internet  
**User Stories Referenced:** US09.01.01  
**Tests Referenced:** OfflineTests - Test 6.1  

    |    Basic Flow
----|---------------------
1   | Claimant adds or makes changes to expense claims while offline
2   | Application saves changes locally
3   | Application pushes changes once internet connectivity is established

### 7. Geolocation
#### 7.1. View Attached Geolocations in a Map

**Participating Actors:** Claimant  
**Goal:** View an attached geolocation on a map.  
**Trigger:** User   
**Precondition:** User has destinations or expense items with attached geolocations.
**Postcondition:** Claimant successfully views attached geolocation on a map.      
**User Stories Referenced:** US10.03.01  
**Tests Referenced:** GeolocationTests - Test 7.1  

    |    Basic Flow
----|---------------------
1   | User selects a destination or expense item they want to view the geolocation of
2   | User taps the **geolocation** button(only available if an attached geolocation exists)
3   | System opens up Google Maps app
4   | System centers the map on a pin of the geolocaiton the user choose to view
5   | User returns to the expense tracker app by tapping the **back** button on their phone
6   | System takes the user back to the expense tracker app

#### 7.2. Set a Home Geolocation for the User

**Participating Actors:** Claimant  
**Goal:** Attach a home geolocation to the current claimant.  
**Trigger:** Claimant opens the application for the first time       
**Precondition:** Claimant's device has GPS functionality or Google Maps.  
**Postcondition:** Claimant attaches a home geolocation to them self.      
**User Stories Referenced:** US10.01.01   
**Tests Referenced:** GeolocationTests - Test 7.2  

    |    Basic Flow
----|---------------------
1   | Claimant opens application for the first time
2   | System prompts the claimant for a username and a home geolocation
3   | Claimant taps the **home geolocation** button
4   | System opens Google Maps services
5   | Claimant chooses the desired geolocation and confirms their selection
6   | Geolocation is attached to the claimant as a home geolocaiton

    |    Exceptions      
----|---------------------
1   | A home geolocation already exists
2   | User opens the top right drop down menu and opens **User settings**
3   | System takes the user to **User settings**
4   | User taps the **geolocation** button
5   | User selects a new home geolocation
6   | System replaces the old home geolocation with the new home geolocation