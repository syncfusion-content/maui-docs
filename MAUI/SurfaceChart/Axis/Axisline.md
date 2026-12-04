---
layout: post
title: Axis Line in .NET MAUI Surface Chart | Syncfusion®
description: Axis Line in .NET MAUI Surface Chart explains how to customize the stroke and width of the axis line.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart axis line, sfSurfaceChart axis line style, surface chart axis customization, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Axis Line in .NET MAUI Surface Chart

The axis line is the line that runs along the edge of an axis. Use the [AxisLineStyle]() property of an axis to customize it. The property accepts a [SurfaceLineStyle]() object.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started]()** guide.

The `SurfaceLineStyle` object has the following properties.

* [Stroke](): Sets the color of the line.
* [StrokeWidth](): Sets the width of the line. The default value is 2.
* [StrokeDashArray](): Sets the dash pattern of the line.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.AxisLineStyle>
                <chart:SurfaceLineStyle Stroke="Red"
                                        StrokeWidth="3"
                                        StrokeDashArray="5,3" />
            </chart:SurfaceAxis.AxisLineStyle>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.XAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.XAxis = new SurfaceAxis
{
    AxisLineStyle = new SurfaceLineStyle
    {
        Stroke = Colors.Red,
        StrokeWidth = 3,
        StrokeDashArray = new DoubleCollection { 5, 3 }
    }
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Axis line customization in .NET MAUI Surface Chart.](../Images/Axis_Images/axis_Line_customization.png)
