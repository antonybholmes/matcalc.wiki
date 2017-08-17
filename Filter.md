# Filter

The Filter module allows you to filter rows in a table to find specific values.

## Instructions

1. Load a matrix.
2. Select a column you want to filter.
3. Click on the **Data** tab and the **Filter** button.
4. Create the filters you want and click **OK**.
5. A filtered version of your matrix will be created.

## Filters

A filter describes what you want to search for in a column. Filters can look for text and numbers. Currently there is a choice of the following filters:

* **Equals** - numerically tests whether a cell equals (==) a number.
* **Does not equal** - the opposite of **Equals**.
* **Is greater than** - tests whether a cell's numeric value is greater than (>) a threshold.
* **Is greater than or equal to**- tests whether a cell's numeric value is greater than or equal to (>=) a threshold.
* **Is less than** - tests whether a cell's numeric value is less than (<) a threshold.
* **Is less than or equal to** - tests whether a cell's numeric value is less than or equal to (<=) a threshold.
* **Starts with** - tests whether a cell text value begins with a sub string.
* **Does not start with** - the opposite of starts with.
* **Ends with** - tests whether a cell text value ends with a sub string.
* **Does not end with** - the opposite of **Ends with**.
* **Contains** - tests whether a cell text value ends with a sub string.
* **Does not contain** - the opposite of **Contains**.

Multiple filters can be chained together to form a Boolean style query. You should be careful using this feature for multiple search criteria unless you fully understand operator precedence and that **AND** is always evaluated before **OR**. Thus for complex queries, please check that the logic of your statement makes sense. As an example consider a logical expression **a AND b OR c** and how this will be interpreted. It will actually be converted to **(a AND b) OR c** since the AND takes precedence over OR when evaluating the statement. You may find it simpler to create multiple separate filters on your data rather than building a more complex query.

* Use the **Add Level** button to add a filter to your search.
* Use the **Clear** button to remove all the filters.
* Use the drop down menu to select which filters you want.