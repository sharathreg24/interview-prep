# Day 6 — Prototypes and the Prototype Chain

## Concept

- Every object has an internal prototype link (`[[Prototype]]`, readable via `Object.getPrototypeOf(obj)`). When you access a property that is not on the object itself, JavaScript walks up the prototype chain until it finds it or reaches `null`.
- `class` syntax is mostly sugar over this: methods defined in a class live on `ClassName.prototype`, and instances delegate to it instead of copying the methods.
- Assigning `obj.x = value` creates/updates an **own** property on `obj`, shadowing any `x` on the prototype — it does not mutate the prototype. Other instances still see the prototype's value.
- `obj.hasOwnProperty('x')` (or `Object.hasOwn(obj, 'x')`) checks only own properties; `'x' in obj` checks the whole chain.
- The chain ends at `Object.prototype`, whose prototype is `null`. That is where `toString`, `hasOwnProperty`, etc. come from.

## Code

```js
class Animal {
  speak() {
    return `${this.name} makes a sound`;
  }
}

class Dog extends Animal {
  constructor(name) {
    super();
    this.name = name; // own property
  }
}

const rex = new Dog('Rex');

rex.speak(); // "Rex makes a sound" — speak found on Animal.prototype
Object.hasOwn(rex, 'name'); // true
Object.hasOwn(rex, 'speak'); // false — inherited, not own
'speak' in rex; // true — `in` walks the chain
Object.getPrototypeOf(rex) === Dog.prototype; // true
Object.getPrototypeOf(Dog.prototype) === Animal.prototype; // true
```

```js
const defaults = { theme: 'light' };
const settings = Object.create(defaults);

settings.theme; // "light" — inherited from defaults
settings.theme = 'dark'; // creates an own property, defaults untouched
defaults.theme; // still "light"
delete settings.theme;
settings.theme; // "light" again — own property gone, chain lookup resumes
```

## Rule to remember

Property **reads** walk the prototype chain; property **writes** land on the object itself and shadow the prototype.

Interview trap: mutating a shared object/array found via the chain (e.g. `Dog.prototype.tricks.push(...)` or `this.tricks.push` where `tricks` only exists on the prototype) affects every instance, because you mutated the shared value rather than assigning an own property. Initialize mutable state per instance in the constructor.
