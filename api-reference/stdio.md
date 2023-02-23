<!-- @generated with lune-cli -->

# stdio

Standard input / output & utility functions

---

## Functions

### `color`

Return an ANSI string that can be used to modify the persistent output color.

Pass `"reset"` to get a string that can reset the persistent output color.

### Example usage

```lua
stdio.write(stdio.color("red"))
print("This text will be red")
stdio.write(stdio.color("reset"))
print("This text will be normal")
```

### `ewrite`

Writes a string directly to stderr, without any newline.

### `format`

Formats arguments into a human-readable string with syntax highlighting for tables.

### `prompt`

Prompts for user input using the wanted kind of prompt:

* `"text"` - Prompts for a plain text string from the user
* `"confirm"` - Prompts the user to confirm with y / n (yes / no)
* `"select"` - Prompts the user to select *one* value from a list
* `"multiselect"` - Prompts the user to select *one or more* values from a list
* `nil` - Equivalent to `"text"` with no extra arguments

### `style`

Return an ANSI string that can be used to modify the persistent output style.

Pass `"reset"` to get a string that can reset the persistent output style.

### Example usage

```lua
stdio.write(stdio.style("bold"))
print("This text will be bold")
stdio.write(stdio.style("reset"))
print("This text will be normal")
```

### `write`

Writes a string directly to stdout, without any newline.
