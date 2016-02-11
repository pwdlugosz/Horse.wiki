Overview

***
In Horse, in memory objects are 'declared' using the DECLARE keyword, and static tables are 'created' using the CREATE keyword. Static tables will exist on disk until they are deleted or overwritten. In memory objects can be destroyed a couple of different ways:
* Local variables used in a READ statement will cease to exist after the statement finishes executing.
* Global variables can be removed using the DROP keyword or when Horse finishes running.

Scalars

***