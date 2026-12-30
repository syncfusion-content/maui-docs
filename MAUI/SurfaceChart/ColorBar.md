---
layout: post
title: Color Bar in .NET MAUI Surface Chart | Syncfusion®
description: Color Bar in .NET MAUI Surface Chart explains how to show, place, and customize the color bar, which maps data values to colors.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart color bar, surface chart color bar settings, surface chart color bar placement, surface chart color bar labels, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Color Bar in .NET MAUI Surface Chart

The color bar shows how the colors of the chart map to the Y values. It helps you read the height of a point from its color.

To customize how colors represent values on the surface, see [Appearance](https://help.syncfusion.com/maui/surfacechart/appearance).

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/surfacechart/getting-started)** guide.

## Enable Color bar

The [ShowColorBar](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_ShowColorBar) property controls whether the chart shows the color bar. The default value is `true`.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart ShowColorBar="False" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.ShowColorBar = false;

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

## Color bar settings

Use the [ColorBarSettings](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_ColorBarSettings) property to customize the color bar. The property accepts a [SurfaceColorBarSettings](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceColorBarSettings.html) object.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.ColorBarSettings>
        <chart:SurfaceColorBarSettings Placement="Bottom" />
    </chart:SfSurfaceChart.ColorBarSettings>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.ColorBarSettings = new SurfaceColorBarSettings
{
    Placement = SurfaceColorBarPlacement.Bottom
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Color bar in .NET MAUI Surface Chart.](Images/ColorBar_Images/colorBar_bottom.png)

### Placement

The [Placement](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceColorBarSettings.html#Syncfusion_Maui_SurfaceChart_SurfaceColorBarSettings_Placement) property sets the side of the chart where the color bar appears. The default value is `Auto`. The `SurfaceColorBarPlacement` enum has the following values.

| Value | Description |
|-------|-------------|
| `Auto` | Places the color bar on the right on Windows and macOS, and at the bottom on Android and iOS. |
| `Left` | Places a vertical color bar on the left side of the chart. |
| `Top` | Places a horizontal color bar at the top of the chart, below the title. |
| `Right` | Places a vertical color bar on the right side of the chart. |
| `Bottom` | Places a horizontal color bar at the bottom of the chart. |

![Color bar placement in .NET MAUI Surface Chart.](Images/ColorBar_Images/colorBar_left.png)

### Labels

The [ShowLabels](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceColorBarSettings.html#Syncfusion_Maui_SurfaceChart_SurfaceColorBarSettings_ShowLabels) property shows or hides the labels of the color bar. The default value is `true`. The [TickCount](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceColorBarSettings.html#Syncfusion_Maui_SurfaceChart_SurfaceColorBarSettings_TickCount) property sets the number of ticks, and so the number of labels, on the color bar. The default value is 5, and the minimum value is 2.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.ColorBarSettings>
        <chart:SurfaceColorBarSettings ShowLabels="True"
                                       TickCount="7" />
    </chart:SfSurfaceChart.ColorBarSettings>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.ColorBarSettings = new SurfaceColorBarSettings
{
    ShowLabels = true,
    TickCount = 7
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

### Thickness

The [Thickness](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceColorBarSettings.html#Syncfusion_Maui_SurfaceChart_SurfaceColorBarSettings_Thickness) property sets the thickness of the color strip. The default value is 16.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.ColorBarSettings>
        <chart:SurfaceColorBarSettings Thickness="24" />
    </chart:SfSurfaceChart.ColorBarSettings>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.ColorBarSettings = new SurfaceColorBarSettings
{
    Thickness = 24
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

### Label style

The [LabelStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceColorBarSettings.html#Syncfusion_Maui_SurfaceChart_SurfaceColorBarSettings_LabelStyle) property customizes the labels of the color bar. The `LabelFormat` property formats the label text.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.ColorBarSettings>
        <chart:SurfaceColorBarSettings>
            <chart:SurfaceColorBarSettings.LabelStyle>
                <chart:SurfaceColorBarLabelStyle TextColor="Red"
                                                 FontSize="16"
                                                 LabelFormat="0.0" />
            </chart:SurfaceColorBarSettings.LabelStyle>
        </chart:SurfaceColorBarSettings>
    </chart:SfSurfaceChart.ColorBarSettings>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.ColorBarSettings = new SurfaceColorBarSettings
{
    LabelStyle = new SurfaceColorBarLabelStyle
    {
        TextColor = Colors.Red,
        FontSize = 16,
        LabelFormat = "0.0"
    }
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Color bar label style in .NET MAUI Surface Chart.](Images/ColorBar_Images/colorBar_labelStyle.png)

### Tick style

The [TickStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceColorBarSettings.html#Syncfusion_Maui_SurfaceChart_SurfaceColorBarSettings_TickStyle) property customizes the ticks of the color bar with a [SurfaceTickStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SurfaceTickStyle.html) object. The default `TickSize` is 4.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.ColorBarSettings>
        <chart:SurfaceColorBarSettings>
            <chart:SurfaceColorBarSettings.TickStyle>
                <chart:SurfaceTickStyle Stroke="Red"
                                        StrokeWidth="3"
                                        TickSize="12" />
            </chart:SurfaceColorBarSettings.TickStyle>
        </chart:SurfaceColorBarSettings>
    </chart:SfSurfaceChart.ColorBarSettings>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.ColorBarSettings = new SurfaceColorBarSettings
{
    TickStyle = new SurfaceTickStyle
    {
        Stroke = Colors.Red,
        StrokeWidth = 3,
        TickSize = 12
    }
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Color bar tick style in .NET MAUI Surface Chart.](Images/ColorBar_Images/colorBar_tickStyle.png)
