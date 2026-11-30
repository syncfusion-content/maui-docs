---
layout: post
title: Radar Stacked Column Chart in .NET MAUI Polar Chart | Syncfusion®
description: Radar Stacked Column Chart in .NET MAUI Polar Chart displays stacked radial columns, enabling comparison of multiple values across categories.
platform: maui
control: SfPolarChart
documentation: ug
appliesto: UI Component Suite, Chart SDK
---

# Radar Stacked Column Chart in .NET MAUI Polar Chart

## Radar Stacked Column Chart

To display a stacked column series in a radar chart, instantiate the [PolarStackingColumnSeries](), set the [GridLineType](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.SfPolarChart.html#Syncfusion_Maui_Charts_SfPolarChart_GridLineType) property of `SfPolarChart` to `Polygon`, and add the series to the `Series` collection. The polygon grid lines create the radar chart appearance.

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

    <chart:PolarStackingColumnSeries ItemsSource="{Binding Data1}"
                                XBindingPath="Name"
                                YBindingPath="Value"/>

    <chart:PolarStackingColumnSeries ItemsSource="{Binding Data2}"
                                XBindingPath="Name"
                                YBindingPath="Value"/>

    <chart:PolarStackingColumnSeries ItemsSource="{Binding Data3}"
                                XBindingPath="Name"
                                YBindingPath="Value"/>
    
    <chart:PolarStackingColumnSeries ItemsSource="{Binding Data4}"
                                XBindingPath="Name"
                                YBindingPath="Value"/>

</chart:SfPolarChart>

{% endhighlight %}

{% highlight c# %}

SfPolarChart chart = new SfPolarChart();
chart.GridLineType = PolarChartGridLineType.Polygon;

CategoryAxis primaryAxis = new CategoryAxis();
chart.PrimaryAxis = primaryAxis;

NumericalAxis secondaryAxis = new NumericalAxis();
chart.SecondaryAxis = secondaryAxis;

PolarStackingColumnSeries series1 = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().Data1,
    XBindingPath = "Name",
    YBindingPath = "Value",
};

PolarStackingColumnSeries series2 = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().Data2,
    XBindingPath = "Name",
    YBindingPath = "Value",
};

PolarStackingColumnSeries series3 = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().Data3,
    XBindingPath = "Name",
    YBindingPath = "Value",
};

PolarStackingColumnSeries series4 = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().Data4,
    XBindingPath = "Name",
    YBindingPath = "Value",
};

chart.Series.Add(series1);
chart.Series.Add(series2);
chart.Series.Add(series3);
chart.Series.Add(series4);
this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Radar stacked column chart type in .NET MAUI Radar Chart](Chart-types_images/MAUI_radar_stacked_column_chart.png)