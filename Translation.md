Translation is an optional, but useful feature. It goes in a `translation_map` object in the root of the extension object:
```javascript
"translation_map": {
// More code goes here
}
```
In this object, you can have smaller objects with language codes as keys. Here are some examples of different things you can translate.
### Extension Name
Use `extensionName`:
```javascript
"translation_map": {
"FR": {
"extensionName":"exemple d'extension"
}
}
```
### Block Text
Use the block's `opcode` as the key:
```javascript
"translation_map": {
"FR": {
"sayForSecs":"dire [TEXT] pendant [TIME] secondes"
}
}
```
### Argument Default Text
Use the block's `opcode`, plus a ".", then the argument name and "_default" as the key:
```javascript
"translation_map": {
"FR": {
"sayForSecs.TEXT_default":"Bonjour!"
}
}
```
### Menu Item Text
Use the menu name, plus "_item" and the item number as the key:
```javascript
"translation_map": {
"FR": {
"GRAPHICEFFECTS_item1":"couleur"
}
}
```