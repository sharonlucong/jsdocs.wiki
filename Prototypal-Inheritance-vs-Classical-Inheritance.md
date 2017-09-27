There is no classical inheritance in JS.

#### Classical Object-oriented
- In classical object-oriented programming, we have 2 types of abstractions: classes and objects. objects are abstractions of real world entities and classes are generalizations (abstractions of either objects or other classes)
- Classes inherit from classes and create subclass relationships.
- Objects/Instances in classical object-oriented programming languages can only be created by instantiating classes.

#### Prototypal Object-Oriented
- In prototypal object-oriented programming we only have one type of abstraction (i.e. objects).
- A prototype is a working object instance. Instances inherit from other instances due to the prototype chain. It is a _prototype object_ which provides a prototype for what the other objects should look like.
- Instances are typically instantiated via factory functions, object literals, or `Object.create()`

---
- Pseudoclassical Inheritance

The pattern of pseudoclassical inheritance uses “constructor function” and the “new” operator to create objects, and uses the “prototype” property to build the inheritance chain.

```js
function Point(x, y) {
    this.x = x || 0;
    this.y = y || 0;
}
Point.prototype.add = function() {
    return this.x + this.y;
};
var p = new Point(3, 4);
console.log(p instanceof Point);    // true
console.log(p.add());   
```

- Prototypal Inheritance
 - create a new object
 - clone an existing one and extend it
We directly create a new object from an existing object, without any notion of classes.
```js
var point = {
    x: 0,
    y: 0,
    add: function() {
        return this.x + this.y;
    }
};

var p = Object.create(point);
p.x = 3;
p.y = 4;
console.log(p.add());           // 7
 
var point_3d = Object.create(point);
point_3d.z = 0;
point_3d.add_3d = function() {
    return this.x + this.y + this.z;
};

var q = Object.create(point_3d);
q.x = 3;
q.y = 4;
q.z = 5;
console.log(q.add());           // 7
console.log(q.add_3d());        // 12
```
Advantages:
- Prototypal Inheritance is Dynamic: we can add new properties to prototypes after they are created. This allows us to add new methods to a prototype which will be automatically made available to all the objects which delegate to that prototype. However,  in classical inheritance because once a class is created we can't modify it at runtime. 
- Simple: We only have objects. In classical inheritance, we have classes, objects, interface and so on