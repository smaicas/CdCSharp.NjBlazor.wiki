# 🌟 Feature: `Markdown Renderer`

Components and ways to render markdown as render fragment.
Using `NjFileRender` component and integrated `MarkdownToRenderFragmentParser`.
Using `NjMarkdownFragment` component to render a string directly. 

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor

<h2>NjFileRenderer</h2>
<NjFileRenderer FileAssets="@FileAssets" RenderFragmentFunction="(s)=> MarkdownToRenderFragmentParser.ParseText(s)"></NjFileRenderer>

<h2>NjMarkdownFragment</h2>
<NjMarkdownFragment Content="async () => FragmentString"></NjMarkdownFragment>


@code {
    string? FragmentString;

    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        await base.OnAfterRenderAsync(firstRender);

        if (firstRender)
        {
            FragmentString = "## This is markdown content";

            Fragment = MarkdownToRenderFragmentParser.ParseText(FragmentString);
            await InvokeAsync(StateHasChanged);
        }
    }

    List<NjFileRendererResource> FileAssets = new()
    {
        new()
        {
            DisplayName="Test 1",
            ResourcePath = "EmbeddedRes/Test1.md"
        },
        new()
        {
            DisplayName="Codeblock",
            ResourcePath = "EmbeddedRes/Codeblock.md"
        }
    };
}

```

---
Enjoy.