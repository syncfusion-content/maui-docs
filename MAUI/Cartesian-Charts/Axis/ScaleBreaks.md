---
layout: post
title: Scale Breaks in .NET MAUI Cartesian Chart | Syncfusion®
description: Scale breaks in the .NET MAUI Cartesian Chart skip a value range on the numerical axis so that small and large data values display clearly together.
platform: maui
control: SfCartesianChart
documentation: ug
keywords: .net maui chart scale break, scale breaks maui cartesian chart, axis break maui chart, chart axis range break, syncfusion maui scale break
appliesto: UI Component Suite, Chart SDK
---

# Scale Breaks in .NET MAUI Cartesian Chart

A scale break is a band drawn across the chart that skips a range of axis values. Use it when a few data points are much larger than the rest. Without a break, the axis must cover the full range, and the small values become too short to read.

A scale break removes the skipped range from the axis and splits the remaining values into segments. Each segment gets its own labels and tick lines, so every data point stays readable.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **Cartesian Chart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/cartesian-charts/getting-started)** guide.

The examples on this page use the following data. Apple, Microsoft, and NVIDIA are far larger than the other companies.

{% tabs %}

{% highlight c# %}

public class ChartDataModel
{
    public string Name { get; set; }
    public double Value { get; set; }

    public ChartDataModel(string name, double value)
    {
        Name = name;
        Value = value;
    }
}

public class ViewModel
{
    public ObservableCollection<ChartDataModel> MarketCapData { get; set; }

    public ViewModel()
    {
        MarketCapData = new ObservableCollection<ChartDataModel>()
        {
            new ChartDataModel("Apple", 3143.82),
            new ChartDataModel("Broadcom", 904.23),
            new ChartDataModel("Eli Lilly", 838.35),
            new ChartDataModel("IBM", 215.5),
            new ChartDataModel("Microsoft", 2913.01),
            new ChartDataModel("NVIDIA", 2708.64),
            new ChartDataModel("Sony", 147.94),
            new ChartDataModel("TCS", 148.98),
            new ChartDataModel("Tesla", 916.55),
            new ChartDataModel("Walmart", 762.32)
        };
    }
}

{% endhighlight %}

{% endtabs %}

## Define a scale break

Add a [ChartAxisScaleBreak](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ChartAxisScaleBreak.html) to the [ScaleBreaks](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.NumericalAxis.html#Syncfusion_Maui_Charts_NumericalAxis_ScaleBreaks) collection of the vertical `NumericalAxis`. Set the [Start](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ChartAxisScaleBreak.html#Syncfusion_Maui_Charts_ChartAxisScaleBreak_Start) and [End](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ChartAxisScaleBreak.html#Syncfusion_Maui_Charts_ChartAxisScaleBreak_End) properties to the axis values that you want to skip.

In the following example, the axis skips the values from 1000 to 2500. No company falls in that range, so the chart does not waste space on it.

N> The break is ignored when `Start` or `End` is not set, when `Start` is not less than `End`, or when the range lies outside the visible axis range. A break that overlaps the start or end of the visible range is trimmed to fit.

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart>

    <chart:SfCartesianChart.BindingContext>
        <local:ViewModel/>
    </chart:SfCartesianChart.BindingContext>

    <chart:SfCartesianChart.XAxes>
        <chart:CategoryAxis/>
    </chart:SfCartesianChart.XAxes>

    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis>
            <chart:NumericalAxis.ScaleBreaks>
                <chart:ChartAxisScaleBreak Start="1000" End="2500"/>
            </chart:NumericalAxis.ScaleBreaks>
        </chart:NumericalAxis>
    </chart:SfCartesianChart.YAxes>

    <chart:ColumnSeries ItemsSource="{Binding MarketCapData}"
                        XBindingPath="Name"
                        YBindingPath="Value"/>

</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

SfCartesianChart chart = new SfCartesianChart();
ViewModel viewModel = new ViewModel();
chart.BindingContext = viewModel;

CategoryAxis xAxis = new CategoryAxis();
chart.XAxes.Add(xAxis);

NumericalAxis yAxis = new NumericalAxis();
yAxis.ScaleBreaks.Add(new ChartAxisScaleBreak()
{
    Start = 1000,
    End = 2500
});
chart.YAxes.Add(yAxis);

ColumnSeries series = new ColumnSeries()
{
    XBindingPath = "Name",
    YBindingPath = "Value"
};
series.SetBinding(ChartSeries.ItemsSourceProperty, "MarketCapData");
chart.Series.Add(series);

this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Scale break on the numerical axis in the .NET MAUI Cartesian Chart](Axis_Images/maui_chart_scalebreaks_single.png)

## Multiple scale breaks

Add more than one `ChartAxisScaleBreak` to skip several ranges. The following example skips the values from 300 to 700 and from 1000 to 2500.

The chart merges breaks that overlap. A break inside another break is ignored. A break that contains another break replaces it. Two breaks that partly overlap become one break that covers both ranges.

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart>
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis>
            <chart:NumericalAxis.ScaleBreaks>
                <chart:ChartAxisScaleBreak Start="300" End="700"/>
                <chart:ChartAxisScaleBreak Start="1000" End="2500"/>
            </chart:NumericalAxis.ScaleBreaks>
        </chart:NumericalAxis>
    </chart:SfCartesianChart.YAxes>
    <!-- code omitted for brevity -->
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

SfCartesianChart chart = new SfCartesianChart();

NumericalAxis yAxis = new NumericalAxis();
yAxis.ScaleBreaks.Add(new ChartAxisScaleBreak()
{
    Start = 300,
    End = 700
});
yAxis.ScaleBreaks.Add(new ChartAxisScaleBreak()
{
    Start = 1000,
    End = 2500
});
chart.YAxes.Add(yAxis);
// code omitted for brevity
this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Multiple scale breaks in the .NET MAUI Cartesian Chart](Axis_Images/maui_chart_scalebreaks_multiple.png)

