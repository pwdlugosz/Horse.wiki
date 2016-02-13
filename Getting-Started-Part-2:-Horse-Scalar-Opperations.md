The following are Horse's current scalar operations (in order of precedence, omit semi colon in list):

Unary:
* +: turns an expression positive; +(1 - 10) = 9
* -: turns an expression negative;  -(10 - 1) = -9
* !: negates an expression; !(TRUE AND FALSE) = TRUE

Binary:
* ^: power; 2 ^ 8 = 256
* *: multiply; 2 * 10 = 20
* /: divide; 10 / 5 = 2, 3 / 0 = NULL
* /?: zero check divide; 10 / 5 = 2, 3 / 0 = 0
* %: modulo; 10 % 3 = 1
* +: add; 3 + 6 = 9
* -: subtract; 15 - 6 = 9
* >: greater than; 10 > 9 = true
* >=: greater than or equal to; 10 >= 9 = true
* <: less than; 4 < 10 = true
* <=: less than or equal to; 4 <= 10 = true
* ==: equals; 4 == 10 = false
* !=: not equals; 4 != 7 = false
* AND: logical and; TRUE AND FALSE = false
* OR: logical or; TRUE OR FALSE = true
* XOR: logical xor; TRUE XOR FALSE = true, TRUE XOR TRUE = false

Other Operands:
* IS NULL: checks if null; (4 IS NULL) = false, (3 / 0 IS NULL) = true
* ->: casts a variable to another type; A -> INT, B -> BOOL, C -> BLOB.16, D -> STRING.16
* ??: is null operator; A ?? B, returns A if A is not null, returns B otherwise
* ?: logical if operator; A == B ? 100, would yield 100 if A equals B, null otherwise; A == B ? 100 : 200, yields 200 instead of null if A and B are not equal
* CASE: SQL-like cast statement; only supports CASE WHEN expression THEN expression; does not support CASE expression WHEN expression THEN expression.

To test this out, use the DECLARE command to create some variables:

DECLARE;

SCALAR_BOOL AS BOOL = TRUE XOR FALSE;

SCALAR_INT AS INT = (10 - 4) / 3 * (12 + 4);

SCALAR_DOUBLE AS DOUBLE = LOG(1D + EXP(4D));

SCALAR_DATE AS DATE = DATE_BUILD(2014,1,1);

SCALAR_BLOB AS BLOB = SHA1('PASSWORD' -> BLOB);

SCALAR_STRING AS STRING = 'THE QUICK BROWN ' + 'FOX JUMPS OVER ' + 'THE LAZY DOG';

%;

PRINT 

SCALAR_BOOL,

CRLF + SCALAR_INT,

CRLF + SCALAR_DOUBLE,

CRLF + SCALAR_DATE,

CRLF + SCALAR_BLOB,

CRLF + SCALAR_STRING;

%;
