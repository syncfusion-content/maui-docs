---
layout: post
title: Color Bar in .NET MAUI Surface Chart | Syncfusion®
description: Color Bar in .NET MAUI Surface Chart explains how to show, place, and customize the color bar and how to map colors to values.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart color bar, sfSurfaceChart colorbar settings, surface chart palette, surface chart color ranges, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Color Bar in .NET MAUI Surface Chart

The color bar shows how the colors of the chart map to the Y values. It helps you read the height of a point from its color.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started]()** guide.

## Show or hide the color bar

The [ShowColorBar]() property controls whether the chart shows the color bar. The default value is `true`.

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

Use the [ColorBarSettings]() property to customize the color bar. The property accepts a [SurfaceColorBarSettings]() object.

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

The [Placement]() property sets the side of the chart where the color bar appears. The default value is `Auto`. The `SurfaceColorBarPlacement` enum has the following values.

| Value | Description |
|-------|-------------|
| `Auto` | Places the color bar on the right on Windows and macOS, and at the bottom on Android and iOS. |
| `Left` | Places a vertical color bar on the left side of the chart. |
| `Top` | Places a horizontal color bar at the top of the chart, below the title. |
| `Right` | Places a vertical color bar on the right side of the chart. |
| `Bottom` | Places a horizontal color bar at the bottom of the chart. |

![Color bar placement in .NET MAUI Surface Chart.](Images/ColorBar_Images/colorBar_left.png)

### Labels

The [ShowLabels]() property shows or hides the labels of the color bar. The default value is `true`. The [TickCount]() property sets the number of ticks, and so the number of labels, on the color bar. The default value is 5, and the minimum value is 2.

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

The [Thickness]() property sets the thickness of the color strip. The default value is 16.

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

The [LabelStyle]() property customizes the labels of the color bar. The `LabelFormat` property formats the label text.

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

The [TickStyle]() property customizes the ticks of the color bar with a [SurfaceTickStyle]() object. The default `TickSize` is 4.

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

## Color mapping

The color bar shows the colors that the chart uses for the surface. Use the following options to control those colors.

### Palette brushes

The [PaletteBrushes]() property sets the brushes that the chart spreads evenly over the color range, from the lowest to the highest value. The chart uses a default palette when you do not set the property.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart>
    <chart:SfSurfaceChart.PaletteBrushes>
        <SolidColorBrush Color="Blue" />
        <SolidColorBrush Color="Green" />
        <SolidColorBrush Color="Yellow" />
        <SolidColorBrush Color="Red" />
    </chart:SfSurfaceChart.PaletteBrushes>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.PaletteBrushes = new List<Brush>
{
    new SolidColorBrush(Colors.Blue),
    new SolidColorBrush(Colors.Green),
    new SolidColorBrush(Colors.Yellow),
    new SolidColorBrush(Colors.Red)
};

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Palette brushes in .NET MAUI Surface Chart.](Images/ColorBar_Images/paletteBrushes.png)

### Color minimum and maximum

The [ColorMinimum]() and [ColorMaximum]() properties set the values where the palette starts and ends. When they are `null`, the palette uses the minimum and maximum of the Y axis.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart ColorMinimum="-5"
                      ColorMaximum="5" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.ColorMinimum = -5;
surfaceChart.ColorMaximum = 5;

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

### Color ranges

The [ColorRanges]() collection maps bands of Y values to solid colors. Each [SurfaceColorRange]() has a `Start` value, an `End` value, and a `Color` brush. The chart ignores a range that has no color or a `NaN` bound.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart Title="Surface Chart - ColorRanges">
    <chart:SfSurfaceChart.ColorRanges>
        <chart:SurfaceColorRange Start="-8" End="-3" Color="Blue" />
        <chart:SurfaceColorRange Start="-3" End="2" Color="Green" />
        <chart:SurfaceColorRange Start="2" End="8" Color="Red" />
    </chart:SfSurfaceChart.ColorRanges>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.Title = "Surface Chart - ColorRanges";
surfaceChart.ColorRanges.Add(new SurfaceColorRange { Start = -8, End = -3, Color = new SolidColorBrush(Colors.Blue) });
surfaceChart.ColorRanges.Add(new SurfaceColorRange { Start = -3, End = 2, Color = new SolidColorBrush(Colors.Green) });
surfaceChart.ColorRanges.Add(new SurfaceColorRange { Start = 2, End = 8, Color = new SolidColorBrush(Colors.Red) });

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Color ranges in .NET MAUI Surface Chart.](Images/ColorBar_Images/colorRanges.png)
