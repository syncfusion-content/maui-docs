---
layout: post
title: Getting started with .NET MAUI Radial Gauge | Syncfusion®
description: Learn how to get started with the Syncfusion® .NET MAUI Radial Gauge control. Explore setup, axes, pointers, ranges, annotations, and customization features.
platform: maui
control: SfRadialGauge
documentation: ug
appliesto: UI Component Suite, Chart SDK
---

# Getting started with .NET MAUI Radial Gauge

This section explains the steps required to add the [`.NET MAUI Radial Gauge`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Gauges.SfRadialGauge.html) control and its elements such as axis, range, pointer, and annotation. This section covers only the basic features needed to get started with the Syncfusion® Radial Gauge control. Follow the steps below to add a .NET MAUI Radial Gauge control to your project.

To get started quickly with our .NET MAUI Radial Gauge, you can check the following video.

<style>#MAUIRadialGaugeVideoTutorial{width : 90% !important; height: 400px !important }</style> <iframe id='MAUIRadialGaugeVideoTutorial' src='https://www.youtube.com/embed/gagnYotFp48'></iframe>

{% tabcontents %}
{% tabcontent Visual Studio %}

## Prerequisites
Before proceeding, ensure the following are set up:

1. Install [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later.
2. Set up a .NET MAUI environment with Visual Studio 2022 v17.12 or later.

## Step 1: Create a new .NET MAUI project

1. Go to **File > New > Project** and choose the **.NET MAUI App** template.
2. Name the project and choose a location. Then click **Next**.
3. Select the .NET framework version and click **Create**.

## Step 2: Install the Syncfusion<sup>&reg;</sup> .NET MAUI Radial Gauge NuGet package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for [Syncfusion.Maui.Gauges](https://www.nuget.org/packages/Syncfusion.Maui.Gauges/) and install the latest version.
3. Ensure the necessary dependencies are installed correctly, and the project is restored.

{% endtabcontent %}
{% tabcontent Visual Studio Code %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later.
2. Set up a .NET MAUI environment with Visual Studio Code.
3. Ensure that the .NET MAUI workloads are installed and configured as described [here](https://learn.microsoft.com/en-us/dotnet/maui/get-started/installation?view=net-maui-9.0&tabs=visual-studio-code).

## Step 1: Create a new .NET MAUI project

1. Open the command palette by pressing `Ctrl+Shift+P` and type **.NET:New Project** and enter.
2. Choose the **.NET MAUI App** template.
3. Select the project location, type the project name and press **Enter**.
4. Then choose **Create project.**

## Step 2: Install the Syncfusion<sup>&reg;</sup> .NET MAUI Radial Gauge NuGet package

1. Press <kbd>Ctrl</kbd> + <kbd>`</kbd> (backtick) to open the integrated terminal in Visual Studio Code.
2. Ensure you're in the project root directory where your .csproj file is located.
3. Run the command `dotnet add package Syncfusion.Maui.Gauges` to install the Syncfusion<sup>®</sup> .NET MAUI Gauges NuGet package.
4. To ensure all dependencies are installed, run `dotnet restore`.

{% endtabcontent %}
{% tabcontent JetBrains Rider %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later.
2. Set up a .NET MAUI environment with JetBrains Rider 2024.3 or later.
3. Make sure the MAUI workloads are installed and configured as described in the [Rider documentation](https://www.jetbrains.com/help/rider/MAUI.html#before-you-start).

## Step 1: Create a new .NET MAUI project

1. Go to **File > New Solution**, select **.NET (C#)**, and choose the **.NET MAUI App** template.
2. Enter the project name, solution name, and location.
3. Select the .NET framework version and click **Create**.

## Step 2: Install the Syncfusion<sup>®</sup> MAUI Radial Gauge package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for [Syncfusion.Maui.Gauges](https://www.nuget.org/packages/Syncfusion.Maui.Gauges/) and install the latest version.
3. Ensure the necessary dependencies are installed correctly and that the project is restored. If not, open the terminal in Rider and run `dotnet restore`.

{% endtabcontent %}
{% endtabcontents %}

## Step 3: Register Syncfusion handler

Make sure to add the namespace.

{% tabs %}
{% highlight c# %}

using Syncfusion.Maui.Core.Hosting;

{% endhighlight %}
{% endtabs %}

Register the Syncfusion core handler in your `CreateMauiApp` method of `MauiProgram.cs` file to use Syncfusion controls.

{% tabs %}
{% highlight c# %}

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
            .UseMauiApp<App>()
            .ConfigureSyncfusionCore()
            .ConfigureFonts(fonts =>
            {
                fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
                fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
            });

#if DEBUG
        builder.Logging.AddDebug();
#endif

        return builder.Build();
    }
}

{% endhighlight %} 
{% endtabs %}

## Step 4: Import Radial Gauge namespace

Add the following namespace in your XAML or C#.

{% tabs %}
{% highlight xaml %}

xmlns:gauge = "clr-namespace:Syncfusion.Maui.Gauges;assembly=Syncfusion.Maui.Gauges"

{% endhighlight %}
{% highlight c# %}

using Syncfusion.Maui.Gauges;

{% endhighlight %}
{% endtabs %}

## Step 5: Add the Radial Gauge component

Learn how to initialize the `Syncfusion .NET MAUI SfRadialGauge` control and configure its elements such as Axes, Ranges, Pointers, and Annotations to visualize data effectively.

{% tabs %}
{% highlight xaml %}

<gauge:SfRadialGauge>
    <gauge:SfRadialGauge.Axes>
        <gauge:RadialAxis Interval = "10"
                          Maximum = "150" >
            <gauge:RadialAxis.Ranges>
                <gauge:RadialRange StartValue = "0"
                                   EndValue = "50"
                                   Fill = "Red" />
                <gauge:RadialRange StartValue = "50"
                                   EndValue = "100"
                                   Fill = "Orange" />
                <gauge:RadialRange StartValue = "100"
                                   EndValue = "150"
                                   Fill = "Green" />
            </gauge:RadialAxis.Ranges>
            <gauge:RadialAxis.Pointers>
                <gauge:NeedlePointer Value = "90" />
            </gauge:RadialAxis.Pointers>
            <gauge:RadialAxis.Annotations>
                <gauge:GaugeAnnotation x:Name = "annotation"
                                       DirectionUnit = "Angle"
                                       DirectionValue = "90"
                                       PositionFactor = "0.5">
                    <gauge:GaugeAnnotation.Content>
                         <Label Text = "90"
                                FontSize = "25"
                                FontAttributes = "Bold" 
                                TextColor = "Black"/>
                    </gauge:GaugeAnnotation.Content>
                </gauge:GaugeAnnotation>
            </gauge:RadialAxis.Annotations>
        </gauge:RadialAxis>
    </gauge:SfRadialGauge.Axes>
</gauge:SfRadialGauge>

{% endhighlight %}

{% highlight c# %}

var gauge = new SfRadialGauge();
var axis = new RadialAxis
{
    Maximum = 150,
    Interval = 10
};

axis.Ranges.Add(new RadialRange { StartValue = 0, EndValue = 50, Fill = Colors.Red });
axis.Ranges.Add(new RadialRange { StartValue = 50, EndValue = 100, Fill = Colors.Orange });
axis.Ranges.Add(new RadialRange { StartValue = 100, EndValue = 150, Fill = Colors.Green });

axis.Pointers.Add(new NeedlePointer { Value = 90 });

var annotation = new GaugeAnnotation
{
    DirectionUnit = AnnotationDirection.Angle,
    DirectionValue = 90,
    PositionFactor = 0.5,
    Content = new Label
    {
        Text = "90",
        FontSize = 25,
        FontAttributes = FontAttributes.Bold,
        TextColor = Colors.Black
    }
};

axis.Annotations.Add(annotation);
gauge.Axes.Add(axis);
Content = gauge;

{% endhighlight %}
{% endtabs %}

<img alt = "MAUI Radial Gauge with Annotation" src = "images/getting-started/maui-radial-gauge-gettingstarted.png" width = "404" />

You can download the Radial Gauge Getting Started sample from [GitHub](https://github.com/SyncfusionExamples/MAUI-Radial-Gauge-Getting-Started-).

N> You can refer to our [.NET MAUI Radial Gauge](https://www.syncfusion.com/maui-controls/maui-radial-gauge) feature tour page for its groundbreaking feature representations. You can also explore our [.NET MAUI Radial Gauge Example](https://github.com/syncfusion/maui-demos/tree/master/MAUI/Gauges/SampleBrowser.Maui.Gauges/Samples/RadialGauge) that shows you how to render the Radial Gauge in .NET MAUI.