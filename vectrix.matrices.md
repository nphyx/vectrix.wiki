# vectrix&#x2F;matrices






### flatten() 

Flattens an array. Used for flattening arguments passed to factories.



### plus(a, b) 

Add two matrices together.

**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | first matrix |

| name | type | description |
|------|------|-------------|
| **b** |  | second matrix |

**Returns**: , sum matrix


### minus(a, b) 

Subtract matrices.

**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | first matrix |

| name | type | description |
|------|------|-------------|
| **b** |  | second matrix |

**Returns**: , difference matrix


### dot(a, b) 

Multiply multiple matrices.

**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | first matrix |

| name | type | description |
|------|------|-------------|
| **b** |  | second matrix |

**Returns**: , matrix dot product


### col(matrix, n) 

**Parameters**

| name | type | description |
|------|------|-------------|
| **matrix** |  |  |

| name | type | description |
|------|------|-------------|
| **n** |  | column number (zero indexed) |

**Returns**: , a single column from a matrix


### row(matrix, n) 

**Parameters**

| name | type | description |
|------|------|-------------|
| **matrix** |  |  |

| name | type | description |
|------|------|-------------|
| **n** |  | row number (zero indexed) |

**Returns**: , a single row from a matrix


### toArray() 

**Returns**: , matrix values as flat array


### create(rows, cols, values) 

Factory for creating generic matrices.

**Parameters**

| name | type | description |
|------|------|-------------|
| **rows** |  | matrix rows |

| name | type | description |
|------|------|-------------|
| **cols** |  | matrix columsn |

| name | type | description |
|------|------|-------------|
| **values** |  | matrix values as an array |

**Returns**: , matrix













