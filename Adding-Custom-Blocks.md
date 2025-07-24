## **Adding Custom Blocks**

### Where to Add Blocks

In the source, find:

```js
// ADD BLOCKS HERE:
blocks.push(
    // ADD YOUR BLOCKS HERE USING registerBlock FUNCTION
);
```

All your custom blocks go **after** this comment, before the extension code.

---

### Using `registerBlock()`

**Syntax:**
```js
registerBlock(id, blockType, text, monitor, arguments)
```

- `id`: Unique string (e.g., `'MY_BLOCK'`)
- `blockType`: One of `Scratch.BlockType.COMMAND`, `REPORTER`, `BOOLEAN`, `BUTTON`, `LABEL`
- `text`: The label shown on the block (use `[ARG]` for input fields)
- `monitor`: Boolean, if false disables monitor (generally set to `false`)
- `arguments`: Object defining inputs, or `{}` if none

**Example:**
```js
blocks.push(
    registerBlock(
        'PRINT_HELLO',
        Scratch.BlockType.COMMAND,
        'Print hello to console',
        false,
        {}
    )
);
```

---

### Adding Arguments

Arguments are defined as objects within the `arguments` parameter.  
For more advanced usage, use `registerArgument()` (see next page).

**Simple Example:**
```js
blocks.push(
    registerBlock(
        'PRINT_NAME',
        Scratch.BlockType.COMMAND,
        'Say hello to [NAME]',
        false,
        {
            NAME: { type: Scratch.ArgumentType.STRING, defaultValue: 'Linux' }
        }
    )
);
```

---

### Block Types

| BlockType                     | Purpose                                                         |
|-------------------------------|-----------------------------------------------------------------|
| `COMMAND`                     | Stack block (performs an action)                                |
| `REPORTER`                    | Returns a value                                                 |
| `BOOLEAN`                     | Returns `true`/`false`                                          |
| `LABEL`                       | Just a label, organizes blocks                                  |
| `BUTTON`                      | Button in extension menu                                        |