# 🌟 Feature: `Form Input Range`

Component to allow the user to add a range input control.
It declares 1 component `NjInputRange`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor

<div class="nj-p-5">
    <h2>NjInputRange</h2>
    <NjInputRange @bind-Value="NjRangeValue" Label="TestRange"></NjInputRange>

    <h3>Readonly</h3>
    <NjInputRange ReadOnly="true" @bind-Value="NjRangeValueSet" Label="TestRange"></NjInputRange>

    <h3>Disabled</h3>
    <NjInputRange Disabled="true" @bind-Value="NjRangeValueSet" Label="TestRange"></NjInputRange>

</div>

```

---
Enjoy.

