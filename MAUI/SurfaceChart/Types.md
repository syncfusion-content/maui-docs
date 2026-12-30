---
layout: post
title: Types in .NET MAUI Surface Chart | Syncfusion®
description: Types in .NET MAUI Surface Chart explains how to render data as a surface, wireframe surface, contour, or wireframe contour.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart types, surface chart wireframe, surface chart contour, surface chart type, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Types in .NET MAUI Surface Chart

The .NET MAUI Surface Chart has four types: `Surface`, `WireframeSurface`, `Contour`, and `WireframeContour`. The [Type](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_Type) property specifies which type to use, and its default value is `Surface`.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/surfacechart/getting-started)** guide.

## Surface

The surface type draws the data as a filled three-dimensional surface. The colors of the surface follow the Y values.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart Type="Surface"
                      ItemsSource="{Binding Data}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.Type = SurfaceType.Surface;
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Surface type in .NET MAUI Surface Chart.](Images/Types_Images/surface.png)

## Wireframe Surface

The wireframe surface type draws the mesh of the surface on top of the filled surface. Use the [WireframeStroke](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_WireframeStroke) and [WireframeStrokeWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_WireframeStrokeWidth) properties to style the mesh lines. The default stroke width is 1.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart Type="WireframeSurface"
                      WireframeStroke="Black"
                      WireframeStrokeWidth="0.5"
                      ItemsSource="{Binding Data}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.Type = SurfaceType.WireframeSurface;
surfaceChart.WireframeStroke = Colors.Black;
surfaceChart.WireframeStrokeWidth = 0.5;
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Wireframe surface type in .NET MAUI Surface Chart.](Images/Types_Images/wireframe_surface.png)

## Contour

The contour type shows the data in a two-dimensional, top-down view. Colored bands group the points with similar Y values. The contour types always use a fixed top-down view, so rotation does not apply to them.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart Type="Contour"
                      ItemsSource="{Binding Data}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.Type = SurfaceType.Contour;
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Contour type in .NET MAUI Surface Chart.](Images/Types_Images/contour.png)

### Contour Lines

Set the [ShowContourLine](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_ShowContourLine) property to `true` to draw lines along the edges of the colored bands. The default value is `false`. The property applies only to the `Contour` and `WireframeContour` types.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart Type="Contour"
                      ShowContourLine="True"
                      ItemsSource="{Binding Data}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.Type = SurfaceType.Contour;
surfaceChart.ShowContourLine = true;
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Contour lines in .NET MAUI Surface Chart.](Images/Types_Images/contourlines.png)

## Wireframe Contour

The wireframe contour type draws the mesh over the contour. The `WireframeStroke` and `WireframeStrokeWidth` properties style the mesh lines in the same way as in the wireframe surface type.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart Type="WireframeContour"
                      ItemsSource="{Binding Data}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.Type = SurfaceType.WireframeContour;
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Wireframe contour type in .NET MAUI Surface Chart.](Images/Types_Images/wireframe_contour.png)
