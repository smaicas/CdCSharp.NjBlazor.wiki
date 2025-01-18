# 🌟 Feature: `Tabs`

Component to add tabs with title and content. 
It declares 1 component `NjTabs`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

Parameters **ContentPadding, HeaderPosition** can be specified for customization

### Basic Example

```razor

<NjStack Direction="FlexDirectionMode.Column" Spacing="5">
    <div class="nj-p-5">
        <h2>NjTabs</h2>

        <h3>NjTabsHeaderPosition.Top</h3>
        <NjTabs ContentPadding="6" HeaderPosition="@NjTabsHeaderPosition.Top">
            <NjTabSection Header="Tab 1">
                <div class="nj-p-3">Tab 1 content</div>
            </NjTabSection>
            <NjTabSection Header="Tab 2">
                <div class="nj-p-3">Tab 2 content</div>
            </NjTabSection>
            <NjTabSection Header="Tab 3">
                <div class="nj-p-3">Tab 3 content</div>
            </NjTabSection>
            <NjTabSection Header="Tab 4">
                <div class="nj-p-3">Tab 4 content</div>
            </NjTabSection>
        </NjTabs>

        <h3>NjTabsHeaderPosition.Right</h3>
        <NjTabs ContentPadding="6" HeaderPosition="@NjTabsHeaderPosition.Right">
            <NjTabSection Header="Tab 1">
                <div class="nj-p-3">Tab 1 content</div>
            </NjTabSection>
            <NjTabSection Header="Tab 2">
                <div class="nj-p-3">Tab 2 content</div>
            </NjTabSection>
            <NjTabSection Header="Tab 3">
                <div class="nj-p-3">Tab 3 content</div>
            </NjTabSection>
            <NjTabSection Header="Tab 4">
                <div class="nj-p-3">Tab 4 content</div>
            </NjTabSection>
        </NjTabs>

        <h3>NjTabsHeaderPosition.Bottom</h3>
        <NjTabs ContentPadding="6" HeaderPosition="@NjTabsHeaderPosition.Bottom">
            <NjTabSection Header="Tab 1">
                <div class="nj-p-3">Tab 1 content</div>
            </NjTabSection>
            <NjTabSection Header="Tab 2">
                <div class="nj-p-3">Tab 2 content</div>
            </NjTabSection>
            <NjTabSection Header="Tab 3">
                <div class="nj-p-3">Tab 3 content</div>
            </NjTabSection>
            <NjTabSection Header="Tab 4">
                <div class="nj-p-3">Tab 4 content</div>
            </NjTabSection>
        </NjTabs>

        <h3>NjTabsHeaderPosition.Left</h3>
        <NjTabs ContentPadding="6" HeaderPosition="@NjTabsHeaderPosition.Left">
            <NjTabSection Header="Tab 1">
                <div class="nj-p-3">Tab 1 content</div>
            </NjTabSection>
            <NjTabSection Header="Tab 2">
                <div class="nj-p-3">Tab 2 content</div>
            </NjTabSection>
            <NjTabSection Header="Tab 3">
                <div class="nj-p-3">Tab 3 content</div>
            </NjTabSection>
            <NjTabSection Header="Tab 4">
                <div class="nj-p-3">Tab 4 content</div>
            </NjTabSection>
        </NjTabs>
    </div>
</NjStack>

```

---
Enjoy.