# Global

* [Description &amp; Usage](#description)
* [Functions](#functions)

 - [defineAliases](#defineAliases)

 - [slerp](#slerp)

 - [invert](#invert)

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
### slerp(a, b, t)  &#x21e8; 

Performs a spherical linear interpolation between a and b



**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | first quaternion |
| **b** |  | second quaternion |
| **t** |  | interval [0...1] |

**Returns**: quaternion

***
## invert
### invert(a)  &#x21e8; 

Finds the inverse of a quaternion by normalizing then inverting the quat



**Parameters**

| name | type | description |
|------|------|-------------|
| **a** |  | the input quaternion |

**Returns**: quaternion

***
## create
### create(vals)  &#x21e8; 

Factory for creating quaternions. Quaternions are represented as 4 member arrays
of (x,y,z,w) where x,y,z are the vector component and w is the scalar component.



**Parameters**

| name | type | description |
|------|------|-------------|
| **vals** |  | = [x,y,z,w] (default [0,0,0,1] = identity quaternion) |

**Returns**: quaternion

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









