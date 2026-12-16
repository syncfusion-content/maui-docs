---
layout: post
title: Customization in .NET MAUI DataPager | Syncfusion®
description: Learn how to customize the appearance of the Syncfusion® .NET MAUI DataPager control including button shapes, sizes, and display modes.
platform: MAUI
control: SfDataPager
documentation: UG
keywords : maui datapager, datapager Customization, button shape, button size, display mode, .net maui datapager
---

# Customization in .NET MAUI DataPager

The DataPager allows you to customize its appearance and layout to match your application's design requirements.

## Numeric button shapes

The `SfDataPager` allows you to change the shape of the buttons using the [SfDataPager.ButtonShape](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_ButtonShape) property.

{% tabs %}
{% highlight xaml %}
<ContentPage.BindingContext>
    <local:OrderInfoViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Border Grid.Row="1" Padding="5">
        <pager:SfDataPager x:Name="dataPager"
                           PageSize="15" 
                           ButtonShape="Rectangle"
                           Source="{Binding Orders}">
        </pager:SfDataPager>
    </Border>
</Grid>
{% endhighlight %}
{% highlight c# %}
SfDataPager dataPager = new SfDataPager();
OrderInfoViewModel viewModel = new OrderInfoViewModel();
dataPager.PageSize = 15;
dataPager.ButtonShape = DataPagerButtonShape.Rectangle;
dataPager.Source = viewModel.Orders;

Border border = new Border();
border.Padding = new Thickness(5);
border.Content = dataPager;

Grid grid = new Grid();
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Star });
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Auto });
grid.Children.Add(border);
grid.SetRow(border, 1);
this.Content = grid;
{% endhighlight %}
{% endtabs %}

<img alt="Numeric button shape .NET MAUI DataPager." src="Images\customization\net-maui-datapager-button-shape.png" width="404"/>

## Generating numeric buttons

The `SfDataPager` allows you to choose the generation mode of numeric buttons using the [SfDataPager.NumericButtonsGenerateMode](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_NumericButtonsGenerateMode) property. The numeric buttons can be generated either automatically in view or by specifying the count directly in the [SfDataPager.NumericButtonCount](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_NumericButtonCount) property.

{% tabs %}
{% highlight xaml %}
<ContentPage.BindingContext>
    <local:OrderInfoViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Border Grid.Row="1" Padding="5">
        <pager:SfDataPager x:Name="dataPager"
                           PageSize="15" 
                           NumericButtonsGenerateMode="Auto"
                           Source="{Binding Orders}">
        </pager:SfDataPager>
    </Border>
</Grid>
{% endhighlight %}
{% highlight c# %}
SfDataPager dataPager = new SfDataPager();
OrderInfoViewModel viewModel = new OrderInfoViewModel();
dataPager.PageSize = 15;
dataPager.NumericButtonsGenerateMode = DataPagerNumericButtonsGenerateMode.Auto;
dataPager.Source = viewModel.Orders;

Border border = new Border();
border.Padding = new Thickness(5);
border.Content = dataPager;

Grid grid = new Grid();
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Star });
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Auto });
grid.Children.Add(border);
grid.SetRow(border, 1);
this.Content = grid;
{% endhighlight %}
{% endtabs %}

> **Note:** The size of the `SfDataPager` is automatically adjusted based on the available screen size if the view cannot accommodate the numeric buttons specified in the `NumericButtonCount` property.

## Customizing button size and font size of pager buttons

The `SfDataPager` button is loaded with a default width and height of 40. The default button font size of `SfDataPager` is 14. You can customize the button size and font size by setting the desired values for the [SfDataPager.ButtonSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_ButtonSize) and [SfDataPager.ButtonFontSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_ButtonFontSize) properties, respectively.

{% tabs %}
{% highlight xaml %}
<ContentPage.BindingContext>
    <local:OrderInfoViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Border Grid.Row="1" Padding="5">
        <pager:SfDataPager x:Name="dataPager"
                           PageSize="15" 
                           ButtonSize="60"
                           ButtonFontSize="21"
                           Source="{Binding Orders}">
        </pager:SfDataPager>
    </Border>
</Grid>
{% endhighlight %}
{% highlight c# %}
SfDataPager dataPager = new SfDataPager();
OrderInfoViewModel viewModel = new OrderInfoViewModel();
dataPager.PageSize = 15;
dataPager.ButtonSize = 60;
dataPager.ButtonFontSize = 21;
dataPager.Source = viewModel.Orders;

Border border = new Border();
border.Padding = new Thickness(5);
border.Content = dataPager;

Grid grid = new Grid();
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Auto });
grid.Children.Add(border);
grid.SetRow(border, 1);
this.Content = grid;
{% endhighlight %}
{% endtabs %}

