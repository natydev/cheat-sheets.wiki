The `console` object has several and interesting methods.


## .log()

Generic  output a log message:

```javascript
console.log('hello world.');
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


## .info(), .debug(), .warn() & .error()

Similars to `console.log()`, having same sintax rules, used to differentiate console messages based on context.


## console.clear()

Cleanup all console messages.


## .group(), .groupEnd() & .groupCollapsed()

Group console messages into a group.
```javascript
// starts a group:
console.group('a custom label');
console.log('hello world.');
console.warn('All messages outputted here are displayed in a group.');
// ends a group (doesn't need a label):
console.groupEnd();
```

By default a group is visualized as open, to visualize as closed use `.groupCollapsed()` instead of .group()


