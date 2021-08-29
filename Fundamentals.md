## Script tag
* Used to insert JS program in HTML document.
### Syntac example
```
<html>
<body>
    <p> Before the Script </p>
    <script>
        alert("Hello World");
    </script>
    <p> After the script </p>
</body>
</html>
```
### Parameter
* `src`: 
```
<script src="/path/to/script.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/lodash.js/4.17.11/lodash.js"></script>
```
   * WE CAN NOT USE BOTH `src` AND INLINE JS CONTENT.
* `type` : In old HTML code. Usually it was `type="text/javascript"`. `<script type=…>`
* `language`: `<script language=…>` Now JS is default language, so no longer used.
* Comments before and after script tag: Old HTML do not know how to process JS. To overcome that.

* There can be multiple script tag in one HTML file.

### Should I use Separate file for JS content or write JS inline in script tag?
* Separate file can be downloaded and stored in cache. Other page can use it also from the cache. So, reduces traffic and faster load.

## Semicolons
* ALWAYS use it to denote end of line.
* If we ommit it, JS assumes the semicolon at line break. But NOT always. For example, JS doe not assume semicolon before square bracket `[...]`
```
alert("Hello")
[1, 2].forEach(alert);
```

## Comments
```
// Single line comment
/* I am multipline comment Line 1
Line 2
Line 3
*/
```
* Nested comments are NOT supported.

## `use strict`
* ES5 added new features and modified old ones. For backward compatibility this new features are OFF by default.
* To use those new fetures at top of the JS file write `"use sctrict"`
* To enable strict mode in one function only, we can also put `"use strict"` at the beginning of the function.
* No way to do strict mode on and off. Once it is enable. it is enable for entire script/function


## Variable
```
let message;
message = "hello";

let message1 = "hello";
```
* old script use `var` instead of `let`

## Constant
```
const PI = 3.14;
```

## alert
* It shows a message and waits for the user to press “OK”.
```
alert("Hello");
```
* mini window with message called **modal window**.
* The word “modal” means that the visitor can’t interact with the rest of the page, press other buttons, etc, until they have dealt with the window. 

## prompt
* Shows modal window with text message, an input field and button to OK/Cancel
```
result = prompt(title, [default]);
// title is text to show to visitor
// default is defualt value for input field
// [] breaket around default shows that parameter is optional
```
* The call to `prompt` returns the text from the input field or null if the input was canceled.
```
let age = prompt('How old are you?', 100);
alert(`You are ${age} years old!`); // You are 100 years old!
```
* For IE, second default argument is needed, otherwise "undefined" will be shown. Do something like
```
let test = prompt("Test", ''); // <-- for IE
```

## Confirm
```
result = confirm(question);
```
* Modal window with question and 2 buttons OK, Cancel
* Result is true if Ok is pressed, False if Cancel is pressed.
```
let isBoss = confirm("Are you the boss?");
```
--------------------
Again MODAL = they pause script execution and don’t allow the visitor to interact with the rest of the page until the window has been dismissed.
* The exact location and look of the modal window is determined by the browser.