<img alt="Button size and font size of .NET MAUI DataPager." src="Images\customization\net-maui-datapager-buttonsize-and-fontsize.png" width="404"/>

## Customizing button spacing

The `SfDataPager` buttons are loaded with a default spacing of 8. You can customize the button spacing by setting the desired values for the [SfDataPager.ButtonSpacing](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_ButtonSpacing).

{% tabs %}
{% highlight xaml %}
<ContentPage.BindingContext>
    <local:OrderInfoViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Border Grid.Row="1" Padding="5">
        <pager:SfDataPager x:Name="dataPager"
                           PageSize="15" 
                           ButtonSpacing="15"
                           Source="{Binding Orders}">
        </pager:SfDataPager>
    </Border>
</Grid>
{% endhighlight %}
{% highlight c# %}
SfDataPager dataPager = new SfDataPager();
OrderInfoViewModel viewModel = new OrderInfoViewModel();
dataPager.PageSize = 15;
dataPager.ButtonSpacing = 15;
dataPager.Source = viewModel.Orders;

Border border = new Border();
border.Padding = new Thickness(5);
border.Content = dataPager;

Grid grid = new Grid();
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Auto });
grid.Children.Add(border);
grid.SetRow(border, 1);
this.Content = grid;
{% endhighlight %}
{% endtabs %}

<img alt="Button size and font size of .NET MAUI DataPager." src="Images\customization\net-maui-datapager-buttonspacing.png" width="404"/>

## Display mode

The visibility of the numeric and navigation buttons can be personalized by using the [SfDataPager.DisplayMode](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_DisplayMode) property. The default value is `FirstLastPreviousNextNumeric`, which displays all navigation and numeric buttons.

<table>
<tr>
<th> Property Value </th>
<th> Description </th>
</tr>
<tr>
<td> {{'`None`'| markdownify }} </td>
<td> Displays no page buttons.</td>
</tr>
<tr>
<td> {{'`First`'| markdownify }} </td>
<td> Displays only the first page button.</td>
</tr>
<tr>
<td> {{'`Last`'| markdownify }} </td>
<td> Displays only the last page button.</td>
</tr>
<tr>
<td> {{'`Previous`'| markdownify }} </td>
<td> Displays only the previous page button.</td>
</tr>
<tr>
<td> {{'`Next`'| markdownify }} </td>
<td> Displays only the next page button.</td>
</tr>
<tr>
<td> {{'`Numeric`'| markdownify }} </td>
<td> Displays only the numeric page buttons.</td>
</tr>
<tr>
<td> {{'`FirstLast`'| markdownify }} </td>
<td> Displays the first and last page buttons.</td>
</tr>
<tr>
<td> {{'`PreviousNext`'| markdownify }} </td>
<td> Displays the previous and next page buttons.</td>
</tr>
<tr>
<td> {{'`FirstLastNumeric`'| markdownify }} </td>
<td> Displays the first, last and numeric page buttons.</td>
</tr>
<tr>
<td> {{'`PreviousNextNumeric`'| markdownify }} </td>
<td> Displays the previous, next and numeric page buttons.</td>
</tr>
<tr>
<td> {{'`FirstLastPreviousNext`'| markdownify }} </td>
<td> Displays the first, last, previous and next page buttons.</td>
</tr>
<tr>
<td> {{'`FirstLastPreviousNextNumeric`'| markdownify }} </td>
<td> Displays the first, last, numeric, previous and next page buttons.</td>
</tr>
</table>

{% tabs %}
{% highlight xaml %}
<ContentPage.BindingContext>
    <local:OrderInfoViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Border Grid.Row="1" Padding="5">
        <pager:SfDataPager x:Name="dataPager"
                           PageSize="15" 
                           DisplayMode="FirstLastNumeric"
                           Source="{Binding Orders}">
        </pager:SfDataPager>
    </Border>
</Grid>
{% endhighlight %}
{% highlight c# %}
SfDataPager dataPager = new SfDataPager();
OrderInfoViewModel viewModel = new OrderInfoViewModel();
dataPager.PageSize = 15;
dataPager.DisplayMode = DataPagerDisplayMode.FirstLastNumeric;
dataPager.Source = viewModel.Orders;

Border border = new Border();
border.Padding = new Thickness(5);
border.Content = dataPager;

Grid grid = new Grid();
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Auto });
grid.Children.Add(border);
grid.SetRow(border, 1);
this.Content = grid;
{% endhighlight %}
{% endtabs %}

