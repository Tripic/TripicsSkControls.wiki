
# Overview
## TSKList is a flexible, high-performance list/grid control for .NET MAUI, rendered with SkiaSharp.
## It supports custom columns, inline controls (like up/down arrows), toolbar actions, and multiple display/color modes.
## Designed for advanced UI scenarios where standard MAUI controls are not enough.
---
Key Features
### •	Custom Columns: Define columns with headers, data bindings, and types.
### •	Inline Controls: Add controls (e.g., up/down arrows, buttons) inside cells.
### •	Toolbar Controls: Add a customizable toolbar with actions (edit, delete, add, etc.).
### •	Multiple Display Modes: Show data as text, checkboxes, radio buttons, or status circles.
### •	Color Modes: Single color, alternating row colors, or status-based coloring.
### •	Card Mode: Render the list inside a card with custom bounding box and height.
### •	Full SkiaSharp Rendering: Fast, pixel-perfect drawing and easy customization.
---
**Basic Usage**
`var columns = new List<TSKList.TSKListColumn>
{
    new() { Header = "Id", Binding = "Id", DataType = typeof(int) },
    new() { Header = "Name", Binding = "Name", DataType = typeof(string) },
    new() { Header = "Active", Binding = "Active", DataType = typeof(bool) }
};

var items = new List<IList<object>>
{
    new List<object> { 1, "Alice", true },
    new List<object> { 2, "Bob", false }
};

var tskList = new TSKList
{
    Columns = columns,
    ListColumnNames = new List<string> { "User ID", "Full Name", "Is Active?" },
    ListItemsSource = items,
    DisplayMode = TSKList.DataDisplayMode.CheckBoxes,
    ListColorMode = TSKList.ColorMode.AlternatingColors,
    PrimaryColor = Colors.White,
    SecondaryColor = Colors.LightGray
};`
## Column and Control Customization
### Inline Controls Example
`new TSKList.TSKListColumn
{
    Header = "Up",
    Binding = "Up",
    DataType = typeof(object),
    InlineControlsAfter = new TSKList.TSKInlineControl
    {
        Control = TSKList.Controls.Up,
        tabTextColor = Colors.Purple,
        tabBackgroundColor = Colors.Transparent
    }
}`

### Toolbar Controls Example
`tskList.ToolBarControls = new List<TSKList.TSKToolbarControl>
{
    new() { Control = TSKList.Controls.Edit, tabBackgroundColor = Colors.Blue, tabTextColor = Colors.White },
    new() { Control = TSKList.Controls.Delete, tabBackgroundColor = Colors.Red, tabTextColor = Colors.White }
};

tskList.ToolbarCommands = new Dictionary<TSKList.Controls, ICommand>
{
    { TSKList.Controls.Edit, new Command(() => /* edit logic */) },
    { TSKList.Controls.Delete, new Command(() => /* delete logic */) }
};
Display Modes
•	TextOnly: Standard text display.
•	CheckBoxes: Boolean values as checkboxes.
•	RadioButtons: Boolean values as radio buttons.
•	CircleIndicators: Boolean values as colored circles.
Color Modes
•	SingleColor: All rows use PrimaryColor.
•	AlternatingColors: Alternates between PrimaryColor and SecondaryColor.
•	StatusColors: Uses GoodColor, WarningColor, or DangerColor based on StatusSelector.
---
Card Mode
Set IsInCard = true and provide a ContentBoundingBox to render the list inside a card layout.
---
Extending and Customizing
•	Add new controls: Extend the Controls enum and handle drawing in DrawInlineControl.
•	Custom row status: Set StatusSelector to a function that returns "Good", "Warning", or "Danger" for each row.
•	Custom drawing: Override DrawControl for advanced scenarios.
---
Tips
•	Use InvalidateSurface() to force a redraw after changing data or appearance.
•	Use OnMeasure to control the default size of the control.
•	For best performance, keep your data and column definitions in sync.
---
Related Classes
•	TSKListColumn: Defines a column (header, binding, type, inline controls).
•	TSKInlineControl: Represents a control rendered inside a cell.
•	TSKToolbarControl: Represents a toolbar button.
•	TSKListCell: Internal class for cell value/type/binding.`