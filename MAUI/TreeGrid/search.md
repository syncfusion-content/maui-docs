---
layout: post
title: Search in .NET MAUI Tree Grid | Syncfusion®
description: Search .NET MAUI Tree Grid data with built-in or programmatic search, highlighting, filtering, and scope options.
platform: MAUI
control: SfTreeGrid
documentation: ug
keywords : maui tree grid, maui treegrid, maui grid, grid maui, .net maui treegrid, .net maui tree grid search, maui treegrid search, treegrid search toolbar
---

# Search in .NET MAUI Tree Grid

The [SfTreeGrid](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html) control allows you to search the data displayed within the tree grid. You can search the data using the built-in search UI or programmatically.

N> The `syncfusion` prefix used in the XAML samples refers to `xmlns:syncfusion="clr-namespace:Syncfusion.Maui.TreeGrid;assembly=Syncfusion.Maui.TreeGrid"`.

## UI Searching

The `SfTreeGrid` allows you to enable searching support by setting the [AllowSearching]() property to `true`. The default value is `false`. By enabling this property, the built-in search UI is displayed above the TreeGrid, allowing users to search the data.

{% tabs %}
{% highlight xaml tabtitle="xaml" %}
<ContentPage.BindingContext>
    <local:EmployeeViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="ReportingPeople"
                       AllowSearching="True">
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% highlight c# tabtitle="C#" %}
EmployeeViewModel viewModel = new EmployeeViewModel();
SfTreeGrid treeGrid = new SfTreeGrid();
treeGrid.ItemsSource = viewModel.Employees;
treeGrid.ChildPropertyName = "ReportingPeople";
treeGrid.AllowSearching = true;
this.Content = treeGrid;
{% endhighlight %}
{% endtabs %}

The search is performed as the user types in the search bar. The text that matches in the cells is highlighted.

### Settings Option

The built-in search UI has a settings icon that offers options for searching: **Match Case**, the search type (**Contains**, **Starts With**, and **Ends With**), and **Filter Result**. You can hide this icon by setting the [TreeGridSearchToolbarView.ShowMoreOptions]() property to `false`. The default value is `true`.

{% tabs %}
{% highlight xaml tabtitle="xaml" %}
<ContentPage.Resources>
    <Style TargetType="syncfusion:TreeGridSearchToolbarView">
        <Setter Property="ShowMoreOptions" Value="False"/>
    </Style>
</ContentPage.Resources>

<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="ReportingPeople"
                       AllowSearching="True">
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% endtabs %}

### Navigation Between Search Results

The navigation icons in the built-in search bar allow users to move to the next or previous search result. You can change the visibility of the navigation icons using the [TreeGridSearchToolbarView.ShowNavigationButtons]() property. The default value is `true`.

{% tabs %}
{% highlight xaml tabtitle="xaml" %}
<ContentPage.Resources>
    <Style TargetType="syncfusion:TreeGridSearchToolbarView">
        <Setter Property="ShowNavigationButtons" Value="False"/>
    </Style>
</ContentPage.Resources>

<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="ReportingPeople"
                       AllowSearching="True">
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% endtabs %}

### Clear Search via UI

You can clear the search results by clicking the clear icon in the search bar. The clear icon is enabled only when the search bar contains text. You can hide the clear icon by setting the [TreeGridSearchToolbarView.ShowClearButton]() property to `false`. The default value is `true`.

{% tabs %}
{% highlight xaml tabtitle="xaml" %}
<ContentPage.Resources>
    <Style TargetType="syncfusion:TreeGridSearchToolbarView">
        <Setter Property="ShowClearButton" Value="False"/>
    </Style>
</ContentPage.Resources>

<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="ReportingPeople"
                       AllowSearching="True">
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% endtabs %}

### Appearance

#### Customize the SearchToolbarView

You can customize the `TreeGridSearchToolbarView` using the following `TreeGridStyle` properties:

* [SearchToolbarStroke](): Sets the border color of the search toolbar.
* [SearchToolbarStrokeThickness](): Sets the border thickness of the search toolbar. The default value is `1`.
* [SearchToolbarBackground](): Sets the background color of the search toolbar.

