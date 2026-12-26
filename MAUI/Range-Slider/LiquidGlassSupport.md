---
layout: post
title: Liquid Glass Effect in .NET MAUI Range Slider | Syncfusion®
description: Learn how to enable and customize the liquid glass effect in the .NET MAUI Range Slider control for a modern translucent UI.
platform: MAUI
control: SfRangeSlider
documentation: ug
---

# Liquid Glass Effect in .NET MAUI Range Slider

The Liquid Glass Effect introduces a modern, translucent design with adaptive color tinting and light refraction, creating a sleek, glass-like user experience that remains clear and accessible. This section explains how to enable and customize the effect in the Syncfusion® .NET MAUI Range Slider (SfRangeSlider) control.

## Apply liquid glass effect

Follow these steps to enable and configure the Liquid Glass Effect in the Range Slider control:

### Step 1: Enable the liquid glass effect on Range Slider

Set the [EnableLiquidGlassEffect](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Sliders.RangeView-1.html#Syncfusion_Maui_Sliders_RangeView_1_EnableLiquidGlassEffect) property to `true` in the [SfRangeSlider](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Sliders.SfRangeSlider.html) control to apply the Liquid Glass Effect. When enabled, it provides responsive interaction for a smooth and engaging user experience.

The following code snippet demonstrates how to apply the Liquid Glass Effect to the `SfRangeSlider` control:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="9" %}
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:sliders="clr-namespace:Syncfusion.Maui.Sliders;assembly=Syncfusion.Maui.Sliders"
             x:Class="RangeSliderSample.MainPage">
    <Grid>
        <Image Source="Wallpaper.png" Aspect="AspectFill" />
        <sliders:SfRangeSlider Minimum="10"
                               Maximum="20"
                               EnableLiquidGlassEffect="True" />
    </Grid>
</ContentPage>
{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="25" %}
using Syncfusion.Maui.Sliders;

namespace RangeSliderSample;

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

        var rangeSlider = new SfRangeSlider
        {
            Minimum = 10,
            Maximum = 20,
            EnableLiquidGlassEffect = true
        };

        grid.Children.Add(rangeSlider);
        this.Content = grid;
    }
}
{% endhighlight %}
{% endtabs %}

The following screenshot illustrates Range Slider with the glass effect visible on the thumb while it is pressed.

![Range Slider with liquid glass support](images/getting-started/rangeslider_liquidglass.gif)

N>
This feature is supported only on .NET 10 along with iOS 26 and macOS 26.