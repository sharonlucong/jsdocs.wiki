In JavaScript, scope refers to the current context of your code.
- local scope: variables declared within a function, become **LOCAL** to the function. They can only be accessed within the function.
- global scope:
  - A variable declared outside a function, becomes GLOBAL.
  - If you assign a value to a variable that has not been declared, it will automatically become a GLOBAL variable.
  - Variables inside the Global scope can be accessed and altered in any other scope.

---

**Lexical Scope** means that in a nested group of functions, the inner functions have access to the variables and other resources of their parent scope. This means that the child functions are lexically bound to the execution context of their parents. Lexical scope is sometimes also referred to as Static Scope.