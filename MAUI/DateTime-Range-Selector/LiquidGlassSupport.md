---
layout: post
title: Liquid glass effect in .NET MAUI DateTime Range Selector | Syncfusion®
description: Learn how to enable and customize the Liquid Glass effect in the Syncfusion® .NET MAUI DateTime Range Selector control.
platform: MAUI
control: SfDateTimeRangeSelector
documentation: ug
---

# Liquid glass effect in .NET MAUI DateTime Range Selector

The Liquid Glass effect uses a translucent design with adaptive color tinting and light refraction. This section explains how to enable the effect in the Syncfusion® .NET MAUI DateTime Range Selector control.

## Apply liquid glass effect

Follow these steps to enable and configure the Liquid Glass effect in the DateTime Range Selector control:

### Step 1: Enable the liquid glass effect on the DateTime Range Selector

Set [EnableLiquidGlassEffect](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Sliders.RangeView-1.html#Syncfusion_Maui_Sliders_RangeView_1_EnableLiquidGlassEffect) to `true` on [SfDateTimeRangeSelector](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Sliders.SfDateTimeRangeSelector.html).

The following code example demonstrates how to apply the Liquid Glass effect to `SfDateTimeRangeSelector`:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="8" %}
    <Grid>
        <Image Source="Wallpaper.png" Aspect="AspectFill">
        <sliders:SfDateTimeRangeSelector
            Minimum="2010-01-01" 
            Maximum="2018-01-01" 
            RangeStart="2012-01-01" 
            RangeEnd="2016-01-01"
            EnableLiquidGlassEffect="True"/>
    </Grid>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="23" %}
using Syncfusion.Maui.Sliders;

var grid = new Grid
{
    BackgroundColor = Colors.Transparent
};

var image = new Image
{
    Source = "Wallpaper.png",
    Aspect = Aspect.AspectFill
};
grid.Children.Add(image);

SfDateTimeRangeSelector rangeSelector = new SfDateTimeRangeSelector()
{
    Minimum = new DateTime(2010, 01, 01),
    Maximum = new DateTime(2018, 01, 01),
    RangeStart = new DateTime(2012, 01, 01),
    RangeEnd = new DateTime(2016, 01, 01),
    EnableLiquidGlassEffect = true
};

grid.Children.Add(rangeSelector);
this.Content = grid;

{% endhighlight %}
{% endtabs %}

The following screenshot illustrates Range Selector with the glass effect visible on the thumb while it is pressed.

![DateTime Range Selector with liquid glass support](images/getting-started/rangeslider_liquidglass.gif)

N>
This feature is supported only on .NET 10 along with iOS 26 and macOS 26 