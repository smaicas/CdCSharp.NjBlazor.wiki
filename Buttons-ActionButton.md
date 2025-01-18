# 🌟 Feature: `Action Button`

Component to allow the user to add a button with an icon to use commonly as action.
It declares 1 component `NjActionButton`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor

<div class="nj-p-5 nj-w-100">
    <h2>NjActionButton</h2>
    <NjActionButton FormControl="true" Icon="@Features.Media.Icons.NjIcons.Materials.MaterialIcons.i_save"
                    Color="@NjColors.Indigo.Default"
                    Variant="NjActionButtonVariant.Flat"></NjActionButton>
    <NjActionButton FormControl="true" Icon="@Features.Media.Icons.NjIcons.Materials.MaterialIcons.i_save"
                    Color="@NjColors.Indigo.Default"
                    Variant="NjActionButtonVariant.Raised"></NjActionButton>
    <NjActionButton FormControl="true" Icon="@Features.Media.Icons.NjIcons.Materials.MaterialIcons.i_save"
                    Color="@NjColors.Indigo.Default"
                    Variant="NjActionButtonVariant.Outline"></NjActionButton>
    <NjActionButton FormControl="true" Icon="@Features.Media.Icons.NjIcons.Materials.MaterialIcons.i_save"
                    Color="@NjColors.Indigo.Default"
                    BackgroundColor="NjColors.Green.Lighten3"
                    Variant="NjActionButtonVariant.Raised"></NjActionButton>

    <h4>Disabled</h4>
    <NjActionButton Disabled="true" FormControl="true" Icon="@Features.Media.Icons.NjIcons.Materials.MaterialIcons.i_save"
                    Color="@NjColors.Indigo.Default"
                    Variant="NjActionButtonVariant.Raised"></NjActionButton>
    <NjActionButton Disabled="true" FormControl="true" Icon="@Features.Media.Icons.NjIcons.Materials.MaterialIcons.i_save"
                    Color="@NjColors.Indigo.Default"
                    BackgroundColor="NjColors.Green.Lighten3"
                    Variant="NjActionButtonVariant.Raised"></NjActionButton>
</div>

```

---
Enjoy.

