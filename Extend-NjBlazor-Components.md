# Extend Nj Blazor Components

You can simply extend a component

.cs:
```chsarp
public partial class NjThemeSelect : NjThemeModeSelector
{
}
```

.razor
```razor
@inherits NjThemeModeSelector
```

Or by using the built-in variant selector

```csharp
[ComponentDeMux<NjThemeSelectVariant>]
public partial class NjThemeSelect : NjThemeModeSelector
{
}

public enum NjThemeSelectVariant
{
    Custom,
}
```

It will create the component with the "Variant" parameter and require the implementation of the concrete component [VariantEnumName][VariantEnumValue]

In the example: NjThemeSelectVariantCustom would be the component to implement

---
Enjoy.