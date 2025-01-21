# 🌟 Feature: `Shadow box`

Component to blank spaces in the layout. Being able to do it based on other elements size to adapt always the space generated. 
It declares 1 component `NjShadowBox`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

Define parameters **Horizontal, Vertical, HorizontalRelativeToQuery, VerticalRelativeToQuery**.

### Basic Example

```razor

<div class="nj-p-5 nj-w-100">
    <h2>NjSpacer</h2>

    <hr />
    <h3>Horizontal</h3>
    <div>A</div><NjSpacer Horizontal="2"/><div>B</div>

    <hr />
    <h3>Vertical</h3>
    <div>A</div><NjSpacer Vertical="2" /><div>B</div>

    <div class=".reference1"></div>
    <hr />
    <h3>HorizontalRelativeToQuery</h3>
    <div>A</div><NjSpacer HorizontalRelativeToQuery=".reference1" Horizontal="2"/><div>B</div>

    <div class=".reference2"></div>
    <hr />
    <h3>VerticalRelativeToQuery</h3>
    <div>A</div><NjSpacer VerticalRelativeToQuery=".reference2" Vertical="2" /><div>B</div>

</div>

```

---
Enjoy.