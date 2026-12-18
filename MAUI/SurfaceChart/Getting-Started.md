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

This section explains how to populate the [SfSurfaceChart](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html) with data, a title, axis titles, and a color bar, as well as the essential aspects of getting started with the chart.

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
2. Search for [Syncfusion.Maui.SurfaceChart](https://www.nuget.org/packages/Syncfusion.Maui.SurfaceChart/) and install the latest version.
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
2. Search for [Syncfusion.Maui.SurfaceChart](https://www.nuget.org/packages/Syncfusion.Maui.SurfaceChart/) and install the latest version.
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

 public class DataModel
 {
     public double X { get; set; }
     public double Y { get; set; }
     public double Z { get; set; }
 }

public class SurfaceViewModel
{
    private ObservableCollection<DataModel>? dataValues;
    public ObservableCollection<DataModel>? DataValues
    {
        get => dataValues;
        set { dataValues = value; }
    }
    public SurfaceViewModel()
    {
        DataValues = GenerateData();
    }
}

{% endhighlight %}

{% endtabs %}

The GenerateData() method will return the following Collection of the DataModel:
{% tabs %}

{% highlight c# %}


        private ObservableCollection<DataModel> GenerateData()
        {
            return new ObservableCollection<DataModel>
            {
                new() { X = -3.0, Y = 0.0001, Z = -3.0 },
                new() { X = -3.0, Y = 0.0002, Z = -2.75 },
                new() { X = -3.0, Y = 0.0003, Z = -2.5 },
                new() { X = -2.75, Y = 0.0002, Z = -3.0 },
                new() { X = -2.75, Y = 0.0005, Z = -2.75 },
                new() { X = -2.75, Y = 0.0011, Z = -2.5 },
                new() { X = -2.5, Y = 0.0007, Z = -3.0 },
                new() { X = -2.5, Y = 0.0016, Z = -2.75 },
                new() { X = -2.5, Y = 0.0032, Z = -2.5 },
                // Add more data points here for a denser surface.
            };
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

Initialize the [SfSurfaceChart](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html) control and bind `Data` to the chart's [ItemsSource](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_ItemsSource) property from its `BindingContext`. Then, set the [XBindingPath](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_XBindingPath), [YBindingPath](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_YBindingPath), and [ZBindingPath](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_ZBindingPath) properties to the names of the model properties that hold the X, Y, and Z values.

Set the chart's [Title](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SurfaceChart.SfSurfaceChart.html#Syncfusion_Maui_SurfaceChart_SfSurfaceChart_Title) property to add a descriptive title.

{% tabs %}

{% highlight xaml %}

<chart:SfSurfaceChart x:Name="surfaceChart"
                      Title="Surface Chart - Peaks Data"
                      ItemsSource="{Binding DataValues}"
                      XBindingPath="X"
                      YBindingPath="Y"
                      ZBindingPath="Z">

    <chart:SfSurfaceChart.ColorBarSettings>
        <chart:SurfaceColorBarSettings TickCount="5"/>
    </chart:SfSurfaceChart.ColorBarSettings>

    <chart:SfSurfaceChart.XAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="X Axis"/>
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.XAxis>
    <chart:SfSurfaceChart.YAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="Y Axis"/>
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.YAxis>
    <chart:SfSurfaceChart.ZAxis>
        <chart:SurfaceAxis>
            <chart:SurfaceAxis.Title>
                <chart:SurfaceAxisTitle Text="Z Axis"/>
            </chart:SurfaceAxis.Title>
        </chart:SurfaceAxis>
    </chart:SfSurfaceChart.ZAxis>

</chart:SfSurfaceChart>

{% endhighlight %}

{% highlight c# %}

SfSurfaceChart surfaceChart = new SfSurfaceChart();
surfaceChart.BindingContext = new SurfaceViewModel();
surfaceChart.SetBinding(SfSurfaceChart.ItemsSourceProperty, "DataValues");
surfaceChart.XBindingPath = "X";
surfaceChart.YBindingPath = "Y";
surfaceChart.ZBindingPath = "Z";
surfaceChart.Title = "Surface Chart - Peaks Data";

surfaceChart.XAxis = new SurfaceAxis
{
    Title = new SurfaceAxisTitle { Text = "X Axis" }
};
surfaceChart.YAxis = new SurfaceAxis
{
    Title = new SurfaceAxisTitle { Text = "Y Axis" }
};
surfaceChart.ZAxis = new SurfaceAxis
{
    Title = new SurfaceAxisTitle { Text = "Z Axis" }
};

surfaceChart.ColorBarSettings = new SurfaceColorBarSettings();
surfaceChart.ColorBarSettings.TickCount = 5;

this.Content = surfaceChart;

{% endhighlight %}

{% endtabs %}

![Getting started sample in .NET MAUI Surface Chart.](Images/Surface_Chart_Getting_started.png)

We can download the Surface Chart Getting Started sample from [Github](https://github.com/SyncfusionExamples/Getting-Started-with-.NET-MAUI-Surface-Chart).
