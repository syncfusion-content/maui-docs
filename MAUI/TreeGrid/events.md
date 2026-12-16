---
layout: post
title: Grid Events in .NET MAUI Tree Grid | Syncfusion®
description: Learn how to handle events and listen for cell value changes in Syncfusion® .NET MAUI Tree Grid to respond to user interactions and data updates.
platform: MAUI
control: SfTreeGrid
documentation: UG
keywords : maui tree grid, maui treegrid, maui grid, grid maui, maui gridview, grid in maui, .net maui treegrid, .net maui grid, .net grid maui, .net maui grid events, maui grid events
appliesto: UI Component Suite, Grid SDK
---

# Grid Events in .NET MAUI Tree Grid

## CellValueChanged event

The [SfTreeGrid.CellValueChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html#Syncfusion_Maui_TreeGrid_SfTreeGrid_CellValueChanged) event is triggered when a cell's value is edited and committed in a `TreeGridTextColumn`, `TreeGridNumericColumn`, `TreeGridDateColumn`, `TreeGridComboBoxColumn`, or `TreeGridCheckBoxColumn`. It also occurs on direct interaction, such as a check box toggle.

The event handler receives a [TreeGridCurrentCellValueChangedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.TreeGridCurrentCellValueChangedEventArgs.html) parameter with the following properties:

* `TreeGridColumn`: Gets the `TreeGridColumn` that contains the cell whose value changed.
* `RowColumnIndex`: Gets the `RowColumnIndex` of the cell whose value changed.
* `RowData`: Gets the data object of the row that contains the cell.
* `OldValue`: Gets the value of the cell before the change.
* `NewValue`: Gets the new value to be committed.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}
<ContentPage.BindingContext>
    <local:EmployeeInfoViewModel x:Name = "viewModel" />
</ContentPage.BindingContext>

<syncfusion:SfTreeGrid x:Name = "treeGrid"
                       CellValueChanged = "treeGrid_CellValueChanged"
                       ItemsSource = "{Binding PersonDetails}" 
                       ChildPropertyName = "Children" />
{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" %}
SfTreeGrid treeGrid = new SfTreeGrid();
EmployeeViewModel viewModel = new EmployeeViewModel();
treeGrid.ItemsSource = viewModel.PersonDetails;
treeGrid.ChildPropertyName = "Children";
treeGrid.CellValueChanged += treeGrid_CellValueChanged;
this.Content = treeGrid;
{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" %}
private void treeGrid_CellValueChanged(object sender, TreeGridCurrentCellValueChangedEventArgs e)
{
    var column = e.TreeGridColumn;
    var oldValue = e.OldValue;
    var newValue = e.NewValue;
    var rowColumnIndex = e.RowColumnIndex;
    var rowData = e.RowData;

    System.Diagnostics.Debug.WriteLine($"{column?.MappingName}: {oldValue} -> {newValue}");
}
{% endhighlight %}
{% endtabs %}

## CurrentCellDropDownSelectionChanged event

The [SfTreeGrid.CurrentCellDropDownSelectionChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html#Syncfusion_Maui_TreeGrid_SfTreeGrid_CurrentCellDropDownSelectionChanged) event occurs when the selected item changes in the drop-down of a `TreeGridComboBoxColumn` and `TreeGridPickerColumn`.

The event handler receives a `CurrentCellDropDownSelectionChangedEventArgs` parameter with the following properties:

* `SelectedItem`: Gets the item selected in the drop-down.
* `SelectedIndex`: Gets the index of the selected item in the drop-down.
* `RowColumnIndex`: Gets the `RowColumnIndex` of the cell whose drop-down selection changed.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}
<syncfusion:SfTreeGrid x:Name = "treeGrid"
                       CurrentCellDropDownSelectionChanged = "treeGrid_CurrentCellDropDownSelectionChanged"
                       ItemsSource = "{Binding PersonDetails}"
                       ChildPropertyName = "Children" />
{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" %}
SfTreeGrid treeGrid = new SfTreeGrid();
EmployeeViewModel viewModel = new EmployeeViewModel();
treeGrid.ItemsSource = viewModel.PersonDetails;
treeGrid.ChildPropertyName = "Children";
treeGrid.CurrentCellDropDownSelectionChanged += treeGrid_CurrentCellDropDownSelectionChanged;
this.Content = treeGrid;
{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" %}
private void treeGrid_CurrentCellDropDownSelectionChanged(object sender, CurrentCellDropDownSelectionChangedEventArgs e)
{
    var selectedItem = e.SelectedItem;
    var selectedIndex = e.SelectedIndex;
    var rowColumnIndex = e.RowColumnIndex;

    System.Diagnostics.Debug.WriteLine($"RowColumnIndex: {rowColumnIndex}, SelectedIndex: {selectedIndex}, SelectedItem: {selectedItem}");
}
{% endhighlight %}
{% endtabs %}

## TreeGridLoaded

This event is triggered once all components in the `SfTreeGrid` have been initialized and rendered.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}
<syncfusion:SfTreeGrid x:Name = "treeGrid"
                       TreeGridLoaded = "treeGrid_TreeGridLoaded"
                       ItemsSource = "{Binding EmployeeCollection}" 
                       ChildPropertyName = "Children" />
{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}
SfTreeGrid treeGrid = new SfTreeGrid();
EmployeeViewModel viewModel = new EmployeeViewModel();
treeGrid.ItemsSource = viewModel.EmployeeCollection;
treeGrid.ChildPropertyName = "Children";
treeGrid.TreeGridLoaded += treeGrid_TreeGridLoaded;
this.Content = treeGrid;
{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" %}
private void treeGrid_TreeGridLoaded(object? sender, EventArgs e)
{

}
{% endhighlight %}
{% endtabs %}