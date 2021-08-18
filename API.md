BtWTodo contains an api for interacting with and extending the addon.

# General

### TriggerEvent
```lua
BtWTodo.TriggerEvent(event, ...)
```

### OpenConfiguration
```lua
BtWTodo.OpenConfiguration()
```
### ToggleSmallFrame
```lua
BtWTodo.ToggleSmallFrame()
```
### ToggleMainFrame
```lua
BtWTodo.ToggleMainFrame()
```

# Todos

## Types

### TodoDescriptor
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
### StateDriver
```lua
```

## Functions

### RegisterTodo
```lua
BtWTodo.RegisterTodo(tbl : TodoDescriptor)
```
### RegisterTodos
```lua
BtWTodo.RegisterTodos(list : [TodoDescriptor])
```
### GetTodoName
```lua
name : string = BtWTodo.GetTodoName(id : string | number)
```
Throws an error if the requested to-do does not exist.
### CreateTodo
```lua
todo : StateDriver = BtWTodo.CreateTodo(tbl : TodoDescriptor)
```
### CreateTodoByID
```lua
BtWTodo.CreateTodoByID(id)
```

# Categories

### BtWTodo.RegisterCategory
### BtWTodo.RegisterCategories
### BtWTodo.GetCategory
### BtWTodo.GetCategoryByName
### BtWTodo.UpdateCategory
### BtWTodo.ResetCategory

# Lists

### BtWTodo.RegisterList
### BtWTodo.RegisterLists

# State Providers

### BtWTodo.CreateBasicStateProvider
### BtWTodo.RegisterStateProvider


