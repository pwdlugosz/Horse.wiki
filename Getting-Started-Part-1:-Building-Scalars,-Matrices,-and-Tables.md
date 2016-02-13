Overview

***
In Horse, in memory objects are 'declared' using the DECLARE keyword, and static tables are 'created' using the CREATE keyword. Static tables will exist on disk until they are deleted or overwritten. In memory objects can be destroyed a couple of different ways:
* Local variables used in a READ statement will cease to exist after the statement finishes executing.
* Global variables can be removed using the DROP keyword or when Horse finishes running.

Scalars

***
Scalars are declared like in memory tables. Scalars disappear after Horse finishes running. When declaring scalars, the user can initialize with an expression. Scalars names must begin with a character, but can contain numbers.

Matrices

***
Matrices act just like scalars. Matrix elements can be assigned values and can be accessed and used in scalar expressions. Matrix values also allow mathematical operations. 