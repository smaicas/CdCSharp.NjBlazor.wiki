# 🌟 Feature: `Form Input File`

Component to allow the user to add a file input control.
It declares 1 component `NjInputFile`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor

<div class="nj-p-5">
    <h2>NjInputFile</h2>

    <NjInputFile FormControl="true" Variant="NjInputFileVariant.Flat" Text="File here" @bind-Value="NjFileValue" OnChange="FileChanged"></NjInputFile>

    <NjInputFile FormControl="true" Variant="NjInputFileVariant.Raised" Text="File here" @bind-Value="NjFileValue" OnChange="FileChanged"></NjInputFile>

    <h3>Multiple</h3>
    <NjInputFile Text="File Multiple here" Multiple="true" @bind-Value="NjFileValue"></NjInputFile>
    @if (null != NjFileValue)
    {
        <span>@NjFileValue[0]</span>
    }
    <span>@FileContent</span>

    <h3>Image input</h3>
    <NjInputFile Text="Image here" @bind-Value="NjFileValue"
                 Extensions="@(new string[]{".jpg", ".webp", ".png"})"
                 ShowImagePreviews="true"
                 Variant="NjInputFileVariant.Flat">
    </NjInputFile>
    <hr />
    <NjInputFile Text="Image here" @bind-Value="NjFileValue"
                 Extensions="@(new string[]{".jpg", ".webp", ".png"})"
                 ShowImagePreviews="true"
                 Variant="NjInputFileVariant.Raised">
    </NjInputFile>

    <h3>Readonly</h3>
    <NjInputFile ReadOnly="true" Text="Image here" @bind-Value="NjFileValue"
                 Extensions="@(new string[]{".jpg", ".webp", ".png"})"
                 ShowImagePreviews="true">
    </NjInputFile>

    <h3>Disabled</h3>
    <NjInputFile Disabled="true" Text="Image here" @bind-Value="NjFileValue"
                 Extensions="@(new string[]{".jpg", ".webp", ".png"})"
                 ShowImagePreviews="true">
    </NjInputFile>

</div>

```

---
Enjoy.

