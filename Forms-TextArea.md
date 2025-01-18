# 🌟 Feature: `Form Input Color`

Component to allow the user to add a color input control.
It declares 1 component `NjInputColor`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor

<div class="nj-p-5">
    <h2>NjInputColor</h2>
    <NjInputColor @bind-Value="NjColorValue"></NjInputColor>

    <h4>Readonly</h4>
    <NjInputColor ReadOnly="true" @bind-Value="NjColorValueSet"></NjInputColor>

    <h4>Disabled</h4>
    <NjInputColor Disabled="true" @bind-Value="NjColorValueSet"></NjInputColor>

</div>

```

---
Enjoy.

