# vectrix&#x2F;matrices






### flatten() 

Flattens an array. Used for flattening arguments passed to factories.

| name | type | description |
|------|------|-------------|


### plus(a, b) 

Add two matrices together.

**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | first matrix |

| **b** |  | second matrix |

**Returns**: , sum matrix


### minus(a, b) 

Subtract matrices.

**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | first matrix |

| **b** |  | second matrix |

**Returns**: , difference matrix


### dot(a, b) 

Multiply multiple matrices.

**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | first matrix |

| **b** |  | second matrix |

**Returns**: , matrix dot product


### col(matrix, n) 

**Parameters**

| name | type | description |
|------|------|-------------|
| **matrix** |  |  |

| **n** |  | column number (zero indexed) |

**Returns**: , a single column from a matrix


### row(matrix, n) 

**Parameters**

| name | type | description |
|------|------|-------------|
| **matrix** |  |  |

| **n** |  | row number (zero indexed) |

**Returns**: , a single row from a matrix


### toArray() 

| name | type | description |
|------|------|-------------|
**Returns**: , matrix values as flat array


### create(rows, cols, values) 

Factory for creating generic matrices.

**Parameters**

| name | type | description |
|------|------|-------------|
| **rows** |  | matrix rows |

| **cols** |  | matrix columsn |

| **values** |  | matrix values as an array |

**Returns**: , matrix













