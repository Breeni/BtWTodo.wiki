BtWTodo contains an api for interacting with and extending the addon.

# General

## TriggerEvent

```lua
BtWTodo.TriggerEvent(event, ...)
```

### Parameters

- `event` : string

## OpenConfiguration

```lua
BtWTodo.OpenConfiguration()
```

## ToggleSmallFrame

```lua
BtWTodo.ToggleSmallFrame()
```

## ToggleMainFrame

```lua
BtWTodo.ToggleMainFrame()
```

# Todos

## RegisterTodo

```lua
BtWTodo.RegisterTodo(tbl)
```

### Parameters

- `tbl` : table
    ```lua
    {
        id = "", -- Unique key for registered to-dos, must be a string
        name = "",
        states = { -- List of state descriptors
        },
        completed = "",
        text = "",
        tooltip = "",
        click = "",
    }
    ```

## RegisterTodos

```lua
BtWTodo.RegisterTodos(list)
```

### Parameters

- `list` : array of tables

## GetTodoName

```lua
name = BtWTodo.GetTodoName(id)
```

Throws an error if the requested to-do does not exist.

### Returns

- `name` : string

## CreateTodo

```lua
todo = BtWTodo.CreateTodo(tbl)
```

### Parameters

- tbl : table

### Returns

- todo : table

## CreateTodoByID

```lua
todo = BtWTodo.CreateTodoByID(id)
```

### Parameters

- id : string | number

### Returns

- todo : table

# Categories

## RegisterCategory

```lua
BtWTodo.RegisterCategory(tbl)
```

### Parameters

- `tbl` : table

## RegisterCategories

```lua
BtWTodo.RegisterCategories(list)
```

### Parameters

- `list` : array of tables

## GetCategory

```lua
BtWTodo.GetCategory(id)
```

### Parameters

- `id` : string | number

### Returns

- `category` : table
    ```lua
    {
        id = string | number,
        name = string,
        color = ColorMixin
    }
    ```

## GetCategoryByName

```lua
id = BtWTodo.GetCategoryByName(name)
```

### Parameters

- `name` : string

### Returns

- `id` : string | number

## UpdateCategory

```lua
BtWTodo.UpdateCategory(id, name, color)
```

### Parameters

- `id` : string | number
- `name` : string
- `color` : ColorMixin

## ResetCategory

```lua
BtWTodo.ResetCategory(id)
```

### Parameters

- `id` : string | number

# Lists

## RegisterList

```lua
BtWTodo.RegisterList(list)
```

### Parameters

- `list` : table
    ```lua
    {
        id = "myaddon:mylist", -- the id can be any string, but must be unique
        name = "My curated list", -- string
        todos = { -- table
            {
                id = "btwtodo:itemlevel",
                category = "btwtodo:character",
            },
            ...
        }
    }
    ```

## RegisterLists

```lua
BtWTodo.RegisterLists(items)
```

Calls `BtWTodo.RegisterList` for each item in `items`

### Parameters

- `items` : table

# State Providers

## CreateBasicStateProvider

```lua
provider = BtWTodo.CreateBasicStateProvider(id, name, mixin)
```

### Parameters

- `id` : string
- `name` : string
- `mixin` : table

### Returns

- `provider` : BtWTodo.StateProviderMixin

## RegisterStateProvider

```lua
BtWTodo.RegisterStateProvider(provider)
```

### Parameters

- `provider` : StateProviderMixin
