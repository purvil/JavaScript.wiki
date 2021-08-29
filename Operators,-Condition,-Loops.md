## Unary Operator
* Operator which only need one operand
### Unary `-` negative sign
```
let x = 1;
x = -x;
```

### Unary `+` 
* Does not affect numbers, but if applied to non numbers, it will change that to number
```
let x = 1;
alert(+x); // 1
let y = -2;
alert(+y) // -2
alert(+true) // 1
alert(+"") // 0
```
* Meaning on `+` with non Number type is working as Number(x).

## Binary Operator
* Requires 2 operand
* `+`, `-`, `*`, `/`, `%`, `**` (Exponentiation) 
```
let x= 1;
let y = 2;
let z = x + y // + is binary operator
alert(4 ** (1/2)) // square root
alert(8 ** (1/3)) // cubic root

let s = "my" + "string" // string concatenation
let s = "1" + 2 // if any operand is string, other will converted to string too "12"
alert(2 + 2 + "1") // "41"
alert("1" + 2 + 2) // "122" 
```
* Only `+` works with string in such way, all others will convert string to number first.


## Chain assignment
```
a = b = c = 2 + 2; // all will have value 4
``` 

## Increment/Decrement
```
++counter
counter++
```

## Bitwise Operator
* AND ( & )
* OR ( | )
* XOR ( ^ )
* NOT ( ~ )
* LEFT SHIFT ( << )
* RIGHT SHIFT ( >> )
* ZERO-FILL RIGHT SHIFT ( >>> )

## Comma
* The comma operator allows us to evaluate several expressions, dividing them with a comma ,. Each of them is evaluated but only the result of the last one is returned.
```
let a = (1 + 2, 3 + 4);

alert( a ); // 7 
```

## Comparision
```
>, < , >=, <=, ==, !=
```
* All comparition operator returns boolean as a result.
* To see whether a string is greater than another, JavaScript uses the so-called “dictionary” or “lexicographical” order.
* "a" is greater than "A", because unicode of "a" is greater than unicode of "A".
* When comparing values of different types, JavaScript converts the values to numbers.

## Strict equality
* A strict equality operator ===, !== checks the equality without type conversion.
```
0 == false // true
0 === false // false
alert( null === undefined ); // false
alert( null == undefined ); // true
```


# `if`
```
if (year == 2015) {
    alert("ok");
} else if (year == 2020){
    alert("woo");
} else {
    alert("fff");
}

# `?`
* ternary operator, becaause it has 3 operands
```
let result = condition ? val1 : val2;
let accessAllowed = (age > 18) ? true : false;
```

# Logical Operator
## `||` OR
* a chain of OR || returns the first truthy value or the last one if no truthy value is found.
```
alert( 1 || 0 ); // 1 (1 is truthy)
alert( null || 1 ); // 1 (1 is the first truthy value)
alert( null || 0 || 1 ); // 1 (the first truthy value)
alert( undefined || null || 0 ); // 0 (all falsy, returns the last value)

let firstName = "";
let lastName = "";
let nickName = "SuperCoder";

alert( firstName || lastName || nickName || "Anonymous"); // SuperCoder
```

## `&&` (AND)
* Same as other programnming language, but other usage in JS is, it returns first falsy value
```
alert( 1 && 0 ); // 0
alert( 1 && 5 ); // 5
alert( 1 && 2 && null && 3 ); // null
```

## `!` (NOT)
* Returns boolean
```
alert( !true ); // false
alert( !0 ); // true
```
* A double NOT !! is sometimes used for converting a value to boolean type:
```
alert( !!"non-empty string" ); // true
alert( !!null ); // false
```

## Nullish coalescing operator '??'
* When some expression is not `null` or not `undefined`, we will call it "DEFINED" expression
* SO, this oprator `??` returns first "defined" expression
```
let user;
alert(user ?? "Anonymous"); // Anonymous (user not defined)

let user = "John";
alert(user ?? "Anonymous"); // John (user defined)

let firstName = null;
let lastName = null;
let nickName = "Supercoder";
// shows the first defined value:
alert(firstName ?? lastName ?? nickName ?? "Anonymous"); // Supercoder
```
* Difference between `||` and `??`
    * `||` returns the first truthy value.
    * `??` returns the first defined value.
    * || doesn’t distinguish between false, 0, an empty string "" and null/undefined. They are all the same – falsy values.
```
let height = 0;

alert(height || 100); // 100
alert(height ?? 100); // 0
```
* Precedence of `??`, `&&`, `||` is the almost equal to each other, Using them together will be syntax error, unless correctly written with parentheses.

# Loops
## `while`
```
while (condition) {
    //
}
```

## `do...while`
* At least 1 execution will be done. The loop will first execute the body, then check the condition, and, while it’s truthy, execute it again and again.
```
do {

} while (condition);
```

## `for`
```
for (begin; condition; step) {
  // ... loop body ...
}
```

## `break`
* Exit from current loop

## `continue`
* Continue to next iteration

## Labels for break/continue
* The ordinary break after input would only break the inner loop. 

```
labelName: for (...) {
  ...
}

// The break <labelName> statement in the loop below breaks out to the label:

outer: for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    let input = prompt(`Value at coords (${i},${j})`, '');
    // if an empty string or canceled, then break out of both loops
    if (!input) break outer;
  }
}
alert('Done!');
```
* break outer looks upwards for the label named outer and breaks out of that loop. So it will go to `alert('Done!')`.
* Writing label like this is better,
```
outer:
for (let i = 0; i < 3; i++) { ... }
```
* The continue directive can also be used with a label. In this case, code execution jumps to the next iteration of the labeled loop.


# `Switch`
```
switch(x) {
  case 'value1':
    ...
    [break]

  case 'value2':
    ...
    [break]

  default:
    ...
    [break]
}
```
* The value of x is checked for a STRICT equality to the value from the first case (that is, value1) then to the second (value2) and so on.
* If the equality is found, switch starts to execute the code starting from the corresponding case, until the nearest break (or until the end of switch).
* If there is no break then the execution continues with the next case without any checks.
* If no case is matched then the default code is executed (if it exists).
