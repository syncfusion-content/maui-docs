---
layout: post
title: Ribbon Gallery in .NET MAUI Ribbon control | Syncfusion
description: Learn about the Ribbon Gallery feature in Syncfusion .NET MAUI Ribbon (SfRibbon) control, including grouping, selection, preview, and MVVM support.
platform: maui
control: SfRibbon
documentation: ug
---

# Ribbon Gallery in .NET MAUI Ribbon

The `RibbonGallery` displays a collection of related items or commands—such as styles, themes, or templates—inside a `RibbonGroup`. It supports grouping, selection tracking, item sizing, simplified layout display, live preview, and MVVM data binding.

## Adding a Ribbon Gallery

Add a `RibbonGallery` inside a `RibbonGroup` and populate it with `RibbonGalleryItem` elements.

{% tabs %}
{% highlight xaml %}
<ribbon:SfRibbon xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon">
    <ribbon:SfRibbon.Tabs>
        <ribbon:RibbonTab Header="Home">
            <ribbon:RibbonGroup Header="Styles">
                <ribbon:RibbonGallery ItemHeight="48" ItemWidth="100">
                    <ribbon:RibbonGallery.Items>
                        <ribbon:RibbonGalleryItem Content="Normal"
                                                  Background="White"
                                                  TextColor="Black" />
                        <ribbon:RibbonGalleryItem Content="Bad"
                                                  Background="#ffc7ce"
                                                  TextColor="#be0006" />
                        <ribbon:RibbonGalleryItem Content="Good"
                                                  Background="#c6efce"
                                                  TextColor="#007b74" />
                        <ribbon:RibbonGalleryItem Content="Neutral"
                                                  Background="#ffeb9c"
                                                  TextColor="#df8c00" />
                    </ribbon:RibbonGallery.Items>
                </ribbon:RibbonGallery>
            </ribbon:RibbonGroup>
        </ribbon:RibbonTab>
    </ribbon:SfRibbon.Tabs>
</ribbon:SfRibbon>
{% endhighlight %}
{% endtabs %}

## Grouping gallery items

Use the `GroupName` property on `RibbonGalleryItem` to organize items into named categories. Items with the same `GroupName` appear together under that group header.

{% tabs %}
{% highlight xaml %}
<ribbon:RibbonGallery ItemHeight="48" ItemWidth="100">
    <ribbon:RibbonGallery.Items>
        <ribbon:RibbonGalleryItem Content="Normal"
                                  GroupName="Good, Bad and Neutral"
                                  Background="White"
                                  TextColor="Black" />
        <ribbon:RibbonGalleryItem Content="Bad"
                                  GroupName="Good, Bad and Neutral"
                                  Background="#ffc7ce"
                                  TextColor="#be0006" />
        <ribbon:RibbonGalleryItem Content="Good"
                                  GroupName="Good, Bad and Neutral"
                                  Background="#c6efce"
                                  TextColor="#007b74" />
        <ribbon:RibbonGalleryItem Content="Neutral"
                                  GroupName="Good, Bad and Neutral"
                                  Background="#ffeb9c"
                                  TextColor="#df8c00" />
        <ribbon:RibbonGalleryItem Content="Calculation"
                                  GroupName="Data and DataModel"
                                  Background="#f2f2f2"
                                  TextColor="#fa7d36" />
        <ribbon:RibbonGalleryItem Content="Check Cell"
                                  GroupName="Data and DataModel"
                                  Background="#a5a5a5"
                                  TextColor="White" />
        <ribbon:RibbonGalleryItem Content="Note"
                                  GroupName="Data and DataModel"
                                  Background="#ffffcc"
                                  TextColor="#3a0000" />
        <ribbon:RibbonGalleryItem Content="Comma"
                                  GroupName="Number Format" />
        <ribbon:RibbonGalleryItem Content="Currency"
                                  GroupName="Number Format" />
        <ribbon:RibbonGalleryItem Content="Percent"
                                  GroupName="Number Format" />
    </ribbon:RibbonGallery.Items>
</ribbon:RibbonGallery>
{% endhighlight %}
{% endtabs %}

## Selection

The `SelectedItem` property gets or sets the currently selected item in a `RibbonGallery`.

### Detecting selection changes

The `SelectionChanged` event fires when a user clicks a gallery item or when the selected item changes. Its handler receives:

* `sender`: The `RibbonGallery` instance.
* `e`: A `SelectionChangedEventArgs` object containing the previously and newly selected items.

{% tabs %}
{% highlight xaml %}
<ribbon:RibbonGallery ItemHeight="96"
                      ItemWidth="100"
                      MaxColumnCount="4"
                      SelectedItem="{Binding SelectedItem, Mode=TwoWay}"
                      SelectionChanged="RibbonGallery_SelectionChanged">
    <ribbon:RibbonGallery.Items>
        <!-- Add gallery items here... -->
    </ribbon:RibbonGallery.Items>
</ribbon:RibbonGallery>
{% endhighlight %}
{% highlight c# %}
private void RibbonGallery_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    if (e.CurrentSelection.Count > 0 && e.CurrentSelection[0] is RibbonGalleryItem item && item.IsSelected)
    {
        // Handle selected item
    }
}
{% endhighlight %}
{% endtabs %}

The `IsSelected` property on `RibbonGalleryItem` indicates whether that item is currently selected.

