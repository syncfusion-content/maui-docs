---
layout: post
title: Liquid Glass Effect in .NET MAUI DateTime Range Slider | Syncfusion®
description: Learn how to enable and customize the Liquid Glass Effect in Syncfusion® .NET MAUI DateTime Range Slider for a modern, translucent experience.
platform: maui
control: SfDateTimeRangeSlider
documentation: ug
---

# Liquid Glass Effect in .NET MAUI DateTime Range Slider

The Liquid Glass Effect introduces a modern, translucent design with adaptive color tinting and light refraction, creating a sleek, glass-like user experience that remains clear and accessible. This section explains how to enable and customize the effect in the Syncfusion® .NET MAUI DateTime Range Slider (SfDateTimeRangeSlider) control.

## Apply liquid glass effect

Follow these steps to enable and configure the Liquid Glass Effect in the DateTime Range Slider control:

### Step 1: Enable the liquid glass effect on DateTime Range Slider

Set the [EnableLiquidGlassEffect](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Sliders.RangeView-1.html#Syncfusion_Maui_Sliders_RangeView_1_EnableLiquidGlassEffect) property to `true` in the [SfDateTimeRangeSlider](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Sliders.SfDateTimeRangeSlider.html) control to apply the Liquid Glass Effect. When enabled, it provides responsive interaction for a smooth and engaging user experience.

The following code snippet demonstrates how to apply the Liquid Glass Effect to the `SfDateTimeRangeSlider` control:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="11" %}
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:sliders="clr-namespace:Syncfusion.Maui.Sliders;assembly=Syncfusion.Maui.Sliders"
             x:Class="DateTimeRangeSliderSample.MainPage">
    <Grid>
        <Image Source="Wallpaper.png" Aspect="AspectFill" />
        <sliders:SfDateTimeRangeSlider Minimum="2010-01-01"
                                       Maximum="2018-01-01"
                                       RangeStart="2012-01-01"
                                       RangeEnd="2016-01-01"
                                       EnableLiquidGlassEffect="True" />
    </Grid>
</ContentPage>
{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="27" %}
using Syncfusion.Maui.Sliders;

namespace DateTimeRangeSliderSample;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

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

        SfDateTimeRangeSlider dateTimeRangeSlider = new SfDateTimeRangeSlider
        {
            Minimum = new DateTime(2010, 01, 01),
            Maximum = new DateTime(2018, 01, 01),
            RangeStart = new DateTime(2012, 01, 01),
            RangeEnd = new DateTime(2016, 01, 01),
            EnableLiquidGlassEffect = true
        };

        grid.Children.Add(dateTimeRangeSlider);
        this.Content = grid;
    }
}
{% endhighlight %}
{% endtabs %}

The following screenshot illustrates DateTime Range Slider with the glass effect visible on the thumb while it is pressed.

![DateTime Range Slider with liquid glass support](images/getting-started/rangeslider_liquidglass.gif)

N>
This feature is supported only on .NET 10 along with iOS 26 and macOS 26.