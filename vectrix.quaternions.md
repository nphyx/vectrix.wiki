# Global

* [Description &amp; Usage](#description)
* [Functions](#functions)

 - [defineAliases](#defineAliases)

 - [slerp](#slerp)

 - [invert](#invert)

 - [quatToString](#quatToString)

 - [create](#create)

 - [identity](#identity)

 - [fromXYZ](#fromXYZ)

# Description





#Functions
***
## defineAliases
### defineAliases()  &#x21e8; 

Adds x,y,z,w aliases to a quaternion.






***
## slerp
### slerp(a, b, t)  &#x21e8; `quaternion`

Performs a spherical linear interpolation between a and b



**Parameters**

| name | type | description |
|------|------|-------------|
| **a** | `quaternion` | first quaternion |
| **b** | `quaternion` | second quaternion |
| **t** | `quaternion` | interval [0...1] |

**Returns**: `quaternion`

***
## invert
### invert(a)  &#x21e8; `quaternion`

Finds the inverse of a quaternion by normalizing then inverting the quat



**Parameters**

| name | type | description |
|------|------|-------------|
| **a** | `quaternion` | the input quaternion |

**Returns**: `quaternion`

***
## quatToString
### quatToString(a)  &#x21e8; `string`

Create a string representation of a quaternion.

**Example**:
```js
quatToString(quaternions.create()); // quaternion(0.00, 0.00, 0.00, 1.00)
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **a** | `quaternion` | quaternion to stringify |

**Returns**: `string`

***
## create
### create(vals)  &#x21e8; `quaternion`

Factory for creating quaternions. Quaternions are represented as 4 member arrays
of (x,y,z,w) where x,y,z are the vector component and w is the scalar component.



**Parameters**

| name | type | description |
|------|------|-------------|
| **vals** | `array-like` | [x,y,z,w] (default [0,0,0,1] = identity quaternion) |

**Returns**: `quaternion`

***
## identity
### identity()  &#x21e8; 

Creates an identity quaternion [0,0,0,1].





**Returns**: quaternion

***
## fromXYZ
### fromXYZ(coords)  &#x21e8; 

Creates a quaternion, calculating the w value from provided x, y, z coordinates.



**Parameters**

| name | type | description |
|------|------|-------------|
| **coords** |  | array-like object containing x, y, and z coordinates |

**Returns**: quaternion









