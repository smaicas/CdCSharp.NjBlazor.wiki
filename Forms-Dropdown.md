# 🌟 Feature: `Form Dropdown`

Component to allow the user to add a dropdown input control.
It declares 1 component `NjInputDropdown`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor

<div class="nj-p-5 nj-w-100">
    <h2>NJ DROPDOWN</h2>
    <span> Value: @NjDropdownValue </span>
    <hr />

    <NjInputDropdown FormControl="true" Variant="NjInputDropdownVariant.Flat"
                     @bind-Value="NjDropdownValue"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>

    <NjInputDropdown FormControl="true" Variant="NjInputDropdownVariant.Filled"
                     @bind-Value="NjDropdownValue"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>
    <NjInputDropdown FormControl="true" Variant="NjInputDropdownVariant.Outline"
                     @bind-Value="NjDropdownValue"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>

    <h2>MULTISELECTION NJ DROPDOWN</h2>
    <span> Value: @(string.Join(",", NjDropdownCollectionValue ?? new string[0]))</span>
    <hr />
    <NjInputDropdown FormControl="true" Variant="NjInputDropdownVariant.Flat"
                     @bind-Value="NjDropdownCollectionValue"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>
    <NjInputDropdown FormControl="true" Variant="NjInputDropdownVariant.Outline"
                     @bind-Value="NjDropdownCollectionValue"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>
    <NjInputDropdown FormControl="true" Variant="NjInputDropdownVariant.Filled"
                     @bind-Value="NjDropdownCollectionValue"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>

    <h4>POSITIONING</h4>
    <h3>Center:</h3>
    <NjInputDropdown OptionsPosition="NjDropdownOptionsPosition.Center"
                     FormControl="true" Variant="NjInputDropdownVariant.Flat"
                     @bind-Value="NjDropdownCollectionValue"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>

    <h3>Top:</h3>
    <NjInputDropdown OptionsPosition="NjDropdownOptionsPosition.Top"
                     FormControl="true" Variant="NjInputDropdownVariant.Flat"
                     @bind-Value="NjDropdownCollectionValue"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>

    <h3>Right:</h3>
    <NjInputDropdown OptionsPosition="NjDropdownOptionsPosition.Right"
                     FormControl="true" Variant="NjInputDropdownVariant.Flat"
                     @bind-Value="NjDropdownCollectionValue"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>

    <h3>Bottom:</h3>
    <NjInputDropdown OptionsPosition="NjDropdownOptionsPosition.Bottom"
                     FormControl="true" Variant="NjInputDropdownVariant.Flat"
                     @bind-Value="NjDropdownCollectionValue"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>

    <h3>OnlyIcon:</h3>
    <NjFitContent>
        <NjIconDropdown FormControl="true"
                        Icon="@CdCSharp.NjBlazor.Features.Media.Icons.NjIcons.Materials.MaterialIconsRound.i_diversity_1"
                        @bind-Value="NjDropdownCollectionValue"
                        Label="Selection">
            <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
            <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
            <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
        </NjIconDropdown>
    </NjFitContent>
    <h3>Left:</h3>
    <NjInputDropdown OptionsPosition="NjDropdownOptionsPosition.Left"
                     FormControl="true" Variant="NjInputDropdownVariant.Flat"
                     @bind-Value="NjDropdownCollectionValue"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>

    <h4>READONLY</h4>
    <NjInputDropdown ReadOnly="true" FormControl="true" Variant="NjInputDropdownVariant.Flat"
                     @bind-Value="NjDropdownValueSet"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>

    <h4>Disabled</h4>
    <NjInputDropdown Disabled="true" FormControl="true" Variant="NjInputDropdownVariant.Flat"
                     @bind-Value="NjDropdownValueSet"
                     Label="Selection">
        <NjInputDropdownOption Value="@NjDropdownItems[0]">@NjDropdownItems[0]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[1]">@NjDropdownItems[1]</NjInputDropdownOption>
        <NjInputDropdownOption Value="@NjDropdownItems[2]">@NjDropdownItems[2]</NjInputDropdownOption>
    </NjInputDropdown>

</div>

```

---
Enjoy.

