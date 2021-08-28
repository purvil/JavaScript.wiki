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

