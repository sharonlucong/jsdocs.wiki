There is no classical inheritance in JS.

#### Classical Object-oriented
- In classical object-oriented programming, we have 2 types of abstractions: classes and objects. objects are abstractions of real world entities and classes are generalizations (abstractions of either objects or other classes)
- Classes inherit from classes and create subclass relationships.
- Objects/Instances in classical object-oriented programming languages can only be created by instantiating classes.

#### Prototypal Object-Oriented
- In prototypal object-oriented programming we only have one type of abstraction (i.e. objects).
- A prototype is a working object instance. Instances inherit from other instances due to the prototype chain. It is a _prototype object_ which provides a prototype for what the other objects should look like.
- Instances are typically instantiated via factory functions, object literals, or `Object.create()`

for example:
Instead of using a constructor function to define the structure, we use object literal (prototype object).
