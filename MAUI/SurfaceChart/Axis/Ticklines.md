---
layout: post
title: Axis Tick Lines in .NET MAUI Surface Chart | Syncfusion®
description: Axis Tick Lines in .NET MAUI Surface Chart explains how to customize the major and minor ticks of an axis.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart tick lines, sfSurfaceChart major tick style, surface chart minor ticks, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Axis Tick Lines in .NET MAUI Surface Chart

Tick marks are short lines on an axis that indicate label positions. By default, they extend outward from the axis line. Major ticks mark the axis intervals, and minor ticks can appear between them.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started]()** guide.

## Major Tick Style

Use the [MajorTickStyle]() property of an axis to customize the major ticks. The property accepts a [SurfaceTickStyle]() object with the following properties.

* [Stroke](): Gets or sets the color of the tick.
* [StrokeWidth](): Gets or sets the width of the tick.
* [TickSize](): Gets or sets the length of the tick. The default value is `8`.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.MajorTickStyle>
                <chart:SurfaceTickStyle Stroke="Red"
                                        StrokeWidth="2"
                                        TickSize="12" />
            </chart:SurfaceAxis.MajorTickStyle>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.XAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.XAxis = new SurfaceAxis
{
    MajorTickStyle = new SurfaceTickStyle
    {
        Stroke = Colors.Red,
        StrokeWidth = 2,
        TickSize = 12
    }
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Major tick style in .NET MAUI Surface Chart.](../Images/Axis_Images/axis_major_tickStyle.png)

## Minor Ticks

Use the [MinorTicksPerInterval]() property to set how many minor ticks appear between each pair of major ticks. Its default value is `0`, so no minor ticks are drawn. Use the [MinorTickStyle]() property to customize their appearance. The default `TickSize` for a minor tick is `3`.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis MinorTicksPerInterval="3">
            <chart:SurfaceAxis.MinorTickStyle>
                <chart:SurfaceTickStyle Stroke="Blue"
                                        StrokeWidth="1"
                                        TickSize="5" />
            </chart:SurfaceAxis.MinorTickStyle>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.XAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.XAxis = new SurfaceAxis
{
    MinorTicksPerInterval = 3,
    MinorTickStyle = new SurfaceTickStyle
    {
        Stroke = Colors.Blue,
        StrokeWidth = 1,
        TickSize = 5
    }
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Minor tick customization in .NET MAUI Surface Chart.](../Images/Axis_Images/axis_minor_tickStyle.png)