{% tabs %}
{% highlight xaml %}
<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="ReportingPeople"
                       AllowSearching="True">
    <syncfusion:SfTreeGrid.DefaultStyle>
        <syncfusion:TreeGridStyle SearchToolbarBackground="Yellow"
                                  SearchToolbarStroke="Brown"
                                  SearchToolbarStrokeThickness="2"/>
    </syncfusion:SfTreeGrid.DefaultStyle>
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% highlight c# %}
SfTreeGrid treeGrid = new SfTreeGrid();
EmployeeViewModel viewModel = new EmployeeViewModel();
treeGrid.ItemsSource = viewModel.Employees;
treeGrid.ChildPropertyName = "ReportingPeople";
treeGrid.AllowSearching = true;

treeGrid.DefaultStyle.SearchToolbarBackground = Colors.Yellow;
treeGrid.DefaultStyle.SearchToolbarStroke = Colors.Brown;
treeGrid.DefaultStyle.SearchToolbarStrokeThickness = 2;

this.Content = treeGrid;
{% endhighlight %}
{% endtabs %}

#### Customize the Search bar

You can customize the search bar using the following `TreeGridStyle` properties:

* [SearchBarBackground](): Sets the background color of the search bar. This is applied on the Windows and macOS platforms.
* [SearchBarTextColor](): Sets the text color of the search bar.
* [SearchBarTextFontSize](): Sets the font size of the search bar text. The default value is `14`.
* [SearchBarTextFontFamily](): Sets the font family of the search bar text.
* [SearchBarTextFontAttributes](): Sets the font attributes of the search bar text.

{% tabs %}
{% highlight xaml %}
<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="ReportingPeople"
                       AllowSearching="True">
    <syncfusion:SfTreeGrid.DefaultStyle>
        <syncfusion:TreeGridStyle SearchBarTextColor="Blue"
                                  SearchBarBackground="Yellow"
                                  SearchBarTextFontAttributes="Bold"
                                  SearchBarTextFontSize="18"
                                  SearchBarTextFontFamily="Roboto"/>
    </syncfusion:SfTreeGrid.DefaultStyle>
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% highlight c# %}
SfTreeGrid treeGrid = new SfTreeGrid();
EmployeeViewModel viewModel = new EmployeeViewModel();
treeGrid.ItemsSource = viewModel.Employees;
treeGrid.ChildPropertyName = "ReportingPeople";
treeGrid.AllowSearching = true;

treeGrid.DefaultStyle.SearchBarTextColor = Colors.Blue;
treeGrid.DefaultStyle.SearchBarBackground = Colors.Yellow;
treeGrid.DefaultStyle.SearchBarTextFontAttributes = FontAttributes.Bold;
treeGrid.DefaultStyle.SearchBarTextFontSize = 18;
treeGrid.DefaultStyle.SearchBarTextFontFamily = "Roboto";

this.Content = treeGrid;
{% endhighlight %}
{% endtabs %}

## Programmatic Searching

The `SfTreeGrid` allows you to search the data using the [SearchController.Search]() method. The search highlights the matched text in the cells. Passing an empty string clears the search.

{% tabs %}
{% highlight xaml %}
<Entry x:Name="entry" Placeholder="Search" />
<Button Text="Search" Clicked="OnSearchClicked" />

