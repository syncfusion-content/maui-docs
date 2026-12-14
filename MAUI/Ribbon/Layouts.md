---
layout: post
title: Layouts in .NET MAUI Ribbon control | Syncfusion®
description: Learn how to use the Normal and Simplified layouts in the Syncfusion® .NET MAUI Ribbon (SfRibbon), switch layouts at run time, and control item visibility.
platform: maui
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon simplified layout, maui ribbon normal layout, layoutmodeoptions, activelayoutmode, ribbon displayoptions.
---

# Simplified Layout in .NET MAUI Ribbon (SfRibbon)

The .NET MAUI Ribbon (SfRibbon) supports two layouts. The Normal layout arranges the items of each group in up to three rows. The Simplified layout arranges the items in a single row, which uses less vertical space. Items that do not fit in the single row can be listed in an overflow menu.

N> The Normal and Simplified layouts are supported only on desktop platforms (Windows and MacCatalyst). They are not supported on Android and iOS.

## Differences between the layouts

| Behavior | Normal layout | Simplified layout |
|----------|---------------|-------------------|
| Item arrangement | Up to three rows in each group. | A single row. |
| Item visibility | Every item is displayed. | Items are displayed based on the `DisplayOptions` property. |
| Overflow | Not used. | Items marked for overflow are listed in an overflow menu. |

## Enable the layouts

The `LayoutModeOptions` property of the `SfRibbon` specifies the layouts that users can use. It is a flags enumeration of type `RibbonLayoutModeOptions` with the following values:

* `Normal`: Allows only the Normal layout.
* `Simplified`: Allows only the Simplified layout.
* `Normal, Simplified`: Allows both layouts. This is the default value.

The value must contain at least one layout. Otherwise, an `ArgumentOutOfRangeException` is thrown.

N> If the active layout is removed from `LayoutModeOptions`, the remaining layout becomes active.

## Set the layout at startup

The `ActiveLayoutMode` property of type `RibbonLayoutMode` specifies the layout that the Ribbon uses. Its default value is `Normal`. The value must be allowed by `LayoutModeOptions`. Otherwise, an `ArgumentOutOfRangeException` is thrown.

The following code example loads the Ribbon in the Simplified layout only.

{% tabs %}
{% highlight XAML %}

<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon"
             x:Class="RibbonSample.MainPage">

    <ribbon:SfRibbon LayoutModeOptions="Simplified"
                     ActiveLayoutMode="Simplified">
        <ribbon:SfRibbon.Tabs>
            <ribbon:SfRibbonTab Header="Home">
                <ribbon:SfRibbonGroup Header="Clipboard">
                    <ribbon:SfRibbonButton Text="Paste" />
                    <ribbon:SfRibbonButton Text="Cut" />
                    <ribbon:SfRibbonButton Text="Copy" />
                </ribbon:SfRibbonGroup>
            </ribbon:SfRibbonTab>
        </ribbon:SfRibbon.Tabs>
    </ribbon:SfRibbon>
</ContentPage>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfRibbon ribbon = new SfRibbon
        {
            LayoutModeOptions = RibbonLayoutModeOptions.Simplified,
            ActiveLayoutMode = RibbonLayoutMode.Simplified
        };

        SfRibbonGroup group = new SfRibbonGroup { Header = "Clipboard" };
        group.Items.Add(new SfRibbonButton { Text = "Paste" });
        group.Items.Add(new SfRibbonButton { Text = "Cut" });
        group.Items.Add(new SfRibbonButton { Text = "Copy" });

        SfRibbonTab tab = new SfRibbonTab { Header = "Home" };
        tab.Items.Add(group);
        ribbon.Tabs.Add(tab);

        Content = ribbon;
    }
}

{% endhighlight %}
{% endtabs %}

## Switch between the layouts

When `LayoutModeOptions` is `Normal, Simplified`, the Ribbon shows a toggle button at the end of the tab strip. Users select it to switch between the layouts at run time. The arrow on the button points up in the Normal layout and down in the Simplified layout.

You can also switch the layout from code by setting `ActiveLayoutMode`. The `ActiveLayoutMode` property supports two-way binding, so a view model can read and change the active layout.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon x:Name="ribbon"
                 LayoutModeOptions="Normal, Simplified"
                 ActiveLayoutMode="Normal">
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