## Auto-ellipsis mode

The `AutoEllipsisMode` property controls whether ellipsis buttons appear for navigating large ranges of page numbers, whereas the `DisplayMode` property controls which button types (First, Last, Previous, Next, Numeric) are visible. The `SfDataPager` offers support for displaying an ellipsis button at the beginning and end of the numeric buttons when the scroll view contains additional numeric buttons before or after the currently selected numeric button. It can be customized by using the [SfDataPager.AutoEllipsisMode](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_AutoEllipsisMode) property.

{% tabs %}
{% highlight xaml %}
<ContentPage.BindingContext>
    <local:OrderInfoViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Border Grid.Row="1" Padding="5">
        <pager:SfDataPager x:Name="dataPager"
                           PageSize="15" 
                           AutoEllipsisMode="After"
                           Source="{Binding Orders}">
        </pager:SfDataPager>
    </Border>
</Grid>
{% endhighlight %}
{% highlight c# %}
SfDataPager dataPager = new SfDataPager();
OrderInfoViewModel viewModel = new OrderInfoViewModel();
dataPager.PageSize = 15;
dataPager.AutoEllipsisMode = DataPagerEllipsisMode.After;
dataPager.Source = viewModel.Orders;

Border border = new Border();
border.Padding = new Thickness(5);
border.Content = dataPager;

Grid grid = new Grid();
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Star });
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Auto });
grid.Children.Add(border);
grid.SetRow(border, 1);
this.Content = grid;
{% endhighlight %}
{% endtabs %}

<img alt="Auto-ellipsis mode .NET MAUI DataPager." src="Images\customization\net-maui-datapager-autoelipsismode.png" width="404"/>

## Customize the auto-ellipsis text

The auto-ellipsis text can be customized by using the [SfDataPager.AutoEllipsisText](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_AutoEllipsisText) property. The default value of `AutoEllipsisText` is set to `…`.

{% tabs %}
{% highlight xaml %}
<ContentPage.BindingContext>
    <local:OrderInfoViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Border Grid.Row="1" Padding="5">
        <pager:SfDataPager x:Name="dataPager"
                           PageSize="15" 
                           AutoEllipsisMode="After"
                           AutoEllipsisText="***"
                           Source="{Binding Orders}">
        </pager:SfDataPager>
    </Border>
</Grid>
{% endhighlight %}
{% highlight c# %}
SfDataPager dataPager = new SfDataPager();
OrderInfoViewModel viewModel = new OrderInfoViewModel();
dataPager.PageSize = 15;
dataPager.AutoEllipsisMode = DataPagerEllipsisMode.After;
dataPager.AutoEllipsisText = "***";
dataPager.Source = viewModel.Orders;

Border border = new Border();
border.Padding = new Thickness(5);
border.Content = dataPager;

Grid grid = new Grid();
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Star });
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Auto });
grid.Children.Add(border);
grid.SetRow(border, 1);
this.Content = grid;
{% endhighlight %}
{% endtabs %}

## Orientation

By default, `SfDataPager` displays buttons in the horizontal direction. However, the [SfDataPager.Orientation](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_Orientation) property allows users to customize the data pager to display the buttons vertically or horizontally according to their preferences.

{% tabs %}
{% highlight xaml %}
<ContentPage.BindingContext>
    <local:OrderInfoViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>
    <Border Grid.Column="1" Padding="5">
        <pager:SfDataPager x:Name="dataPager"
                           PageSize="15" 
                           Orientation="Vertical"
                           Source="{Binding Orders}">
        </pager:SfDataPager>
    </Border>
    <syncfusion:SfDataGrid x:Name="dataGrid"
                           Grid.Column="0"
                           ItemsSource="{Binding Source={x:Reference dataPager}, Path=PagedSource}">
    </syncfusion:SfDataGrid>
