## Pandas Notes

These are my scratch notes for how to manipulate Pandas DataFrames.

### Combining/Appending DataFrames
It is more efficient to create a list of data frames and then call `pd.concat` rather than to append them one at a time with `pd.DataFrame.append`


### Avoid `apply` in algorithms
The `pd.DataFrame.apply` function is not efficient and should be replaced by vectorized alternatives when speed + performance is a concern.
For EDA, `pd.DataFrame.apply` is fine.


### Renaming
If you know the existing names of the rows/columns you wish to change, then use:
* To rename index _values_ use `pd.DataFrame.rename`.
* To rename index _names_ use `pd.DataFrame.rename_axis`.
* To rename columns use `pd.DataFrame.rename` or `pd.DataFrame.rename_axis`

If you know the indices of the rows/columns you wish to change, then use:
* Use direct assignment for index _names_ `df.index.name = ...`
* Use direct assignment + list comprehension for index _values_ and columns

### References
Here are some useful web references
* [Guide to 'Modern' Pandas](https://tomaugspurger.github.io/modern-1.html)
* [Pandas Cheat Sheet](https://github.com/pandas-dev/pandas/blob/master/doc/cheatsheet/Pandas_Cheat_Sheet.pdf)