---
layout: post
title: Axis Grid Lines in .NET MAUI Surface Chart | Syncfusion®
description: Axis Grid Lines in .NET MAUI Surface Chart explains how to show, hide, and customize the major and minor grid lines of an axis.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart grid lines, sfSurfaceChart major grid lines, surface chart minor grid lines, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Axis Grid Lines in .NET MAUI Surface Chart

Grid lines extend from the ticks of an axis across the chart and make it easier to read values. The axis can draw major grid lines at each interval and minor grid lines between them.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started]()** guide.

## Show or hide grid lines

The [ShowMajorGridLines]() property controls the major grid lines. The default value is `true`. The [ShowMinorGridLines]() property controls the minor grid lines. The default value is `false`.

N> The minor grid lines need minor ticks. Set the `MinorTicksPerInterval` property of the axis to a value greater than 0 to see them.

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

## Major grid line style

Use the [MajorGridLineStyle]() property to customize the major grid lines. The property accepts a [SurfaceLineStyle]() object with the following properties.

* [Stroke](): Sets the color of the line.
* [StrokeWidth](): Sets the width of the line. The default value is 1.
* [StrokeDashArray](): Sets the dash pattern of the line.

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

## Minor grid line style

Use the [MinorGridLineStyle]() property to customize the minor grid lines. It accepts a `SurfaceLineStyle` object. The default `StrokeWidth` is 0.5.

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
