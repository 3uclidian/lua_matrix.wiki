```lua
local matrix = require "lua_matrix"
```
# `matrix.new()`
This constructor can take 3 different types of arguments outlined here.

### `matrix.new(rows:int, cols:int)`
Creates a zero matrix of the given size.

### `matrix.new(entries:table, rows:int)`
Takes the given table and turns it into a matrix with the given amount of rows.

### `matrix.new(entries:table:table)`
Takes a table of tables and turns it into a matrix

# Identity
### `matrix.identity(int:size)`
Creates a square identity matrix of the given size
