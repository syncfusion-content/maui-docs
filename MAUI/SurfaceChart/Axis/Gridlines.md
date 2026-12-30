---
layout: post
title: Axis Grid Lines in .NET MAUI Surface Chart | Syncfusion®
description: Axis Grid Lines in .NET MAUI Surface Chart explains how to show, hide, and customize the major and minor grid lines of an axis.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart grid lines, surface chart major grid lines, surface chart minor grid lines, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Axis Grid Lines in .NET MAUI Surface Chart

Grid lines extend across the chart from axis ticks, helping users compare data values. Major grid lines align with major tick positions, while minor grid lines can appear between them when minor ticks are enabled.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/surfacechart/getting-started)** guide.

## Enable Gridlines

By default, major grid lines are visible at major tick positions. Use the [ShowMajorGridLines](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html#Syncfusion_Maui_SurfaceChart_SurfaceAxis_ShowMajorGridLines) property to control their visibility; its default value is `true`. Use the [ShowMinorGridLines](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html#Syncfusion_Maui_SurfaceChart_SurfaceAxis_ShowMinorGridLines) property to control minor grid line visibility; its default value is `false`.

N> Minor grid lines are visible only when minor ticks are enabled. Set the axis's `MinorTicksPerInterval` property to a value greater than `0` to enable minor ticks.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis ShowMajorGridLines="False"
                           ShowMinorGridLines="True"
                           MinorTicksPerInterval="1" />
    </chart:SfSurfaceChart.XAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.XAxis = new SurfaceAxis
{
    ShowMajorGridLines = false,
    ShowMinorGridLines = true,
    MinorTicksPerInterval = 1
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Minor grid lines in .NET MAUI Surface Chart.](../Images/Axis_Images/axis_minor_gridLine.png)

## Major Grid Line Style

Use the [MajorGridLineStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html#Syncfusion_Maui_SurfaceChart_SurfaceAxis_MajorGridLineStyle) property to customize the major grid lines. The property accepts a [SurfaceLineStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLineStyle.html) object with the following properties.

* [Stroke](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLineStyle.html#Syncfusion_Maui_SurfaceChart_SurfaceLineStyle_Stroke): Gets or sets the color of the line.
* [StrokeWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLineStyle.html#Syncfusion_Maui_SurfaceChart_SurfaceLineStyle_StrokeWidth): Gets or sets the width of the line. The default value is 1.
* [StrokeDashArray](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLineStyle.html#Syncfusion_Maui_SurfaceChart_SurfaceLineStyle_StrokeDashArray): Gets or sets the dash pattern of the line.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.MajorGridLineStyle>
                <chart:SurfaceLineStyle Stroke="Red"
                                        StrokeWidth="2"
                                        StrokeDashArray="5,3" />
            </chart:SurfaceAxis.MajorGridLineStyle>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.XAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.XAxis = new SurfaceAxis
{
    MajorGridLineStyle = new SurfaceLineStyle
    {
        Stroke = Colors.Red,
        StrokeWidth = 2,
        StrokeDashArray = new DoubleCollection { 5, 3 }
    }
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Major grid line style in .NET MAUI Surface Chart.](../Images/Axis_Images/axis_major_gridLine.png)

## Minor Grid Line Style

Use the [MinorGridLineStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html#Syncfusion_Maui_SurfaceChart_SurfaceAxis_MinorGridLineStyle) property to customize the minor grid lines. It accepts a `SurfaceLineStyle` object. The default `StrokeWidth` is `0.5`.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis ShowMinorGridLines="True"
                           MinorTicksPerInterval="1">
            <chart:SurfaceAxis.MinorGridLineStyle>
                <chart:SurfaceLineStyle Stroke="Blue"
                                        StrokeWidth="1"
                                        StrokeDashArray="3,2" />
            </chart:SurfaceAxis.MinorGridLineStyle>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.XAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.XAxis = new SurfaceAxis
{
    ShowMinorGridLines = true,
    MinorTicksPerInterval = 1,
    MinorGridLineStyle = new SurfaceLineStyle
    {
        Stroke = Colors.Blue,
        StrokeWidth = 1,
        StrokeDashArray = new DoubleCollection { 3, 2 }
    }
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Minor grid line style in .NET MAUI Surface Chart.](../Images/Axis_Images/axis_minor_gridLine_style.png)
