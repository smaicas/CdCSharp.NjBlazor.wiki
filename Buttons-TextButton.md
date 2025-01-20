# 🌟 Feature: `Text Button`

Component to allow the user to add a button with text and icons.
It declares 1 component `NjTextButton`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor

<div class="nj-p-5 nj-w-100">
    <h2>NjTextButton</h2>

    <h3>NjTextButtonVariant.Flat</h3>

    <NjFitContent>
        <NjTextButton FormControl="true" Text="Test Button Flat" Variant="NjTextButtonVariant.Flat"></NjTextButton>
    </NjFitContent>

    <h3>NjTextButtonVariant.Flat</h3>
    <p>Features.Media.Icons.NjIcons.Materials.MaterialIconsRound.i_airplanemode_inactive</p>
    <p>Features.Media.Icons.NjIcons.Materials.MaterialIconsRound.i_fluorescent</p>
    <NjFitContent>
        <NjTextButton FormControl="true" Text="Test Button Flat" Variant="NjTextButtonVariant.Flat" PreAdornment="@Features.Media.Icons.NjIcons.Materials.MaterialIconsRound.i_airplanemode_inactive" PostAdornment="@Features.Media.Icons.NjIcons.Materials.MaterialIconsRound.i_fluorescent"
                      PostAdornmentColor="@NjColors.Indigo.Default"></NjTextButton>
    </NjFitContent>
    <h3>NjTextButtonVariant.Raised</h3>
    <NjFitContent>
        <NjTextButton FormControl="true" Text="Test Button Raised" Variant="NjTextButtonVariant.Raised"></NjTextButton>
    </NjFitContent>
    <h3>NjTextButtonVariant.Outline</h3>
    <NjFitContent>
        <NjTextButton FormControl="true" Text="Test Button Outline" Variant="NjTextButtonVariant.Outline"></NjTextButton>
    </NjFitContent>

    <h3>NjTextButtonVariant.Flat Disabled</h3>
    <NjFitContent>
        <NjTextButton FormControl="true" Disabled="true" OnClick="DisabledClick" Text="Test Button Flat" Variant="NjTextButtonVariant.Flat"></NjTextButton>
    </NjFitContent>
    <h3>NjTextButtonVariant.Raised Disabled</h3>
    <NjFitContent>
        <NjTextButton FormControl="true" Disabled="true" OnClick="DisabledClick" Text="Test Button Raised" Variant="NjTextButtonVariant.Raised"></NjTextButton>
    </NjFitContent>
</div>

```

---
Enjoy.