To prevent an item from being selected when clicked, set `SelectsOnInvoked` to `False` (default is `True`).

{% tabs %}
{% highlight xaml %}
<ribbon:RibbonGallery ItemHeight="48" ItemWidth="100">
    <ribbon:RibbonGallery.Items>
        <ribbon:RibbonGalleryItem Content="Normal"
                                  GroupName="Good, Bad and Neutral"
                                  SelectsOnInvoked="False" />
    </ribbon:RibbonGallery.Items>
</ribbon:RibbonGallery>
{% endhighlight %}
{% endtabs %}

## Customizing gallery item size and columns

Use `ItemWidth` and `ItemHeight` on `RibbonGallery` to control the dimensions of each gallery item. Use `MaxColumnCount` to limit how many items appear in a single row (default is `5`).

{% tabs %}
{% highlight xaml %}
<ribbon:RibbonGallery ItemHeight="48"
                      ItemWidth="100"
                      MaxColumnCount="4">
    <ribbon:RibbonGallery.Items>
        <!-- Add gallery items here... -->
    </ribbon:RibbonGallery.Items>
</ribbon:RibbonGallery>
{% endhighlight %}
{% endtabs %}

## Ribbon gallery in simplified layout

The `DisplayOptions` property controls whether `RibbonGallery` appears in the `Normal` layout, the `Simplified` layout, or both. By default, it appears in both modes.

{% tabs %}
{% highlight xaml %}
<ribbon:RibbonGallery ItemHeight="48"
                      ItemWidth="100"
                      MaxColumnCount="4"
                      DisplayOptions="Simplified">
    <ribbon:RibbonGallery.Items>
        <!-- Add gallery items here... -->
    </ribbon:RibbonGallery.Items>
</ribbon:RibbonGallery>
{% endhighlight %}
{% endtabs %}

## Ribbon gallery preview

The preview feature lets users see the effect of a gallery item when hovering over it before committing a selection. Handle `ItemPointerEnter` to apply the preview and `ItemPointerExit` to restore the committed selection.

{% tabs %}
{% highlight xaml %}
<ribbon:RibbonGallery ItemHeight="70"
                      ItemWidth="100"
                      ItemsSource="{Binding FontList}"
                      ItemTemplate="{StaticResource PreviewTemplate}"
                      SelectedItem="{Binding SelectedFont, Mode=TwoWay}"
                      ItemPointerEnter="FontGallery_ItemPointerEnter"
                      ItemPointerExit="FontGallery_ItemPointerExit" />
{% endhighlight %}
{% highlight c# %}
private void FontGallery_ItemPointerEnter(object sender, RibbonRoutedEventArgs e)
{
    if (e.Source is RibbonGalleryItem galleryItem && galleryItem.Content is FontInfo previewFont)
    {
        FontViewModel.FontSize = previewFont.FontSize;
        FontViewModel.FontAttributes = previewFont.FontAttributes;
    }
}

private void FontGallery_ItemPointerExit(object sender, RibbonRoutedEventArgs e)
{
    if (sender is RibbonGallery gallery && gallery.SelectedItem is FontInfo selectedFont)
    {
        FontViewModel.FontSize = selectedFont.FontSize;
        FontViewModel.FontAttributes = selectedFont.FontAttributes;
    }
}
{% endhighlight %}
{% endtabs %}

## Populating Ribbon Gallery with MVVM

Bind `ItemsSource` to a collection in your view model and define `ItemTemplate` to render each item.

{% tabs %}
{% highlight xaml %}
<ContentPage.Resources>
    <DataTemplate x:Key="RibbonGalleryItemTemplate">
        <VerticalStackLayout Padding="4">
            <Label HorizontalTextAlignment="Center"
                   FontSize="{Binding FontSize}"
                   FontAttributes="{Binding FontAttributes}"
                   Text="{Binding FontText}" />
            <Label HorizontalTextAlignment="Center"
                   FontSize="11"
                   Text="{Binding FontDescription}"
                   LineBreakMode="TailTruncation" />
        </VerticalStackLayout>
    </DataTemplate>
</ContentPage.Resources>

<ribbon:RibbonGroup Header="Font Styles">
    <ribbon:RibbonGallery ItemHeight="56"
                          ItemTemplate="{StaticResource RibbonGalleryItemTemplate}"
                          ItemsSource="{Binding FontStyleCollection}"
                          SelectedItem="{Binding SelectedItem, Mode=TwoWay}" />
</ribbon:RibbonGroup>
{% endhighlight %}
{% highlight c# %}
public class FontStyleInfo
{
    public string FontText { get; set; }
    public string FontDescription { get; set; }
    public double FontSize { get; set; } = 14;
    public FontAttributes FontAttributes { get; set; } = FontAttributes.None;
}

public ObservableCollection<FontStyleInfo> FontStyleCollection { get; set; } = new()
{
    new FontStyleInfo { FontText = "AaBbCcDd", FontDescription = "Normal" },
    new FontStyleInfo { FontText = "AaBbCcDd", FontDescription = "Heading 1", FontSize = 17 },
    new FontStyleInfo { FontText = "AaBbCcDd", FontDescription = "Strong", FontAttributes = FontAttributes.Bold },
    new FontStyleInfo { FontText = "AaBbCcDd", FontDescription = "Emphasis", FontAttributes = FontAttributes.Italic }
};
{% endhighlight %}
{% endtabs %}
