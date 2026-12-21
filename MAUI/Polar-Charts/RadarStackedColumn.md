---
layout: post
title: Radar Stacked Column Chart in .NET MAUI Polar Chart | Syncfusion®
description: Radar Stacking Column Chart in .NET MAUI displays data as stacked columns in a polar coordinate system for comparing cumulative values across categories.
platform: maui
control: SfPolarChart
documentation: ug
appliesto: UI Component Suite, Chart SDK
---

# Radar Stacked Column Chart in .NET MAUI Polar Chart

## Radar stacked column chart

To display a stacked column series in a radar chart, instantiate the [PolarStackingColumnSeries](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PolarStackingColumnSeries.html), set the [GridLineType](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.SfPolarChart.html#Syncfusion_Maui_Charts_SfPolarChart_GridLineType) property of [SfPolarChart](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.SfPolarChart.html) to `Polygon`, and add the series to the [Series](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.SfPolarChart.html#Syncfusion_Maui_Charts_SfPolarChart_Series) collection. The polygon grid lines create the radar chart appearance.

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

## Spacing and width

The [Spacing](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PolarColumnSeriesBase.html#Syncfusion_Maui_Charts_PolarColumnSeriesBase_Spacing) property is used to change the spacing between two segments. The default value of the spacing is `0`, and the value ranges from 0 to 1. Here, 1 and 0 correspond to 100% and 0% of the available space, respectively. 

The [Width](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PolarColumnSeriesBase.html#Syncfusion_Maui_Charts_PolarColumnSeriesBase_Width) property is used to change the width of the rectangle. The default value of the width is `0.8`, and the value ranges from 0 to 1.

The following code example demonstrates how to apply the `Spacing` and `Width` properties in a polar stacking column series.

{% tabs %}

{% highlight xaml %}

<chart:SfPolarChart GridLineType="Polygon"> 
    <!-- code omitted for brevity -->
        <chart:PolarStackingColumnSeries ItemsSource="{Binding DataOne}"
                                XBindingPath="Name"
                                YBindingPath="Value"
                                Spacing = "0.3"
                                Width = "0.7"/>

    <chart:PolarStackingColumnSeries ItemsSource="{Binding DataTwo}"
                                XBindingPath="Name"
                                YBindingPath="Value"
                                Spacing = "0.3"
                                Width = "0.7"/>

    <chart:PolarStackingColumnSeries ItemsSource="{Binding DataThree}"
                                XBindingPath="Name"
                                YBindingPath="Value"
                                Spacing = "0.3"
                                Width = "0.7"/>
    
    <chart:PolarStackingColumnSeries ItemsSource="{Binding DataFour}"
                                XBindingPath="Name"
                                YBindingPath="Value"
                                Spacing = "0.3"
                                Width = "0.7"/>

</chart:SfPolarChart>

{% endhighlight %}

{% highlight c# %}

SfPolarChart chart = new SfPolarChart();
chart.GridLineType = PolarChartGridLineType.Polygon;
// code omitted for brevity

PolarStackingColumnSeries seriesOne = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().DataOne,
    XBindingPath = "Name",
    YBindingPath = "Value",
    Spacing = 0.3,
    Width = 0.7,
};

PolarStackingColumnSeries seriesTwo = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().DataTwo,
    XBindingPath = "Name",
    YBindingPath = "Value",
    Spacing = 0.3,
    Width = 0.7,
};

PolarStackingColumnSeries seriesThree = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().DataThree,
    XBindingPath = "Name",
    YBindingPath = "Value",
    Spacing = 0.3,
    Width = 0.7,
};

PolarStackingColumnSeries seriesFour = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().DataFour,
    XBindingPath = "Name",
    YBindingPath = "Value",
    Spacing = 0.3,
    Width = 0.7,
};

chart.Series.Add(seriesOne);
chart.Series.Add(seriesTwo);
chart.Series.Add(seriesThree);
chart.Series.Add(seriesFour);

this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Radar width and spacing in .NET MAUI Polar Chart](Chart-types_images/MAUI_radar_stacked_column_chart_spacing_and_width.png)

## Grouping series

Each series in a polar stacked chart with several series may be difficult to compare. To solve that problem, grouping is used.

The [GroupingLabel](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PolarStackingColumnSeries.html#Syncfusion_Maui_Charts_PolarStackingColumnSeries_GroupingLabel) property is used to group the series, which allows users to assign a label to each polar stacked column series. This label identifies the specific group to which the polar stacked column series belongs and can be used to group similar series.

N> If the [GroupingLabel](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PolarStackingColumnSeries.html#Syncfusion_Maui_Charts_PolarStackingColumnSeries_GroupingLabel) is not provided, the polar stacked column will consider all series as a single group.

{% tabs %}

{% highlight xaml %}

<chart:SfPolarChart GridLineType="Polygon">
    <!-- code omitted for brevity -->
    <chart:PolarStackingColumnSeries ItemsSource="{Binding DataOne}"
                                XBindingPath="Name"
                                YBindingPath="Value"
                                GroupingLabel="GroupOne"/>

    <chart:PolarStackingColumnSeries ItemsSource="{Binding DataTwo}"
                                XBindingPath="Name"
                                YBindingPath="Value"
                                GroupingLabel="GroupTwo"/>

    <chart:PolarStackingColumnSeries ItemsSource="{Binding DataThree}"
                                XBindingPath="Name"
                                YBindingPath="Value"
                                GroupingLabel="GroupOne"/>
    
    <chart:PolarStackingColumnSeries ItemsSource="{Binding DataFour}"
                                XBindingPath="Name"
                                YBindingPath="Value"
                                GroupingLabel="GroupTwo"/>
</chart:SfPolarChart>


{% endhighlight %}

{% highlight c# %}

SfPolarChart chart = new SfPolarChart();
chart.GridLineType = PolarChartGridLineType.Polygon;
// code omitted for brevity

PolarStackingColumnSeries seriesOne = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().DataOne,
    XBindingPath = "Name",
    YBindingPath = "Value",
    GroupingLabel = "GroupOne"
};

PolarStackingColumnSeries seriesTwo = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().DataTwo,
    XBindingPath = "Name",
    YBindingPath = "Value",
    GroupingLabel = "GroupTwo"
};

PolarStackingColumnSeries seriesThree = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().DataThree,
    XBindingPath = "Name",
    YBindingPath = "Value",
    GroupingLabel = "GroupOne"
};

PolarStackingColumnSeries seriesFour = new PolarStackingColumnSeries()
{
    ItemsSource = new ViewModel().DataFour,
    XBindingPath = "Name",
    YBindingPath = "Value",
    GroupingLabel = "GroupTwo"
};

chart.Series.Add(seriesOne);
chart.Series.Add(seriesTwo);
chart.Series.Add(seriesThree);
chart.Series.Add(seriesFour);

this.Content = chart;

{% endhighlight %}

{% endtabs %}

![Radar grouping label in .NET MAUI Polar Chart](Chart-types_images/MAUI_radar_stacked_column_chart_grouping_label.png)