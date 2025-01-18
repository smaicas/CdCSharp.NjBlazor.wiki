# 🌟 Feature: `Localization`

Nj Blazor has integrated localization using `Microsoft.Extensions.Localization`.
It declares 1 component `NjLocalizationSelect`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

---

## 🔧 Usage

**OnlyIcon** parameter can be specified to show only an icon button instead of a dropdown.
**OptionsPosition** parameter can be specified to set where the options must be shown.

### Basic Example

```razor
<h2>NjLocalizationSelect</h2>

<h3>NjDropdownOptionsPosition.TopRight OnlyIcon</h3>
<NjFitContent>
    <NjLocalizationSelect OptionsPosition="NjDropdownOptionsPosition.TopRight"
                          OnlyIcon="@Features.Media.Icons.NjIcons.Materials.MaterialIconsRound.i_language" />
</NjFitContent>

<div>@Loc["Localized string"]</div>

<br />

<h3>NjDropdownOptionsPosition.Center</h3>

<NjFitContent>
    <NjLocalizationSelect OptionsPosition="NjDropdownOptionsPosition.Center" />
</NjFitContent>

<div>@Loc["Localized string"]</div>

```
---
Enjoy.