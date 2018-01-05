To define blocks, you will have to create a function on the `MyExtension` object. It is a bit different code for different types of blocks.

### Command (stack)
Just run the code in the function

**Example:**
```javascript
ExampleExtension.prototype.alert = function () {
alert("Hello from extension!");
};
```
### Reporter
Return the result.

**Example:**
```javascript
ExampleExtension.prototype.prompt = function () {
return pronpt("Prompt from extension:");
};
```
### Boolean
Return true or false.

**Example:**
```javascript
ExampleExtension.prototype.false = function () {
return false;
};
```
### Hat
Return true if the hat should run.

**Example:**
```javascript
ExampleExtension.prototype.neverRun = function () {
return false;
};
```
### Conditional
Return which branch to run (starting at 1, not 0), or 0 if none should run.

**Example:**
```javascript
ExampleExtension.prototype.runHalfTheTime = function () {
return Math.round(Math.random())
};
```
## Getting Arguments
The function will be provided with an argument object containing the values of all the arguments.

**Example:**
```javascript
ExampleExtension.prototype.alert = function (args) {
alert(args.TEXT);
};
```