Horse allows a variety of ways to define scalar literal values:
* BOOL: either TRUE or FALSE, no quotes needed
* INT: any integral expression: 1, 1000; for negative values, ~100 is really -100, the difference is, ~100 is a literal value, but -100 is an expression.
* DOUBLE: any numeric value with a decimal, such as 9.99 or 0.01; similar to INT, ~100.01 is a literal version of -100.01; you can almost always use -100.01 and ~100.01 interchangeably. To force the value 10 to compile to a DOUBLE instead of an INT, use 10D, which is essentially the same 10.0.
* DATE: 'YYYY-MM-DD'T, 'YYYY-MM-DD:HH:MM:SS'T, or 'YYYY-MM-DD:HH:MM:SS.LLLLLLLL'T; the choice depends on how precise the value needs to be. The key is the value needs to be in quotes with an unquoted T at the end.
* STRING: there are many options for string literals: 'string', "string", $$string$$. Horse does not support escape sequences. For general declarations, use either 'string' or "string". When creating scripts or dynamic code, its recommended programmers use $$string$$.
* BLOB: data needs to be input as hexadecimal characters with a leading zero and ex, such as: 0xAB0F09, 0x00ff. 

For array literals:
