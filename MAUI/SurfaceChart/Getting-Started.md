---
layout: post
title: Getting Started with .NET MAUI Surface Chart | Syncfusion®
description: Learn how to get started with the Syncfusion® .NET MAUI Surface Chart control. Explore setup, data binding, axes, color bar, and rotation features.
platform: maui
control: SfSurfaceChart
documentation: ug
keywords: .net maui surface chart, .net maui 3d chart, surface chart maui, syncfusion surface chart maui, maui chart control, surface chart example maui.
appliesto: UI Component Suite, Chart SDK
---

# Getting Started with .NET MAUI Surface Chart

This section explains how to populate the [Surface Chart]() with data, a title, axis titles, and a color bar, as well as the essential aspects of getting started with the chart.

{% tabcontents %}
{% tabcontent Visual Studio %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later.
2. Set up a .NET MAUI environment with Visual Studio 2022 v17.12 or later.

## Step 1: Create a new .NET MAUI project

1. Go to **File > New > Project** and choose the **.NET MAUI App** template.
2. Name the project and choose a location. Click **Next**.
3. Select the .NET framework version and click **Create**.

## Step 2: Install the Syncfusion<sup>®</sup> .NET MAUI Surface Chart package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for [Syncfusion.Maui.SurfaceChart]() and install the latest version.
3. Ensure the necessary dependencies are installed correctly, and the project is restored.

{% endtabcontent %}
{% tabcontent Visual Studio Code %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later.
2. Set up a .NET MAUI environment with Visual Studio Code.
3. Ensure that the .NET MAUI workloads are installed and configured as described [here](https://learn.microsoft.com/en-us/dotnet/maui/get-started/installation?view=net-maui-9.0&tabs=visual-studio-code).

## Step 1: Create a new .NET MAUI project

1. Open the command palette by pressing `Ctrl+Shift+P`, type **.NET: New Project**, and press **Enter**.
2. Choose the **.NET MAUI App** template.
3. Select the project location, type the project name, and press **Enter**.
4. Then choose **Create project**.

## Step 2: Install the Syncfusion<sup>®</sup> .NET MAUI Surface Chart package

1. Press <kbd>Ctrl</kbd> + <kbd>`</kbd> (backtick) to open the integrated terminal in Visual Studio Code.
2. Ensure you're in the project root directory where your .csproj file is located.
3. Run the command `dotnet add package Syncfusion.Maui.SurfaceChart` to install the Syncfusion<sup>®</sup> .NET MAUI Surface Chart NuGet package.
4. To ensure all dependencies are installed, run `dotnet restore`.

{% endtabcontent %}
{% tabcontent JetBrains Rider %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later.
2. Set up a .NET MAUI environment with JetBrains Rider 2024.3 or later.
3. Make sure the MAUI workloads are installed and configured as described [here.](https://www.jetbrains.com/help/rider/MAUI.html#before-you-start)

## Step 1: Create a new .NET MAUI project

1. Go to **File > New Solution.** Select .NET (C#) and choose the .NET MAUI App template.
2. Enter the Project Name, Solution Name, and Location.
3. Select the .NET framework version and click Create.

## Step 2: Install the Syncfusion<sup>®</sup> .NET MAUI Surface Chart package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for [Syncfusion.Maui.SurfaceChart]() and install the latest version.
3. Ensure the necessary dependencies are installed correctly and the project is restored. If not, open the Terminal in Rider and manually run: `dotnet restore`

{% endtabcontent %}
{% endtabcontents %}

## Step 3: Register the Syncfusion handler

The Syncfusion handler registration initializes the platform renderers required for Syncfusion controls to render on Android, iOS, macOS, and Windows. Register the Syncfusion core handler in the `CreateMauiApp` method of the `MauiProgram.cs` file.

{% tabs %}
{% highlight c# %}

using Syncfusion.Maui.Core.Hosting;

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

N> The `ConfigureSyncfusionCore()` call registers all Syncfusion controls, including `SfSurfaceChart`. No separate Surface Chart registration is required.

## Step 4: Create the Model and ViewModel

Now, let us define a simple data Model and ViewModel that represents the data points in the surface chart. Each data point has an X value, a Y value that sets the height, and a Z value.

{% tabs %}

{% highlight c# %}

public class SurfaceModel
{
    public double X { get; set; }
    public double Y { get; set; }
    public double Z { get; set; }

    public SurfaceModel(double x, double y, double z)
    {
        X = x;
        Y = y;
        Z = z;
    }
}

public class SurfaceViewModel
{
    public List<SurfaceModel> Data { get; set; }

    public SurfaceViewModel()
    {
        Data = new List<SurfaceModel>();

        for (int i = 0; i <= 24; i++)
        {
            double x = -3.0 + (i * 0.25);

            for (int j = 0; j <= 24; j++)
            {
                double z = -3.0 + (j * 0.25);

                double height =
                    3 * Math.Pow(1 - x, 2) * Math.Exp(-(x * x) - Math.Pow(z + 1, 2))
                    - 10 * ((x / 5) - Math.Pow(x, 3) - Math.Pow(z, 5)) * Math.Exp(-(x * x) - (z * z))
                    - (1.0 / 3.0) * Math.Exp(-Math.Pow(x + 1, 2) - (z * z));

                Data.Add(new SurfaceModel(Math.Round(x, 2), Math.Round(height, 5), Math.Round(z, 2)));
            }
        }
    }
}

{% endhighlight %}

{% endtabs %}

Set the `SurfaceViewModel` instance as the `BindingContext` of your page to bind the `SurfaceViewModel` properties to the chart.

N> Add the namespace of the `SurfaceViewModel` class to your XAML page, if you prefer to set `BindingContext` in XAML.

## Step 5: Import the Surface Chart namespace

Add the following namespaces to your XAML or C#.

{% tabs %}
{% highlight xaml %}

xmlns:chart="clr-namespace:Syncfusion.Maui.SurfaceChart;assembly=Syncfusion.Maui.SurfaceChart"

{% endhighlight %}
{% highlight c# %}

using Syncfusion.Maui.SurfaceChart;

{% endhighlight %}
{% endtabs %}

## Step 6: Add the Surface Chart component

Initialize the [SfSurfaceChart]() control and bind `Data` to the chart's [ItemsSource]() property from its `BindingContext`. Then, set the [XBindingPath](), [YBindingPath](), and [ZBindingPath]() properties to the names of the model properties that hold the X, Y, and Z values.

The sample also sets the chart [Title](), the axis titles with [SurfaceAxisTitle](), and the default [ColorBarSettings]().

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart Title="Surface Chart"
                      ItemsSource="{Binding Data}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z">
    <chart:SfSurfaceChart.BindingContext>
        <local:SurfaceViewModel />
    </chart:SfSurfaceChart.BindingContext>
    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="X" />
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.XAxis>
    <chart:SfSurfaceChart.YAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="Y" />
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.YAxis>
    <chart:SfSurfaceChart.ZAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="Z" />
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.ZAxis>
    <chart:SfSurfaceChart.ColorBarSettings>
        <chart:SurfaceColorBarSettings />
    </chart:SfSurfaceChart.ColorBarSettings>
</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.BindingContext = new SurfaceViewModel();
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "Data");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";
surfaceChart.Title = "Surface Chart";

surfaceChart.XAxis = new SurfaceAxis
{
    Title = new SurfaceAxisTitle { Text = "X" }
};
surfaceChart.YAxis = new SurfaceAxis
{
    Title = new SurfaceAxisTitle { Text = "Y" }
};
surfaceChart.ZAxis = new SurfaceAxis
{
    Title = new SurfaceAxisTitle { Text = "Z" }
};

surfaceChart.ColorBarSettings = new SurfaceColorBarSettings();

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Getting started sample in .NET MAUI Surface Chart.]()

You can download the Surface Chart Getting Started sample from [GitHub]().
