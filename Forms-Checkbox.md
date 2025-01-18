# 🌟 Feature: `Form Checkbox`

Component to allow the user to add a checkbox input control.
It declares 1 component `NjCheckbox`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor

<div class="nj-p-5">
    <h2>NjCheckbox</h2>
    <NjInputCheckbox @bind-Value="NjCheckboxValue" Size="NjInputCheckboxSize.Small"></NjInputCheckbox>
    <NjInputCheckbox @bind-Value="NjCheckboxValue" Size="NjInputCheckboxSize.Medium"></NjInputCheckbox>
    <NjInputCheckbox @bind-Value="NjCheckboxValue" Size="NjInputCheckboxSize.Large"></NjInputCheckbox>
    <NjInputCheckbox TriState="true" @bind-Value="NjCheckboxValue" Size="NjInputCheckboxSize.Large">TriState</NjInputCheckbox>

    <h3>Readonly</h3>
    <NjInputCheckbox ReadOnly="true" TriState="true" @bind-Value="NjCheckboxValueSet" Size="NjInputCheckboxSize.Large">TriState</NjInputCheckbox>

    <h3>Disabled</h3>
    <NjInputCheckbox Disabled="true" TriState="true" @bind-Value="NjCheckboxValueSet" Size="NjInputCheckboxSize.Large">TriState</NjInputCheckbox>

</div>

```

---
Enjoy.

