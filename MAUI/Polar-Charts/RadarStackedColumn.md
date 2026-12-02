---
layout: post
title: Radar Stacked Column Chart in .NET MAUI Polar Chart | Syncfusion®
description: Radar Stacked Column Chart in .NET MAUI Polar Chart displays stacked radial columns in a polar coordinate system, enabling comparison of cumulative values.
platform: maui
control: SfPolarChart
documentation: ug
appliesto: UI Component Suite, Chart SDK
---

# Radar Stacked Column Chart in .NET MAUI Polar Chart

## Radar Stacked Column Chart

To display a stacked column series in a radar chart, instantiate the [PolarStackingColumnSeries](), set the [GridLineType](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.SfPolarChart.html#Syncfusion_Maui_Charts_SfPolarChart_GridLineType) property of [SfPolarChart](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.SfPolarChart.html) to `Polygon`, and add the series to the [Series](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.SfPolarChart.html#Syncfusion_Maui_Charts_SfPolarChart_Series) collection. The polygon grid lines create the radar chart appearance.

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

    <chart:PolarStackingColumnSeries ItemsSource="{Binding DataOne}"
                                XBindingPath="Name"
                                YBindingPath="Value"/>

    <chart:PolarStackingColumnSeries ItemsSource="{Binding DataTwo}"
                                XBindingPath="Name"
                                YBindingPath="Value"/>

    <chart:PolarStackingColumnSeries ItemsSource="{Binding DataThree}"
                                XBindingPath="Name"
                                YBindingPath="Value"/>
    
    <chart:PolarStackingColumnSeries ItemsSource="{Binding DataFour}"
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

PolarStackingColumnSeries seriesOne = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().DataOne,
    XBindingPath = "Name",
    YBindingPath = "Value",
};

PolarStackingColumnSeries seriesTwo = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().DataTwo,
    XBindingPath = "Name",
    YBindingPath = "Value",
};

PolarStackingColumnSeries seriesThree = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().DataThree,
    XBindingPath = "Name",
    YBindingPath = "Value",
};

PolarStackingColumnSeries seriesFour = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().DataFour,
    XBindingPath = "Name",
    YBindingPath = "Value",
};

chart.Series.Add(seriesOne);
chart.Series.Add(seriesTwo);
chart.Series.Add(seriesThree);
chart.Series.Add(seriesFour);

this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Radar stacked column chart type in .NET MAUI Radar Chart](Chart-types_images/MAUI_radar_stacked_column_chart.png)