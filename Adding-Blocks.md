To add blocks, add a `blocks` array in your object from before.

Each block is represented by an object in this array.

Here are the properties of a block object:

**Required:**
- `opcode` - Machine-readable name of block - cannot contain "."
- `blockType` - The type of block - See [block types](#types)
- `text` - The content of the block as a string - See [block content](#content)
- `arguments` - Object of arguments - See [arguments](#arguments)

**Optional:**
- `func` - The name of the function used to generate code for the block - opcode is used if not defined
- `filter` - Array of places the block should appear - See [scopes](#scopes)
- `branchCount` - How many openings a conditional block should have
- `isTerminal` - Is this block meant to be the last block in the script - like "stop all"
- `hideFromPalette` - Should the block be hidden from the block palette. Used for old blocks.

### Types
Block type values are:
- `BlockType.COMMAND` - stack block
- `BlockType.REPORTER` - reporter block
- `BlockType.BOOLEAN` - boolean (true/false) block
- `BlockType.HAT` - hat block
- `BlockType.CONDITIONAL` - conditional block

### Content
Block content is formatted as a string. Arguments are in all-caps and in [SQUARE_BRACKETS].

**For example:** "move [STEPS] steps"

### Arguments
Arguments are properties of the `arguments` object. Each one has it's own object. Argument names must be in all-caps.

Argument objects have three properties:
- `type` - Like block types, but prefixed by `ArgumentType.` and can be STRING, NUMBER or BOOLEAN. Even if this is a dropdown menu, you must provide a type. This can depend on the menu type. See [the menus page](Dropdown-Menus)
- `defaultValue` - Default value of argument - use proper data type
- `menu` - See [the menus page](Dropdown-Menus)

### Scopes

Scopes are the places a block appears.

**Default scopes:**
- `stage`
- `sprite`

Some extensions can also create scopes - scopes will be `extensionId.ScopeName`

To create a scope, add the `targetTypes` array to your extension's object, and use strings to name each scope. This lets extension have their own "sprite" that extension blocks can run on. This feature may not be in the final version of Scratch 3.0.

Creating custom scopes will probably not be in Scratch 3.0