---
layout: post
title: Axis Range in .NET MAUI Surface Chart | Syncfusion®
description: Axis Range in .NET MAUI Surface Chart explains how to set the minimum, maximum, interval, and range padding of an axis.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart axis range, sfSurfaceChart minimum maximum, surface chart axis interval, surface chart range padding, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Axis Range in .NET MAUI Surface Chart

By default, each axis calculates its range and interval from the data. Use the properties on this page to set the range yourself.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started]()** guide.

## Minimum, maximum, and interval

The [Minimum]() and [Maximum]() properties set the start and end of the axis. The [Interval]() property sets the distance between two major ticks. The default value of each property is `null`, which means the axis calculates the value automatically.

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

## Range padding

The [RangePadding]() property adds space before the start or after the end of the axis range. The default value is `Round`. When you set only one of `Minimum` or `Maximum`, the padding applies to the other side only.

The `SurfaceNumericalPadding` enum has the following values.

| Value | Description |
|-------|-------------|
| `Auto` | Rounds the start and the end to the nearest interval. |
| `None` | Uses exactly the range of the data. |
| `Round` | Rounds the start outward and the end outward to the nearest interval. |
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
