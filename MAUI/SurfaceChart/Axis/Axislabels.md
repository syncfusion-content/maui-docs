---
layout: post
title: Axis Labels in .NET MAUI Surface Chart | Syncfusion®
description: Axis Labels in .NET MAUI Surface Chart explains how to customize the label text style and format of an axis.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart axis labels, sfSurfaceChart label style, surface chart label format, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Axis Labels in .NET MAUI Surface Chart

The axis labels show the value of each major tick. Use the [LabelStyle]() property of an axis to customize them. The property accepts a [SurfaceLabelStyle]() object.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started]()** guide.

## Label style

Use the following properties of `SurfaceLabelStyle` to change the look of the labels.

* [TextColor](): Sets the color of the label text.
* [FontSize](): Sets the size of the label text.
* [FontFamily](): Sets the font family of the label text.
* [FontAttributes](): Sets the font attributes, such as bold or italic.
* [Margin](): Sets the space around each label.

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

## Label format

The [LabelFormat]() property formats the label text with a .NET numeric format string. By default, the labels show at most one decimal digit and no trailing zeros. A format you set replaces the default.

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