<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="ReportingPeople" />
{% endhighlight %}
{% highlight c# %}
private void OnSearchClicked(object sender, EventArgs e)
{
    this.treeGrid.SearchController.Search(entry.Text);
}
{% endhighlight %}
{% endtabs %}

N> `SearchController.SearchText` is also a bindable property. Setting it triggers the search with the new text.

### Filtering

Filtering can be enabled for the search results by setting the [SearchController.AllowFiltering]() property to `true`. When enabled, only the records that match the search text are displayed. The default value is `false`.

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController.AllowFiltering = true;
this.treeGrid.SearchController.Search(entry.Text);
{% endhighlight %}
{% endtabs %}

N> When `AllowFiltering` is `true`, the search controller sets the `Filter` of the [View](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html#Syncfusion_Maui_TreeGrid_SfTreeGrid_View). Setting it back to `false`, or clearing the search, removes this filter. Verification Required – combination with a filter that you apply to the `View` yourself is not verified.

### Case-sensitive Search

You can search the data with case-sensitivity by setting the [SearchController.AllowCaseSensitive]() property to `true`. The default value is `false`.

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController.AllowCaseSensitive = true;
{% endhighlight %}
{% endtabs %}

### Search with Pattern Matching

You can customize the type of search for the `SearchController` by using the [SearchType]() property. The available search types in the [TreeGridSearchType]() enum are `StartsWith`, `Contains`, and `EndsWith`. The default value is `Contains`. The following code snippet demonstrates how to set the search type to `StartsWith`.

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController.SearchType = TreeGridSearchType.StartsWith;
{% endhighlight %}
{% endtabs %}

### Search Scope

Since the TreeGrid displays hierarchical data, you can restrict the search to root nodes or child nodes by using the [SearchScope]() property. The default value is `Both`. When the value is changed while a search text is present, the search is applied again.

| [TreeGridSearchScope]() | Description |
|---|---|
| `Both` | The search is applied to both the root nodes and the child nodes. |
| `RootNodes` | The search is applied only to the root nodes. |
| `ChildNodes` | The search is applied only to the child nodes. |

{% tabs %}
{% highlight xaml %}
<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="ReportingPeople">
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% highlight c# %}
// Search only in the root nodes.
this.treeGrid.SearchController.SearchScope = TreeGridSearchScope.RootNodes;
this.treeGrid.SearchController.Search("Anna");
{% endhighlight %}
{% endtabs %}

### Highlighting the Search Text

The matched text is highlighted by default. You can turn the highlighting off by setting the [SearchController.CanHighlightSearchText]() property to `false`. The default value is `true`. Setting it to `false` clears the current highlighting, and setting it to `true` applies the highlighting again for the current search text.

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController.CanHighlightSearchText = false;
{% endhighlight %}
{% endtabs %}

N> The built-in search UI enables the highlighting when text is entered, and disables it when the search is cleared using the clear icon.

### Navigating Cells Based on Search Text

The `SfTreeGrid` allows navigation between search results programmatically using the [SearchController.FindNext]() and [SearchController.FindPrevious]() methods. Both methods return `true` when a matching cell is found, scroll the matched cell into view, and highlight it with the highlight colors of the current result.

{% tabs %}
{% highlight c# %}
bool isFound = this.treeGrid.SearchController.FindNext("SearchText");
isFound = this.treeGrid.SearchController.FindPrevious("SearchText");
{% endhighlight %}
{% endtabs %}

The row and column index of the cell that matches the search text is available in the [SearchController.CurrentRowColumnIndex]() property. Its value is `(-1, -1)` when no cell is navigated.

{% tabs %}
{% highlight c# %}
if (this.treeGrid.SearchController.FindNext("SearchText"))
{
    var index = this.treeGrid.SearchController.CurrentRowColumnIndex;
    Debug.WriteLine($"Row: {index.RowIndex}, Column: {index.ColumnIndex}");
}
{% endhighlight %}
{% endtabs %}

### Clear Search Programmatically

You can clear the search by using the [SearchController.ClearSearch]() method. It clears the highlighting, resets the `SearchText` and `CurrentRowColumnIndex`, and removes the search filter when `AllowFiltering` is enabled.

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController.ClearSearch();
{% endhighlight %}
{% endtabs %}

## Customize the Appearance of Highlight Text

You can customize the appearance of the searched text by using the [SearchTextColor](), [SearchTextBackground](), [SearchHighlightTextColor](), and [SearchHighlightTextBackground]() properties.

* `SearchTextColor` and `SearchTextBackground` are applied to all the matched text.
* `SearchHighlightTextColor` and `SearchHighlightTextBackground` are applied to the current search result, that is, the cell that is navigated using `FindNext` or `FindPrevious`.

{% tabs %}
{% highlight xaml %}
<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="ReportingPeople"
                       AllowSearching="True">
    <syncfusion:SfTreeGrid.DefaultStyle>
        <syncfusion:TreeGridStyle SearchTextColor="Black"
                                  SearchTextBackground="LightBlue"
                                  SearchHighlightTextColor="Black"
                                  SearchHighlightTextBackground="LightGreen"/>
    </syncfusion:SfTreeGrid.DefaultStyle>
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% highlight c# %}
treeGrid.DefaultStyle.SearchTextColor = Colors.Black;
treeGrid.DefaultStyle.SearchTextBackground = Colors.LightBlue;
treeGrid.DefaultStyle.SearchHighlightTextColor = Colors.Black;
treeGrid.DefaultStyle.SearchHighlightTextBackground = Colors.LightGreen;
{% endhighlight %}
{% endtabs %}

## Search Customization

The `SfTreeGrid` processes search operations in the [TreeGridSearchController]() class. You can change the default search behaviors by creating a custom class that derives from `TreeGridSearchController` and setting it to the [SfTreeGrid.SearchController]() property.

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController = new CustomTreeGridSearchController(this.treeGrid);

public class CustomTreeGridSearchController : TreeGridSearchController
{
    public CustomTreeGridSearchController(SfTreeGrid treeGrid)
        : base(treeGrid)
    {
    }
}
{% endhighlight %}
{% endtabs %}

The following members can be overridden in a derived class:

| Member | Description |
|---|---|
| `Search(string text)` | Initiates the search operation. |
| `ClearSearch()` | Clears the search highlighting and the search filter. |
| `FindNext(string text)` | Finds and highlights the next matching cell. |
| `FindPrevious(string text)` | Finds and highlights the previous matching cell. |
| `SearchRow(TreeGridDataRowBase row)` | Searches the cells in the row. Protected internal virtual. |
| `SearchCell(TreeGridDataColumnBase column, object? record, bool applySearchHighlightBrush)` | Searches the cell and applies the highlighting when it matches. Protected internal virtual. |
| `ApplySpan(TreeGridDataColumnBase column, object? data, bool applySearchHighlightBrush, SfTreeGridLabel label)` | Applies the highlighted spans on the cell label. Protected virtual. |
| `ClearSearchRow(TreeGridDataRowBase row)` | Clears the highlighting in the cells of the row. Protected internal virtual. |
| `ClearSearchCell(TreeGridDataColumnBase column, object? record)` | Clears the highlighting in the cell. Protected internal virtual. |

### Search Only a Specific Column

You can search only a specific column by overriding the [SearchCell]() method of the `TreeGridSearchController`. In the `SearchCell` method, you can perform a search for the column you want based on the `MappingName`.

In the following code snippet, all columns except the `Name` column are excluded from the highlighting.

{% tabs %}
{% highlight c# %}
public class CustomTreeGridSearchController : TreeGridSearchController
{
    public CustomTreeGridSearchController(SfTreeGrid treeGrid) : base(treeGrid)
    {
    }

    protected override bool SearchCell(TreeGridDataColumnBase column, object? record, bool applySearchHighlightBrush)
    {
        if (column.TreeGridColumn?.MappingName == "Name")
            return base.SearchCell(column, record, applySearchHighlightBrush);

        return false;
    }
}
{% endhighlight %}
{% endtabs %}

N> Overriding `SearchCell` changes only the cell highlighting. `FindNext`, `FindPrevious`, `GetSearchRecords`, and the filtering use their own matching logic over all the visible columns that have a `MappingName`. Verification Required – restricting those operations to a single column through a derived class is not verified.

## Obtain the Search Records

You can get the matched records by using the [GetSearchRecords]() method of the `TreeGridSearchController`. This method returns a `List<TreeGridSearchCellInfo>`. It returns an empty list when the `SearchText` is empty. Each [TreeGridSearchCellInfo]() provides the following properties:

| Property | Type | Description |
|---|---|---|
| [Record]() | `object?` | The data object that is associated with the matched row. |
| [ColumnCollection]() | `List<TreeGridColumn>` | The columns in the row that match the search text. |

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController.Search("Anna");
var records = this.treeGrid.SearchController.GetSearchRecords();

foreach (var info in records)
{
    var columns = string.Join(", ", info.ColumnCollection.Select(c => c.MappingName));
    Debug.WriteLine($"{info.Record} matched in: {columns}");
}
{% endhighlight %}
{% endtabs %}
