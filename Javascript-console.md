The `Console` object has several and interesting methods.

## console.log()

Generic  output a log message:

```javascript
console.log('hello world.')
//Hello world.
```

with multiple parameters:
```javascript
const name = 'John';
console.log('hello', name,'how are you?');
//hello John how are you?
```

with multiple parameters wrapped inside an object:
```javascript
const brand = 'Ford';
const model = 'Mustang GT';
console.log({brand, model});
//{brand: "Ford", model: "Mustang GT"}
```

using variables inside message parameter:
```javascript
const quantity = 1.21;
// %s for string
// %d for integer
// %f for float
console.log('You need %f GW of energy.', quantity);
//You need 1.21 KW of energy.
```

## console.info(), console.debug(), console.warn(), console.error()

Similars to `console.log()`, having same sintax rules, used to differentiate console messages based on context.