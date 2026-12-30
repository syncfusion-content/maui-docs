---
layout: post
title: Axis Title in .NET MAUI Surface Chart | Syncfusion®
description: Axis Title in .NET MAUI Surface Chart provides descriptive text for chart axes, helping clarify data context and improve chart understanding.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart axis title, surface chart axis title, surface chart axis labeling, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Axis Title in .NET MAUI Surface Chart

An axis title describes the values represented along that axis. Assign a [SurfaceAxisTitle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxisTitle.html) object to the axis's [Title](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxis.html#Syncfusion_Maui_SurfaceChart_SurfaceAxis_Title) property to display a title; axes do not display one by default.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/surfacechart/getting-started)** guide.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="East-West (km)" />
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.XAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.XAxis = new SurfaceAxis
{
    Title = new SurfaceAxisTitle { Text = "East-West (km)" }
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Axis title in .NET MAUI Surface Chart.](../Images/Axis_Images/axis_title.png)

## Title Customization

Use the following properties of `SurfaceAxisTitle` to customize the title.

* [TextColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxisTitle.html#Syncfusion_Maui_SurfaceChart_SurfaceAxisTitle_TextColor): Gets or sets the color of the title text.
* [FontSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxisTitle.html#Syncfusion_Maui_SurfaceChart_SurfaceAxisTitle_FontSize): Gets or sets the size of the title text.
* [FontFamily](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxisTitle.html#Syncfusion_Maui_SurfaceChart_SurfaceAxisTitle_FontFamily): Gets or sets the font family of the title text.
* [FontAttributes](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxisTitle.html#Syncfusion_Maui_SurfaceChart_SurfaceAxisTitle_FontAttributes): Gets or sets the font attributes, such as bold or italic.
* [Margin]https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceAxisTitle.html#Syncfusion_Maui_SurfaceChart_SurfaceAxisTitle_Margin): Gets or sets the space around the title.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.YAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="Elevation (m)"
                                        TextColor="Red"
                                        FontSize="16"
                                        FontAttributes="Bold"
                                        Margin="5" />
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.YAxis>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.YAxis = new SurfaceAxis
{
    Title = new SurfaceAxisTitle
    {
        Text = "Elevation (m)",
        TextColor = Colors.Red,
        FontSize = 16,
        FontAttributes = FontAttributes.Bold,
        Margin = new Thickness(5)
    }
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Axis title customization in .NET MAUI Surface Chart.](../Images/Axis_Images/axis_title_customization.png)
