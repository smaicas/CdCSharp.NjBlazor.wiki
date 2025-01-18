# 🌟 Feature: `Form Input Text`

Component to allow the user to add images or svg icons.
It declares 1 component `NjInputText`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor

<div class="nj-p-5 nj-w-100">
    <h2>NjText</h2>
    <NjInputText FormControl="true" @bind-Value="NjTextFlatValue" Label="Classic" Variant="NjInputTextVariant.Flat" />
    <NjInputText FormControl="true" @bind-Value="NjTextFilledValue" Label="Filled" Variant="NjInputTextVariant.Filled" />
    <NjInputText FormControl="true" Placeholder="Test Place Holder" Title="Test Input Title" @bind-Value="NjTextFilledValue" Label="Filled" Variant="NjInputTextVariant.Filled" />

    <NjInputText FormControl="true" @bind-Value="NjTextOutlineValue" Label="Outline" Variant="NjInputTextVariant.Outline" />
    <hr>
    <h4>Password</h4>
    <NjInputText FormControl="true" IsPassword="true" @bind-Value="NjTextFlatValue" Label="Classic" Variant="NjInputTextVariant.Flat" />
    <NjInputText FormControl="true" IsPassword="true" @bind-Value="NjTextFilledValue" Label="Filled" Variant="NjInputTextVariant.Filled" />
    <NjInputText FormControl="true" IsPassword="true" @bind-Value="NjTextOutlineValue" Label="Outline" Variant="NjInputTextVariant.Outline" />
    <hr />
    <h4>Readonly</h4>
    <NjInputText FormControl="true" ReadOnly="true" @bind-Value="TextValue" Label="Classic" Variant="NjInputTextVariant.Flat" />
    <NjInputText FormControl="true" ReadOnly="true" @bind-Value="TextValue" Label="Filled" Variant="NjInputTextVariant.Filled" />
    <NjInputText FormControl="true" ReadOnly="true" @bind-Value="TextValue" Label="Outline" Variant="NjInputTextVariant.Outline" />
    <hr />
    <h4>Disabled</h4>
    <NjInputText FormControl="true" Disabled="true" @bind-Value="TextValue" Label="Classic" Variant="NjInputTextVariant.Flat" />
    <NjInputText FormControl="true" Disabled="true" @bind-Value="TextValue" Label="Filled" Variant="NjInputTextVariant.Filled" />
    <NjInputText FormControl="true" Disabled="true" @bind-Value="TextValue" Label="Outline" Variant="NjInputTextVariant.Outline" />
    <hr />
    <NjInputText FormControl="true" @bind-Value="NjTextFlatValue"
                 Label="Classic"
                 Variant="NjInputTextVariant.Filled"
                 PreAdornment="@CdCSharp.NjBlazor.Features.Media.Icons.NjIcons.Materials.MaterialIcons.i_castle"
                 PreAdornmentColor="@NjColors.Crimson.Default" />

    <NjInputText FormControl="true" @bind-Value="NjTextFilledValue"
                 Label="Filled"
                 Variant="NjInputTextVariant.Filled"
                 PreAdornment="@CdCSharp.NjBlazor.Features.Media.Icons.NjIcons.Custom.Uncategorized.NoIcon" />

    <NjInputText FormControl="true" @bind-Value="NjTextFlatValue"
                 Label="Classic"
                 Variant="NjInputTextVariant.Filled"
                 PostAdornment="@CdCSharp.NjBlazor.Features.Media.Icons.NjIcons.Materials.MaterialIcons.i_castle"
                 PreAdornmentColor="@NjColors.Crimson.Default" />

    <NjInputText FormControl="true" @bind-Value="NjTextFilledValue"
                 Label="Filled"
                 Variant="NjInputTextVariant.Filled"
                 PostAdornment="Kg" />
    <NjInputText FormControl="true" @bind-Value="NjTextFilledValue"
                 Label="Filled"
                 Variant="NjInputTextVariant.Filled"
                 PreAdornment="LaBibliaEnVerso" />
</div>

```

---
Enjoy.

