# 🌟 Feature: `Media`

Component to allow the user to add images or svg icons.
It declares 2 component `NjImage`, `NjSvgIcon`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor

<h2>NjImage</h2>

 <NjImage Width="50" Height="50"
                         Src="./njframework512.svg"
                         AlignSelf="AlignSelfMode.FlexStart"
                         Alt="Nj Blazor Logo" />

<h2>NjSvgIcon</h2>

<NjSvgIcon Icon="@Features.Media.Icons.NjIcons.Materials.MaterialIconsSharp.i_biotech" Color="@Core.Css.NjColors.Azure.Default" />

```

---
Enjoy.