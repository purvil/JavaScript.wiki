```
function showMessage(parameter1, parameter2, ... parameterN) {
  alert( 'Hello everyone!' );
}

showMessage();
```
* Function's benefit: avoid code duplication
* A variable declared inside a function is only visible inside that function. (Local variable)
* A function can access an outer variable (Global variable) as well. Also, it can modify it.
* If a same-named variable is declared inside the function then, inner variable will be used.

## Default value
* If a function is called, but an argument is not provided, then the corresponding value becomes undefined. To avoid that we can pass default value to parameter.
```
function showMessage(from, text = "no text given") {
  alert( from + ": " + text );
}

showMessage("Ann"); // Ann: no text given


function showMessage(from, text = anotherFunction()) {
  // anotherFunction() only executed if no text given
  // its result becomes the value of text
}
```

## Return value
```
function sum(a, b) {
  return a + b;
}
let result = sum(1, 2);
```
* A function with an empty return or without it returns undefined
* If return statement is big, and does not fit in one line. Do this
```
return (
  some + long + expression
  + or +
  whatever * f(a) + f(b)
  )
```

## Advice for naming funciton
* Function starting with…
  * "get…" – return a value,
  * "calc…" – calculate something,
  * "create…" – create something,
  * "check…" – check something and return a boolean, etc.

##  Function Expression
// Function declaration
```
function sayHi() {
  alert( "Hello" );
}
// function expression
let sayHi = function() {
  alert( "Hello" );
}; // look at this semicolon it is needed

alert( sayHi ); // shows the function code. It does not run the function, because there are no parentheses after sayHi



function sayHi() {   // (1) create
  alert( "Hello" );
}
let func = sayHi;
func(); // Hello 
sayHi(); // Hello
```

## Callback function
```
function ask(question, yes, no) {
  if (confirm(question)) yes()
  else no();
}

function showOk() {
  alert( "You agreed." );
}

function showCancel() {
  alert( "You canceled the execution." );
}

// usage: functions showOk, showCancel are passed as arguments to ask
ask("Do you agree?", showOk, showCancel);
```
* The arguments `showOk` and `showCancel` are called callback functions or just callbacks.  we pass a function and expect it to be “called back” later if necessary
* Also we can do
```
ask(
  "Do you agree?",
  function() { alert("You agreed."); }, // function has no name, so called anonymous function
  function() { alert("You canceled the execution."); }
);
```
* A Function Expression is created when the execution reaches it and is usable only from that moment.
* A Function Declaration can be called earlier than it is defined.  a global Function Declaration is visible in the whole script, no matter where it is. When JavaScript prepares to run the script, it first looks for global Function Declarations in it and creates the functions. We can think of it as an “initialization stage”. And after all Function Declarations are processed, the code is executed. 
* In strict mode, when a Function Declaration is within a code block, it’s visible everywhere inside that block. But not outside of it.

## Arrow functions
```
let func = (arg1, arg2, ..., argN) => expression
```
* above is shorter version of 
```
let func = function(arg1, arg2, ..., argN) {
  return expression;
};

let sum = (a, b) => a + b;
let sayHi = () => alert("Hello!");
let double = n => n * 2;


let age = prompt("What is your age?", 18);

let welcome = (age < 18) ?
  () => alert('Hello') :
  () => alert("Greetings!");

welcome();

let sum = (a, b) => { 
  let result = a + b;
  return result; // if we use curly braces, then we need an explicit "return"
};
```





