# Day 3: this in Arrow vs Regular Functions
## Regular function
this depends on how it is called: obj.method() -> obj; plain call -> undefined in strict mode / global otherwise; new -> new object; call/apply/bind set it.
## Arrow function
No own this; inherits lexically from enclosing scope. Cannot be rebound by call/apply/bind, cannot be constructor.
```js
const obj={name:'Sharath', regular(){return this.name;}, arrow:()=>this?.name};
obj.regular(); // Sharath
```
## Rule of thumb
Methods: regular. Callbacks preserving outer this: arrow.
