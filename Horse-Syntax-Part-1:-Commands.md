Horse's core commands can be categorized into:
* Create: this includes creating static tables, declaring in memory tables, declaring scalar variables, declaring matrices, and creating lambdas (functions).
* Read: there are three ways to read data: (1). structured read, which allows local variables, actions, and appending more than one table; (2). fast reads, which only allow returning data to one table, and no local variables or actions; (3). map-reduce reads which is essentially a structured read running on more than one thread.
* Update: allows updating a table's fields. The syntax is identical to SQL, except it doesn't allow updating form a join.
* Delete: removes rows from a table. Like updates, the syntax is similar to SQL.
* Aggregate: allows for aggregating rows of data based on key expression. Horse contains many SQL standard aggregate functions.
* Merge: combines two tables together. While the syntax is different from SQL, merge supports the inner, left, right, full, anti-left, anti-right, and anti-inner lambda-calculus joins.
* Inline: this is strong dynamic evaluation. Horse will take text, parse it and add it to the execution stack.
* Actions: actions can be run within a read statement, or alone as a command. Actions include, adding data to a table, for-loops, if-statements, variable assignment, running scripts (executing in a vacuum), and executing procedures written in C#.

Every Horse commands always end with '%;'.