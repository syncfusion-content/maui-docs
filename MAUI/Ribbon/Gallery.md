---
layout: post
title: Gallery in .NET MAUI Ribbon control | Syncfusion®
description: Learn how to add, group, select, and customize gallery items in the Syncfusion® .NET MAUI Ribbon (SfRibbon) control.
platform: maui
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon gallery, sfribbongallery, sfribbongalleryitem, ribbon gallery grouping, ribbon gallery selection.
---

# Gallery in .NET MAUI Ribbon

The [`SfRibbonGallery`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html) displays a list of selectable items in a grid inside a ribbon group. The gallery shows a limited number of rows, and you can use the scroll buttons to move through the items. The expand button opens a popup that shows all the items, grouped by category.

## Add gallery items

Add [`SfRibbonGalleryItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html) objects to the `Items` property of the [`SfRibbonGallery`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html). Use the `Text` property to set the item text, and the `Icon` property to set the item image. The `Background` and `TextColor` properties customize the appearance of an item. The following example shows how to add gallery items to a ribbon group.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon>
    <ribbon:SfRibbon.Tabs>
        <ribbon:SfRibbonTab Header="Home">
            <ribbon:SfRibbonGroup Header="Cell Styles">
                <ribbon:SfRibbonGallery ItemHeight="48"
                                        ItemWidth="100"
                                        MaxColumnCount="2"
                                        Text="Styles">
                    <ribbon:SfRibbonGallery.Items>
                        <ribbon:SfRibbonGalleryItem Text="Normal" Background="White" TextColor="Black" />
                        <ribbon:SfRibbonGalleryItem Text="Bad" Background="#ffc7ce" TextColor="#be0006" />
                        <ribbon:SfRibbonGalleryItem Text="Good" Background="#c6efce" TextColor="#007b74" />
                        <ribbon:SfRibbonGalleryItem Text="Neutral" Background="#ffeb9c" TextColor="#df8c00" />
                        <ribbon:SfRibbonGalleryItem Text="Calculation" Background="#f2f2f2" TextColor="#fa7d36" />
                        <ribbon:SfRibbonGalleryItem Text="Check Cell" Background="#a5a5a5" TextColor="White" />
                        <ribbon:SfRibbonGalleryItem Text="Input" Background="#ffcc99" TextColor="#3f5a88" />
                        <ribbon:SfRibbonGalleryItem Text="Warning Text" TextColor="Red" />
                    </ribbon:SfRibbonGallery.Items>
                </ribbon:SfRibbonGallery>
            </ribbon:SfRibbonGroup>
        </ribbon:SfRibbonTab>
    </ribbon:SfRibbon.Tabs>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

SfRibbon ribbon = new SfRibbon();
SfRibbonTab homeTab = new SfRibbonTab { Header = "Home" };
SfRibbonGroup stylesGroup = new SfRibbonGroup { Header = "Cell Styles" };

SfRibbonGallery gallery = new SfRibbonGallery
{
    ItemHeight = 48,
    ItemWidth = 100,
    MaxColumnCount = 2,
    Text = "Styles"
};

gallery.Items.Add(new SfRibbonGalleryItem { Text = "Normal", Background = Colors.White, TextColor = Colors.Black });
gallery.Items.Add(new SfRibbonGalleryItem { Text = "Bad", Background = Color.FromArgb("#ffc7ce"), TextColor = Color.FromArgb("#be0006") });
gallery.Items.Add(new SfRibbonGalleryItem { Text = "Good", Background = Color.FromArgb("#c6efce"), TextColor = Color.FromArgb("#007b74") });
gallery.Items.Add(new SfRibbonGalleryItem { Text = "Neutral", Background = Color.FromArgb("#ffeb9c"), TextColor = Color.FromArgb("#df8c00") });
gallery.Items.Add(new SfRibbonGalleryItem { Text = "Calculation", Background = Color.FromArgb("#f2f2f2"), TextColor = Color.FromArgb("#fa7d36") });
gallery.Items.Add(new SfRibbonGalleryItem { Text = "Check Cell", Background = Color.FromArgb("#a5a5a5"), TextColor = Colors.White });
gallery.Items.Add(new SfRibbonGalleryItem { Text = "Input", Background = Color.FromArgb("#ffcc99"), TextColor = Color.FromArgb("#3f5a88") });
gallery.Items.Add(new SfRibbonGalleryItem { Text = "Warning Text", TextColor = Colors.Red });

stylesGroup.Items.Add(gallery);
homeTab.Items.Add(stylesGroup);
ribbon.Tabs.Add(homeTab);

{% endhighlight %}
{% endtabs %}

![Gallery in .NET MAUI Ribbon control](images/gallery/ribbon-gallery.png)

N> The `Text` and `Icon` properties of the [`SfRibbonGallery`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html) are used only when the ribbon is in the `Simplified` layout on desktop platforms (Windows and MacCatalyst). In this layout, the gallery is shown as a single button with the text, icon, and a drop-down arrow, and clicking it opens the popup with all items. In the `Normal` layout, and on Android and iOS, the gallery shows the inline grid of items, and these properties are not displayed. The gallery does not switch to the button when the ribbon is resized.

## Item size and columns

The [`ItemWidth`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemWidth) and [`ItemHeight`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemHeight) properties set the size of each item in device-independent units. The default values are 88 and 28. Both values must be greater than zero.

The [`MaxColumnCount`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_MaxColumnCount) property sets the maximum number of columns in the inline grid. The default value is 5, and the value must be at least 1.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGallery ItemWidth="100"
                        ItemHeight="40"
                        MaxColumnCount="3" />

{% endhighlight %}
{% highlight C# %}

SfRibbonGallery gallery = new SfRibbonGallery
{
    ItemWidth = 100,
    ItemHeight = 40,
    MaxColumnCount = 3
};

{% endhighlight %}
{% endtabs %}

## Scroll and expand the gallery

The gallery displays a limited number of rows. Use the up and down buttons at the side of the gallery to scroll by one row. The expand button opens a popup that shows all the items.

The [`IsExpanded`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_IsExpanded) property indicates whether the popup is open. Set it to `true` to open the popup from code. The popup closes when you select an item or tap outside the popup.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGallery IsExpanded="True" />

{% endhighlight %}
{% highlight C# %}

SfRibbonGallery gallery = new SfRibbonGallery
{
    IsExpanded = true
};

{% endhighlight %}
{% endtabs %}

![Expanded Gallery in .NET MAUI Ribbon control](images/gallery/ribbon-gallery-expanded.png)

## Group gallery items

Set the [`GroupName`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html#Syncfusion_Maui_Ribbon_SfRibbonGalleryItem_GroupName) property of the [`SfRibbonGalleryItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html) to organize the items into categories in the popup. Items that share the same group name are listed under one heading. Items without a group name are listed without a heading.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGallery ItemHeight="40"
                        ItemWidth="100">
    <ribbon:SfRibbonGalleryItem Text="Normal" GroupName="Text" />
    <ribbon:SfRibbonGalleryItem Text="Quote" GroupName="Text" />
    <ribbon:SfRibbonGalleryItem Text="Heading 1" GroupName="Headings" />
    <ribbon:SfRibbonGalleryItem Text="Heading 2" GroupName="Headings" />
