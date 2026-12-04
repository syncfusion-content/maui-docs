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

The ticks are small marks on the axis line that show the position of each label. The axis draws a major tick at every interval and can draw minor ticks between two major ticks.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started]()** guide.

## Major tick style

Use the [MajorTickStyle]() property of an axis to customize the major ticks. The property accepts a [SurfaceTickStyle]() object with the following properties.

* [Stroke](): Sets the color of the tick.
* [StrokeWidth](): Sets the width of the tick.
* [TickSize](): Sets the length of the tick. The default value is 8.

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

## Minor ticks

The [MinorTicksPerInterval]() property sets the number of minor ticks between two major ticks. The default value is 0, so the axis draws no minor ticks. The [MinorTickStyle]() property customizes them in the same way as the major ticks. The default `TickSize` of a minor tick is 3.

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

![Minor ticks in .NET MAUI Surface Chart.]()
