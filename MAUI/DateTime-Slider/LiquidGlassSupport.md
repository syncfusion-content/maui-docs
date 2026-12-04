---
layout: post
title: Liquid glass effect in .NET MAUI DateTime Slider | Syncfusion®
description: Learn how to enable and customize the liquid glass effect in the Syncfusion® .NET MAUI DateTime Slider control.
platform: maui
control: SfDateTimeSlider
documentation: ug
---

# Liquid glass effect in .NET MAUI DateTime Slider

The Liquid Glass effect uses a translucent design with adaptive color tinting and light refraction. This section explains how to enable the effect in the Syncfusion® .NET MAUI DateTime Slider control.

## Apply liquid glass effect

Follow these steps to enable and configure the Liquid Glass effect:

### Step 1: Enable the liquid glass effect on the DateTime Slider

Set [EnableLiquidGlassEffect](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Sliders.RangeView-1.html#Syncfusion_Maui_Sliders_RangeView_1_EnableLiquidGlassEffect) to `true` on [SfDateTimeSlider](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Sliders.SfDateTimeSlider.html).

The following code example demonstrates how to apply the Liquid Glass effect to `SfDateTimeSlider`:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="6" %}
    <Grid>
        <Image Source="Wallpaper.png" Aspect="AspectFill">
            <sliders:SfDateTimeSlider
                Minimum="2010-01-01" 
                Maximum="2018-01-01" 
                EnableLiquidGlassEffect="True" />
    </Grid>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}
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

SfDateTimeSlider dateTimeSlider = new SfDateTimeSlider
{
    Minimun = new DateTime(2010, 01, 01),
    Maximum = new DateTime(2018, 01, 01),
    EnableLiquidGlassEffect = true
};

grid.Children.Add(dateTimeSlider);
this.Content = grid;

{% endhighlight %}
{% endtabs %}

The following screenshot illustrates DateTime Slider with the glass effect visible on the thumb while it is pressed.

![date time slider with liquid glass support](images/getting-started/slider_liquidglass.gif)

N>
This feature is supported only on .NET 10 along with iOS 26 and macOS 26 