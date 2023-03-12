### Registering New Action
To be performed in `OnPostActivate(KitchenMods.Mod mod)`
```cs
InputAction BindingsRegistry.AddButtonAction(string id, string displayName, Category category, bool allowRebind = true)
InputAction BindingsRegistryAddValueAction(string id, string displayName, Category category)
```

### Reading States for Specific Player
```cs
BindingsRegistry.PlayerActionState BindingsRegistry.GetPlayerActionStates(int playerId)
Dictionary<string, Controllers.ButtonState> BindingsRegistry.GetPlayerButtonActionStates(int playerId)
Dictionary<string, UnityEngine.Vector2> BindingsRegistry.GetPlayerValueActionStates(int playerId)
```

### Reading States for All Players for Specified Action
```cs
Dictionary<int, Controllers.ButtonState> BindingsRegistry.GetrButtonActionStates(string action)
Dictionary<int, UnityEngine.Vector2> BindingsRegistry.GetValueActionStates(string action)
```

### Reading States for Specified Player and Specified Action
```cs
Controllers.ButtonState BindingsRegistry.GetPlayerButtonActionState(int playerId, string action)
UnityEngine.Vector2 BindingsRegistry.GetPlayerValueActionState(int playerId, string action)
```