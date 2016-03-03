# vectrix&#x2F;matrices

* [Description &amp; Usage](#description)
* [Functions](#functions)

 - [flatten](#flatten)

 - [plus](#plus)

 - [minus](#minus)

 - [dot](#dot)

 - [col](#col)

 - [row](#row)

 - [toArray](#toArray)

 - [create](#create)

# Description





#Functions
***
## flatten
### flatten()  &#x21e8; 

Flattens an array. Used for flattening arguments passed to factories.






***
## plus
### plus(a, b)  &#x21e8; 

Add two matrices together.



**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | first matrix |
| **b** |  | second matrix |

**Returns**: sum matrix

***
## minus
### minus(a, b)  &#x21e8; 

Subtract matrices.



**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | first matrix |
| **b** |  | second matrix |

**Returns**: difference matrix

***
## dot
### dot(a, b)  &#x21e8; 

Multiply multiple matrices.



**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | first matrix |
| **b** |  | second matrix |

**Returns**: matrix dot product

***
## col
### col(matrix, n)  &#x21e8; 




**Parameters**

| name | type | description |
|------|------|-------------|
| **matrix** |  |  |
| **n** |  | column number (zero indexed) |

**Returns**: a single column from a matrix

***
## row
### row(matrix, n)  &#x21e8; 




**Parameters**

| name | type | description |
|------|------|-------------|
| **matrix** |  |  |
| **n** |  | row number (zero indexed) |

**Returns**: a single row from a matrix

***
## toArray
### toArray()  &#x21e8; 






**Returns**: matrix values as flat array

***
## create
### create(rows, cols, values)  &#x21e8; 

Factory for creating generic matrices.



**Parameters**

| name | type | description |
|------|------|-------------|
| **rows** |  | matrix rows |
| **cols** |  | matrix columsn |
| **values** |  | matrix values as an array |

**Returns**: matrix









