SQL
The SQL functions that are useful are the limit and offset to determine how many rows of data are shown.
The limit will set the number of rows returned which can be a great time savings when querying for test data.
Also the offset is wonderful for test data as well so the same information is not reused.  It will start at a certain row number of returned data and then apply the limit.  Clearly, lower numbers for the offset still mean less processing since the total number of rows processed with be the offset plus the limit.
For example,  Select * from movies where year = 2010 limit 10 offset 15 would process a total of 25 rows displaying rows 16-25 for a total of ten rows returned.

Another item I like is the IF EXISTS, especially when dropping a table.  DROP TABLE IF EXISTS MOVIES  will only delete the movie table if it exists which is a good practice of handling exceptions and avoiding error messages.