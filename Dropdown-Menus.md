> The dropdown menu specification is not finished yet, but here is what has been added so far

To add menus to you extension, first create a `menus` object in your main object. The keys of this object will be the names of your menus. The value of these will be arrays of string option names or objects that have two properties:
- `value`- The value to be used when this option is selected.
- `text` - Optional (`value` is used if not present) - The text to be displayed

#### Example
```javascript
{
menus: {
myMenu: [{value: "valueToBePassedToScript",text: "Human-readable text in block"},"This will be used for both"]
}
}
```
### Dynamic Menus
You can also use a script to get the items for a menu. This could be useful if the options kept changing, ex. a menu that listed all the sprites*.

To do this, instead of an array, you pass a string name of a function to get the items.
#### Example
In the object:
```javascript
{
menus: {
myMenu: "myFunction"
}
}
```
Outside the object:
```javascript
ExampleExtension.prototype.myFunction = function (){return [{value: "valueToBePassedToScript",text: "Human-readable text in block"},"This will be used for both"]}
```
### Adding menus to blocks
When defining the block’s paramaters, use the string menu property:
```javascript
 MENU: {
   type: ArgumentType.STRING,
   menu: 'menu name'
           }
```
