# 🌟 Feature: `Grid`

Component to create css grid. 
It declares 1 component `NjGrid`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage
Grid content must be inside an `NjGridCell`

### Basic Example

```razor

<h2>Grid</h2>

<h3>TemplateColumnsMode.Fill</h3>
<NjGrid TemplateColumns="TemplateColumnsMode.Fill">
    <NjGridCell Row="1">
        1
    </NjGridCell>
    <NjGridCell Row="2">
        2
    </NjGridCell>
    <NjGridCell Row="3">
        3
    </NjGridCell>
</NjGrid>

<h3>TemplateColumnsMode.Fit</h3>
<NjGrid TemplateColumns="TemplateColumnsMode.Fit">
    <NjGridCell Row="1">
        1
    </NjGridCell>
    <NjGridCell Row="2">
        2
    </NjGridCell>
    <NjGridCell Row="3">
        3
    </NjGridCell>
</NjGrid>

<h3>TemplateColumnsSpecific</h3>
<NjGrid TemplateColumnsSpecific="20% 30% 50%">
    <NjGridCell>
        <span style="background: #555;">20%</span>
    </NjGridCell>
    <NjGridCell>
        <span style="background: #555;">30%</span>
    </NjGridCell>
    <NjGridCell>
        <span style="background: #555;">50%</span>
    </NjGridCell>
</NjGrid>

```
---
Enjoy.