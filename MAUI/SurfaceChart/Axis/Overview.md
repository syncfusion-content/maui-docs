---
layout: post
title: Axis in .NET MAUI Surface Chart | Syncfusion®
description: Axis in .NET MAUI Surface Chart explains the X, Y, and Z axes and the options available to customize them.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart axis, sfSurfaceChart xaxis yaxis zaxis, surface chart axis customization, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Axis in .NET MAUI Surface Chart

The [SfSurfaceChart]() has three axes that show the position of each data point. Each axis is a [SurfaceAxis]() object.

* [XAxis](): Shows the X values along the width of the chart.
* [YAxis](): Shows the Y values along the height of the chart.
* [ZAxis](): Shows the Z values along the depth of the chart.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started]()** guide.

## Customizing the axes

Create a `SurfaceAxis` and assign it to the `XAxis`, `YAxis`, or `ZAxis` property of the chart. The chart creates a default axis for each property, so you set an axis only when you want to change it.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart ItemsSource="{Binding Data}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z">
    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis Minimum="-3" Maximum="3" />
    </chart:SfSurfaceChart.XAxis>
    <chart:SfSurfaceChart.YAxis>
        <chart:SurfaceAxis ShowMinorGridLines="True" MinorTicksPerInterval="1" />
    </chart:SfSurfaceChart.YAxis>
    <chart:SfSurfaceChart.ZAxis>
        <chart:SurfaceAxis Minimum="-3" Maximum="3" />
    </chart:SfSurfaceChart.ZAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";

surfaceChart.XAxis = new SurfaceAxis { Minimum = -3, Maximum = 3 };
surfaceChart.YAxis = new SurfaceAxis { ShowMinorGridLines = true, MinorTicksPerInterval = 1 };
surfaceChart.ZAxis = new SurfaceAxis { Minimum = -3, Maximum = 3 };

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

## Axis visibility

Set the [IsVisible]() property of an axis to `false` to hide the axis, including its labels, ticks, and title. The default value is `true`.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.ZAxis>
        <chart:SurfaceAxis IsVisible="False" />
    </chart:SfSurfaceChart.ZAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.ZAxis = new SurfaceAxis { IsVisible = false };

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

N> The contour types show only the X and Z axes, because the contour view looks at the chart from the top.

## Axis customization options

| Topic | Description |
|-------|-------------|
| [Axis title]() | Add a title to an axis and style its text. |
| [Axis range]() | Set the minimum, maximum, interval, and range padding. |
| [Axis labels]() | Style the labels and format the label text. |
| [Tick lines]() | Style the major and minor ticks and set the number of minor ticks. |
| [Grid lines]() | Show, hide, and style the major and minor grid lines. |
| [Axis line]() | Style the axis line. |