</ribbon:SfRibbonGallery>

{% endhighlight %}
{% highlight C# %}

SfRibbonGallery gallery = new SfRibbonGallery
{
    ItemHeight = 40,
    ItemWidth = 100
};

gallery.Items.Add(new SfRibbonGalleryItem { Text = "Normal", GroupName = "Text" });
gallery.Items.Add(new SfRibbonGalleryItem { Text = "Quote", GroupName = "Text" });
gallery.Items.Add(new SfRibbonGalleryItem { Text = "Heading 1", GroupName = "Headings" });
gallery.Items.Add(new SfRibbonGalleryItem { Text = "Heading 2", GroupName = "Headings" });

{% endhighlight %}
{% endtabs %}

N> The grouping applies to the popup and to items declared in the `Items` collection. When `ItemsSource` is set, all the items are listed in a single group.

## Selection

The gallery supports single selection. You can select an item by tapping it, or from code by using the following properties:

* **SelectedItem**: Gets or sets the selected item. The value is an [`SfRibbonGalleryItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html), or a data item from `ItemsSource`. A `null` value clears the selection.
* **IsSelected**: Gets or sets whether a [`SfRibbonGalleryItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html) is selected. This property stays in sync with `SelectedItem` of its gallery.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGallery>
    <ribbon:SfRibbonGalleryItem Text="Normal" IsSelected="True" />
    <ribbon:SfRibbonGalleryItem Text="Heading 1" />
    <ribbon:SfRibbonGalleryItem Text="Heading 2" />
</ribbon:SfRibbonGallery>

{% endhighlight %}
{% highlight C# %}

SfRibbonGallery gallery = new SfRibbonGallery();
SfRibbonGalleryItem heading = new SfRibbonGalleryItem { Text = "Heading 1" };

gallery.Items.Add(new SfRibbonGalleryItem { Text = "Normal" });
gallery.Items.Add(heading);
gallery.SelectedItem = heading;

{% endhighlight %}
{% endtabs %}

![Gallery Selection in .NET MAUI Ribbon control](images/gallery/ribbon-gallery-default-selection.png)

### Selection changed event

The `SelectionChanged` event occurs when the selected item changes. The [`SfRibbonGallerySelectionChangedEventArgs`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallerySelectionChangedEventArgs.html) provides the previously selected item in `OldItem` and the new selected item in `NewItem`. The event does not occur when the same item is assigned again.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGallery x:Name="gallery"
                        SelectionChanged="OnSelectionChanged" />

{% endhighlight %}
{% highlight C# %}

gallery.SelectionChanged += OnSelectionChanged;

private void OnSelectionChanged(object? sender, SfRibbonGallerySelectionChangedEventArgs e)
{
    var oldItem = e.OldItem;
    var newItem = e.NewItem;
}

{% endhighlight %}
{% endtabs %}

### Invoke an item without selecting it

By default, selecting an item makes it the `SelectedItem`. Set the [`SelectsOnInvoked`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html#Syncfusion_Maui_Ribbon_SfRibbonGalleryItem_SelectsOnInvoked) property of an [`SfRibbonGalleryItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html) to `false` to invoke the item without selecting it. This is useful for command-like items such as **Clear Formatting**.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGalleryItem Text="Clear Formatting"
                            SelectsOnInvoked="False" />

{% endhighlight %}
{% highlight C# %}

SfRibbonGalleryItem item = new SfRibbonGalleryItem
{
    Text = "Clear Formatting",
    SelectsOnInvoked = false
};

{% endhighlight %}
{% endtabs %}

### Selected item appearance

Use the [`SelectedItemBackground`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_SelectedItemBackground) and [`SelectedItemTextColor`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_SelectedItemTextColor) properties of the [`SfRibbonGallery`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html) to customize the selected item. When these properties are not set, the colors are taken from the theme.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGallery SelectedItemBackground="#0078D4"
                        SelectedItemTextColor="White" />

{% endhighlight %}
{% highlight C# %}

SfRibbonGallery gallery = new SfRibbonGallery
{
    SelectedItemBackground = Color.FromArgb("#0078D4"),
    SelectedItemTextColor = Colors.White
};

{% endhighlight %}
{% endtabs %}

![Gallery Selection Customizatio in .NET MAUI Ribbon control](images/gallery/ribbon-gallery-selection-customization.png)

## Disable a gallery item

Set the `IsEnabled` property of an [`SfRibbonGalleryItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html) to `false` to prevent users from selecting it.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGalleryItem Text="Heading 3"
                            IsEnabled="False" />

{% endhighlight %}
{% highlight C# %}

SfRibbonGalleryItem item = new SfRibbonGalleryItem
{
    Text = "Heading 3",
    IsEnabled = false
};

{% endhighlight %}
{% endtabs %}

![Disabled Gallery Item  in .NET MAUI Ribbon control](images/gallery/ribbon-gallery-disabled.png)

## Bind to a data source

Use the `ItemsSource` property to populate the gallery from a collection. When `ItemsSource` is set, the `Items` collection is ignored. By default, the text of each data item is displayed. Use the `ItemTemplate` property to customize the appearance of each item.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGallery ItemsSource="{Binding Styles}"
                        SelectedItem="{Binding SelectedStyle}">
    <ribbon:SfRibbonGallery.ItemTemplate>
        <DataTemplate>
            <Label Text="{Binding Name}"
                   HorizontalOptions="Center"
                   VerticalOptions="Center" />
        </DataTemplate>
    </ribbon:SfRibbonGallery.ItemTemplate>
</ribbon:SfRibbonGallery>

{% endhighlight %}
{% highlight C# %}

SfRibbonGallery gallery = new SfRibbonGallery
{
    ItemsSource = viewModel.Styles,
    ItemTemplate = new DataTemplate(() =>
    {
        Label label = new Label
        {
            HorizontalOptions = LayoutOptions.Center,
            VerticalOptions = LayoutOptions.Center
        };
        label.SetBinding(Label.TextProperty, "Name");
        return label;
    })
};

gallery.SetBinding(SfRibbonGallery.SelectedItemProperty, "SelectedStyle");

{% endhighlight %}
{% endtabs %}

## Preview an item on pointer hover

The [`ItemPointerEnter`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemPointerEnter) event occurs when the pointer enters an item, and the [`ItemPointerExit`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemPointerExit) event occurs when the pointer leaves it. The `SfRibbonGalleryItemPointerEventArgs.Item` property provides the item. These events help you preview the effect of an item without changing the selection.

N> The [`ItemPointerEnter`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemPointerEnter) and [`ItemPointerExit`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemPointerExit) events are supported only on desktop platforms (Windows and MacCatalyst). They are not applicable on Android and iOS.

The events do not occur for a disabled item. The [`ItemPointerExit`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemPointerExit) event also occurs when the preview ends without pointer movement, such as when the popup closes.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGallery x:Name="gallery"
                        ItemPointerEnter="OnItemPointerEnter"
                        ItemPointerExit="OnItemPointerExit" />

{% endhighlight %}
{% highlight C# %}

gallery.ItemPointerEnter += OnItemPointerEnter;
gallery.ItemPointerExit += OnItemPointerExit;

private void OnItemPointerEnter(object? sender, SfRibbonGalleryItemPointerEventArgs e)
{
    var item = e.Item;
}

private void OnItemPointerExit(object? sender, SfRibbonGalleryItemPointerEventArgs e)
{
    var item = e.Item;
}

{% endhighlight %}
{% endtabs %}
