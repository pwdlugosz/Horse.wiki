Horse allows a variety of ways to define scalar literal values:
* BOOL: either TRUE or FALSE, no quotes needed
* INT: any integral expression: 1, 1000; for negative values, ~100 is really -100, the difference is, ~100 is a literal value, but -100 is an expression.
* DOUBLE: any numeric value with a decimal, such as 9.99 or 0.01; similar to INT, ~100.01 is a literal version of -100.01; you can almost always use -100.01 and ~100.01 interchangeably. To force the value 10 to compile to a DOUBLE instead of an INT, use 10D, which is essentially the same 10.0.
* DATE: 'YYYY-MM-DD'T, 'YYYY-MM-DD:HH:MM:SS'T, or 'YYYY-MM-DD:HH:MM:SS.LLLLLLLL'T; the choice depends on how precise the value needs to be. The key is the value needs to be in quotes with an unquoted T at the end.
* STRING: there are many options for string literals: 'string', "string", $$string$$. Horse does not support escape sequences, which is why there are three different string literal options. For general declarations, use either 'string' or "string". When creating scripts or dynamic code, its recommended programmers use $$string$$.
* BLOB: data needs to be input as hexadecimal characters with a leading zero and ex, such as: 0xAB0F09, 0x00ff. 

Null literals look like this:
* @@NULL_BOOL
* @@NULL_INT
* @@NULL_DOUBLE
* @@NULL_DATE
* @@NULL_STRING
* @@NULL_BLOB

For array literals, use curly brackets {} to define a one dimensional array, with each element separated by a comma. For multi-dimensional arrays, treat them as a series of one dimension array separated by a comma.
One Dimension: {1D, LOG(100.00), 0x00FF -> DOUBLE}
Two Dimensions: {1D, 2.5} , {1.5, 10D}
