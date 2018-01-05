Hello, this is an unofficial set of docs for Scratch 3.0 extensions!!

First, create a JavaScript file, and add the following code:
```javascript
var MyExtension = function () {
};
```
This is just to create a blank object for your extension.

Then add:
```javascript
MyExtension.prototype.getInfo = function () {
    return {
// Object goes here
}}
```
Now, in the object, add the following properties:
- `id` - Machine-readable name for the extension - cannot include "."
- `name` - Human readable name for the extension

**Optional:**
- `iconURI` - URL of extension icon - should be PNG - can be data URI
- `docsURI` - URL of extension documentation

At the end of the file, add:
```javascript
Scratch.extensions.register(new MyExtension());
```