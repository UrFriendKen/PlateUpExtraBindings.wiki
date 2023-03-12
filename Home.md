## Registering Your Custom Actions
To be performed in `OnPostActivate(KitchenMods.Mod mod)`

### Creating Input Action
```cs
static InputAction BindingsRegistry.AddButtonAction(string id, string displayName, Category category, bool allowRebind = true)
static InputAction BindingsRegistry.AddValueAction(string id, string displayName, Category category)
```

### Adding Default Keybinding
```cs
InputAction InputAction.AddBinding(Binding binding)
```

### Create Binding
The available paths can be retrieved within the Binding.
Eg.
`KeyboardBinding.Button.Alpha1`
`ControllerBinding.Button.LeftShoulder`
`KeyboardBinding.Composite.WASD`
```cs
ControllerBinding ControllerBinding(string path, bool isAnalog = true)
KeyboardBinding KeyboardBinding(string path, bool isAnalog = false)
```



## Reading Control State

### Specific Player
```cs
static BindingsRegistry.PlayerActionState BindingsRegistry.GetPlayerActionStates(int playerId)
static Dictionary<string, Controllers.ButtonState> BindingsRegistry.GetPlayerButtonActionStates(int playerId)
static Dictionary<string, UnityEngine.Vector2> BindingsRegistry.GetPlayerValueActionStates(int playerId)
```

### Specific Action
```cs
static Dictionary<int, Controllers.ButtonState> BindingsRegistry.GetrButtonActionStates(string action)
static Dictionary<int, UnityEngine.Vector2> BindingsRegistry.GetValueActionStates(string action)
```

### Specific Player and Action
```cs
static Controllers.ButtonState BindingsRegistry.GetPlayerButtonActionState(int playerId, string action)
static UnityEngine.Vector2 BindingsRegistry.GetPlayerValueActionState(int playerId, string action)
```