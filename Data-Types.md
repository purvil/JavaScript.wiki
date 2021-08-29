* JS is dynamically typed, means there is a concept of data type, but variable is not bound to specific type
```
let message = "hello";
message = 100; // we can re-assign to different type
```
* But in Java once you said `int a = 50`, `a` can not be assigned value of other type.

# Number
```
let n = 123;
n = 12.5;
```
* Special numbers: 
   * `Infinity`
       * `alert(1/0)` will return it
   * `-Infinity`
   * `NaN`
      * Computation error in math operation
      * `alert("not a number" / 2)`
      * In JS, math operation is never fatal. It will NOT kill program. In the worst case it returns `NaN`
# BigInt
* `number` type can represent value between 2^53 - 1 to -(2^53 - 1)
* BigInt is created by appending `n` at the end of integer
```
let big = 23423452352353235423454235423534253453245n;
```

# String
```
let str = "hello";
let phrase = `Hi and ${str}` // include string in other string, but we need to use backticks ``
```
* `""`, `''` and \`\`  can be used to define string.
* Backticks \`\` is used to embed variable and expression in string
```
alert(`the result is $(1 + 2)`);
```
* THERE IS NO CHARACTER TYPE

# Boolean
* `true` `false`

# null
```
let age = null;
```
* Special value that represent nothing or unknown.

# Undefined
* Means value is not assigned
```
let age;
// at this point age is undefined
```
-----------------------------
* All above type is called PRIMITIVE : because they can only contain single thing. 
## `typeof`
* returns the type of argument
```
let x = "Hello";
typeof x;
typeof(x);
// above both syntax is allowed

typeof 0 // number

typeof undefined // undefined

typeof 10n // bigint

typeof "foo" // string

typeof alert // function

typeof null // object. (null is its own type, but JS return object here. For backward compatibility. It is KNOWN issue)

typeof Math  // object 
// Math is a built-in object that provides mathematical operations
``` 

# Object
* Used to store more complex data (ex. Collections)

# Symbol

```