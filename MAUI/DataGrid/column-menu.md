---
layout: post
title: Column Menu in .NET MAUI DataGrid | Syncfusion®
description: Learn how to display and customize the column menu in Syncfusion .NET MAUI DataGrid, including configuring menu items and user interactions.
platform: MAUI
control: SfDataGrid
documentation: ug
keywords: maui datagrid column menu, .net maui datagrid column menu, maui grid header column menu, maui datagrid column actions, header menu, column menu customization
appliesto: UI Component Suite, Grid SDK
---

# Column Menu in .NET MAUI DataGrid (SfDataGrid)

The [SfDataGrid](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataGrid.SfDataGrid.html) provides built-in support for displaying a column menu in column headers. The column menu helps users quickly access column-specific actions through a menu icon displayed in the header.

The column menu is based on the DataGrid context menu infrastructure and can be customized through properties, events, and menu items.

## Column Menu Properties

| Property | Description |
|-----------|-------------|
| [SfDataGrid.ShowColumnMenu]() | Gets or sets a value indicating whether the column menu is shown for all columns. |
| [DataGridColumn.ShowColumnMenu]() | Gets or sets a value indicating whether the column menu is shown for a specific column. |
| [SfDataGrid.ColumnMenuItems]() | Specifies the collection of menu items displayed in the column menu. |
| [DataGridStyle.ColumnMenuIconColor]() | Specifies the color of the column menu icon. |

## Enable column menu with custom menu items

You can enable the column menu for all columns in the DataGrid by setting the `ShowColumnMenu` property to `true`. Use the `SfDataGrid.ColumnMenuItems` collection to add custom menu items that should be displayed when the column menu is opened.

When the column menu is enabled, a menu icon is displayed in the headers of eligible columns. Tapping the icon opens the column menu popup and displays the custom menu items added through the `ColumnMenuItems` collection.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}
<syncfusion:SfDataGrid x:Name="dataGrid"
                       ItemsSource="{Binding Orders}"
                       ShowColumnMenu="True">
    <syncfusion:SfDataGrid.ColumnMenuItems>
        <syncfusion:MenuItemCollection>
            <syncfusion:MenuItem Text="Sort Ascending">
                <syncfusion:MenuItem.Icon>
                    <Label Text="&#xe791;"
                           FontFamily="MaterialAssets"
                           HorizontalTextAlignment="Center"
                           VerticalTextAlignment="Center"/>
                </syncfusion:MenuItem.Icon>
            </syncfusion:MenuItem>
            <syncfusion:MenuItem Text="Sort Descending">
                <syncfusion:MenuItem.Icon>
                    <Label Text="&#xe792;"
                           FontFamily="MaterialAssets"
                           HorizontalTextAlignment="Center"
                           VerticalTextAlignment="Center"/>
                </syncfusion:MenuItem.Icon>
            </syncfusion:MenuItem>
            <syncfusion:MenuItem Text="Clear Sorting">
                <syncfusion:MenuItem.Icon>
                    <Label Text="&#xe70e;"
                           FontFamily="MaterialAssets"
                           HorizontalTextAlignment="Center"
                           VerticalTextAlignment="Center"/>
                </syncfusion:MenuItem.Icon>
            </syncfusion:MenuItem>
            <syncfusion:MenuItem Text="Search">
                <syncfusion:MenuItem.Icon>
                    <Label Text="&#xe715;"
                           FontFamily="MaterialAssets"
                           HorizontalTextAlignment="Center"
                           VerticalTextAlignment="Center"/>
                </syncfusion:MenuItem.Icon>
            </syncfusion:MenuItem>
        </syncfusion:MenuItemCollection>
    </syncfusion:SfDataGrid.ColumnMenuItems>