SfRibbon ribbon = new SfRibbon
{
    LayoutModeOptions = RibbonLayoutModeOptions.Normal | RibbonLayoutModeOptions.Simplified,
    ActiveLayoutMode = RibbonLayoutMode.Normal
};

// Switch to the Simplified layout at run time.
ribbon.ActiveLayoutMode = RibbonLayoutMode.Simplified;

{% endhighlight %}
{% endtabs %}

N> The toggle button is hidden when `LayoutModeOptions` allows only one layout, unless the `AllowMinimize` property is `true`. In that case, the button minimizes and restores the Ribbon.

## Item visibility between the layouts

The `DisplayOptions` property of a Ribbon item specifies where the item is displayed. It is a flags enumeration of type `RibbonDisplayOptions` with the following values:

* `Normal`: Displays the item only in the Normal layout.
* `Simplified`: Displays the item in the single row of the Simplified layout. This is the default value.
* `Overflow`: Displays the item in the overflow menu of the Simplified layout.

The Normal layout always displays every item, regardless of the `DisplayOptions` value. The following combinations are supported:

| DisplayOptions | Normal layout | Simplified layout |
|----------------|---------------|-------------------|
| `Normal` | Displayed. | Not displayed. |
| `Simplified` | Displayed. | Displayed in the single row. |
| `Overflow` | Displayed. | Listed in the overflow menu only. |
| `Simplified, Overflow` | Displayed. | Displayed in the single row and listed in the overflow menu. |

The following code example shows the **Paste** button in both layouts, hides **Cut** from the Simplified layout, and moves **Copy** to the overflow menu.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon LayoutModeOptions="Normal, Simplified">
    <ribbon:SfRibbon.Tabs>
        <ribbon:SfRibbonTab Header="Home">
            <ribbon:SfRibbonGroup Header="Clipboard">
                <ribbon:SfRibbonButton Text="Paste"
                                       DisplayOptions="Simplified" />
                <ribbon:SfRibbonButton Text="Cut"
                                       DisplayOptions="Normal" />
                <ribbon:SfRibbonButton Text="Copy"
                                       DisplayOptions="Overflow" />
            </ribbon:SfRibbonGroup>
        </ribbon:SfRibbonTab>
    </ribbon:SfRibbon.Tabs>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

SfRibbonGroup group = new SfRibbonGroup { Header = "Clipboard" };
group.Items.Add(new SfRibbonButton { Text = "Paste", DisplayOptions = RibbonDisplayOptions.Simplified });
group.Items.Add(new SfRibbonButton { Text = "Cut", DisplayOptions = RibbonDisplayOptions.Normal });
group.Items.Add(new SfRibbonButton { Text = "Copy", DisplayOptions = RibbonDisplayOptions.Overflow });

SfRibbonTab tab = new SfRibbonTab { Header = "Home" };
tab.Items.Add(group);

SfRibbon ribbon = new SfRibbon
{
    LayoutModeOptions = RibbonLayoutModeOptions.Normal | RibbonLayoutModeOptions.Simplified
};
ribbon.Tabs.Add(tab);

{% endhighlight %}
{% endtabs %}

### Overflow menu

In the Simplified layout, the overflow menu appears when at least one item has the `Overflow` option. By default, the `OverflowItemDisplayMode` property of the `SfRibbonGroup` lists the overflow items of all groups in one tab-level menu, with a section for each group. Set it to `RibbonOverflowMode.GroupLevel` to give each group its own overflow menu.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGroup Header="Clipboard"
                      OverflowItemDisplayMode="GroupLevel">
    <ribbon:SfRibbonButton Text="Copy"
                           DisplayOptions="Overflow" />
</ribbon:SfRibbonGroup>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

SfRibbonGroup group = new SfRibbonGroup
{
    Header = "Clipboard",
    OverflowItemDisplayMode = RibbonOverflowMode.GroupLevel
};
group.Items.Add(new SfRibbonButton { Text = "Copy", DisplayOptions = RibbonDisplayOptions.Overflow });

{% endhighlight %}
{% endtabs %}
