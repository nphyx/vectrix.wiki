# Global






### defineAliases() 

Adds x,y,z,w aliases to a quaternion.



### slerp(a, b, t) 

Performs a spherical linear interpolation between a and b

**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | first quaternion |

| name | type | description |
|------|------|-------------|
| **b** |  | second quaternion |

| name | type | description |
|------|------|-------------|
| **t** |  | interval [0...1] |

**Returns**: , quaternion


### invert(a) 

Finds the inverse of a quaternion by normalizing then inverting the quat

**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | the input quaternion |

**Returns**: , quaternion


### create(vals) 

Factory for creating quaternions. Quaternions are represented as 4 member arrays
of (x,y,z,w) where x,y,z are the vector component and w is the scalar component.

**Parameters**

| name | type | description |
|------|------|-------------|
| **vals** |  | = [x,y,z,w] (default [0,0,0,1] = identity quaternion) |

**Returns**: , quaternion


### identity() 

Creates an identity quaternion [0,0,0,1].

**Returns**: , quaternion


### fromXYZ(coords) 

Creates a quaternion, calculating the w value from provided x, y, z coordinates.

**Parameters**

| name | type | description |
|------|------|-------------|
| **coords** |  | array-like object containing x, y, and z coordinates |

**Returns**: , quaternion













