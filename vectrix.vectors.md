## Modules

<dl>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a></dt>
<dd><p>The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#homogenous">homogenous(a)</a> ⇒</dt>
<dd><p>Homogenous coordinates for a vector. Note this does not return
a vector because it&#39;s not really useful to do so.</p>
</dd>
<dt><a href="#normalize">normalize(a)</a> ⇒</dt>
<dd><p>Normalize a vector.</p>
</dd>
<dt><a href="#lerp">lerp(a, b, t)</a> ⇒</dt>
<dd><p>Perform a linear interpolation between two vectors.</p>
</dd>
<dt><a href="#cubic">cubic(a, b, c, d, t)</a> ⇒</dt>
<dd><p>Perform a cubic bezier interpolation</p>
</dd>
<dt><a href="#angle">angle(a, b)</a> ⇒</dt>
<dd><p>Find the angle between two vectors in radians.</p>
</dd>
<dt><a href="#distance">distance(a, b)</a> ⇒ <code>float</code></dt>
<dd><p>Find the distance between two vectors.</p>
</dd>
<dt><a href="#times">times(a, b)</a> ⇒ <code>matrix</code> | <code>float</code></dt>
<dd><p>Vector times product for matching vector types. Accepts vectors or generic arrays, 
or defaults up to the matrix times product if the vectors don&#39;t match (which supports
vector*matrix and scalar products).</p>
</dd>
<dt><a href="#cross">cross(a, b)</a> ⇒ <code>vector</code></dt>
<dd><p>Vector cross products are technically only defined for 3D, but 2D can be
crossed with implicit z=0</p>
</dd>
<dt><a href="#create
Creates a new vector. Note that vectors created directly with this function
will not have convenience aliases, meaning theyre initialized faster but...
ah, less convenient.">create
Creates a new vector. Note that vectors created directly with this function
will not have convenience aliases, meaning theyre initialized faster but...
ah, less convenient.(len, args)</a> ⇒ <code>vector</code></dt>
<dd></dd>
<dt><a href="#create.vec2
Creates a 2d vector.">create.vec2
Creates a 2d vector.()</a> ⇒ <code>vector</code></dt>
<dd></dd>
<dt><a href="#create.vec3
Creates a 3d vector.">create.vec3
Creates a 3d vector.()</a> ⇒ <code>vector</code></dt>
<dd></dd>
<dt><a href="#create.vec4
Creates a 4d vector.">create.vec4
Creates a 4d vector.()</a> ⇒ <code>vector</code></dt>
<dd></dd>
</dl>

<a name="module_vectrix/vectors"></a>
## vectrix/vectors
The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

<a name="homogenous"></a>
## homogenous(a) ⇒
Homogenous coordinates for a vector. Note this does not return
a vector because it's not really useful to do so.

**Kind**: global function  
**Returns**: matrix  

| Param | Type |
| --- | --- |
| a | <code>vector</code> | 

<a name="normalize"></a>
## normalize(a) ⇒
Normalize a vector.

**Kind**: global function  
**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | vector to normalize |

<a name="lerp"></a>
## lerp(a, b, t) ⇒
Perform a linear interpolation between two vectors.

**Kind**: global function  
**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> | second operand |
| t | <code>float</code> | interval |

<a name="cubic"></a>
## cubic(a, b, c, d, t) ⇒
Perform a cubic bezier interpolation

**Kind**: global function  
**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | start point |
| b | <code>vector</code> | first control point |
| c | <code>vector</code> | second control point |
| d | <code>vector</code> | end point |
| t | <code>float</code> | interval |

<a name="angle"></a>
## angle(a, b) ⇒
Find the angle between two vectors in radians.

**Kind**: global function  
**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> | second operand |

<a name="distance"></a>
## distance(a, b) ⇒ <code>float</code>
Find the distance between two vectors.

**Kind**: global function  
**Returns**: <code>float</code> - distance  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> | second operand |

<a name="times"></a>
## times(a, b) ⇒ <code>matrix</code> &#124; <code>float</code>
Vector times product for matching vector types. Accepts vectors or generic arrays, 
or defaults up to the matrix times product if the vectors don't match (which supports
vector*matrix and scalar products).

**Kind**: global function  
**Returns**: <code>matrix</code> &#124; <code>float</code> - product of a and b  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> &#124; <code>float</code> | second operand |

<a name="cross"></a>
## cross(a, b) ⇒ <code>vector</code>
Vector cross products are technically only defined for 3D, but 2D can be
crossed with implicit z=0

**Kind**: global function  
**Returns**: <code>vector</code> - cross product  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> &#124; <code>float</code> | second operand |

<a name="create
Creates a new vector. Note that vectors created directly with this function
will not have convenience aliases, meaning theyre initialized faster but...
ah, less convenient."></a>
## create
Creates a new vector. Note that vectors created directly with this function
will not have convenience aliases, meaning theyre initialized faster but...
ah, less convenient.(len, args) ⇒ <code>vector</code>
**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| len | <code>int</code> | [2...4] vector length |
| args | <code>mixed</code> | values in any combination of array-like and scalar values |

<a name="create.vec2
Creates a 2d vector."></a>
## create.vec2
Creates a 2d vector.() ⇒ <code>vector</code>
**Kind**: global function  
<a name="create.vec3
Creates a 3d vector."></a>
## create.vec3
Creates a 3d vector.() ⇒ <code>vector</code>
**Kind**: global function  
<a name="create.vec4
Creates a 4d vector."></a>
## create.vec4
Creates a 4d vector.() ⇒ <code>vector</code>
**Kind**: global function  
