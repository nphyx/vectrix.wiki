# vectrix&#x2F;matrices

* [Description &amp; Usage](#description)
* [Functions](#functions)

# Description
Matrices
========

Usage
-----
Require the module:
```javascript
const matrices = require("vectrix.matrices.js");
```

Create a 2x2 matrix using `create(rows, columns, values)`:
```javascript
let mat = matrices.create(2,2,[0,1, 2,3]);
```

Add two matrices using `a.add(b)`:
```javascript
let first =  matrices.create(2,2,[1,2, 3,4]);
let second = matrices.create(2,2,[3,4, 5,6]);
let sum = first.add(second);
```

Subtract two matrices with `a.sub(b)`:
```javascript
let diff = second.sub(first);
```

Get the dot product of two matrices via `a.dot(b)`:
```javascript
let prod = first.dot(second);
```

Dot can also multiply a matrix by a scalar:
```javascript
let scalarProd = first.dot(3);
```

All matrix and vector methods produce a new object from their operands, creating and
returning a new object as a result.
```javascript
sum.toArray(); // [4,6,8,10]
diff.toArray(); // [2,2,2,2]
product.toArray(); // [13,16,29,26]
first.toArray(); // [1,2,3,4]
second.toArray(); // [3,4,5,6]
scalarProd; // [3,6,9,12]
```

This means matrix operations are composable in an intuitive left-to-right fashion:
```javascript
first.sub(second).dot(diff).toArray(); // [8,8,8,8]
```

But keep in mind that you must follow matrix operation rules! Operating on two
incompatible matrices returns undefined:
```javascript
let third = matrices.create(1,2,[0,1]);
first.add(third); // undefined
```

It turned out to be useful to get a single row or column from a matrix, so you can
do that too using `mat.row(N)` and `mat.col(N)`:
```javascript
first.row(0); // matrix(2,1,[1,2])
first.col(1); // matrix(1,2,[2,4])
`




#Functions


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









