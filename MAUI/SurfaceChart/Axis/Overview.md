---
layout: post
title: Axis in .NET MAUI Surface Chart | Syncfusion®
description: Axis in .NET MAUI Surface Chart explains the X, Y, and Z axes and the options available to customize them.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart axis, surface chart xaxis yaxis zaxis, surface chart axis customization, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Axis in .NET MAUI Surface Chart

The [SfSurfaceChart](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html) has three axes that show the position of each data point. Each axis is a [SurfaceAxis](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html) object.

* [XAxis](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_XAxis): Represents X values across the chart's width.
* [YAxis](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_YAxis): Represents Y values along the chart's height.
* [ZAxis](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_ZAxis): Represents Z values through the chart's depth.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/surfacechart/getting-started)** guide.

## Customizing the Axes

The chart provides a default axis for each of its `XAxis`, `YAxis`, and `ZAxis` properties. Assign a `SurfaceAxis` to one of these properties when you want to customize that axis.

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

## Axis Visibility

Set the [IsVisible](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html#Syncfusion_Maui_SurfaceChart_SurfaceAxis_IsVisible) property of an axis to `false` to hide the axis, including its labels, ticks, and title. The default value is `true`.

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

## Axis Customization Options

| Topic | Description |
|-------|-------------|
| [Axis Title](https://help.syncfusion.com/maui/surfacechart/axis/title) | Add a title to an axis and style its text. |
| [Axis Range](https://help.syncfusion.com/maui/surfacechart/axis/range) | Set the minimum, maximum, interval, and range padding. |
| [Axis Labels](https://help.syncfusion.com/maui/surfacechart/axis/axislabels) | Style the labels and format their text. |
| [Tick Lines](https://help.syncfusion.com/maui/surfacechart/axis/ticklines) | Style the major and minor ticks and set the number of minor ticks. |
| [Grid Lines](https://help.syncfusion.com/maui/surfacechart/axis/gridlines) | Show, hide, and style the major and minor grid lines. |
| [Axis Line](https://help.syncfusion.com/maui/surfacechart/axis/axisline) | Style the axis line. |
