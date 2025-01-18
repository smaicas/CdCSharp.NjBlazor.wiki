# 🌟 Feature: `Search`

Component to allow the user search in data.
It declares 1 component `NjSearch`
Optionally uses `SearchFilterAlgorithms` 

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage
Parameters **SearchFunction, SourceData, DynamicSearch, TSearchObject, DisplayFunction, Placeholder, PreAdornment, PostAdornment, PreAdornmentColor, PostAdornmentColor** can be specified.

Some searching algorithms can be used through the class `Search Filter Algorithms`

### Basic Example

```razor

<div class="nj-p-5">
    <h2>NjSearch</h2>
    <NjSearch SearchFuntion="(p, search)=>p.Name.Contains(search)"
              SourceData="@Source"
              DynamicSearch="false"
              TSearchObject="ProductSample"
              DisplayFunction="@((p)=>$"{p.Name} - {p.Price}")"
              Placeholder="Busca"
              PreAdornment="@Features.Media.Icons.NjIcons.Materials.MaterialIconsRound.i_search"
              PostAdornment="@Features.Media.Icons.NjIcons.Materials.MaterialIconsRound.i_search"
              PreAdornmentColor="@NjColors.Blue.Darken1"
              PostAdornmentColor="@NjColors.DarkSeaGreen.Darken2">
    </NjSearch>

    <h2>NjSearch Only Contains</h2>
    <NjSearch SearchFuntion="(p, search)=>p.Name.Contains(search)"
              SourceData="@Source"
              DynamicSearch="true"
              TSearchObject="ProductSample"
              DisplayFunction="@((p)=>$"{p.Name} - {p.Price}")"
              Placeholder="Busca">
    </NjSearch>


    <h2>NjSearch Contains + LevenshteinDistance</h2>
    <NjSearch SearchFuntion="(p, search)=>
        p.Name.Contains(search)
        || SearchFilterAlgorithms.LevenshteinDistance(p.Name, search) <= MaxAllowedDistance(search)"
        SourceData="@Source"
        DynamicSearch="true"
        TSearchObject="ProductSample"
        DisplayFunction="@((p)=>$"{p.Name} - {p.Price}")"
        Placeholder="Busca">
    </NjSearch>

    <h2>NjSearch Contains + Fuzzy</h2>
    <NjSearch SearchFuntion="(p, search)=>
                            p.Name.Contains(search)
                            || SearchFilterAlgorithms.IsFuzzyMatch(p.Name, search)"
              SourceData="@Source"
              DynamicSearch="true"
              TSearchObject="ProductSample"
              DisplayFunction="@((p)=>$"{p.Name} - {p.Price}")"
              Placeholder="Busca">
    </NjSearch>

    <h2>NjSearch Contains + LevenshteinDistance + Fuzzy</h2>
    <NjSearch SearchFuntion="(p, search)=>
        p.Name.Contains(search)
        || SearchFilterAlgorithms.IsFuzzyMatch(p.Name, search)
        || SearchFilterAlgorithms.LevenshteinDistance(p.Name, search) <= MaxAllowedDistance(search)"
        SourceData="@Source"
        DynamicSearch="true"
        TSearchObject="ProductSample"
        DisplayFunction="@((p)=>$"{p.Name} - {p.Price}")"
        Placeholder="Busca">
    </NjSearch>
</div>

```

---
Enjoy.

