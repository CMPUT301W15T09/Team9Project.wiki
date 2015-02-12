## US01.01.01

As a claimant, I want make an expense claim that records my name, a starting date of travel, and an ending date of travel.

```java
Some java code here
```

##US01.02.01

As a claimant, I want an expense claim to record one or more destinations of travel and an associated reason for travel to each destination.

```java
More java code here
```

##US04.01.01

As a claimant, I want to make one or more expense items for an expense claim, each of which has a date the expense was incurred, a category, a textual description, amount spent, and unit of currency.

```java
public void testExpenseClaim() {
		// As a claimant, I want to view an expense item and its details.
		// add an expense and then check to see if its inside the claim list
		ExpenseClaim claim = new ExpenseClaim(null, null, null, null, null);
		ExpenseItem item = new ExpenseItem(null, null, null, null, null);
		ExpenseItem item2 = new ExpenseItem(null, null, null, null, null);

		claim.addItem(item);
		assert (claim.getItems().size() == 1);
		
                claim.addItem(item2);
		assert (claim.getItems().size() == 2);
		
	}
```

##US04.02.01

As a claimant, I want the category for an expense item to be one of air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.

```java
More java code here
```

##US04.03.01

As a claimant, I want the currency for an expense amount to be one of CAD, USD, EUR, GBP, CHF, JPY, or CNY.

```java
More java code here
```

##US04.04.01

As a claimant, I want to manually flag an expense item with an incompleteness indicator, even if all item fields have values, so that I am reminded that the item needs further editing.

```java
More java code here
```

##US04.05.01

As a claimant, I want to view an expense item and its details.

```java
More java code here
```

##US04.06.01

As a claimant, I want to edit an expense item while changes are allowed.

```java
More java code here
```

##US04.07.01

As a claimant, I want to delete an expense item while changes are allowed.

```java
More java code here
```

##US04.08.01

As a claimant, I want the entry of an expense item to have minimal required navigation in the user interface.

```java
More java code here
```

##US05.01.01

As a claimant, I want to list all the expense items for a claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, and incompleteness indicator.

```java
More java code here
```