## Break position

The skipped ranges split the axis into segments. The [BreakPosition](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.NumericalAxis.html#Syncfusion_Maui_Charts_NumericalAxis_BreakPosition) property of the axis decides how much of the axis length each segment gets. The [ScaleBreakPosition](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ScaleBreakPosition.html) enum provides the following values:

| Value | Space for each segment depends on | Use when |
|---|---|---|
| `DataCount` (default) | The number of data points in the segment | Data points are spread unevenly across the segments |
| `Scale` | The size of the value range of the segment | You want the axis to stay proportional to the values |
| `Percent` | The `BreakPercent` value of the break | You want to set the space yourself |

### Data count

With `DataCount`, half of the axis length is shared equally between the segments. The other half is shared in proportion to the number of data points in each segment. A segment that holds more data points gets more space, whatever its value range.

For example, if one segment holds 7 of 15 data points and the other holds 8, the two segments get about 48 percent and 52 percent of the axis, even when one value range is much larger than the other.

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart>
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis BreakPosition="DataCount">
            <chart:NumericalAxis.ScaleBreaks>
                <chart:ChartAxisScaleBreak Start="1000" End="2500"/>
            </chart:NumericalAxis.ScaleBreaks>
        </chart:NumericalAxis>
    </chart:SfCartesianChart.YAxes>
    <!-- code omitted for brevity -->
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

SfCartesianChart chart = new SfCartesianChart();

NumericalAxis yAxis = new NumericalAxis()
{
    BreakPosition = ScaleBreakPosition.DataCount
};
yAxis.ScaleBreaks.Add(new ChartAxisScaleBreak()
{
    Start = 1000,
    End = 2500
});
chart.YAxes.Add(yAxis);
// code omitted for brevity
this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Scale break position based on data count in the .NET MAUI Cartesian Chart](Axis_Images/maui_chart_scalebreaks_datacount.png)

### Scale

With `Scale`, each segment gets space in proportion to the size of its value range. For example, if the visible ranges are 0 to 350 and 8000 to 10000, their sizes are 350 and 2000. The segments get about 15 percent and 85 percent of the axis.

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart>
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis BreakPosition="Scale">
            <chart:NumericalAxis.ScaleBreaks>
                <chart:ChartAxisScaleBreak Start="1000" End="2500"/>
            </chart:NumericalAxis.ScaleBreaks>
        </chart:NumericalAxis>
    </chart:SfCartesianChart.YAxes>
    <!-- code omitted for brevity -->
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

SfCartesianChart chart = new SfCartesianChart();

NumericalAxis yAxis = new NumericalAxis()
{
    BreakPosition = ScaleBreakPosition.Scale
};
yAxis.ScaleBreaks.Add(new ChartAxisScaleBreak()
{
    Start = 1000,
    End = 2500
});
chart.YAxes.Add(yAxis);
// code omitted for brevity
this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Scale break position based on scale in the .NET MAUI Cartesian Chart](Axis_Images/maui_chart_scalebreaks_scale.png)

### Percent

