BtWTodo contains an api for interacting with and extending the addon.

# General

### BtWTodo.TriggerEvent
```lua
BtWTodo.TriggerEvent(event, ...)
```
### BtWTodo.OpenConfiguration
```lua
BtWTodo.OpenConfiguration()
```
### BtWTodo.ToggleSmallFrame
```lua
BtWTodo.ToggleSmallFrame()
```
### BtWTodo.ToggleMainFrame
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

### BtWTodo.RegisterTodo
```lua
BtWTodo.RegisterTodo(tbl : TodoDescriptor)
```
### BtWTodo.RegisterTodos
```lua
BtWTodo.RegisterTodos(list : [TodoDescriptor])
```
### BtWTodo.GetTodoName
```lua
name : string = BtWTodo.GetTodoName(id : string | number)
```
Throws an error if the requested to-do does not exist.
### BtWTodo.CreateTodo
```lua
todo : StateDriver = BtWTodo.CreateTodo(tbl : TodoDescriptor)
```
### BtWTodo.CreateTodoByID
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


