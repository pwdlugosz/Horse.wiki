Cells are the fundamental unit of data within Horse. Cells are C# value tables with primitive data types stored in overlapping memory (like a C++ union), and reference types stored in separate overlapping memory. Each cell has one byte to hold the data type, and another byte representing whether the data is null.

Below is a description of the memory layout:
* NULL: Offset 0; 1 == null, 0 == not null
* AFFINITY: Offset 1; holds active cell data type
* INT64: Offset 2; core data type
* DOUBLE: Offset 2; core data type
* DATE: Offset 2; core data type
* BOOL: Offset 2; core data type
* STRING: Offset 12; core data type
* BLOB: Offset 12; core data type
* INTA: Offset 2; meta data only; holds hash code of strings and blobs; end user cannot manipulate
* INTB: Offset 8; meta data only; holds length of strings and blobs; end user cannot manipulate
* ULONG: Offset 2; meta data only; used for quick equality checks; end user cannot manipulate
* B0-B1: Offsets 2-9: one byte each; used for data serialization
