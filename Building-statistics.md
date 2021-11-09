Outputs various types of statistics.

Kinds:
* mean_age

`statistics(data frame: pd.Data Frame, status_type='mean_age', cold='ever_married', target='Yes')`

Counts the average age among those people who have 'Yes' in the 'ever_married' column

* line

`statistics(data frame: pd.Data Frame, status_type='mean_age', cold='ever_married', target='As', opposite_target='No')`

Returns those whose age is on average greater: those who have `Yes' in the `ever_married' column, or those who have `No`, and returns `Yes` or `No` depending on the result