# vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful.





* * *

### vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful..homogenous(a) 

Homogenous coordinates for a vector. Note this does not return
a vector because it's not really useful to do so.

**Parameters**

**a**: `vector`, Homogenous coordinates for a vector. Note this does not return
a vector because it's not really useful to do so.

**Returns**: , matrix


### vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful..normalize(a) 

Normalize a vector.

**Parameters**

**a**: `vector`, vector to normalize

**Returns**: , vector

**Example**:
```js
normalize(vector); // function style
vector.normalize(); // method style
```


### vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful..lerp(a, b, t) 

Perform a linear interpolation between two vectors.

**Parameters**

**a**: `vector`, first operand

**b**: `vector`, second operand

**t**: `float`, interval

**Returns**: , vector


### vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful..cubic(a, b, c, d, t) 

Perform a cubic bezier interpolation

**Parameters**

**a**: `vector`, start point

**b**: `vector`, first control point

**c**: `vector`, second control point

**d**: `vector`, end point

**t**: `float`, interval

**Returns**: , vector


### vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful..angle(a, b) 

Find the angle between two vectors in radians.

**Parameters**

**a**: `vector`, first operand

**b**: `vector`, second operand

**Returns**: , vector


### vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful..distance(a, b) 

Find the distance between two vectors.

**Parameters**

**a**: `vector`, first operand

**b**: `vector`, second operand

**Returns**: `float`, distance


### vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful..times(a, b) 

Vector times product for matching vector types. Accepts vectors or generic arrays, 
or defaults up to the matrix times product if the vectors don't match (which supports
vector*matrix and scalar products).

**Parameters**

**a**: `vector`, first operand

**b**: `vector | float`, second operand

**Returns**: `matrix | float`, product of a and b


### vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful..cross(a, b) 

Vector cross products are technically only defined for 3D, but 2D can be
crossed with implicit z=0

**Parameters**

**a**: `vector`, first operand

**b**: `vector | float`, second operand

**Returns**: `vector`, cross product


### vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful..create(len, args) 

Creates a new vector. Note that vectors created directly with this function
will not have convenience aliases, meaning they're initialized faster but...
ah, less convenient.

**Parameters**

**len**: `int`, [2...4] vector length

**args**: `mixed`, values in any combination of array-like and scalar values

**Returns**: `vector`


### vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful..vec2() 

Creates a 2d vector.

**Returns**: `vector`


### vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful..vec3() 

Creates a 3d vector.

**Returns**: `vector`


### vectrix&#x2F;vectors

The vectors module contains functions and objects related to 2d, 3d, and 4d vectors.
Vectors are composed from columnar matrices, so they support all the methods that
[[vectrix.matrices|matrices]] do.

Usage
-----
Require the vector module:
```javascript
const vectors = require(&quot;vectrix.vectors.js&quot;);
const vec2 = vectors.create.vec2;
const vec3 = vectors.create.vec3;
const vec4 = vectors.create.vec4;
```

You can construct them with vec2, vec3, and vec4, passing zero, one or N arguments
where N is the vector size. Do whatever is convenient.
```javascript
let first = vec2(); &#x2F;&#x2F; passing no arguments will give you a vector filled with zeroes
first.toArray(); &#x2F;&#x2F; [0,0]
let second = vec2([3,7]); &#x2F;&#x2F; you can pass an array-like object
second.toArray(); &#x2F;&#x2F; [3,7] 
let third = vec2(17,4); &#x2F;&#x2F; or just pass the components as arguments
third.toArray(); &#x2F;&#x2F; [14,4] 
let fourth = vec3(1,2,3); &#x2F;&#x2F; and so on with 3d and 4d vectors
fourth.toArray(); &#x2F;&#x2F; [1,2,3]
```

Vectors are composed from columnar matrices, so they can do the things that matrices
do. 
```javascript
second.add(second).toArray(); &#x2F;&#x2F; [6,14]
third.sub(second).toArray(); &#x2F;&#x2F; [11,-3]

const matrices = require(&quot;vectrix.matrices.js&quot;);
let identity = matrices.create(2,2,[1,0, 0,1]);
identity.dot(second).toArray(); &#x2F;&#x2F; [3,7]
let scale2x = matrixes.create(2,2,[2,0, 0,2]);
scale2x.dot(third).toArray(); &#x2F;&#x2F; [34,8]
```

Vector dot products are a special case. As in vector math, multplying two vectors
produces a scalar:
```javascript
let first = vec2(2,2);
let second = vec2([2,2]);
first.dot(second); &#x2F;&#x2F; 8
let third = vec2(1,0);
let fourth = vec2(0,1);
third.dot(fourth); &#x2F;&#x2F; 0
```

They also have some of their own useful properties.

You can find the cross product of two 3d vectors using `vec.cross()`:
```javascript
let first = vec3(1,2,1);
let second = vec3(2,-2,2);
first.cross(second).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Cross can be called on 2d vectors, with z implicitly being zero:
```javascript
let first = vec2(2,4);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [0,0,2]
```

If you cross a vec2 with a vec3 for whatever reason, vec2.z is implicitly zero:
```javascript
let first = vec3(1,2,1);
let second = vec2(1,3);
first.cross(second).toArray(); &#x2F;&#x2F; [-3,1,1]
```

Most vector operations are duck typed and make few assumptions internally, so you 
can just pass in anything array-like of the correct length if you want:
```javascript
let first = vec3(1,2,1);
first.cross([2,-2,2]).toArray(); &#x2F;&#x2F; [6,0,-6]
```
Just beware weird behavior might result if it looks like a duck and quacks like a duck
but it&#39;s actually a trick-or-treating platypus.

You can produce a homogenous coordinate for matrix multiplication using `vec.homogenous()`:
```javascript
first.homogenous().toArray(); &#x2F;&#x2F; [0,0,1]
```

Which lets you do a few useful matrix-vector ops more easily:
```javascript
const matrices = require(&quot;vectrix.matrices.js&quot;);
const vectors = require(&quot;vectrix.vectors.js&quot;);
let myVec = vectors.vec2([22,9]); 
let translate = matrices.create(3,3,[1,0,5, 0,1,6, 0,0,1]);
translate.dot(myVec.homogenous()).toArray(); &#x2F;&#x2F; [27,15,1]
```
Making this more intuitive is on the roadmap.

Last but not least, they have a whole bunch of virtual properties that you might
be used to in GLSL. Once I used them I couldn&#39;t live without.
```javascript
let position = vectors.vec3([0,-0.5,0.5]);
position.x; &#x2F;&#x2F; 0
position.y; &#x2F;&#x2F; -0.5
position.z; &#x2F;&#x2F; 0.5
position.xy; &#x2F;&#x2F; vec2(0,-0.5)
position.zx; &#x2F;&#x2F; vec2(0.5,0)
position.yzx; &#x2F;&#x2F; vec3(-0.5,0.5,0)
let color = vectors.vec4(255,128,64,0.1)
color.rgb; &#x2F;&#x2F; vec3(255,128,64)
color.bgr; &#x2F;&#x2F; vec3(64,128,255)
```
...and so on - all aliases and combinations thereof for the xyzw and rgba sets
are available. vec2s only support x&#x2F;y because r&#x2F;g is not useful..vec4() 

Creates a 4d vector.

**Returns**: `vector`



* * *










