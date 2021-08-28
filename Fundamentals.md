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

