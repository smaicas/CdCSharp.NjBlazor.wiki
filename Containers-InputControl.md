# 🌟 Feature: `Input Control`

Component to expose control classes. 
It declares 1 component `NjInputControl`.
Exposes css class `nj-input-control` for customization.

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

**FormControl** parameter is a value to use `nj-input-control-formcontrol` css class

### Basic Example

```razor

<style>
    .nj-input-control{
        border: 1px solid deeppink;
    }

    .nj-input-control-formcontrol{
        text-decoration:underline;
    }
</style>

<NjInputControl FormControl="false">@Loc["Here Input Control - FormControl = false"]</NjInputControl>
<NjInputControl FormControl="true">@Loc["Here Input Control - FormControl = true"]</NjInputControl>

```
---
Enjoy.