</syncfusion:SfDataGrid>
{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" %}
SfDataGrid dataGrid = new SfDataGrid();
OrderInfoViewModel orderInfoViewModel = new OrderInfoViewModel();
dataGrid.ItemsSource = orderInfoViewModel.Orders;
dataGrid.ShowColumnMenu = true; // Enable column menu

// Create Column Menu Items
var columnMenuItems = new Syncfusion.Maui.DataGrid.MenuItemCollection
{
    new Syncfusion.Maui.DataGrid.MenuItem
    {
        Text = "Sort Ascending",
        Icon = new Label
        {
            Text = "\ue791",
            FontFamily = "MaterialAssets",
            HorizontalTextAlignment = TextAlignment.Center,
            VerticalTextAlignment = TextAlignment.Center
        }
    },
    new Syncfusion.Maui.DataGrid.MenuItem
    {
        Text = "Sort Descending",
        Icon = new Label
        {
            Text = "\ue792",
            FontFamily = "MaterialAssets",
            HorizontalTextAlignment = TextAlignment.Center,
            VerticalTextAlignment = TextAlignment.Center
        }
    },
    new Syncfusion.Maui.DataGrid.MenuItem
    {
        Text = "Clear Sorting",
        Icon = new Label
        {
            Text = "\ue70e",
            FontFamily = "MaterialAssets",
            HorizontalTextAlignment = TextAlignment.Center,
            VerticalTextAlignment = TextAlignment.Center
        }
    },
    new Syncfusion.Maui.DataGrid.MenuItem
    {
        Text = "Search",
        Icon = new Label
        {
            Text = "\ue715",
            FontFamily = "MaterialAssets",
            HorizontalTextAlignment = TextAlignment.Center,
            VerticalTextAlignment = TextAlignment.Center
        }
    }
};

dataGrid.ColumnMenuItems = columnMenuItems;
this.Content = dataGrid;
{% endhighlight %}
{% endtabs %}

<img src="Images/column-menu/datagrid-with-columnmenu.png" width="404" alt="DataGrid with Column Menu">

## Disable column menu for a specific column

By default, all columns inherit the value specified by the `SfDataGrid.ShowColumnMenu` property. You can override this behavior for individual columns by setting the `DataGridColumn.ShowColumnMenu` property.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}
<syncfusion:SfDataGrid x:Name="dataGrid"
                       ItemsSource="{Binding Orders}"
                       ShowColumnMenu="True"
                       AutoGenerateColumnsMode="None">

    <!-- Configure ColumnMenuItems Collection -->

    <syncfusion:SfDataGrid.Columns>
        <syncfusion:DataGridNumericColumn HeaderText="Order ID"
                                          MappingName="OrderID"
                                          ShowColumnMenu="False"/>
        <syncfusion:DataGridTextColumn HeaderText="Customer"
                                       MappingName="CustomerName"/>
        <syncfusion:DataGridTextColumn HeaderText="Ship City"
                                       MappingName="City"/>
        <syncfusion:DataGridTextColumn HeaderText="Ship Country"
                                       MappingName="Country"/>
    </syncfusion:SfDataGrid.Columns>

