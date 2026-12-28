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


## UI Searching

The `SfTreeGrid` allows you to enable searching support by setting the [AllowSearching](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html#Syncfusion_Maui_TreeGrid_SfTreeGrid_AllowSearching) property to `true`. The default value is `false`. By enabling this property, the built-in search UI is displayed above the TreeGrid, allowing users to search the data.

{% tabs %}
{% highlight xaml tabtitle="xaml" %}
<ContentPage.BindingContext>
    <local:EmployeeViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="Children"
                       AllowSearching="True">
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% highlight c# tabtitle="C#" %}
EmployeeViewModel viewModel = new EmployeeViewModel();
SfTreeGrid treeGrid = new SfTreeGrid();
treeGrid.ItemsSource = viewModel.Employees;
treeGrid.ChildPropertyName = "Children";
treeGrid.AllowSearching = true;
this.Content = treeGrid;
{% endhighlight %}
{% endtabs %}

<img alt="UI searching" src="Images\search\maui-treegrid-built-in-searchUI.png" width="404"/>

The search is performed as the user types in the search bar. The text that matches in the cells is highlighted.

### Settings Option

The built-in search UI has a settings icon that offers options for searching: **Match Case**, the search type (**Contains**, **Starts With**, and **Ends With**), and **Filter Result**. You can hide this icon by setting the [TreeGridSearchToolbarView.ShowMoreOptions](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchToolbarView.html#Syncfusion_Maui_TreeGrid_TreeGridSearchToolbarView_ShowMoreOptions) property to `false`. The default value is `true`.

{% tabs %}
{% highlight xaml tabtitle="xaml" %}
<ContentPage.Resources>
    <Style TargetType="syncfusion:TreeGridSearchToolbarView">
        <Setter Property="ShowMoreOptions" Value="False"/>
    </Style>
</ContentPage.Resources>

<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="Children"
                       AllowSearching="True">
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% endtabs %}

### Navigation Between Search Results

The navigation icons in the built-in search bar allow users to move to the next or previous search result. You can change the visibility of the navigation icons using the [TreeGridSearchToolbarView.ShowNavigationButtons](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchToolbarView.html#Syncfusion_Maui_TreeGrid_TreeGridSearchToolbarView_ShowNavigationButtons) property. The default value is `true`.

{% tabs %}
{% highlight xaml tabtitle="xaml" %}
<ContentPage.Resources>
    <Style TargetType="syncfusion:TreeGridSearchToolbarView">
        <Setter Property="ShowNavigationButtons" Value="False"/>
    </Style>
</ContentPage.Resources>

<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="Children"
                       AllowSearching="True">
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% endtabs %}

### Clear Search via UI

You can clear the search results by clicking the clear icon in the search bar. The clear icon is enabled only when the search bar contains text. You can hide the clear icon by setting the [TreeGridSearchToolbarView.ShowClearButton](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchToolbarView.html#Syncfusion_Maui_TreeGrid_TreeGridSearchToolbarView_ShowClearButton) property to `false`. The default value is `true`.

{% tabs %}
{% highlight xaml tabtitle="xaml" %}
<ContentPage.Resources>
    <Style TargetType="syncfusion:TreeGridSearchToolbarView">
        <Setter Property="ShowClearButton" Value="False"/>
    </Style>
</ContentPage.Resources>

<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="Children"
                       AllowSearching="True">
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% endtabs %}

### Appearance

#### Customize the SearchToolbarView

You can customize the `TreeGridSearchToolbarView` using the following `TreeGridStyle` properties:

* [SearchToolbarStroke](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridStyle.html#Syncfusion_Maui_TreeGrid_TreeGridStyle_SearchToolbarStroke): Sets the border color of the search toolbar.
* [SearchToolbarStrokeThickness](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridStyle.html#Syncfusion_Maui_TreeGrid_TreeGridStyle_SearchToolbarStrokeThickness): Sets the border thickness of the search toolbar. The default value is `1`.
* [SearchToolbarBackground](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridStyle.html#Syncfusion_Maui_TreeGrid_TreeGridStyle_SearchToolbarBackground): Sets the background color of the search toolbar.

{% tabs %}
{% highlight xaml %}
<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="Children"
                       AllowSearching="True">
    <syncfusion:SfTreeGrid.DefaultStyle>
        <syncfusion:TreeGridStyle SearchToolbarBackground="LightBlue"
                                  SearchToolbarStroke="Purple"
                                  SearchToolbarStrokeThickness="2"/>
    </syncfusion:SfTreeGrid.DefaultStyle>
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% highlight c# %}
SfTreeGrid treeGrid = new SfTreeGrid();
EmployeeViewModel viewModel = new EmployeeViewModel();
treeGrid.ItemsSource = viewModel.Employees;
treeGrid.ChildPropertyName = "Children";
treeGrid.AllowSearching = true;

treeGrid.DefaultStyle.SearchToolbarBackground = Colors.LightBlue;
treeGrid.DefaultStyle.SearchToolbarStroke = Colors.Purple;
treeGrid.DefaultStyle.SearchToolbarStrokeThickness = 2;

this.Content = treeGrid;
{% endhighlight %}
{% endtabs %}

#### Customize the Search bar

You can customize the search bar using the following `TreeGridStyle` properties:

* [SearchBarBackground](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridStyle.html#Syncfusion_Maui_TreeGrid_TreeGridStyle_SearchBarBackground): Sets the background color of the search bar. This is applied on the Windows and macOS platforms.
* [SearchBarTextColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridStyle.html#Syncfusion_Maui_TreeGrid_TreeGridStyle_SearchBarTextColor): Sets the text color of the search bar.
* [SearchBarTextFontSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridStyle.html#Syncfusion_Maui_TreeGrid_TreeGridStyle_SearchBarTextFontSize): Sets the font size of the search bar text. The default value is `14`.
* [SearchBarTextFontFamily](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridStyle.html#Syncfusion_Maui_TreeGrid_TreeGridStyle_SearchBarTextFontFamily): Sets the font family of the search bar text.
* [SearchBarTextFontAttributes](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridStyle.html#Syncfusion_Maui_TreeGrid_TreeGridStyle_SearchBarTextFontAttributes): Sets the font attributes of the search bar text.

{% tabs %}
{% highlight xaml %}
<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="Children"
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
treeGrid.ChildPropertyName = "Children";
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

The `SfTreeGrid` allows you to search the data using the [SearchController.Search](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchController.html#Syncfusion_Maui_TreeGrid_TreeGridSearchController_Search_System_String_) method. The search highlights the matched text in the cells. Passing an empty string clears the search.

{% tabs %}
{% highlight xaml %}
<Entry x:Name="entry" Placeholder="Search" />
<Button Text="Search" Clicked="OnSearchClicked" />

<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="Children" />
{% endhighlight %}
{% highlight c# %}
private void OnSearchClicked(object sender, EventArgs e)
{
    this.treeGrid.SearchController.Search(entry.Text);
}
{% endhighlight %}
{% endtabs %}

<img alt="programmatic searching" src="Images\search\maui-treegrid-search.png" width="404"/>

### Filtering

Filtering can be enabled for the search results by setting the [SearchController.AllowFiltering](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchController.html#Syncfusion_Maui_TreeGrid_TreeGridSearchController_AllowFiltering) property to `true`. When enabled, only the records that match the search text are displayed. The default value is `false`.

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController.AllowFiltering = true;
this.treeGrid.SearchController.Search(entry.Text);
{% endhighlight %}
{% endtabs %}

<img alt="search filtering" src="Images/search/maui-treegrid-search-filtering.png" width="404"/>

### Case-sensitive Search

You can search the data with case-sensitivity by setting the [SearchController.AllowCaseSensitive](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchController.html#Syncfusion_Maui_TreeGrid_TreeGridSearchController_AllowCaseSensitive) property to `true`. The default value is `false`.

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController.AllowCaseSensitive = true;
{% endhighlight %}
{% endtabs %}

### Search with Pattern Matching

You can customize the type of search for the `SearchController` by using the [SearchType](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchController.html#Syncfusion_Maui_TreeGrid_TreeGridSearchController_SearchType) property. The available search types in the [TreeGridSearchType](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchType.html) enum are `StartsWith`, `Contains`, and `EndsWith`. The default value is `Contains`. The following code snippet demonstrates how to set the search type to `StartsWith`.

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController.SearchType = TreeGridSearchType.StartsWith;
{% endhighlight %}
{% endtabs %}

### Search Scope

Since the TreeGrid displays hierarchical data, you can restrict the search to root nodes or child nodes by using the [SearchScope](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchController.html#Syncfusion_Maui_TreeGrid_TreeGridSearchController_SearchScope) property. The default value is `Both`. When the value is changed while a search text is present, the search is applied again.

| TreeGridSearchScope | Description |
|---|---|
| `Both` | The search is applied to both the root nodes and the child nodes. |
| `RootNodes` | The search is applied only to the root nodes. |
| `ChildNodes` | The search is applied only to the child nodes. |

{% tabs %}
{% highlight xaml %}
<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="Children">
</syncfusion:SfTreeGrid>
{% endhighlight %}
{% highlight c# %}
// Search only in the root nodes.
this.treeGrid.SearchController.SearchScope = TreeGridSearchScope.RootNodes;
this.treeGrid.SearchController.Search("Anna");
{% endhighlight %}
{% endtabs %}

### Highlighting the Search Text

The matched text is highlighted by default. You can turn the highlighting off by setting the [SearchController.CanHighlightSearchText](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchController.html#Syncfusion_Maui_TreeGrid_TreeGridSearchController_CanHighlightSearchText) property to `false`. The default value is `true`. Setting it to `false` clears the current highlighting, and setting it to `true` applies the highlighting again for the current search text.

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController.CanHighlightSearchText = false;
{% endhighlight %}
{% endtabs %}

N> The built-in search UI enables the highlighting when text is entered, and disables it when the search is cleared using the clear icon.

### Navigating Cells Based on Search Text

The `SfTreeGrid` allows navigation between search results programmatically using the [SearchController.FindNext](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchController.html#Syncfusion_Maui_TreeGrid_TreeGridSearchController_FindNext_System_String_) and [SearchController.FindPrevious](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchController.html#Syncfusion_Maui_TreeGrid_TreeGridSearchController_FindPrevious_System_String_) methods. Both methods return `true` when a matching cell is found, scroll the matched cell into view, and highlight it with the highlight colors of the current result.

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController.FindNext(entry.Text);
this.treeGrid.SearchController.FindPrevious(entry.Text);
{% endhighlight %}
{% endtabs %}

<img alt="search navigation" src="Images/search/maui-treegrid-searchtext-navigate.png" width="404"/>

### Clear Search Programmatically

You can clear the search by using the [SearchController.ClearSearch](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchController.html#Syncfusion_Maui_TreeGrid_TreeGridSearchController_ClearSearch) method. It clears the highlighting, resets the `SearchText` and `CurrentRowColumnIndex`, and removes the search filter when `AllowFiltering` is enabled.

{% tabs %}
{% highlight c# %}
this.treeGrid.SearchController.ClearSearch();
{% endhighlight %}
{% endtabs %}

## Customize the Appearance of Highlight Text

You can customize the appearance of the searched text by using the [SearchTextColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridStyle.html#Syncfusion_Maui_TreeGrid_TreeGridStyle_SearchTextColor), [SearchTextBackground](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridStyle.html#Syncfusion_Maui_TreeGrid_TreeGridStyle_SearchTextBackground), [SearchHighlightTextColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridStyle.html#Syncfusion_Maui_TreeGrid_TreeGridStyle_SearchHighlightTextColor), and [SearchHighlightTextBackground](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridStyle.html#Syncfusion_Maui_TreeGrid_TreeGridStyle_SearchHighlightTextBackground) properties.

* `SearchTextColor` and `SearchTextBackground` are applied to all the matched text.
* `SearchHighlightTextColor` and `SearchHighlightTextBackground` are applied to the current search result, that is, the cell that is navigated using `FindNext` or `FindPrevious`.

{% tabs %}
{% highlight xaml %}
<syncfusion:SfTreeGrid x:Name="treeGrid"
                       ItemsSource="{Binding Employees}"
                       ChildPropertyName="Children"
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

The `SfTreeGrid` processes search operations in the [TreeGridSearchController](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchController.html) class. You can change the default search behaviors by creating a custom class that derives from `TreeGridSearchController` and setting it to the [SfTreeGrid.SearchController](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html#Syncfusion_Maui_TreeGrid_SfTreeGrid_SearchController) property.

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

### Search Only a Specific Column

You can search only a specific column by overriding the [SearchCell](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchController.html#Syncfusion_Maui_TreeGrid_TreeGridSearchController_SearchCell_Syncfusion_Maui_TreeGrid_TreeGridDataColumnBase_System_Object_System_Boolean_) method of the `TreeGridSearchController`. In the `SearchCell` method, you can perform a search for the column you want based on the `MappingName`.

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

<img alt="search specific column" src="Images/search/maui-treegrid-search-selected-column.png" width="404"/>

## Obtain the Search Records

You can get the matched records by using the [GetSearchRecords](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchController.html#Syncfusion_Maui_TreeGrid_TreeGridSearchController_GetSearchRecords) method of the `TreeGridSearchController`. This method returns a `List<TreeGridSearchCellInfo>`. It returns an empty list when the `SearchText` is empty. Each [TreeGridSearchCellInfo](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchCellInfo.html) provides the following properties:

| Property | Type | Description |
|---|---|---|
| [Record](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchCellInfo.html#Syncfusion_Maui_TreeGrid_TreeGridSearchCellInfo_Record) | `object?` | The data object that is associated with the matched row. |
| [ColumnCollection](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridSearchCellInfo.html#Syncfusion_Maui_TreeGrid_TreeGridSearchCellInfo_ColumnCollection) | `List<TreeGridColumn>` | The columns in the row that match the search text. |

{% tabs %}
{% highlight c# %}
var records = this.treeGrid.SearchController.GetSearchRecords();
{% endhighlight %}
{% endtabs %}