</Grid>
{% endhighlight %}
{% highlight c# %}
SfDataPager dataPager = new SfDataPager();
OrderInfoViewModel viewModel = new OrderInfoViewModel();
dataPager.PageSize = 15;
dataPager.Orientation = DataPagerScrollOrientation.Vertical;
dataPager.Source = viewModel.Orders;

SfDataGrid dataGrid = new SfDataGrid();
dataGrid.ItemsSource = dataPager.PagedSource;

Border border = new Border();
border.Padding = new Thickness(5);
border.Content = dataPager;

Grid grid = new Grid();
grid.ColumnDefinitions.Add(new ColumnDefinition() { Width = GridLength.Star });
grid.ColumnDefinitions.Add(new ColumnDefinition() { Width = GridLength.Auto });
grid.Children.Add(dataGrid);
grid.Children.Add(border);
grid.SetColumn(dataGrid, 0);
grid.SetColumn(border, 1);
this.Content = grid;
{% endhighlight %}
{% endtabs %}

## Navigation button templates

The `SfDataPager` allows you to replace the default icons of the first, previous, next, and last page buttons with your own content using the following properties. Each property accepts a [DataTemplate](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/datatemplate) whose root element is a `View`.

* [FirstPageButtonTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_FirstPageButtonTemplate) - Customizes the first page button.
* [PreviousPageButtonTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_PreviousPageButtonTemplate) - Customizes the previous page button.
* [NextPageButtonTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_NextPageButtonTemplate) - Customizes the next page button.
* [LastPageButtonTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_LastPageButtonTemplate) - Customizes the last page button.

The default value of each property is `null`, which renders the built-in icon. The button itself, including its tap handling, enabled and disabled states, and background, is still provided by the pager. Only the content inside the button is replaced.

{% tabs %}
{% highlight xaml %}
<ContentPage.BindingContext>
    <local:OrderInfoViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Border Grid.Row="1" Padding="5">
        <pager:SfDataPager x:Name="dataPager"
                           PageSize="15"
                           Source="{Binding Orders}">
            <pager:SfDataPager.FirstPageButtonTemplate>
                <DataTemplate>
                    <Label Text="First" HorizontalOptions="Center" VerticalOptions="Center" />
                </DataTemplate>
            </pager:SfDataPager.FirstPageButtonTemplate>
            <pager:SfDataPager.PreviousPageButtonTemplate>
                <DataTemplate>
                    <Label Text="&lt;" HorizontalOptions="Center" VerticalOptions="Center" />
                </DataTemplate>
            </pager:SfDataPager.PreviousPageButtonTemplate>
            <pager:SfDataPager.NextPageButtonTemplate>
                <DataTemplate>
                    <Label Text="&gt;" HorizontalOptions="Center" VerticalOptions="Center" />
                </DataTemplate>
            </pager:SfDataPager.NextPageButtonTemplate>
            <pager:SfDataPager.LastPageButtonTemplate>
                <DataTemplate>
                    <Label Text="Last" HorizontalOptions="Center" VerticalOptions="Center" />
                </DataTemplate>
            </pager:SfDataPager.LastPageButtonTemplate>
        </pager:SfDataPager>
    </Border>
</Grid>
{% endhighlight %}
{% highlight c# %}
SfDataPager dataPager = new SfDataPager();
OrderInfoViewModel viewModel = new OrderInfoViewModel();
dataPager.PageSize = 15;
dataPager.Source = viewModel.Orders;

dataPager.FirstPageButtonTemplate = new DataTemplate(() => new Label
{
    Text = "First",
    HorizontalOptions = LayoutOptions.Center,
    VerticalOptions = LayoutOptions.Center
});
dataPager.PreviousPageButtonTemplate = new DataTemplate(() => new Label
{
    Text = "<",
    HorizontalOptions = LayoutOptions.Center,
    VerticalOptions = LayoutOptions.Center
});
dataPager.NextPageButtonTemplate = new DataTemplate(() => new Label
{
    Text = ">",
    HorizontalOptions = LayoutOptions.Center,
    VerticalOptions = LayoutOptions.Center
});
dataPager.LastPageButtonTemplate = new DataTemplate(() => new Label
{
    Text = "Last",
    HorizontalOptions = LayoutOptions.Center,
    VerticalOptions = LayoutOptions.Center
});

Border border = new Border();
border.Padding = new Thickness(5);
border.Content = dataPager;

Grid grid = new Grid();
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Star });
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Auto });
grid.Children.Add(border);
grid.SetRow(border, 1);
this.Content = grid;
{% endhighlight %}
{% endtabs %}


<img alt="Navigation button templates .NET MAUI DataPager." src="Images\customization\net-maui-datapager-navigation-button-templates.png" width="404"/>

N> The icon color settings of [DataPagerStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.DataPagerStyle.html) apply only to the built-in icons, not to template content.

## Numeric button template

