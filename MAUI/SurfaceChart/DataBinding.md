---
layout: post
title: Data Binding in .NET MAUI Surface Chart | Syncfusion®
description: Data binding in .NET MAUI Surface Chart explains how to bind a collection to the chart and handle empty points in the data.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart data binding, sfSurfaceChart itemssource, surface chart binding path, surface chart empty points, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Data Binding in .NET MAUI Surface Chart

The [SfSurfaceChart]() plots a collection of data items in which each item holds an X value, a Y value, and a Z value. The Y value sets the height of the point on the surface.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started]()** guide.

## Binding a collection

Bind a collection to the [ItemsSource]() property. Then, set the [XBindingPath](), [YBindingPath](), and [ZBindingPath]() properties to the names of the properties that hold the X, Y, and Z values in each item.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart ItemsSource="{Binding Data}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

The chart reads the items into a grid. Each distinct X value becomes a column, and each distinct Z value becomes a row. The Y value of an item sets the height at the crossing of its column and row.

N> The chart ignores items whose X or Z value is not a finite number. The grid can hold at most 1,000,000 points.

## Updating the data

When the `ItemsSource` is an `ObservableCollection`, the chart refreshes when you add, remove, or replace items. You can also assign a new collection to the `ItemsSource` property to replace all the data.

{% tabs %}

{% highlight c# %}

public class SurfaceViewModel
{
    public ObservableCollection<SurfaceModel> Data { get; set; }

    public void AddPoint()
    {
        Data.Add(new SurfaceModel(1.5, 2.3, 0.75));
    }
}

{% endhighlight %}

{% endtabs %}

## Empty points

An empty point is a missing, `null`, or `NaN` Y value. A missing combination of an X value and a Z value also becomes an empty point. Use the [EmptyPointMode]() property to choose how the chart draws empty points. The default value is `None`.

* **None**: The empty point leaves a hole. The chart does not draw any grid cell that touches the point.
* **Zero**: The chart draws the empty point with a Y value of 0.
* **Average**: The chart fills the empty point with the average of its valid neighbors.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart ItemsSource="{Binding Data}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z"
                      EmptyPointMode="Average" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";
surfaceChart.EmptyPointMode = SurfaceEmptyPointMode.Average;

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Empty point mode in .NET MAUI Surface Chart.]()