With `Percent`, you set the space of each segment with the [BreakPercent](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ChartAxisScaleBreak.html#Syncfusion_Maui_Charts_ChartAxisScaleBreak_BreakPercent) property of the break that follows the segment. The default value is 50. The value must be between 0 and 100.

The chart applies the percentages in axis order, from the first segment to the last:

1. The first segment takes its `BreakPercent` of the full axis length.
2. The next segment takes its `BreakPercent` of the length that remains.
3. The last segment takes all the length that remains.

In the following example, the first break has `BreakPercent` set to 60 and the second has 50. The first segment gets 60 percent of the axis. The second segment gets 50 percent of the remaining 40 percent, which is 20 percent. The last segment gets the remaining 20 percent.

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart>
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis BreakPosition="Percent">
            <chart:NumericalAxis.ScaleBreaks>
                <chart:ChartAxisScaleBreak Start="300" End="700" BreakPercent="60"/>
                <chart:ChartAxisScaleBreak Start="1000" End="2500" BreakPercent="50"/>
            </chart:NumericalAxis.ScaleBreaks>
        </chart:NumericalAxis>
    </chart:SfCartesianChart.YAxes>
    <!-- code omitted for brevity -->
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

SfCartesianChart chart = new SfCartesianChart();

NumericalAxis yAxis = new NumericalAxis()
{
    BreakPosition = ScaleBreakPosition.Percent
};
yAxis.ScaleBreaks.Add(new ChartAxisScaleBreak()
{
    Start = 300,
    End = 700,
    BreakPercent = 60
});
yAxis.ScaleBreaks.Add(new ChartAxisScaleBreak()
{
    Start = 1000,
    End = 2500,
    BreakPercent = 50
});
chart.YAxes.Add(yAxis);
// code omitted for brevity
this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Scale break position based on percent in the .NET MAUI Cartesian Chart](Axis_Images/maui_chart_scalebreaks_percent.png)

## Customization

You can change how the break looks with the following properties of `ChartAxisScaleBreak`:

* [LineType](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ChartAxisScaleBreak.html#Syncfusion_Maui_Charts_ChartAxisScaleBreak_LineType) - Draws the edges of the break as a `StraightLine` (default) or a `Wave`. The [ScaleBreakLineType](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ScaleBreakLineType.html) enum defines these values.
* [Fill](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ChartAxisScaleBreak.html#Syncfusion_Maui_Charts_ChartAxisScaleBreak_Fill) - Sets the color of the band between the edges. The default is white.
* [Stroke](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ChartAxisScaleBreak.html#Syncfusion_Maui_Charts_ChartAxisScaleBreak_Stroke) - Sets the color of the edge lines. The default is black.
* [StrokeWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ChartAxisScaleBreak.html#Syncfusion_Maui_Charts_ChartAxisScaleBreak_StrokeWidth) - Sets the thickness of the edge lines. The default is 1.
* [BreakSpacing](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ChartAxisScaleBreak.html#Syncfusion_Maui_Charts_ChartAxisScaleBreak_BreakSpacing) - Sets the space that the break band takes on the axis. The default is 5.

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart>
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis>
            <chart:NumericalAxis.ScaleBreaks>
                <chart:ChartAxisScaleBreak Start="1000"
                                           End="2500"
                                           LineType="Wave"
                                           Fill="PaleTurquoise"
                                           Stroke="Black"
                                           StrokeWidth="1.5"
                                           BreakSpacing="12"/>
            </chart:NumericalAxis.ScaleBreaks>
        </chart:NumericalAxis>
    </chart:SfCartesianChart.YAxes>
    <!-- code omitted for brevity -->
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

SfCartesianChart chart = new SfCartesianChart();

NumericalAxis yAxis = new NumericalAxis();
yAxis.ScaleBreaks.Add(new ChartAxisScaleBreak()
{
    Start = 1000,
    End = 2500,
    LineType = ScaleBreakLineType.Wave,
    Fill = new SolidColorBrush(Colors.PaleTurquoise),
    Stroke = new SolidColorBrush(Colors.Black),
    StrokeWidth = 1.5,
    BreakSpacing = 12
});
chart.YAxes.Add(yAxis);
// code omitted for brevity
this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Scale break customization in the .NET MAUI Cartesian Chart](Axis_Images/maui_chart_scalebreaks_customization.png)

## Limitations

The chart skips the scale breaks and draws a regular axis in the following cases:

* The axis is a horizontal axis. Scale breaks work only on the vertical axis.
* The axis is not a `NumericalAxis`.
* The axis has no series, or it has a stacking series such as `StackingColumnSeries`. A stacking series cannot be split across a break.
* The axis is zoomed or panned. The breaks return when the chart is back at the default zoom.
* The axis labels are customized, for example by overriding the `OnCreateLabels` method. A break changes the label sequence, so custom labels cannot follow it.
