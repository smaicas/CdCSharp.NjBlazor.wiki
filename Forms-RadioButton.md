# 🌟 Feature: `Form Input Radio`

Component to allow the user to add a radio input control.
It declares 1 component `NjInputRadio`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor

<div class="nj-p-5">
    <h2>NjInputRadio</h2>
    <NjInputRadio @bind-Value="NjRadioButtonValue" Variant="NjInputRadioVariant.Classic">
        <NjInputRadioOption Value="Yes">Yes</NjInputRadioOption>
        <NjInputRadioOption Value="No"><div style="color:red">No</div></NjInputRadioOption>
    </NjInputRadio>

    <h3>Readonly</h3>
    <NjInputRadio ReadOnly="true" @bind-Value="NjRadioButtonValueSet" Variant="NjInputRadioVariant.Classic">
        <NjInputRadioOption Value="Yes">Yes</NjInputRadioOption>
        <NjInputRadioOption Value="No"><div style="color:red">No</div></NjInputRadioOption>
    </NjInputRadio>

    <h3>Disabled</h3>
    <NjInputRadio Disabled="true" @bind-Value="NjRadioButtonValueSet" Variant="NjInputRadioVariant.Classic">
        <NjInputRadioOption Value="Yes">Yes</NjInputRadioOption>
        <NjInputRadioOption Value="No"><div style="color:red">No</div></NjInputRadioOption>
    </NjInputRadio>

</div>

```

---
Enjoy.

