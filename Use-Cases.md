### 1. Expense Claims
#### 1. Create Expense Claim

**Use Case Name:** CreateExpenseClaim  
**Participating Actors:** Claimant  
**Goal:** Claimant creates an expense claim that records their name, starting date of travel, and ending date of travel.  
**Trigger:** Claimant chooses the "Add Claim" option from the main menu.  
**Precondition:** Claimant knows name, starting date of travel, and ending date of travel. The ending date of travel must be equal to or later than than the starting date of travel.  
**Postcondition:** On success, the claimant is returned to the main listing of expense claims and the newly created expense claim will be displayed in the list. The position of the created expense claim in the list will depend on the starting date entered by the claimant (sorted in ascending order).
**User Stories Referenced:** US01.01.01, US02.02.01

   |    Basic Flow      
---|---------------------
1  | Application displays an **empty** field for the name and fields for the starting date and ending date with the **current date already filled** for both.
2  | Claimant taps the name field and enters the name.
3  | Claimant taps the start date and/or end date fields to open the date picker dialog and select new date(s), if the date(s) differ from the current date.
4  | Claimant taps the Done button to confirm the creation of the expense claim.
5  | Application returns to the main expenses list, which now contains the newly added expense claim among previously added claims (sorted by starting date in ascending order).

    |    Exceptions
----|---------------------
4   | Claimant taps Cancel button instead of Done button.
4.1 | Application returns to main expenses list without adding the new expense claim.
