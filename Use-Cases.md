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