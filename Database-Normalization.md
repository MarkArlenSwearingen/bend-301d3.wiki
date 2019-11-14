https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/

The goals of improving the normalization of a database are to:
    1. reduce storage and increase performance by minimizing duplicate data,
    2. increase data accuracy by minimizing or avoiding data modification issues
    3. to improve reporting by simplifying queries.

There are three normalized forms each building upon the prior form.

First Normal Form – The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.
    • The data is in a database table.
    • The table stores information in rows and columns where one or more columns, called the primary key, uniquely identify each row.
    • Each column contains atomic values, and there are not repeating groups of columns.
Second Normal Form – The table is in first normal form and all the columns depend on the table’s primary key.
    • The table is in 1st normal form, and
    • All the non-key columns are dependent on the table’s primary key.
Third Normal Form– the table is in second normal form and all of its columns are not transitively dependent on the primary key
    • Transitive dependence means a column’s value relies upon another column through a second intermediate column.