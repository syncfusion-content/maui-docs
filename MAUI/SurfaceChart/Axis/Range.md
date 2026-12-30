---
layout: post
title: Axis Range in .NET MAUI Surface Chart | Syncfusion®
description: Axis Range in .NET MAUI Surface Chart explains how to set the minimum, maximum, interval, and range padding of an axis.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart axis range, surface chart minimum maximum, surface chart axis interval, surface chart range padding, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Axis Range in .NET MAUI Surface Chart

By default, the chart calculates each axis's range and interval from the bound data. Set the properties below to specify them manually.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/surfacechart/getting-started)** guide.

## Minimum, Maximum, and Interval

The [Minimum](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html#Syncfusion_Maui_SurfaceChart_SurfaceAxis_Minimum) and [Maximum](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html#Syncfusion_Maui_SurfaceChart_SurfaceAxis_Maximum) properties set the lower and upper bounds of the axis range. The [Interval](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html#Syncfusion_Maui_SurfaceChart_SurfaceAxis_Interval) property sets the spacing between major ticks. These properties default to `null`, so the chart calculates their values automatically.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis Minimum="-0.5" Maximum="2.5" Interval="0.5" />
    </chart:SfSurfaceChart.XAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.XAxis = new SurfaceAxis
{
    Minimum = -0.5,
    Maximum = 2.5,
    Interval = 0.5
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Axis range in .NET MAUI Surface Chart.](../Images/Axis_Images/axis_range_customization.png)

## Range Padding

The [RangePadding](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html#Syncfusion_Maui_SurfaceChart_SurfaceAxis_RangePadding) property controls the extra space at the ends of the axis range. Its default value is `Round`. If you set only `Minimum` or `Maximum`, padding applies only to the other end.

The `SurfaceNumericalPadding` enum has the following values.

| Value | Description |
|-------|-------------|
| `Auto` | Rounds the start and end to the nearest interval. |
| `None` | Uses exactly the range of the data. |
| `Round` | Rounds both ends outward to the nearest interval. |
| `Normal` | Rounds like `Round`, but the start does not go below zero for positive data. |
| `Additional` | Rounds the range and adds one extra interval on each side. |
| `RoundStart` | Rounds only the start down. |
| `RoundEnd` | Rounds only the end up. |
| `PrependInterval` | Adds one interval before the start. |
| `AppendInterval` | Adds one interval after the end. |

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.YAxis>
        <chart:SurfaceAxis RangePadding="Additional" />
    </chart:SfSurfaceChart.YAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.YAxis = new SurfaceAxis
{
    RangePadding = SurfaceNumericalPadding.Additional
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Axis range padding in .NET MAUI Surface Chart.](../Images/Axis_Images/axis_range_padding.png)
