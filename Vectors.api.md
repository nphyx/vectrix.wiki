## Modules

<dl>
<dt><a href="#module_vectrix/vectors">vectrix/vectors</a></dt>
<dd><p>The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.</p>
<h2 id="usage">Usage</h2>
<p>Require the vector module:</p>
<pre><code class="lang-javascript">const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
</code></pre>
<p>You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.</p>
<pre><code class="lang-javascript">let first = vec2(); // passing no arguments will give you a vector filled with zeroes
first.toArray(); // [0,0]
let second = vec2([3,7]); // you can pass an array-like object
second.toArray(); // [3,7] 
let third = vec2(17,4); // or just pass the components as arguments
third.toArray(); // [14,4] 
let fourth = vec3(1,2,3); // and so on with 3d and 4d vectors
fourth.toArray(); // [1,2,3]
</code></pre>
<p>Vectors are composed from columnar matrices, so they can do the things that matrices
do. </p>
<pre><code class="lang-javascript">second.add(second).toArray(); // [6,14]
third.sub(second).toArray(); // [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); // [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); // [34,8]
</code></pre>
<p>Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:</p>
<pre><code class="lang-javascript">let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); // 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); // 0
</code></pre>
<p>They also have some of their own useful properties.</p>
<p>You can find the cross product of two 3d vectors using <code>vec.cross()</code>:</p>
<pre><code class="lang-javascript">let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); // [6,0,-6]
</code></pre>
<p>Cross can be called on 2d vectors, with z implicitly being zero:</p>
<pre><code class="lang-javascript">let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); // [0,0,2]
</code></pre>
<p>If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:</p>
<pre><code class="lang-javascript">let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); // [-3,1,1]
</code></pre>
<p>Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:</p>
<pre><code class="lang-javascript">let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); // [6,0,-6]
</code></pre>
<p>Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.</p>
<p>You can produce a homogenous coordinate for matrix multiplication using <code>vec.homogenous()</code>:</p>
<pre><code class="lang-javascript">first.homogenous().toArray(); // [0,0,1]
</code></pre>
<p>Which lets you do a few useful matrix-vector ops more easily:</p>
<pre><code class="lang-javascript">const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); // [27,15,1]
</code></pre>
<p>Making this more intuitive is on the roadmap.</p>
<p>Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.</p>
<pre><code class="lang-javascript">let position = vectors.vec3([0,-0.5,0.5]);
position.x; // 0
position.y; // -0.5
position.z; // 0.5
position.xy; // vec2(0,-0.5)
position.zx; // vec2(0.5,0)
position.yzx; // vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; // vec3(255,128,64)
color.bgr; // vec3(64,128,255)
</code></pre>
<p>...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x/y because r/g is not useful.</p>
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
<dt><a href="#create">create(len, args)</a> ⇒ <code>vector</code></dt>
<dd><p>Creates a new vector. Note that vectors created directly with this function
will not have convenience aliases, meaning they&#39;re initialized faster but...
ah, less convenient.</p>
</dd>
</dl>

<a name="module_vectrix/vectors"></a>
## vectrix/vectors
The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require("vectrix.vectors.js");
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); // passing no arguments will give you a vector filled with zeroes
first.toArray(); // [0,0]
let second = vec2([3,7]); // you can pass an array-like object
second.toArray(); // [3,7] 
let third = vec2(17,4); // or just pass the components as arguments
third.toArray(); // [14,4] 
let fourth = vec3(1,2,3); // and so on with 3d and 4d vectors
fourth.toArray(); // [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); // [6,14]
third.sub(second).toArray(); // [11,-3]

const matrices = require("vectrix.matrices.js");
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); // [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); // [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); // 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); // 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); // [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); // [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); // [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); // [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it's actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); // [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require("vectrix.matrices.js");
const vectors = require("vectrix.vectors.js");
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); // [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn't live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; // 0
position.y; // -0.5
position.z; // 0.5
position.xy; // vec2(0,-0.5)
position.zx; // vec2(0.5,0)
position.yzx; // vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; // vec3(255,128,64)
color.bgr; // vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x/y because r/g is not useful.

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

**Example**  
```js
normalize(vector); // function style
vector.normalize(); // method style
```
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

<a name="create"></a>
## create(len, args) ⇒ <code>vector</code>
Creates a new vector. Note that vectors created directly with this function
will not have convenience aliases, meaning they're initialized faster but...
ah, less convenient.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| len | <code>int</code> | [2...4] vector length |
| args | <code>mixed</code> | values in any combination of array-like and scalar values |


* [create(len, args)](#create) ⇒ <code>vector</code>
    * [.vec2()](#create.vec2) ⇒ <code>vector</code>
    * [.vec3()](#create.vec3) ⇒ <code>vector</code>
    * [.vec4()](#create.vec4) ⇒ <code>vector</code>

<a name="create.vec2"></a>
### create.vec2() ⇒ <code>vector</code>
Creates a 2d vector.

**Kind**: static method of <code>[create](#create)</code>  
<a name="create.vec3"></a>
### create.vec3() ⇒ <code>vector</code>
Creates a 3d vector.

**Kind**: static method of <code>[create](#create)</code>  
<a name="create.vec4"></a>
### create.vec4() ⇒ <code>vector</code>
Creates a 4d vector.

**Kind**: static method of <code>[create](#create)</code>  
