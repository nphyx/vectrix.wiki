<a name="module_vectrix/vectors"></a>
## vectrix/vectors

* [vectrix/vectors](#module_vectrix/vectors)
    * [~permutations()](#module_vectrix/vectors..permutations)
    * [~homogenous(a)](#module_vectrix/vectors..homogenous) ⇒
    * [~normalize(a)](#module_vectrix/vectors..normalize) ⇒
    * [~lerp(a, b, t)](#module_vectrix/vectors..lerp) ⇒
    * [~cubic(a, b, c, d, t)](#module_vectrix/vectors..cubic) ⇒
    * [~angle(a, b)](#module_vectrix/vectors..angle) ⇒
    * [~distance(a, b)](#module_vectrix/vectors..distance) ⇒ <code>float</code>
    * [~times(a, b)](#module_vectrix/vectors..times) ⇒ <code>matrix</code> &#124; <code>float</code>
    * [~cross(a, b)](#module_vectrix/vectors..cross) ⇒ <code>vector</code>
    * [~create(len, args)](#module_vectrix/vectors..create) ⇒
        * [.vec2()](#module_vectrix/vectors..create.vec2) ⇒
        * [.vec3()](#module_vectrix/vectors..create.vec3) ⇒
        * [.vec4()](#module_vectrix/vectors..create.vec4) ⇒

<a name="module_vectrix/vectors..permutations"></a>
### vectrix/vectors~permutations()
Util function to help generate permutations of property alias
sets

**Kind**: inner method of <code>[vectrix/vectors](#module_vectrix/vectors)</code>  
<a name="module_vectrix/vectors..homogenous"></a>
### vectrix/vectors~homogenous(a) ⇒
Homogenous coordinates for a vector. Note this does not return
a vector because it's not really useful to do so.

**Kind**: inner method of <code>[vectrix/vectors](#module_vectrix/vectors)</code>  
**Returns**: matrix  

| Param | Type |
| --- | --- |
| a | <code>vector</code> | 

<a name="module_vectrix/vectors..normalize"></a>
### vectrix/vectors~normalize(a) ⇒
Normalize a vector.

**Kind**: inner method of <code>[vectrix/vectors](#module_vectrix/vectors)</code>  
**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | vector to normalize |

<a name="module_vectrix/vectors..lerp"></a>
### vectrix/vectors~lerp(a, b, t) ⇒
Perform a linear interpolation between two vectors.

**Kind**: inner method of <code>[vectrix/vectors](#module_vectrix/vectors)</code>  
**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> | second operand |
| t | <code>float</code> | interval |

<a name="module_vectrix/vectors..cubic"></a>
### vectrix/vectors~cubic(a, b, c, d, t) ⇒
Perform a cubic bezier interpolation

**Kind**: inner method of <code>[vectrix/vectors](#module_vectrix/vectors)</code>  
**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | start point |
| b | <code>vector</code> | first control point |
| c | <code>vector</code> | second control point |
| d | <code>vector</code> | end point |
| t | <code>float</code> | interval |

<a name="module_vectrix/vectors..angle"></a>
### vectrix/vectors~angle(a, b) ⇒
Find the angle between two vectors in radians.

**Kind**: inner method of <code>[vectrix/vectors](#module_vectrix/vectors)</code>  
**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> | second operand |

<a name="module_vectrix/vectors..distance"></a>
### vectrix/vectors~distance(a, b) ⇒ <code>float</code>
Find the distance between two vectors.

**Kind**: inner method of <code>[vectrix/vectors](#module_vectrix/vectors)</code>  
**Returns**: <code>float</code> - distance  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> | second operand |

<a name="module_vectrix/vectors..times"></a>
### vectrix/vectors~times(a, b) ⇒ <code>matrix</code> &#124; <code>float</code>
Vector times product for matching vector types. Accepts vectors or generic arrays, 
or defaults up to the matrix times product if the vectors don't match (which supports
vector*matrix and scalar products).

**Kind**: inner method of <code>[vectrix/vectors](#module_vectrix/vectors)</code>  
**Returns**: <code>matrix</code> &#124; <code>float</code> - product of a and b  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> &#124; <code>float</code> | second operand |

<a name="module_vectrix/vectors..cross"></a>
### vectrix/vectors~cross(a, b) ⇒ <code>vector</code>
Vector cross products are technically only defined for 3D, but 2D can be
crossed with implicit z=0

**Kind**: inner method of <code>[vectrix/vectors](#module_vectrix/vectors)</code>  
**Returns**: <code>vector</code> - cross product  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> &#124; <code>float</code> | second operand |

<a name="module_vectrix/vectors..create"></a>
### vectrix/vectors~create(len, args) ⇒
Creates a new vector. Note that vectors created directly with this function
will not have convenience aliases, meaning they're initialized faster but...
ah, less convenient.

**Kind**: inner method of <code>[vectrix/vectors](#module_vectrix/vectors)</code>  
**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| len | <code>int</code> | [2...4] vector length |
| args | <code>mixed</code> | values in any combination of array-like and scalar values |


* [~create(len, args)](#module_vectrix/vectors..create) ⇒
    * [.vec2()](#module_vectrix/vectors..create.vec2) ⇒
    * [.vec3()](#module_vectrix/vectors..create.vec3) ⇒
    * [.vec4()](#module_vectrix/vectors..create.vec4) ⇒

<a name="module_vectrix/vectors..create.vec2"></a>
#### create.vec2() ⇒
Creates a 2d vector.

**Kind**: static method of <code>[create](#module_vectrix/vectors..create)</code>  
**Returns**: vector  
<a name="module_vectrix/vectors..create.vec3"></a>
#### create.vec3() ⇒
Creates a 3d vector.

**Kind**: static method of <code>[create](#module_vectrix/vectors..create)</code>  
**Returns**: vector  
<a name="module_vectrix/vectors..create.vec4"></a>
#### create.vec4() ⇒
Creates a 4d vector.

**Kind**: static method of <code>[create](#module_vectrix/vectors..create)</code>  
**Returns**: vector  
