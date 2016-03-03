## Modules

<dl>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a></dt>
<dd></dd>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a> ⇒</dt>
<dd><p>Homogenous coordinates for a vector. Note this does not return
a vector because it&#39;s not really useful to do so.</p>
</dd>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a> ⇒</dt>
<dd><p>Normalize a vector.</p>
</dd>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a> ⇒</dt>
<dd><p>Perform a linear interpolation between two vectors.</p>
</dd>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a> ⇒</dt>
<dd><p>Perform a cubic bezier interpolation</p>
</dd>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a> ⇒</dt>
<dd><p>Find the angle between two vectors in radians.</p>
</dd>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a> ⇒ <code>float</code></dt>
<dd><p>Find the distance between two vectors.</p>
</dd>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a> ⇒ <code>matrix</code> | <code>float</code></dt>
<dd><p>Vector times product for matching vector types. Accepts vectors or generic arrays, 
or defaults up to the matrix times product if the vectors don&#39;t match (which supports
vector*matrix and scalar products).</p>
</dd>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a> ⇒ <code>vector</code></dt>
<dd><p>Vector cross products are technically only defined for 3D, but 2D can be
crossed with implicit z=0</p>
</dd>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a> ⇒</dt>
<dd><p>Creates a 2d vector.</p>
</dd>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a> ⇒</dt>
<dd><p>Creates a 3d vector.</p>
</dd>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a> ⇒</dt>
<dd><p>Creates a 4d vector.</p>
</dd>
</dl>

## Members

<dl>
<dt><a href="#distance">distance</a></dt>
<dd></dd>
<dt><a href="#normalize">normalize</a></dt>
<dd></dd>
</dl>

<a name="module_vectrix/vectors"></a>
## vectrix/vectors
<a name="module_vectrix/vectors"></a>
## vectrix/vectors ⇒
Homogenous coordinates for a vector. Note this does not return
a vector because it's not really useful to do so.

**Returns**: matrix  

| Param | Type |
| --- | --- |
| a | <code>vector</code> | 

<a name="module_vectrix/vectors"></a>
## vectrix/vectors ⇒
Normalize a vector.

**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | vector to normalize |

<a name="module_vectrix/vectors"></a>
## vectrix/vectors ⇒
Perform a linear interpolation between two vectors.

**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> | second operand |
| t | <code>float</code> | interval |

<a name="module_vectrix/vectors"></a>
## vectrix/vectors ⇒
Perform a cubic bezier interpolation

**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | start point |
| b | <code>vector</code> | first control point |
| c | <code>vector</code> | second control point |
| d | <code>vector</code> | end point |
| t | <code>float</code> | interval |

<a name="module_vectrix/vectors"></a>
## vectrix/vectors ⇒
Find the angle between two vectors in radians.

**Returns**: vector  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> | second operand |

<a name="module_vectrix/vectors"></a>
## vectrix/vectors ⇒ <code>float</code>
Find the distance between two vectors.

**Returns**: <code>float</code> - distance  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> | second operand |

<a name="module_vectrix/vectors"></a>
## vectrix/vectors ⇒ <code>matrix</code> &#124; <code>float</code>
Vector times product for matching vector types. Accepts vectors or generic arrays, 
or defaults up to the matrix times product if the vectors don't match (which supports
vector*matrix and scalar products).

**Returns**: <code>matrix</code> &#124; <code>float</code> - product of a and b  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> &#124; <code>float</code> | second operand |

<a name="module_vectrix/vectors"></a>
## vectrix/vectors ⇒ <code>vector</code>
Vector cross products are technically only defined for 3D, but 2D can be
crossed with implicit z=0

**Returns**: <code>vector</code> - cross product  

| Param | Type | Description |
| --- | --- | --- |
| a | <code>vector</code> | first operand |
| b | <code>vector</code> &#124; <code>float</code> | second operand |

<a name="module_vectrix/vectors"></a>
## vectrix/vectors ⇒
Creates a 2d vector.

**Returns**: vector  
<a name="module_vectrix/vectors"></a>
## vectrix/vectors ⇒
Creates a 3d vector.

**Returns**: vector  
<a name="module_vectrix/vectors"></a>
## vectrix/vectors ⇒
Creates a 4d vector.

**Returns**: vector  
<a name="distance"></a>
## distance
**Kind**: global variable  
<a name="normalize"></a>
## normalize
**Kind**: global variable  
