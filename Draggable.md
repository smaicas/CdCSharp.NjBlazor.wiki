# 🌟 Feature: `Draggable`

Component to add dragging event handling. 
It declares 1 component `NjDraggable`

*Class glossary can be found in the [website](https://cdcsharp.github.io/)*
*You always can [Extend Nj Blazor Components](https://github.com/smaicas/CdCSharp.NjBlazor/wiki/Extend-NjBlazor-Components)*

## 🔧 Usage

Parameters **OnDragStart, OnDrag, OnDragEnds, OnMouseLeave** can be specified.

### Basic Example

```razor

<NjDraggable OnDragStart="DragStart" OnDrag="Drag" OnDragEnds="DragEnds" OnMouseLeave="MouseLeave">
    <div style="width:500px; height:500px; background-color:#666666"></div>

</NjDraggable>

@TestText

@code {
    private string TestText { get; set; } = string.Empty;

    private void DragStart(MouseEventArgs args){
        TestText = "DragStart";
    }
    private void Drag(MouseEventArgs args)
    {
        TestText = "Drag";
    }
    private void DragEnds(MouseEventArgs args)
    {
        TestText = "DragEnds";
    }
    private void MouseLeave(MouseEventArgs args)
    {
        TestText = "MouseLeave";
    }
}

```

---
Enjoy.