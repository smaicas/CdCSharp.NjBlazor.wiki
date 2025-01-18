# 🌟 Feature: `Stack`

Component to stack content vertically or horizontally. 
It declares 1 component `NjStack`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage
Parameters **Grow, Spacing, AlignItems, JustifyContent, Direction, Wrap, Inline** can  be specified.

### Basic Example

```razor

<h2>Stack</h2>

<h3>Stack row</h3>

<NjStack Grow="1" Spacing="5" AlignItems="Core.AlignItemsMode.Center" Direction="Core.FlexDirectionMode.Row" Wrap="Core.FlexWrapMode.Wrap">
    <div>1</div>
    <div>2</div>
    <div>3</div>
</NjStack>

<h3>Stack column</h3>

<NjStack Grow="1" Spacing="5" AlignItems="Core.AlignItemsMode.Center" Direction="Core.FlexDirectionMode.Column" Wrap="Core.FlexWrapMode.Wrap">
    <div>1</div>
    <div>2</div>
    <div>3</div>
</NjStack>

```
---
Enjoy.