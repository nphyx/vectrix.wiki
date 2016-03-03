# Global





* * *

### homogenous(a) 

Homogenous coordinates for a vector. Note this does not return
a vector because it's not really useful to do so.

**Parameters**

**a**: `vector`, Homogenous coordinates for a vector. Note this does not return
a vector because it's not really useful to do so.

**Returns**: , matrix


### normalize(a) 

Normalize a vector.

**Parameters**

**a**: `vector`, vector to normalize

**Returns**: , vector

**Example**:
```js
normalize(vector); // function style
vector.normalize(); // method style
```


### lerp(a, b, t) 

Perform a linear interpolation between two vectors.

**Parameters**

**a**: `vector`, first operand

**b**: `vector`, second operand

**t**: `float`, interval

**Returns**: , vector


### cubic(a, b, c, d, t) 

Perform a cubic bezier interpolation

**Parameters**

**a**: `vector`, start point

**b**: `vector`, first control point

**c**: `vector`, second control point

**d**: `vector`, end point

**t**: `float`, interval

**Returns**: , vector


### angle(a, b) 

Find the angle between two vectors in radians.

**Parameters**

**a**: `vector`, first operand

**b**: `vector`, second operand

**Returns**: , vector


### distance(a, b) 

Find the distance between two vectors.

**Parameters**

**a**: `vector`, first operand

**b**: `vector`, second operand

**Returns**: `float`, distance


### times(a, b) 

Vector times product for matching vector types. Accepts vectors or generic arrays, 
or defaults up to the matrix times product if the vectors don't match (which supports
vector*matrix and scalar products).

**Parameters**

**a**: `vector`, first operand

**b**: `vector | float`, second operand

**Returns**: `matrix | float`, product of a and b


### cross(a, b) 

Vector cross products are technically only defined for 3D, but 2D can be
crossed with implicit z=0

**Parameters**

**a**: `vector`, first operand

**b**: `vector | float`, second operand

**Returns**: `vector`, cross product


### create(len, args) 

Creates a new vector. Note that vectors created directly with this function
will not have convenience aliases, meaning they're initialized faster but...
ah, less convenient.

**Parameters**

**len**: `int`, [2...4] vector length

**args**: `mixed`, values in any combination of array-like and scalar values

**Returns**: `vector`


### vec2() 

Creates a 2d vector.

**Returns**: `vector`


### vec3() 

Creates a 3d vector.

**Returns**: `vector`


### vec4() 

Creates a 4d vector.

**Returns**: `vector`



* * *










