---
layout: post
title: Radar Column Chart in .NET MAUI Polar Chart | Syncfusion®
description: Radar Column Chart in .NET MAUI displays data as columns in a polar coordinate system for comparing values across categories.
platform: maui
control: SfPolarChart
documentation: ug
appliesto: UI Component Suite, Chart SDK
---

# Radar Column Chart in .NET MAUI Polar Chart

## Radar column chart

To display an column series in a radar chart, instantiate the [PolarColumnSeries](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PolarColumnSeries.html), set the [GridLineType](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.SfPolarChart.html#Syncfusion_Maui_Charts_SfPolarChart_GridLineType) property of [SfPolarChart](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.SfPolarChart.html) to `Polygon`, and add the series to the [Series](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.SfPolarChart.html#Syncfusion_Maui_Charts_SfPolarChart_Series) collection. The polygon grid lines create the radar chart appearance.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfPolarChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/polar-charts/getting-started)** guide.

{% tabs %}

{% highlight xaml %}

<chart:SfPolarChart GridLineType="Polygon">

    <chart:SfPolarChart.PrimaryAxis>
        <chart:CategoryAxis/>
    </chart:SfPolarChart.PrimaryAxis>

    <chart:SfPolarChart.SecondaryAxis>
        <chart:NumericalAxis/>
    </chart:SfPolarChart.SecondaryAxis>

    <chart:PolarColumnSeries ItemsSource="{Binding PlantDetails}"
                           XBindingPath="Direction"
                           YBindingPath="Tree"/>

</chart:SfPolarChart>

{% endhighlight %}

{% highlight c# %}

SfPolarChart chart = new SfPolarChart();
chart.GridLineType = PolarChartGridLineType.Polygon;

CategoryAxis primaryAxis = new CategoryAxis();
chart.PrimaryAxis = primaryAxis;

NumericalAxis secondaryAxis = new NumericalAxis();
chart.SecondaryAxis = secondaryAxis;

PolarColumnSeries series = new PolarColumnSeries()
{
    ItemsSource = new PlantViewModel().PlantDetails,
    XBindingPath = "Direction",
    YBindingPath = "Tree"
};

chart.Series.Add(series);

this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Radar column chart type in .NET MAUI Radar Chart](Chart-types_images/MAUI_radar_column_chart.png)

## Spacing and width

The [Spacing](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PolarColumnSeriesBase.html#Syncfusion_Maui_Charts_PolarColumnSeriesBase_Spacing) property is used to change the spacing between two segments. The default value of the spacing is `0`, and the value ranges from 0 to 1. Here, 1 and 0 correspond to 100% and 0% of the available space, respectively. 

The [Width](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PolarColumnSeriesBase.html#Syncfusion_Maui_Charts_PolarColumnSeriesBase_Width) property is used to change the width of the rectangle. The default value of the width is `0.8`, and the value ranges from 0 to 1.

The following code example demonstrates how to apply the `Spacing` and `Width` properties in a polar column series.

{% tabs %}

{% highlight xaml %}

<chart:SfPolarChart GridLineType="Polygon"> 
    <!-- code omitted for brevity -->
    <chart:PolarColumnSeries ItemsSource = "{Binding PlantDetails}"
                           XBindingPath = "Direction"
                           YBindingPath = "Tree"
                           Spacing="0.3"
                           Width="0.7"/>
</chart:SfPolarChart>

{% endhighlight %}

{% highlight c# %}

SfPolarChart chart = new SfPolarChart();
chart.GridLineType = PolarChartGridLineType.Polygon;
// code omitted for brevity
PolarColumnSeries series = new PolarColumnSeries()
{
    ItemsSource = new PlantViewModel().PlantDetails,
    XBindingPath = "Direction",
    YBindingPath = "Tree",
    Spacing = 0.3,
    Width = 0.7,
};

chart.Series.Add(series);
this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Radar width and spacing in .NET MAUI Polar Chart](Chart-types_images/MAUI_radar_column_chart_spacing_and_width.png)

## Corner radius

The [CornerRadius](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PolarColumnSeries.html#Syncfusion_Maui_Charts_PolarColumnSeries_CornerRadius) property is used to apply rounded corners to the segments of a [PolarColumnSeries](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PolarColumnSeries.html).

The following code example demonstrates how to apply the `CornerRadius` property in a polar column series.

{% tabs %}

{% highlight xaml %}

<chart:SfPolarChart GridLineType="Polygon"> 
    <!-- code omitted for brevity -->
    <chart:PolarColumnSeries ItemsSource = "{Binding PlantDetails}"
                           XBindingPath = "Direction"
                           YBindingPath = "Tree"
                           CornerRadius = "5"/>
</chart:SfPolarChart>

{% endhighlight %}

{% highlight c# %}

SfPolarChart chart = new SfPolarChart();
chart.GridLineType = PolarChartGridLineType.Polygon;
// code omitted for brevity
PolarColumnSeries series = new PolarColumnSeries()
{
    ItemsSource = new PlantViewModel().PlantDetails,
    XBindingPath = "Direction",
    YBindingPath = "Tree",
    CornerRadius = "5"
};

chart.Series.Add(series);
this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Radar corner radius in .NET MAUI Polar Chart](Chart-types_images/MAUI_radar_column_chart_corner_radius.png)