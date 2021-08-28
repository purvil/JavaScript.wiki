* JS is dynamically typed, means there is data type but variable is not bound to specific type
```
let message = "hello";
message = 100;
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
let phrase = "Hi and ${str}" // include string in other string
```
* `""`, `''` and `\`\`` 