Horse supports six different fundamental data types: 
* BOOL: true/false, akin to C# bool
* INT: 64 bit signed integer, akin to C# long
* DOUBLE: 64 bit floating point number, akin to C# double
* DATE: 64 bit type supporting dates with the time component, akin to C# DateTime
* STRING: variable length UTF16 string, akin to C# string; limited to 65,536 characters as a variable, 8,192 as a table field.
* BLOB: variable length unsigned-byte array, akin to C# byte[]; limited to 65,563 elements as variable, 8,192 as a table field.

The fundamental unit of data within Horse is known as a cell (see the Cell wiki page). Cells store three pieces of information:
* The data type (CellAffinity)
* A null flag
* The data itself

Cells can be grouped into either a record or an array (vector):
* Records must reside in a table, and conform to the table's schema, which dictates size and data type. Each element of a record can have a different type.
* Arrays exist only in memory, and require that each element have the same data type. Horse supports matrix math on arrays.

Tables may exist either in memory exclusively (known as a chunk or 'RecordSet' in the source code), or the may reside on disk (creatively known as a 'Table' in the source code and HorseScript). Chunks have an internal limit of 100,000 records, but static tables have no defined limitation (theoretically, 4 trillion, but at that point you should be using Hadoop).

 
