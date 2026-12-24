---
layout: post
title: Axis Line in .NET MAUI Surface Chart | Syncfusion®
description: Axis Line in .NET MAUI Surface Chart explains how to customize the stroke and width of the axis line.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart axis line, surface chart axis line style, surface chart axis customization, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Axis Line in .NET MAUI Surface Chart

The axis line marks the edge of an axis in the chart area. To customize its appearance, use the [AxisLineStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html#Syncfusion_Maui_SurfaceChart_SurfaceAxis_AxisLineStyle) property of the axis. This property accepts a [SurfaceLineStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLineStyle.html) object, which lets you customize the line's color, width, and dash pattern.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/surfacechart/getting-started)** guide.

The `SurfaceLineStyle` object has the following properties.

* [Stroke](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLineStyle.html#Syncfusion_Maui_SurfaceChart_SurfaceLineStyle_Stroke): Gets or sets the color of the line.
* [StrokeWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLineStyle.html#Syncfusion_Maui_SurfaceChart_SurfaceLineStyle_StrokeWidth): Gets or sets the width of the line. The default value is 2.
* [StrokeDashArray](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLineStyle.html#Syncfusion_Maui_SurfaceChart_SurfaceLineStyle_StrokeDashArray): Gets or sets the dash pattern of the line.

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
