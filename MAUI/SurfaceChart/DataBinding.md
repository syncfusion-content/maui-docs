---
layout: post
title: Data Binding in .NET MAUI Surface Chart | Syncfusion®
description: Learn supported data values, complex binding paths for nested and indexed data, updating bound data, and handling empty points in .NET MAUI Surface Chart.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart data binding, surface chart itemssource, surface chart binding path, surface chart complex binding, surface chart nested property binding, surface chart empty points, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Data Binding in .NET MAUI Surface Chart

We can bind the X, Y, and Z values from direct properties or use complex binding paths to read values from nested objects and collections. Complex paths support nested properties, indexed collection items, or a combination of both. The chart uses the Y value as the height of each point.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/surfacechart/getting-started)** guide.

## How the Chart Maps Data

The chart arranges the items in a grid. Each distinct X value becomes a column, and each distinct Z value becomes a row. The Y value sets the height at the intersection of its column and row.

N> The chart needs at least two distinct X values and two distinct Z values to draw a surface.

## Supported Value Types

The chart converts X, Y, and Z values to numbers. It supports the following types.

* `double`, `float`, `int`, `long`, and `decimal`.
* `DateTime`, which the chart converts to its OLE Automation date number.
* Other types that implement `IConvertible` and convert to a number.

The chart treats a `null` value, a `string`, or a value that cannot be converted to a number as empty. It ignores an item whose X or Z value is not a finite number. For Y values, see [Empty Points](#empty-points).

## Complex Binding

The binding path properties accept more than a single property name. Use a complex path when the X, Y, or Z value is not a direct property of the item. We can set a different kind of path for each of the three properties.

N> A binding path reads public instance properties only. The chart does not read fields, static properties, or indexers. If a part of the path is missing or is `null`, the chart treats the value as empty.

### Nested Property Binding

Separate property names with a dot (`.`) to read a property of a child object. The path `Position.X` reads the `X` property of the `Position` property of each item. We can chain any number of levels.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart ItemsSource="{Binding Data}"
                      XBindingPath="Position.X"
                      YBindingPath="Height"
                      ZBindingPath="Position.Z" />

{% endhighlight %}

{% highlight c# %}

public class Position
{
    public double X { get; set; }

    public double Z { get; set; }
}

public class TerrainModel
{
    public Position Position { get; set; }

    public double Height { get; set; }
}

public class TerrainViewModel
{
    public ObservableCollection<TerrainModel> Data { get; set; }

    public TerrainViewModel()
    {
        Data = new ObservableCollection<TerrainModel>
        {
            new TerrainModel { Position = new Position { X = 0, Z = 0 }, Height = 2.5 },
            new TerrainModel { Position = new Position { X = 1, Z = 0 }, Height = 3.1 },
            new TerrainModel { Position = new Position { X = 0, Z = 1 }, Height = 1.8 },
            new TerrainModel { Position = new Position { X = 1, Z = 1 }, Height = 4.2 },
        };
    }
}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.BindingContext = new TerrainViewModel();
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "Position.X";
surfaceChart.YBindingPath = "Height";
surfaceChart.ZBindingPath = "Position.Z";

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

### Indexed Binding

Add a zero-based index in square brackets (`[ ]`) after a property name to read an item of a list. The path `Values[1]` reads the second item of the `Values` property. The property must return a collection that implements `IList`, such as an array or a `List<T>`. If the index is outside the list, the chart treats the value as empty.

The index must be a whole number that is zero or greater. The bracket must be the last character of its path part. For example, `Values[1]` is valid, and `Values[1]Name` is not valid.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart ItemsSource="{Binding Data}"
                      XBindingPath="Coordinates[0]"
                      YBindingPath="Height"
                      ZBindingPath="Coordinates[1]" />

{% endhighlight %}

{% highlight c# %}

public class IndexedModel
{
    public double[] Coordinates { get; set; }

    public double Height { get; set; }
}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "Coordinates[0]";
surfaceChart.YBindingPath = "Height";
surfaceChart.ZBindingPath = "Coordinates[1]";

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

### Combined Nested and Indexed Binding

We can combine dots and indexes in one path. The path `Reading.Values[2].Value` reads the `Reading` property, then the third item of its `Values` list, and then the `Value` property of that item.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart ItemsSource="{Binding Data}"
                      XBindingPath="Column"
                      YBindingPath="Reading.Values[2].Value"
                      ZBindingPath="Row" />

{% endhighlight %}

{% highlight c# %}

public class Sample
{
    public double Value { get; set; }
}

public class Reading
{
    public List<Sample> Values { get; set; }
}

public class CombinedModel
{
    public double Column { get; set; }

    public double Row { get; set; }

    public Reading Reading { get; set; }
}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "Column";
surfaceChart.YBindingPath = "Reading.Values[2].Value";
surfaceChart.ZBindingPath = "Row";

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

## Updating the Data

When the `ItemsSource` is an `ObservableCollection`, the chart refreshes when you add, remove, or replace items. We can also assign a new collection to the `ItemsSource` property to replace all the data.

{% tabs %}

{% highlight c# %}

public class SurfaceViewModel
{
    private ObservableCollection<DataModel>? dataValues;
    public ObservableCollection<DataModel>? DataValues
    {
        get => dataValues;
        set { dataValues = value; }
    }
    public SurfaceViewModel()
    {
        DataValues = GenerateData();
    }

    private ObservableCollection<DataModel> GenerateData()
    {
        return new ObservableCollection<DataModel>()
        {
            new() { X = -2, Y = 1, Z = -2 },
            new() { X = -1, Y = 2, Z = -2 },
            new() { X =  0, Y = 3, Z = -2 },
            new() { X =  1, Y = 4, Z = -2 },
            new() { X =  2, Y = 5, Z = -2 },
            
            new() { X = -2, Y = 2, Z = -1 },
            new() { X = -1, Y = 3, Z = -1 },
            new() { X =  0, Y = 4, Z = -1 },
            new() { X =  1, Y = 5, Z = -1 },
            new() { X =  2, Y = 6, Z = -1 },
            
            new() { X = -2, Y = 3, Z =  0 },
            new() { X = -1, Y = 4, Z =  0 },
            new() { X =  0, Y = double.NaN, Z = 0 }, // Empty point
            new() { X =  1, Y = 6, Z =  0 },
            new() { X =  2, Y = 7, Z =  0 },
            
            new() { X = -2, Y = 4, Z =  1 },
            new() { X = -1, Y = 5, Z =  1 },
            new() { X =  0, Y = 6, Z =  1 },
            new() { X =  1, Y = 7, Z =  1 },
            new() { X =  2, Y = 8, Z =  1 },
            
            new() { X = -2, Y = 5, Z =  2 },
            new() { X = -1, Y = 6, Z =  2 },
            new() { X =  0, Y = 7, Z =  2 },
            new() { X =  1, Y = 8, Z =  2 },
            new() { X =  2, Y = 9, Z =  2 },
        }
    }
}

{% endhighlight %}

{% endtabs %}

## Empty Points

An empty point is a missing, `null`, or `NaN` Y value. A missing combination of an X value and a Z value also becomes an empty point. Use the [EmptyPointMode](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_EmptyPointMode) property to choose how the chart draws empty points. The default value is `None`.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart Title="Surface Chart - Empty Points"
                      ItemsSource="{Binding DataValues}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z"
                      EmptyPointMode="Average">

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.Title = "Surface Chart - Empty Points";
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "DataValues");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";
surfaceChart.EmptyPointMode = SurfaceEmptyPointMode.Average;

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

### Empty Point Mode - None

* **None**: The empty point leaves a hole. The chart does not draw any grid cell that touches the point.

![Empty point mode - None in .NET MAUI Surface Chart.](Images/Data_Binding_Images/emptypointsmode_none.png)

### Empty Point Mode - Zero

* **Zero**: The chart draws the empty point with a Y value of 0.

![Empty point mode - Zero in .NET MAUI Surface Chart.](Images/Data_Binding_Images/emptypointsmode_zero.png)

### Empty Point Mode - Average

* **Average**: The chart fills the empty point with the average of its valid neighbors.

![Empty point mode - Average in .NET MAUI Surface Chart.](Images/Data_Binding_Images/emptypointsmode_average.png)