# 🌟 Feature: `Color Picker`

Component to allow the user to pick a color.
It declares 1 component `NjColorPicker`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor
<h2>NjColorPicker</h2>

<NjColorPicker @bind-PickedColor="CurrentValue" OnSave="AcceptPicker" OnCancel="CancelPicker"></NjColorPicker>

@code {
    private Color CurrentValue;

    protected Task AcceptPicker()
    {
        return Task.CompletedTask;
    }

    protected Task CancelPicker()
    {
        return Task.CompletedTask;
    }

}

```

---
Enjoy.