# vectrix&#x2F;matrices

* [Description &amp; Usage](#description)
* [Functions](#functions)

 - [plus](#plus)

 - [mut_plus](#mut_plus)

 - [mut_minus](#mut_minus)

 - [dot](#dot)

 - [col](#col)

 - [row](#row)

 - [toArray](#toArray)

 - [matToString](#matToString)

 - [create](#create)

 - [identity](#identity)

 - [translation](#translation)

 - [rotateY](#rotateY)

 - [rotateX](#rotateX)

 - [rotateZ](#rotateZ)

# Description
Require the module:
```javascript
const matrices = require("vectrix.matrices.js");
```

Create a 2x2 matrix using `create(rows, columns, values)`:
```javascript
let mat = matrices.create(2,2,[0,1, 2,3]);
```

Add two matrices using `a.plus(b)`:
```javascript
let first =  matrices.create(2,2,[1,2, 3,4]);
let second = matrices.create(2,2,[3,4, 5,6]);
let sum = first.plus(second);
```

Subtract two matrices with `a.minus(b)`:
```javascript
let diff = second.minus(first);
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
```




#Functions
***
## plus
### plus(a, b, out)  &#x21e8; `matrix`

Add two matrices together.

**Example**:
```js
plus(matrix, anotherMatrix); // function
matrix.plus(anotherMatrix); // method
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **a** | `matrix` | first matrix |
| **b** | `matrix` | second matrix |
| **out** | `matrix` | out value (optional) |

**Returns**: `matrix`

***
## mut_plus
### mut_plus(a, b, out)  &#x21e8; `matrix`

Mutating version of [plus](#plus).



**Parameters**

| name | type | description |
|------|------|-------------|
| **a** | `matrix` | first matrix |
| **b** | `matrix` | second matrix |
| **out** | `matrix` | out value (optional) |

**Returns**: `matrix`

***
## mut_minus
### mut_minus(a, b, out)  &#x21e8; `matrix`

Mutating version of [minus](#plus).



**Parameters**

| name | type | description |
|------|------|-------------|
| **a** | `matrix` | first matrix |
| **b** | `matrix` | second matrix |
| **out** | `matrix` | out value (optional) |

**Returns**: `matrix`

***
## dot
### dot(a, b)  &#x21e8; `matrix`

Multiply matrices.

**Example**:
```js
dot(matrix, anotherMatrix); // function 
matrix.dot(anotherMatrix); // method
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **a** | `matrix` | first matrix |
| **b** | `matrix` | second matrix |

**Returns**: `matrix`

***
## col
### col(a, column)  &#x21e8; `matrix`

Get a single column from a matrix.

**Example**:
```js
col(matrix, 2); // function
matrix.col(2); // method
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **a** | `matrix` | source matrix |
| **column** | `n` | number (zero indexed) |

**Returns**: `matrix`a single column from the source matrix

***
## row
### row(a, row)  &#x21e8; `matrix`

Get a single row from a matrix.

**Example**:
```js
row(matrix, 2); // function
matrix.row(2); // method
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **a** | `matrix` | source matrix |
| **row** | `n` | number (zero indexed) |

**Returns**: `matrix`a single row from the source matrix

***
## toArray
### toArray(a)  &#x21e8; `array`

Get the basic array representation of a matrix.

**Example**:
```js
toArray(matrix); // function
matrix.toArray(); // method
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **a** | `matrix` | Get the basic array representation of a matrix. |

**Returns**: `array`values as flat array

***
## matToString
### matToString(a)  &#x21e8; `string`

Get a nicely formatted string representation of a matrix.

**Example**:
```js
matToString(matrix); // function
matrix.toString(); // method
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **a** | `matrix` | Get a nicely formatted string representation of a matrix. |

**Returns**: `string`

***
## create
### create(rows, cols, values)  &#x21e8; `matrix`

Factory for creating generic matrices.



**Parameters**

| name | type | description |
|------|------|-------------|
| **rows** | `int` | matrix rows |
| **cols** | `int` | matrix columsn |
| **values** | `array-like` | matrix values as an array |

**Returns**: `matrix`

***
## identity
### identity(n)  &#x21e8; `matrix`

Creates an identity matrix of arbitrary dimensions.

**Example**:
```js
matrices.create.identity(4); // a 4x4 identity matrix
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **n** | `int` | dimensions of the matrix |

**Returns**: `matrix`identity matrix

***
## translation
### translation(v)  &#x21e8; `matrix`

Creates a translation matrix for a homogenous coordinate in 2D or 3D space.

**Example**:
```js
let vec = vectors.create.vec3(3,4,5).toHomogenous();
matrices.create.identity(vec); // translates by 3x, 4y, 5z
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **v** | `vector` | vector representing the distance to translate |

**Returns**: `matrix`3x3 or 4x4 matrix

***
## rotateY
### rotateY(r)  &#x21e8; `matrix`

Creates a rotation matrix around absolute Y axis of angle r.

**Example**:
```js
matrices.create.rotateY(1.5708); // 90 degree rotation around Y axis
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **r** | `radian` | angle as a radian |

**Returns**: `matrix`3x3 matrix

***
## rotateX
### rotateX(r)  &#x21e8; `matrix`

Creates a rotation matrix around absolute X axis of angle r.

**Example**:
```js
matrices.create.rotateX(1.5708); // 90 degree rotation around X axis
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **r** | `radian` | angle as a radian |

**Returns**: `matrix`3x3 matrix

***
## rotateZ
### rotateZ(r)  &#x21e8; `matrix`

Creates a rotation matrix around absolute Z axis of angle r.

**Example**:
```js
matrices.create.rotateZ(1.5708); // 90 degree rotation around Z axis
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **r** | `radian` | angle as a radian |

**Returns**: `matrix`3x3 matrix









