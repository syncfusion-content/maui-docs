---
layout: post
title: Axis Labels in .NET MAUI Surface Chart | Syncfusion®
description: Axis Labels in .NET MAUI Surface Chart explains how to customize the label text style and format of an axis.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart axis labels, surface chart label style, surface chart label format, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Axis Labels in .NET MAUI Surface Chart

Axis labels show values along the X, Y, and Z axes, such as measurements or category values, helping users interpret the chart. The chart generates labels from the axis range and the data values mapped to that axis by the corresponding `XBindingPath`, `YBindingPath`, or `ZBindingPath` property. Use an axis's [LabelStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html#Syncfusion_Maui_SurfaceChart_SurfaceAxis_LabelStyle) property to customize the labels' appearance and format. This property accepts a [SurfaceLabelStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLabelStyle.html) object.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/surfacechart/getting-started)** guide.

## Label Style

Use the following properties of `SurfaceLabelStyle` to change the look of the labels.

* [TextColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLabelStyle.html#Syncfusion_Maui_SurfaceChart_SurfaceLabelStyle_TextColor): Gets or sets the color of the label text.
* [FontSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLabelStyle.html#Syncfusion_Maui_SurfaceChart_SurfaceLabelStyle_FontSize): Gets or sets the size of the label text.
* [FontFamily](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLabelStyle.html#Syncfusion_Maui_SurfaceChart_SurfaceLabelStyle_FontFamily): Gets or sets the font family of the label text.
* [FontAttributes](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLabelStyle.html#Syncfusion_Maui_SurfaceChart_SurfaceLabelStyle_FontAttributes): Gets or sets the font attributes, such as bold or italic.
* [Margin](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLabelStyle.html#Syncfusion_Maui_SurfaceChart_SurfaceLabelStyle_Margin): Gets or sets the space around each label.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.LabelStyle>
                <chart:SurfaceLabelStyle TextColor="Red"
                                         FontSize="14"
                                         FontAttributes="Italic" />
            </chart:SurfaceAxis.LabelStyle>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.XAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.XAxis = new SurfaceAxis
{
    LabelStyle = new SurfaceLabelStyle
    {
        TextColor = Colors.Red,
        FontSize = 14,
        FontAttributes = FontAttributes.Italic
    }
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Axis label customization in .NET MAUI Surface Chart.](../Images/Axis_Images/label_customization.png)

## Label Format

The [LabelFormat](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceLabelStyle.html#Syncfusion_Maui_SurfaceChart_SurfaceLabelStyle_LabelFormat) property of `SurfaceLabelStyle` gets or sets a .NET numeric format string for the label text. By default, labels show at most one decimal digit and omit trailing zeros. A custom format replaces this default.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.YAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.LabelStyle>
                <chart:SurfaceLabelStyle LabelFormat="0.00" />
            </chart:SurfaceAxis.LabelStyle>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.YAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.YAxis = new SurfaceAxis
{
    LabelStyle = new SurfaceLabelStyle { LabelFormat = "0.00" }
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Axis label format in .NET MAUI Surface Chart.](../Images/Axis_Images/labelFormat_customization.png)