</syncfusion:SfDataGrid>
{% endhighlight %}
{% highlight c# %}
SfDataGrid dataGrid = new SfDataGrid();
OrderInfoViewModel orderInfoViewModel = new OrderInfoViewModel();
dataGrid.ItemsSource = orderInfoViewModel.Orders;
dataGrid.ShowColumnMenu = true; // Enable column menu
dataGrid.AutoGenerateColumnsMode = AutoGenerateColumnsMode.None;

//Configure ColumnMenuItems Collection

dataGrid.Columns.Add(new DataGridNumericColumn()
{
    MappingName = "OrderID",
    HeaderText = "Order ID",
    ShowColumnMenu = false // Disable Column menu
});

dataGrid.Columns.Add(new DataGridTextColumn()
{
    MappingName = "CustomerName",
    HeaderText = "Customer",
});

dataGrid.Columns.Add(new DataGridTextColumn()
{
    MappingName = "City",
    HeaderText = "Ship City",
});

dataGrid.Columns.Add(new DataGridTextColumn()
{
    MappingName = "Country",
    HeaderText = "Ship Country",
});

this.Content = dataGrid;
{% endhighlight %}
{% endtabs %}

In this example, the column menu is hidden for the **Order ID** column, regardless of the value set for `SfDataGrid.ShowColumnMenu`.

<img src="Images/column-menu/disable-columnmenu-for-a-column.png" width="404" alt="Disable Column Menu for a Column">

## Column Menu with Commands

When binding a column menu item to a `Command`, the command parameter is passed as a `HeaderContextInfo` object. This object provides contextual information about the column menu interaction, including the associated `DataGrid` instance, the selected `Column`, and the corresponding `RowIndex` and `ColumnIndex`.

This information can be used within the command to identify the column that triggered the menu action and perform column-specific operations.

{% tabs %}
{% highlight xaml %}
<ContentPage.BindingContext>
    <local:OrderInfoViewModel x:Name="viewmodel"/>
</ContentPage.BindingContext>

<syncfusion:SfDataGrid x:Name="dataGrid"
                       ItemsSource="{Binding Orders}"
                       ShowColumnMenu="True">
    
    <syncfusion:SfDataGrid.ColumnMenuItems>
        <syncfusion:MenuItemCollection>
            <syncfusion:MenuItem Text="Sort Ascending"
                                 BindingContext="{x:Reference viewmodel}"
                                 Command="{Binding SortAscendingCommand}">
                <syncfusion:MenuItem.Icon>
                    <Label Text="&#xe791;"
                           FontFamily="MaterialAssets"
                           HorizontalTextAlignment="Center"
                           VerticalTextAlignment="Center"/>
                </syncfusion:MenuItem.Icon>
            </syncfusion:MenuItem>
        </syncfusion:MenuItemCollection>
    </syncfusion:SfDataGrid.ColumnMenuItems>

</syncfusion:SfDataGrid>
{% endhighlight %}

{% highlight c# %}
// ViewModel for the DataGrid
public class OrderInfoViewModel
{
    // Command to sort the column in ascending order
    public ICommand SortAscendingCommand { get; set; }

    public OrderInfoViewModel()
    {
        SortAscendingCommand = new Command<object>(SortAscending);
    }

    private void SortAscending(object obj)
    {
        if (obj is HeaderContextInfo context && context.Column != null)
        {
            context.DataGrid.SortColumnDescriptions.Clear();

            context.DataGrid.SortColumnDescriptions.Add(
                new SortColumnDescription()
                {
                    ColumnName = context.Column.MappingName,
                    SortDirection = System.ComponentModel.ListSortDirection.Ascending
                });
        }
    }
}
{% endhighlight %}
{% endtabs %}

<img src="Images/column-menu/columnmenu-with-command.gif" width="404" alt="DataGrid Column Menu with Command">

## Customize the Column Menu Icon Appearance

You can customize the appearance of the column menu icon through the `DataGridStyle`. The `ColumnMenuIconColor` property specifies the icon color, and the `ColumnMenuIconHoverBackground` property customizes the background color displayed when the pointer hovers over the column menu icon.

The following example sets the column menu icon color to `#CB7087` and the hover background color to `#FFF1E4`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}
<syncfusion:SfDataGrid x:Name="dataGrid"
                       ItemsSource="{Binding Orders}"
                       ShowColumnMenu="True">

    <syncfusion:SfDataGrid.DefaultStyle>
        <syncfusion:DataGridStyle ColumnMenuIconColor="#CB7087"
                                  ColumnMenuIconHoverBackground="#FFF1E4"/>
    </syncfusion:SfDataGrid.DefaultStyle>

</syncfusion:SfDataGrid>
{% endhighlight %}
{% highlight c# %}
// Customize the Column Menu Icon Appearance
dataGrid.DefaultStyle.ColumnMenuIconColor = Color.FromArgb("#CB7087");
dataGrid.DefaultStyle.ColumnMenuIconHoverBackground = Color.FromArgb("#FFF1E4");
{% endhighlight %}
{% endtabs %}

<img src="Images/column-menu/customize-column-menu-icon-appearance.gif" width="404" alt="Customized Column Menu Icon Appearance">

## Events

The DataGrid provides the following events to customize and respond to the column menu lifecycle.

| Event | Description |
|---------|-------------|
| `ColumnMenuOpening` | Occurs before the column menu is displayed. |
| `ColumnMenuOpened` | Occurs after the column menu has been displayed. |
| `ColumnMenuItemClicked` | Occurs when a column menu item is selected. |
| `ColumnMenuClosing` | Occurs before the column menu is closed. |
| `ColumnMenuClosed` | Occurs after the column menu has been closed. |

### ColumnMenuOpening

The `ColumnMenuOpening` event occurs before the column menu is displayed. This event allows you to customize the menu items for a specific column or cancel the display of the column menu.

The event handler receives `ColumnMenuOpeningEventArgs` with the following properties:

- **Cancel**: Set to `true` to prevent the column menu from being displayed.
- **Column**: Represents the column for which the column menu is opening.
- **MenuItems**: Provides access to the collection of `MenuItem` objects that will be displayed in the column menu. You can add, remove, or modify menu items.

#### Conditional Visibility of Column Menu Items using ColumnMenuOpening

The visibility of column menu items can be customized when the column menu is opening by using the `ColumnMenuOpening` event. You can show, hide, add, remove, or replace menu items based on the column for which the menu is being displayed.

Use the `IsVisible` property of a `MenuItem` to control its visibility.

The following example demonstrates how to customize column menu items dynamically.

{% tabs %}
{% highlight c# %}
private void DataGrid_ColumnMenuOpening(object sender, ColumnMenuOpeningEventArgs e)
{
    // Hide specific menu items for the OrderID column.
    if (e.Column.MappingName == "OrderID")
    {
        e.MenuItems[0].IsVisible = false;

        if (e.MenuItems.Count > 2)
            e.MenuItems[2].IsVisible = false;
    }

    // Add a custom menu item for the Ship City column.
    if (e.Column.MappingName == "City")
    {
        e.MenuItems.Add(new Syncfusion.Maui.DataGrid.MenuItem()
        {
            Text = "Locate"
        });
    }

    // Remove a menu item for the Customer column.
    if (e.Column.MappingName == "CustomerName")
    {
        e.MenuItems.RemoveAt(1);
    }

    // Replace all menu items for the Ship Country column.
    if (e.Column.MappingName == "Country")
    {
        e.MenuItems = new System.Collections.ObjectModel.ObservableCollection<Syncfusion.Maui.DataGrid.MenuItem>()
        {
            new Syncfusion.Maui.DataGrid.MenuItem()
            {
                Text = "Menu Item 1",
                Icon = new Label()
                {
                    Text = "\ue78b",
                    FontFamily = "MaterialAssets",
                    HorizontalTextAlignment = TextAlignment.Center,
                    VerticalTextAlignment = TextAlignment.Center
                }
            },
            new Syncfusion.Maui.DataGrid.MenuItem()
            {
                Text = "Menu Item 2",
                Icon = new Label()
                {
                    Text = "\ue78b",
                    FontFamily = "MaterialAssets",
                    HorizontalTextAlignment = TextAlignment.Center,
                    VerticalTextAlignment = TextAlignment.Center
                }
            },
            new Syncfusion.Maui.DataGrid.MenuItem()
            {
                Text = "Menu Item 3",
                Icon = new Label()
                {
                    Text = "\ue78b",
                    FontFamily = "MaterialAssets",
                    HorizontalTextAlignment = TextAlignment.Center,
                    VerticalTextAlignment = TextAlignment.Center
                }
            }
        };
    }
}
{% endhighlight %}
{% endtabs %}

### ColumnMenuOpened

The `ColumnMenuOpened` event occurs immediately after the column menu has been displayed.

The event handler receives `ColumnMenuOpenedEventArgs` with the following properties:

- **Column**: Represents the column for which the column menu was opened.
- **MenuItems**: Provides access to the collection of `MenuItem` objects currently displayed in the column menu.

### ColumnMenuItemClicked

The `ColumnMenuItemClicked` event occurs when a menu item in the column menu is selected.

The event handler receives `ColumnMenuItemClickedEventArgs` with the following properties:

- **MenuItem**: Represents the menu item selected by the user.
- **Column**: Represents the column associated with the selected menu item.

### ColumnMenuClosing

The `ColumnMenuClosing` event occurs before the column menu is closed. This event allows you to prevent the menu from closing.

The event handler receives `ColumnMenuClosingEventArgs` with the following properties:

- **Cancel**: Set to `true` to keep the column menu open and prevent it from closing.
- **Column**: Represents the column for which the column menu is closing.
- **MenuItems**: Provides access to the collection of `MenuItem` objects displayed in the column menu.

### ColumnMenuClosed

The `ColumnMenuClosed` event occurs after the column menu has been closed.

The event handler receives `ColumnMenuClosedEventArgs` with the following properties:

- **Column**: Represents the column associated with the closed column menu.
- **MenuItems**: Provides access to the collection of `MenuItem` objects that were displayed in the closed column menu.
 



