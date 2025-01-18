# 🌟 Feature: `Markdown Renderer`

Component to render markdown as render fragment.
Using `NjFileRender` component and integrated `MarkdownToRenderFragmentParser`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

### Basic Example

```razor

<NjFileRenderer FileAssets="@FileAssets" RenderFragmentFunction="(s)=> MarkdownToRenderFragmentParser.ParseText(s)"></NjFileRenderer>

@code {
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