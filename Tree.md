# 🌟 Feature: `Tree`

Component to add an accordion horizontal or vertical. 
It declares 1 component `NjTree`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

Content of `NjTree` must be always be inside an `NjTreeNode`.
**NjTreeNode** has 2 content templates:
    * Title: Razor template for the title
    * [Optional]ChildContent: Optional child razor template for the content. Can be another `NjTreeNode`.

### Basic Example

```razor

<h2>NjTree</h2>

<h3>FlexDirectionMode.Column</h3>
<NjTree Direction="FlexDirectionMode.Column">
    <NjTreeNode>
        <Title><h2>Title 1</h2></Title>
        <ChildContent>
            <NjTreeNode>
                <Title><h3>Title 1.1</h3></Title>
                <ChildContent>
                    <NjTreeNode><Title><h3>Title 1.1.1</h3></Title></NjTreeNode>
                </ChildContent>
            </NjTreeNode>
            <NjTreeNode><Title><h3>Title 1.2</h3></Title></NjTreeNode>
            <NjTreeNode><Title><h3>Title 1.3</h3></Title></NjTreeNode>
        </ChildContent>
    </NjTreeNode>
    <NjTreeNode>
        <Title><h2>Title 2</h2></Title>
        <ChildContent>
            <NjTreeNode><Title><h3>Title 2.1</h3></Title></NjTreeNode>
            <NjTreeNode><Title><h3>Title 2.2</h3></Title></NjTreeNode>
            <NjTreeNode><Title><h3>Title 2.3</h3></Title></NjTreeNode>
        </ChildContent>
    </NjTreeNode>
    <NjTreeNode>
        <Title><h2>Title 3</h2></Title>
        <ChildContent>
            <NjTreeNode><Title><h3>Title 3.1</h3></Title></NjTreeNode>
            <NjTreeNode><Title><h3>Title 3.2</h3></Title></NjTreeNode>
            <NjTreeNode><Title><h3>Title 3.3</h3></Title></NjTreeNode>
        </ChildContent>
    </NjTreeNode>
</NjTree>

<h3>FlexDirectionMode.Row</h3>
<NjTree Direction="FlexDirectionMode.Row">
    <NjTreeNode>
        <Title><h2>Title 1</h2></Title>
        <ChildContent>
            <NjTreeNode>
                <Title><h3>Title 1.1</h3></Title>
                <ChildContent>
                    <NjTreeNode><Title><h3>Title 1.1.1</h3></Title></NjTreeNode>
                </ChildContent>
            </NjTreeNode>
            <NjTreeNode><Title><h3>Title 1.2</h3></Title></NjTreeNode>
            <NjTreeNode><Title><h3>Title 1.3</h3></Title></NjTreeNode>
        </ChildContent>
    </NjTreeNode>
    <NjTreeNode>
        <Title><h2>Title 2</h2></Title>
        <ChildContent>
            <NjTreeNode><Title><h3>Title 2.1</h3></Title></NjTreeNode>
            <NjTreeNode><Title><h3>Title 2.2</h3></Title></NjTreeNode>
            <NjTreeNode><Title><h3>Title 2.3</h3></Title></NjTreeNode>
        </ChildContent>
    </NjTreeNode>
    <NjTreeNode>
        <Title><h2>Title 3</h2></Title>
        <ChildContent>
            <NjTreeNode><Title><h3>Title 3.1</h3></Title></NjTreeNode>
            <NjTreeNode><Title><h3>Title 3.2</h3></Title></NjTreeNode>
            <NjTreeNode><Title><h3>Title 3.3</h3></Title></NjTreeNode>
        </ChildContent>
    </NjTreeNode>
</NjTree>

```

---
Enjoy.