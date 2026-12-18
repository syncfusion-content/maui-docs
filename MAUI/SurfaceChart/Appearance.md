---
layout: post
title: Appearance in .NET MAUI Surface Chart | Syncfusion®
description: Learn how to customize surface colors and lighting in .NET MAUI Surface Chart with palettes, color bounds, ranges, and shading.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart appearance, surface chart palette brushes, surface chart color mapping, surface chart color ranges, surface chart lighting, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Appearance in .NET MAUI Surface Chart

Control how the chart maps `Y values` to surface colors. Set a palette, define the value range for that palette, or assign colors to specific value ranges.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/surfacechart/getting-started)** guide.

## Palette Brushes

The [PaletteBrushes](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_PaletteBrushes) property sets the brushes that the chart spreads evenly over the color range, from the lowest to the highest value. The chart uses a default palette when you do not set the property.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.PaletteBrushes>
        <SolidColorBrush Color="Aqua" />
        <SolidColorBrush Color="DodgerBlue" />
        <SolidColorBrush Color="Indigo" />
    </chart:SfSurfaceChart.PaletteBrushes>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.PaletteBrushes = new List<Brush>
{
    new SolidColorBrush(Colors.Aqua),
    new SolidColorBrush(Colors.DodgerBlue),
    new SolidColorBrush(Colors.Indigo)
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Palette brushes in .NET MAUI Surface Chart.](Images/Appearance_Images/paletteBrushes.png)

## Color Minimum and Maximum

The [ColorMinimum](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_ColorMinimum) and [ColorMaximum](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_ColorMaximum) properties set the values where the palette starts and ends. When they are `null`, the palette uses the minimum and maximum of the Y axis.

The chart distributes the palette across the range between these bounds. Values below `ColorMinimum` use the first palette color, and values above `ColorMaximum` use the last.

**Example:** Suppose the Y values range from 0 to 100 and the palette contains `Blue`, `Yellow`, and `Red`.

* Without explicit bounds, the palette spans the Y-axis range (0 to 100), so a value of 50 maps to yellow.
* With `ColorMinimum="20"` and `ColorMaximum="80"`, values of 20 or below use blue, and values of 80 or above use red. A value of 50 maps to yellow; a value of 35 maps to a color between blue and yellow.

Use explicit bounds when values of interest fall within a narrow band and you want the palette to show more color variation in that range.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart ColorMinimum="20"
                      ColorMaximum="80" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.ColorMinimum = 20;
surfaceChart.ColorMaximum = 80;

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

## Color Ranges

The [ColorRanges](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_ColorRanges) collection maps bands of Y values to solid colors. Each [SurfaceColorRange](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceColorRange.html) has a `Start` value, an `End` value, and a `Color` brush. The chart ignores a range that has no color or a `NaN` bound.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart Title="Surface Chart - ColorRanges">
    <chart:SfSurfaceChart.ColorRanges>
        <chart:SurfaceColorRange Start="-8" End="-3" Color="Blue" />
        <chart:SurfaceColorRange Start="-3" End="2" Color="Green" />
        <chart:SurfaceColorRange Start="2" End="8" Color="Red" />
    </chart:SfSurfaceChart.ColorRanges>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.Title = "Surface Chart - ColorRanges";
surfaceChart.ColorRanges.Add(new SurfaceColorRange { Start = -8, End = -3, Color = new SolidColorBrush(Colors.Blue) });
surfaceChart.ColorRanges.Add(new SurfaceColorRange { Start = -3, End = 2, Color = new SolidColorBrush(Colors.Green) });
surfaceChart.ColorRanges.Add(new SurfaceColorRange { Start = 2, End = 8, Color = new SolidColorBrush(Colors.Red) });

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Color ranges in .NET MAUI Surface Chart.](Images/Appearance_Images/colorRanges.png)

## Lighting

The [EnableLighting](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_EnableLighting) property adds shading to the surface to make its shape easier to read. Its default value is `true`. Set it to `false` to display the surface with flat colors.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart Type="Surface"
                      EnableLighting="False"
                      ItemsSource="{Binding Data}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.Type = SurfaceType.Surface;
surfaceChart.EnableLighting = false;
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Lighting in .NET MAUI Surface Chart.](Images/Appearance_Images/enable_lighting_false.png)
