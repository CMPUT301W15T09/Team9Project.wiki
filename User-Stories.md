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

##US03.01.01

As a claimant, I want to give an expense claim zero or more alphanumeric tags, so that claims can be organized by me into groups.     

```java
public void testAddClaimToGroups() {
    String tag1 = "tag 1";
    String tag5 = "tag 5";
    String tag3 = "tag 3";
    Claim claim = new Claim("Some claim", new Date(2015, 01, 20), new Date(2015, 01, 31));
    Claim claim2 = new Claim("Some other claim", new Date(2015, 01, 20), new Date(2015, 01, 25));
    Claim claim3 = new Claim("Some claim", new Date(2015, 01, 26), new Date(2015, 01, 31));
    
    claim.addTag(tag1);
    claim2.addTag(tag5);
    claim3.addTag(tag3);
    
    ClaimGroup group = new ClaimGroup();
    ClaimGroup group2 = new ClaimGroup();
    
    
    assertNull(group.list());
    assertNull(group2.list());
    
    
    group.add(claim);
    group.add(claim2);

    List<Claim> check1 = new ArrayList<Claim>();
    check1.add(claim);
    check1.add(claim2);
    assertArrayEquals(check1, group.list);
    
    
    group2.add(claim3);
    
    List<Claim> check2 = new ArrayList<Claim>;
    check2.add(claim3);
    assertArrayEquals(check2, group2.list);
}
```

##US03.02.01

As a claimant, I want to manage my personal use of tags by listing the available tags, adding a tag, renaming a tag, and deleting a tag.    

```java
public void testManipulateTags() {
    Tags tag = new Tags();
    
    assertNull(tags.listTags());
    
    
    tags.addTag(tag1);
    tags.addTag(tag5);
    
    List<String> check = new ArrayList<String>();
    check.add(tag1);
    check.add(tag5);
    assertArrayEquals(check, tags.listTags());
    
    
    tags.renameTag(tag1, tag3);
    
    check.set(check.indexOf(tag1), tag5);
    assertArrayEquals(check,tag.listTags());
    
    
    tags.removeTag(tag3);
    check.remove(tag3);
    assertArrayEquals(check, tags.ListTag());
}
```

##US03.03.01

As a claimant, I want to filter the list of expense claims by tags, to show only those claims that have at least one tag matching any of a given set of one or more filter tags.    
 
```java
public void testMatchTags() {
    String tag1 = "tag 1";
    String tag5 = "tag 5";
    String tag3 = "tag 3";
    Claim claim = new Claim("Some claim", new Date(2015, 01, 20), new Date(2015, 01, 31));
    Claim claim2 = new Claim("Some other claim", new Date(2015, 01, 20), new Date(2015, 01, 25));
    Claim claim3 = new Claim("Some claim", new Date(2015, 01, 26), new Date(2015, 01, 31));
    
    claim.addTag(tag1);
    claim2.addTag(tag5);
    claim3.addTag(tag3);
    
    ClaimGroup group = new ClaimGroup();
    ClaimGroup group2 = new ClaimGroup();
            

    ClaimGroup filteredGroup = new ClaimGroup();
    
    group.add(claim);
    group.add(claim2);
    group2.add(claim3);
    
    filteredGroup = group.filter(tag1);

    List<Claim> check = new ArrayList<Claim>();
    check2.add(claim2);
    assertArrayEquals(check, group2.list);
    
    
    filteredGroup = group2.filter(tag3);

    assertNull(group2.list); //Null if there's nothing in the group 
}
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