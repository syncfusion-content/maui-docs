---
layout: post
title: Rotation in .NET MAUI Surface Chart | Syncfusion®
description: Rotation in .NET MAUI Surface Chart explains how to rotate and tilt the chart by touch or by setting the rotation and tilt angles.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart rotation, surface chart rotate tilt, surface chart enable rotation, syncfusion surface chart maui.
appliesto: UI Component Suite, Chart SDK
---

# Rotation in .NET MAUI Surface Chart

The Surface Chart lets you explore three-dimensional data from different angles. Drag the chart to rotate it, or set the [Rotate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_Rotate) and [Tilt](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_Tilt) properties to specify the view.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **SfSurfaceChart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/surfacechart/getting-started)** guide.

## Enable Rotation

The [EnableRotation](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_EnableRotation) property controls whether the user can rotate the chart by dragging. The default value is `true`. Set the property to `false` to lock the view. The `Rotate` and `Tilt` properties still apply when rotation is disabled.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart EnableRotation="False"
                      Rotate="45"
                      Tilt="30" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.EnableRotation = false;
surfaceChart.Rotate = 45;
surfaceChart.Tilt = 30;

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

N> The `Contour` and `WireframeContour` types always use a fixed top-down view. Rotation does not apply to them.

## Rotate

The [Rotate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_Rotate) property sets the angle of rotation around the vertical axis, in degrees. The chart wraps the angle to the range from `0` to `360`. The default value is `10`.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart Rotate="45" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.Rotate = 45;

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

## Tilt

The [Tilt](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_Tilt) property sets the elevation of the view, in degrees. The chart limits the angle to the range from `-90` to `90`. The default value is `10`. A negative value views the surface from below.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart Tilt="30" />

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.Tilt = 30;

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Rotation in .NET MAUI Surface Chart.](Images/rotation.gif)