The [NumericButtonTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.SfDataPager.html#Syncfusion_Maui_DataPager_SfDataPager_NumericButtonTemplate) property customizes the content of every numeric page button. The default value is `null`, which renders the built-in page number text.

The `BindingContext` of the template content is a [BindingContextHelper](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataPager.BindingContextHelper.html) object. Its `PageNumber` property holds the one-based page number shown by that button, so you can bind to it with `{Binding PageNumber}`. When the numeric buttons are recycled during scrolling, `PageNumber` is updated and the binding refreshes automatically.

{% tabs %}
{% highlight xaml %}
<ContentPage.BindingContext>
    <local:OrderInfoViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Border Grid.Row="1" Padding="5">
        <pager:SfDataPager x:Name="dataPager"
                           PageSize="15"
                           Source="{Binding Orders}">
            <pager:SfDataPager.NumericButtonTemplate>
                <DataTemplate>
                    <Label Text="{Binding PageNumber, StringFormat='P{0}'}"
                           HorizontalOptions="Center"
                           VerticalOptions="Center"/>
                </DataTemplate>
            </pager:SfDataPager.NumericButtonTemplate>
        </pager:SfDataPager>
    </Border>
</Grid>
{% endhighlight %}
{% highlight c# %}
SfDataPager dataPager = new SfDataPager();
OrderInfoViewModel viewModel = new OrderInfoViewModel();
dataPager.PageSize = 15;
dataPager.Source = viewModel.Orders;

dataPager.NumericButtonTemplate = new DataTemplate(() =>
{
    var label = new Label
    {
        HorizontalOptions = LayoutOptions.Center,
        VerticalOptions = LayoutOptions.Center
    };
    label.SetBinding(Label.TextProperty, new Binding("PageNumber", stringFormat: "P{0}"));
    return label;
});

Border border = new Border();
border.Padding = new Thickness(5);
border.Content = dataPager;

Grid grid = new Grid();
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Star });
grid.RowDefinitions.Add(new RowDefinition() { Height = GridLength.Auto });
grid.Children.Add(border);
grid.SetRow(border, 1);
this.Content = grid;
{% endhighlight %}
{% endtabs %}


<img alt="Numeric button template in .NET MAUI DataPager." src="Images\customization\net-maui-datapager-numeric-button-template.png" width="404"/>

### Choosing a template based on the page number

`NumericButtonTemplate` also accepts a `DataTemplateSelector`. The selector's `item` argument is the same `BindingContextHelper` object, so you can choose a template by page number. The template is re-evaluated when buttons are recycled.

{% tabs %}
{% highlight xaml %}
<ContentPage.Resources>
    <ResourceDictionary>
        <DataTemplate x:Key="evenTemplate">
            <Label
                Text="Even",
                TextColor="Green"
                HorizontalTextAlignment="Center"
                VerticalTextAlignment="Center" />
        </DataTemplate>
        <DataTemplate x:Key="oddTemplate">
            <Label
                Text="Odd"
                TextColor="Red
                HorizontalTextAlignment="Center"
                VerticalTextAlignment="Center" />
        </DataTemplate>
        <local:NumericButtonTemplateSelector x:Key="NumericButtonSelector"
                                    EvenPageTemplate="{StaticResource evenTemplate}"
                                    OddPageTemplate="{StaticResource oddTemplate}" />
    </ResourceDictionary>
</ContentPage.Resources>

<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Border Grid.Row="1" Padding="5">
        <pager:SfDataPager x:Name="dataPager"
                   PageSize="10"
                   Source="{Binding Orders}" 
                   NumericButtonTemplate="{StaticResource NumericButtonSelector}">
        </pager:SfDataPager>
    </Border>
</Grid>

{% endhighlight %}
{% highlight c# %}
public class PageTemplateSelector : DataTemplateSelector
{
    public DataTemplate? EvenPageTemplate { get; set; }
    public DataTemplate? OddPageTemplate { get; set; }

    protected override DataTemplate? OnSelectTemplate(object item, BindableObject container)
    {
        var context = (BindingContextHelper)item;
        return context.PageNumber % 2 == 0 ? EvenPageTemplate : OddPageTemplate;
    }
}

dataPager.NumericButtonTemplate = new PageTemplateSelector
{
    EvenPageTemplate = new DataTemplate(() => new Label { Text = "Even", TextColor = Colors.Green, HorizontalOptions = LayoutOptions.Center, VerticalOptions = LayoutOptions.Center }),
    OddPageTemplate = new DataTemplate(() => new Label { Text = "Odd", TextColor = Colors.Red, HorizontalOptions = LayoutOptions.Center, VerticalOptions = LayoutOptions.Center })
};
{% endhighlight %}
{% endtabs %}

N> If the template (or the template returned by the selector) does not produce a `View`, the pager falls back to the built-in page number text. Ellipsis buttons are not affected by `NumericButtonTemplate`; their text is controlled by `AutoEllipsisText`. The `NumericButtonTextColor` and `NumericButtonSelectionTextColor` style settings apply only to the built-in text, so style the template content yourself if you need to distinguish the current page.
