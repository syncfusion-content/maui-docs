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
            return new ObservableCollection<DataModel>() {
                new() { X = -3.0, Y = 0.0001, Z = -3.0 },
                new() { X = -3.0, Y = 0.0002, Z = -2.75 },
                new() { X = -3.0, Y = 0.0003, Z = -2.5 },
                new() { X = -3.0, Y = 0.0005, Z = -2.25 },
                new() { X = -3.0, Y = 0.0007, Z = -2.0 },
                new() { X = -3.0, Y = 0.0006, Z = -1.75 },
                new() { X = -3.0, Y = -0.0005, Z = -1.5 },
                new() { X = -3.0, Y = -0.0033, Z = -1.25 },
                new() { X = -3.0, Y = -0.0088, Z = -1.0 },
                new() { X = -3.0, Y = -0.0166, Z = -0.75 },
                new() { X = -3.0, Y = -0.0255, Z = -0.5 },
                new() { X = -3.0, Y = -0.033, Z = -0.25 },
                new() { X = -3.0, Y = -0.0365, Z = 0.0 },
                new() { X = -3.0, Y = -0.0351, Z = 0.25 },
                new() { X = -3.0, Y = -0.0295, Z = 0.5 },
                new() { X = -3.0, Y = -0.0216, Z = 0.75 },
                new() { X = -3.0, Y = -0.0137, Z = 1.0 },
                new() { X = -3.0, Y = -0.0073, Z = 1.25 },
                new() { X = -3.0, Y = -0.0031, Z = 1.5 },
                new() { X = -3.0, Y = -0.0009, Z = 1.75 },
                new() { X = -3.0, Y = 0.0, Z = 2.0 },
                new() { X = -3.0, Y = 0.0002, Z = 2.25 },
                new() { X = -3.0, Y = 0.0002, Z = 2.5 },
                new() { X = -3.0, Y = 0.0001, Z = 2.75 },
                new() { X = -3.0, Y = 0.0, Z = 3.0 },

                new() { X = -2.75, Y = 0.0002, Z = -3.0 },
                new() { X = -2.75, Y = 0.0005, Z = -2.75 },
                new() { X = -2.75, Y = 0.0011, Z = -2.5 },
                new() { X = -2.75, Y = 0.0019, Z = -2.25 },
                new() { X = -2.75, Y = 0.0028, Z = -2.0 },
                new() { X = -2.75, Y = 0.0029, Z = -1.75 },
                new() { X = -2.75, Y = 0.0002, Z = -1.5 },
                new() { X = -2.75, Y = -0.0081, Z = -1.25 },
                new() { X = -2.75, Y = -0.0244, Z = -1.0 },
                new() { X = -2.75, Y = -0.0489, Z = -0.75 },
                new() { X = -2.75, Y = -0.0771, Z = -0.5 },
                new() { X = -2.75, Y = -0.101, Z = -0.25 },
                new() { X = -2.75, Y = -0.1127, Z = 0.0 },
                new() { X = -2.75, Y = -0.1089, Z = 0.25 },
                new() { X = -2.75, Y = -0.0916, Z = 0.5 },
                new() { X = -2.75, Y = -0.0671, Z = 0.75 },
                new() { X = -2.75, Y = -0.0421, Z = 1.0 },
                new() { X = -2.75, Y = -0.0219, Z = 1.25 },
                new() { X = -2.75, Y = -0.0085, Z = 1.5 },
                new() { X = -2.75, Y = -0.0016, Z = 1.75 },
                new() { X = -2.75, Y = 0.0008, Z = 2.0 },
                new() { X = -2.75, Y = 0.0011, Z = 2.25 },
                new() { X = -2.75, Y = 0.0007, Z = 2.5 },
                new() { X = -2.75, Y = 0.0004, Z = 2.75 },
                new() { X = -2.75, Y = 0.0001, Z = 3.0 },
                new() { X = -2.5, Y = 0.0007, Z = -3.0 },
                new() { X = -2.5, Y = 0.0016, Z = -2.75 },
                new() { X = -2.5, Y = 0.0032, Z = -2.5 },
                new() { X = -2.5, Y = 0.0058, Z = -2.25 },
                new() { X = -2.5, Y = 0.0088, Z = -2.0 },
                new() { X = -2.5, Y = 0.0103, Z = -1.75 },
                new() { X = -2.5, Y = 0.0053, Z = -1.5 },
                new() { X = -2.5, Y = -0.0143, Z = -1.25 },
                new() { X = -2.5, Y = -0.0565, Z = -1.0 },
                new() { X = -2.5, Y = -0.1223, Z = -0.75 },
                new() { X = -2.5, Y = -0.2, Z = -0.5 },
                new() { X = -2.5, Y = -0.2669, Z = -0.25 },
                new() { X = -2.5, Y = -0.301, Z = 0.0 },
                new() { X = -2.5, Y = -0.2924, Z = 0.25 },
                new() { X = -2.5, Y = -0.2468, Z = 0.5 },
                new() { X = -2.5, Y = -0.1805, Z = 0.75 },
                new() { X = -2.5, Y = -0.1119, Z = 1.0 },
                new() { X = -2.5, Y = -0.0558, Z = 1.25 },
                new() { X = -2.5, Y = -0.0189, Z = 1.5 },
                new() { X = -2.5, Y = -0.0004, Z = 1.75 },
                new() { X = -2.5, Y = 0.0053, Z = 2.0 },
                new() { X = -2.5, Y = 0.005, Z = 2.25 },
                new() { X = -2.5, Y = 0.003, Z = 2.5 },
                new() { X = -2.5, Y = 0.0014, Z = 2.75 },
                new() { X = -2.5, Y = 0.0005, Z = 3.0 },
                new() { X = -2.25, Y = 0.0017, Z = -3.0 },
                new() { X = -2.25, Y = 0.0038, Z = -2.75 },
                new() { X = -2.25, Y = 0.0077, Z = -2.5 },
                new() { X = -2.25, Y = 0.0141, Z = -2.25 },
                new() { X = -2.25, Y = 0.0227, Z = -2.0 },
                new() { X = -2.25, Y = 0.03, Z = -1.75 },
                new() { X = -2.25, Y = 0.0252, Z = -1.5 },
                new() { X = -2.25, Y = -0.0119, Z = -1.25 },
                new() { X = -2.25, Y = -0.1032, Z = -1.0 },
                new() { X = -2.25, Y = -0.2545, Z = -0.75 },
                new() { X = -2.25, Y = -0.4391, Z = -0.5 },
                new() { X = -2.25, Y = -0.602, Z = -0.25 },
                new() { X = -2.25, Y = -0.6886, Z = 0.0 },
                new() { X = -2.25, Y = -0.6741, Z = 0.25 },
                new() { X = -2.25, Y = -0.5711, Z = 0.5 },
                new() { X = -2.25, Y = -0.4165, Z = 0.75 },
                new() { X = -2.25, Y = -0.2535, Z = 1.0 },
                new() { X = -2.25, Y = -0.118, Z = 1.25 },
                new() { X = -2.25, Y = -0.0293, Z = 1.5 },
                new() { X = -2.25, Y = 0.013, Z = 1.75 },
                new() { X = -2.25, Y = 0.0232, Z = 2.0 },
                new() { X = -2.25, Y = 0.0183, Z = 2.25 },
                new() { X = -2.25, Y = 0.0105, Z = 2.5 },
                new() { X = -2.25, Y = 0.0048, Z = 2.75 },
                new() { X = -2.25, Y = 0.0018, Z = 3.0 },
                new() { X = -2.0, Y = 0.0034, Z = -3.0 },
                new() { X = -2.0, Y = 0.0074, Z = -2.75 },
                new() { X = -2.0, Y = 0.0147, Z = -2.5 },
                new() { X = -2.0, Y = 0.0272, Z = -2.25 },
                new() { X = -2.0, Y = 0.0468, Z = -2.0 },
                new() { X = -2.0, Y = 0.0703, Z = -1.75 },
                new() { X = -2.0, Y = 0.0789, Z = -1.5 },
                new() { X = -2.0, Y = 0.0299, Z = -1.25 },
                new() { X = -2.0, Y = -0.1301, Z = -1.0 },
                new() { X = -2.0, Y = -0.4232, Z = -0.75 },
                new() { X = -2.0, Y = -0.7989, Z = -0.5 },
                new() { X = -2.0, Y = -1.1412, Z = -0.25 },
                new() { X = -2.0, Y = -1.3327, Z = 0.0 },
                new() { X = -2.0, Y = -1.319, Z = 0.25 },
                new() { X = -2.0, Y = -1.123, Z = 0.5 },
                new() { X = -2.0, Y = -0.8151, Z = 0.75 },
                new() { X = -2.0, Y = -0.4808, Z = 1.0 },
                new() { X = -2.0, Y = -0.1972, Z = 1.25 },
                new() { X = -2.0, Y = -0.0121, Z = 1.5 },
                new() { X = -2.0, Y = 0.07, Z = 1.75 },
                new() { X = -2.0, Y = 0.0797, Z = 2.0 },
                new() { X = -2.0, Y = 0.0573, Z = 2.25 },
                new() { X = -2.0, Y = 0.0316, Z = 2.5 },
                new() { X = -2.0, Y = 0.0142, Z = 2.75 },
                new() { X = -2.0, Y = 0.0053, Z = 3.0 },

                new() { X = -1.75, Y = 0.0051, Z = -3.0 },
                new() { X = -1.75, Y = 0.0101, Z = -2.75 },
                new() { X = -1.75, Y = 0.0188, Z = -2.5 },
                new() { X = -1.75, Y = 0.0357, Z = -2.25 },
                new() { X = -1.75, Y = 0.0698, Z = -2.0 },
                new() { X = -1.75, Y = 0.1271, Z = -1.75 },
                new() { X = -1.75, Y = 0.1851, Z = -1.5 },
                new() { X = -1.75, Y = 0.1667, Z = -1.25 },
                new() { X = -1.75, Y = -0.0427, Z = -1.0 },
                new() { X = -1.75, Y = -0.5096, Z = -0.75 },
                new() { X = -1.75, Y = -1.1576, Z = -0.5 },
                new() { X = -1.75, Y = -1.7752, Z = -0.25 },
                new() { X = -1.75, Y = -2.1425, Z = 0.0 },
                new() { X = -1.75, Y = -2.1565, Z = 0.25 },
                new() { X = -1.75, Y = -1.8494, Z = 0.5 },
                new() { X = -1.75, Y = -1.3303, Z = 0.75 },
                new() { X = -1.75, Y = -0.7403, Z = 1.0 },
                new() { X = -1.75, Y = -0.225, Z = 1.25 },
                new() { X = -1.75, Y = 0.1094, Z = 1.5 },
                new() { X = -1.75, Y = 0.2411, Z = 1.75 },
                new() { X = -1.75, Y = 0.2279, Z = 2.0 },
                new() { X = -1.75, Y = 0.1547, Z = 2.25 },
                new() { X = -1.75, Y = 0.0833, Z = 2.5 },
                new() { X = -1.75, Y = 0.0369, Z = 2.75 },
                new() { X = -1.75, Y = 0.0137, Z = 3.0 },
                new() { X = -1.5, Y = 0.0042, Z = -3.0 },
                new() { X = -1.5, Y = 0.0045, Z = -2.75 },
                new() { X = -1.5, Y = 0.0028, Z = -2.5 },
                new() { X = -1.5, Y = 0.0074, Z = -2.25 },
                new() { X = -1.5, Y = 0.0452, Z = -2.0 },
                new() { X = -1.5, Y = 0.1532, Z = -1.75 },
                new() { X = -1.5, Y = 0.3265, Z = -1.5 },
                new() { X = -1.5, Y = 0.4485, Z = -1.25 },
                new() { X = -1.5, Y = 0.3007, Z = -1.0 },
                new() { X = -1.5, Y = -0.2806, Z = -0.75 },
                new() { X = -1.5, Y = -1.2128, Z = -0.5 },
                new() { X = -1.5, Y = -2.1635, Z = -0.25 },
                new() { X = -1.5, Y = -2.7736, Z = 0.0 },
                new() { X = -1.5, Y = -2.8733, Z = 0.25 },
                new() { X = -1.5, Y = -2.4923, Z = 0.5 },
                new() { X = -1.5, Y = -1.7597, Z = 0.75 },
                new() { X = -1.5, Y = -0.8639, Z = 1.0 },
                new() { X = -1.5, Y = -0.047, Z = 1.25 },
                new() { X = -1.5, Y = 0.4784, Z = 1.5 },
                new() { X = -1.5, Y = 0.6464, Z = 1.75 },
                new() { X = -1.5, Y = 0.5539, Z = 2.0 },
                new() { X = -1.5, Y = 0.3626, Z = 2.25 },
                new() { X = -1.5, Y = 0.192, Z = 2.5 },
                new() { X = -1.5, Y = 0.0843, Z = 2.75 },
                new() { X = -1.5, Y = 0.0312, Z = 3.0 },
                new() { X = -1.25, Y = -0.005, Z = -3.0 },
                new() { X = -1.25, Y = -0.0244, Z = -2.75 },
                new() { X = -1.25, Y = -0.0671, Z = -2.5 },
                new() { X = -1.25, Y = -0.1224, Z = -2.25 },
                new() { X = -1.25, Y = -0.1285, Z = -2.0 },
                new() { X = -1.25, Y = 0.0232, Z = -1.75 },
                new() { X = -1.25, Y = 0.3923, Z = -1.5 },
                new() { X = -1.25, Y = 0.8358, Z = -1.25 },
                new() { X = -1.25, Y = 0.9838, Z = -1.0 },
                new() { X = -1.25, Y = 0.4947, Z = -0.75 },
                new() { X = -1.25, Y = -0.5959, Z = -0.5 },
                new() { X = -1.25, Y = -1.8359, Z = -0.25 },
                new() { X = -1.25, Y = -2.7119, Z = 0.0 },
                new() { X = -1.25, Y = -2.9786, Z = 0.25 },
                new() { X = -1.25, Y = -2.6376, Z = 0.5 },
                new() { X = -1.25, Y = -1.7802, Z = 0.75 },
                new() { X = -1.25, Y = -0.5991, Z = 1.0 },
                new() { X = -1.25, Y = 0.5471, Z = 1.25 },
                new() { X = -1.25, Y = 1.2745, Z = 1.5 },
                new() { X = -1.25, Y = 1.4291, Z = 1.75 },
                new() { X = -1.25, Y = 1.1578, Z = 2.0 },
                new() { X = -1.25, Y = 0.7406, Z = 2.25 },
                new() { X = -1.25, Y = 0.3877, Z = 2.5 },
                new() { X = -1.25, Y = 0.1693, Z = 2.75 },
                new() { X = -1.25, Y = 0.0624, Z = 3.0 },
                new() { X = -1.0, Y = -0.0299, Z = -3.0 },
                new() { X = -1.0, Y = -0.0959, Z = -2.75 },
                new() { X = -1.0, Y = -0.2346, Z = -2.5 },
                new() { X = -1.0, Y = -0.4382, Z = -2.25 },
                new() { X = -1.0, Y = -0.5921, Z = -2.0 },
                new() { X = -1.0, Y = -0.4619, Z = -1.75 },
                new() { X = -1.0, Y = 0.1483, Z = -1.5 },
                new() { X = -1.0, Y = 1.1071, Z = -1.25 },
                new() { X = -1.0, Y = 1.8559, Z = -1.0 },
                new() { X = -1.0, Y = 1.7829, Z = -0.75 },
                new() { X = -1.0, Y = 0.7969, Z = -0.5 },
                new() { X = -1.0, Y = -0.5659, Z = -0.25 },
                new() { X = -1.0, Y = -1.6523, Z = 0.0 },
                new() { X = -1.0, Y = -2.1491, Z = 0.25 },
                new() { X = -1.0, Y = -1.9968, Z = 0.5 },
                new() { X = -1.0, Y = -1.1629, Z = 0.75 },
                new() { X = -1.0, Y = 0.2289, Z = 1.0 },
                new() { X = -1.0, Y = 1.6944, Z = 1.25 },
                new() { X = -1.0, Y = 2.6076, Z = 1.5 },
                new() { X = -1.0, Y = 2.6731, Z = 1.75 },
                new() { X = -1.0, Y = 2.0967, Z = 2.0 },
                new() { X = -1.0, Y = 1.3221, Z = 2.25 },
                new() { X = -1.0, Y = 0.6872, Z = 2.5 },
                new() { X = -1.0, Y = 0.2989, Z = 2.75 },
                new() { X = -1.0, Y = 0.1099, Z = 3.0 },

                new() { X = -0.75, Y = -0.0752, Z = -3.0 },
                new() { X = -0.75, Y = -0.2217, Z = -2.75 },
                new() { X = -0.75, Y = -0.526, Z = -2.5 },
                new() { X = -0.75, Y = -0.9942, Z = -2.25 },
                new() { X = -0.75, Y = -1.4478, Z = -2.0 },
                new() { X = -0.75, Y = -1.4783, Z = -1.75 },
                new() { X = -0.75, Y = -0.6798, Z = -1.5 },
                new() { X = -0.75, Y = 0.8826, Z = -1.25 },
                new() { X = -0.75, Y = 2.4537, Z = -1.0 },
                new() { X = -0.75, Y = 3.0862, Z = -0.75 },
                new() { X = -0.75, Y = 2.4879, Z = -0.5 },
                new() { X = -0.75, Y = 1.2281, Z = -0.25 },
                new() { X = -0.75, Y = 0.0636, Z = 0.0 },
                new() { X = -0.75, Y = -0.6469, Z = 0.25 },
                new() { X = -0.75, Y = -0.7599, Z = 0.5 },
                new() { X = -0.75, Y = -0.0458, Z = 0.75 },
                new() { X = -0.75, Y = 1.5069, Z = 1.0 },
                new() { X = -0.75, Y = 3.2876, Z = 1.25 },
                new() { X = -0.75, Y = 4.3742, Z = 1.5 },
                new() { X = -0.75, Y = 4.2896, Z = 1.75 },
                new() { X = -0.75, Y = 3.306, Z = 2.0 },
                new() { X = -0.75, Y = 2.0681, Z = 2.25 },
                new() { X = -0.75, Y = 1.0706, Z = 2.5 },
                new() { X = -0.75, Y = 0.4646, Z = 2.75 },
                new() { X = -0.75, Y = 0.1706, Z = 3.0 },
                new() { X = -0.5, Y = -0.1373, Z = -3.0 },
                new() { X = -0.5, Y = -0.3908, Z = -2.75 },
                new() { X = -0.5, Y = -0.915, Z = -2.5 },
                new() { X = -0.5, Y = -1.7436, Z = -2.25 },
                new() { X = -0.5, Y = -2.639, Z = -2.0 },
                new() { X = -0.5, Y = -3.0044, Z = -1.75 },
                new() { X = -0.5, Y = -2.1871, Z = -1.5 },
                new() { X = -0.5, Y = -0.1387, Z = -1.25 },
                new() { X = -0.5, Y = 2.2247, Z = -1.0 },
                new() { X = -0.5, Y = 3.6265, Z = -0.75 },
                new() { X = -0.5, Y = 3.5507, Z = -0.5 },
                new() { X = -0.5, Y = 2.5614, Z = -0.25 },
                new() { X = -0.5, Y = 1.4796, Z = 0.0 },
                new() { X = -0.5, Y = 0.6823, Z = 0.25 },
                new() { X = -0.5, Y = 0.3898, Z = 0.5 },
                new() { X = -0.5, Y = 1.04, Z = 0.75 },
                new() { X = -0.5, Y = 2.7942, Z = 1.0 },
                new() { X = -0.5, Y = 4.9199, Z = 1.25 },
                new() { X = -0.5, Y = 6.1956, Z = 1.5 },
                new() { X = -0.5, Y = 5.9599, Z = 1.75 },
                new() { X = -0.5, Y = 4.5569, Z = 2.0 },
                new() { X = -0.5, Y = 2.8399, Z = 2.25 },
                new() { X = -0.5, Y = 1.4674, Z = 2.5 },
                new() { X = -0.5, Y = 0.6362, Z = 2.75 },
                new() { X = -0.5, Y = 0.2335, Z = 3.0 },
                new() { X = -0.25, Y = -0.201, Z = -3.0 },
                new() { X = -0.25, Y = -0.5616, Z = -2.75 },
                new() { X = -0.25, Y = -1.3066, Z = -2.5 },
                new() { X = -0.25, Y = -2.505, Z = -2.25 },
                new() { X = -0.25, Y = -3.8835, Z = -2.0 },
                new() { X = -0.25, Y = -4.6961, Z = -1.75 },
                new() { X = -0.25, Y = -4.0754, Z = -1.5 },
                new() { X = -0.25, Y = -1.8447, Z = -1.25 },
                new() { X = -0.25, Y = 0.9965, Z = -1.0 },
                new() { X = -0.25, Y = 2.9423, Z = -0.75 },
                new() { X = -0.25, Y = 3.3044, Z = -0.5 },
                new() { X = -0.25, Y = 2.6254, Z = -0.25 },
                new() { X = -0.25, Y = 1.753, Z = 0.0 },
                new() { X = -0.25, Y = 1.0566, Z = 0.25 },
                new() { X = -0.25, Y = 0.7963, Z = 0.5 },
                new() { X = -0.25, Y = 1.5519, Z = 0.75 },
                new() { X = -0.25, Y = 3.5855, Z = 1.0 },
                new() { X = -0.25, Y = 6.065, Z = 1.25 },
                new() { X = -0.25, Y = 7.5413, Z = 1.5 },
                new() { X = -0.25, Y = 7.2199, Z = 1.75 },
                new() { X = -0.25, Y = 5.5089, Z = 2.0 },
                new() { X = -0.25, Y = 3.4298, Z = 2.25 },
                new() { X = -0.25, Y = 1.7713, Z = 2.5 },
                new() { X = -0.25, Y = 0.7677, Z = 2.75 },
                new() { X = -0.25, Y = 0.2817, Z = 3.0 },

                new() { X = 0.0, Y = -0.245, Z = -3.0 },
                new() { X = 0.0, Y = -0.6769, Z = -2.75 },
                new() { X = 0.0, Y = -1.5692, Z = -2.5 },
                new() { X = 0.0, Y = -3.022, Z = -2.25 },
                new() { X = 0.0, Y = -4.7596, Z = -2.0 },
                new() { X = 0.0, Y = -5.9729, Z = -1.75 },
                new() { X = 0.0, Y = -5.6803, Z = -1.5 },
                new() { X = 0.0, Y = -3.6043, Z = -1.25 },
                new() { X = 0.0, Y = -0.7239, Z = -1.0 },
                new() { X = 0.0, Y = 1.3962, Z = -0.75 },
                new() { X = 0.0, Y = 1.9975, Z = -0.5 },
                new() { X = 0.0, Y = 1.585, Z = -0.25 },
                new() { X = 0.0, Y = 0.981, Z = 0.0 },
                new() { X = 0.0, Y = 0.5228, Z = 0.25 },
                new() { X = 0.0, Y = 0.4641, Z = 0.5 },
                new() { X = 0.0, Y = 1.4226, Z = 0.75 },
                new() { X = 0.0, Y = 3.6886, Z = 1.0 },
                new() { X = 0.0, Y = 6.3901, Z = 1.25 },
                new() { X = 0.0, Y = 7.9966, Z = 1.5 },
                new() { X = 0.0, Y = 7.6723, Z = 1.75 },
                new() { X = 0.0, Y = 5.8591, Z = 2.0 },
                new() { X = 0.0, Y = 3.6493, Z = 2.25 },
                new() { X = 0.0, Y = 1.885, Z = 2.5 },
                new() { X = 0.0, Y = 0.8171, Z = 2.75 },
                new() { X = 0.0, Y = 0.2999, Z = 3.0 },
                new() { X = 0.25, Y = -0.2527, Z = -3.0 },
                new() { X = 0.25, Y = -0.6937, Z = -2.75 },
                new() { X = 0.25, Y = -1.6047, Z = -2.5 },
                new() { X = 0.25, Y = -3.0991, Z = -2.25 },
                new() { X = 0.25, Y = -4.9299, Z = -2.0 },
                new() { X = 0.25, Y = -6.3265, Z = -1.75 },
                new() { X = 0.25, Y = -6.3256, Z = -1.5 },
                new() { X = 0.25, Y = -4.6024, Z = -1.25 },
                new() { X = 0.25, Y = -2.0151, Z = -1.0 },
                new() { X = 0.25, Y = -0.0048, Z = -0.75 },
                new() { X = 0.25, Y = 0.7001, Z = -0.5 },
                new() { X = 0.25, Y = 0.5256, Z = -0.25 },
                new() { X = 0.25, Y = 0.1904, Z = 0.0 },
                new() { X = 0.25, Y = -0.0281, Z = 0.25 },
                new() { X = 0.25, Y = 0.0898, Z = 0.5 },
                new() { X = 0.25, Y = 1.1205, Z = 0.75 },
                new() { X = 0.25, Y = 3.3404, Z = 1.0 },
                new() { X = 0.25, Y = 5.937, Z = 1.25 },
                new() { X = 0.25, Y = 7.4805, Z = 1.5 },
                new() { X = 0.25, Y = 7.1939, Z = 1.75 },
                new() { X = 0.25, Y = 5.4989, Z = 2.0 },
                new() { X = 0.25, Y = 3.4264, Z = 2.25 },
                new() { X = 0.25, Y = 1.7702, Z = 2.5 },
                new() { X = 0.25, Y = 0.7675, Z = 2.75 },
                new() { X = 0.25, Y = 0.2817, Z = 3.0 },
                new() { X = 0.5, Y = -0.2228, Z = -3.0 },
                new() { X = 0.5, Y = -0.609, Z = -2.75 },
                new() { X = 0.5, Y = -1.4063, Z = -2.5 },
                new() { X = 0.5, Y = -2.7192, Z = -2.25 },
                new() { X = 0.5, Y = -4.3468, Z = -2.0 },
                new() { X = 0.5, Y = -5.6382, Z = -1.75 },
                new() { X = 0.5, Y = -5.7616, Z = -1.5 },
                new() { X = 0.5, Y = -4.3997, Z = -1.25 },
                new() { X = 0.5, Y = -2.2222, Z = -1.0 },
                new() { X = 0.5, Y = -0.4134, Z = -0.75 },
                new() { X = 0.5, Y = 0.3896, Z = -0.5 },
                new() { X = 0.5, Y = 0.4756, Z = -0.25 },
                new() { X = 0.5, Y = 0.3744, Z = 0.0 },
                new() { X = 0.5, Y = 0.2795, Z = 0.25 },
                new() { X = 0.5, Y = 0.3754, Z = 0.5 },
                new() { X = 0.5, Y = 1.1713, Z = 0.75 },
                new() { X = 0.5, Y = 2.9344, Z = 1.0 },
                new() { X = 0.5, Y = 5.019, Z = 1.25 },
                new() { X = 0.5, Y = 6.2513, Z = 1.5 },
                new() { X = 0.5, Y = 5.9862, Z = 1.75 },
                new() { X = 0.5, Y = 4.5675, Z = 2.0 },
                new() { X = 0.5, Y = 2.8437, Z = 2.25 },
                new() { X = 0.5, Y = 1.4685, Z = 2.5 },
                new() { X = 0.5, Y = 0.6365, Z = 2.75 },
                new() { X = 0.5, Y = 0.2336, Z = 3.0 },
                new() { X = 0.75, Y = -0.1687, Z = -3.0 },
                new() { X = 0.75, Y = -0.4598, Z = -2.75 },
                new() { X = 0.75, Y = -1.0599, Z = -2.5 },
                new() { X = 0.75, Y = -2.0476, Z = -2.25 },
                new() { X = 0.75, Y = -3.2721, Z = -2.0 },
                new() { X = 0.75, Y = -4.2413, Z = -1.75 },
                new() { X = 0.75, Y = -4.3156, Z = -1.5 },
                new() { X = 0.75, Y = -3.223, Z = -1.25 },
                new() { X = 0.75, Y = -1.4251, Z = -1.0 },
                new() { X = 0.75, Y = 0.2037, Z = -0.75 },
                new() { X = 0.75, Y = 1.1388, Z = -0.5 },
                new() { X = 0.75, Y = 1.4962, Z = -0.25 },
                new() { X = 0.75, Y = 1.5728, Z = 0.0 },
                new() { X = 0.75, Y = 1.4682, Z = 0.25 },
                new() { X = 0.75, Y = 1.3442, Z = 0.5 },
                new() { X = 0.75, Y = 1.6492, Z = 0.75 },
                new() { X = 0.75, Y = 2.6622, Z = 1.0 },
                new() { X = 0.75, Y = 3.9669, Z = 1.25 },
                new() { X = 0.75, Y = 4.7222, Z = 1.5 },
                new() { X = 0.75, Y = 4.4457, Z = 1.75 },
                new() { X = 0.75, Y = 3.3676, Z = 2.0 },
                new() { X = 0.75, Y = 2.0894, Z = 2.25 },
                new() { X = 0.75, Y = 1.0771, Z = 2.5 },
                new() { X = 0.75, Y = 0.4664, Z = 2.75 },
                new() { X = 0.75, Y = 0.1711, Z = 3.0 },

                new() { X = 1.0, Y = -0.11, Z = -3.0 },
                new() { X = 1.0, Y = -0.2991, Z = -2.75 },
                new() { X = 1.0, Y = -0.6879, Z = -2.5 },
                new() { X = 1.0, Y = -1.3242, Z = -2.25 },
                new() { X = 1.0, Y = -2.1024, Z = -2.0 },
                new() { X = 1.0, Y = -2.6867, Z = -1.75 },
                new() { X = 1.0, Y = -2.6349, Z = -1.5 },
                new() { X = 1.0, Y = -1.7376, Z = -1.25 },
                new() { X = 1.0, Y = -0.2729, Z = -1.0 },
                new() { X = 1.0, Y = 1.176, Z = -0.75 },
                new() { X = 1.0, Y = 2.1978, Z = -0.5 },
                new() { X = 1.0, Y = 2.7556, Z = -0.25 },
                new() { X = 1.0, Y = 2.9369, Z = 0.0 },
                new() { X = 1.0, Y = 2.7624, Z = 0.25 },
                new() { X = 1.0, Y = 2.3768, Z = 0.5 },
                new() { X = 1.0, Y = 2.1708, Z = 0.75 },
                new() { X = 1.0, Y = 2.4338, Z = 1.0 },
                new() { X = 1.0, Y = 2.9689, Z = 1.25 },
                new() { X = 1.0, Y = 3.254, Z = 1.5 },
                new() { X = 1.0, Y = 2.9614, Z = 1.75 },
                new() { X = 1.0, Y = 2.2099, Z = 2.0 },
                new() { X = 1.0, Y = 1.3614, Z = 2.25 },
                new() { X = 1.0, Y = 0.6992, Z = 2.5 },
                new() { X = 1.0, Y = 0.3021, Z = 2.75 },
                new() { X = 1.0, Y = 0.1107, Z = 3.0 },
                new() { X = 1.25, Y = -0.0617, Z = -3.0 },
                new() { X = 1.25, Y = -0.1676, Z = -2.75 },
                new() { X = 1.25, Y = -0.3841, Z = -2.5 },
                new() { X = 1.25, Y = -0.7343, Z = -2.25 },
                new() { X = 1.25, Y = -1.1487, Z = -2.0 },
                new() { X = 1.25, Y = -1.4198, Z = -1.75 },
                new() { X = 1.25, Y = -1.271, Z = -1.5 },
                new() { X = 1.25, Y = -0.5561, Z = -1.25 },
                new() { X = 1.25, Y = 0.5807, Z = -1.0 },
                new() { X = 1.25, Y = 1.7864, Z = -0.75 },
                new() { X = 1.25, Y = 2.7582, Z = -0.5 },
                new() { X = 1.25, Y = 3.3721, Z = -0.25 },
                new() { X = 1.25, Y = 3.5823, Z = 0.0 },
                new() { X = 1.25, Y = 3.3618, Z = 0.25 },
                new() { X = 1.25, Y = 2.8338, Z = 0.5 },
                new() { X = 1.25, Y = 2.3181, Z = 0.75 },
                new() { X = 1.25, Y = 2.0844, Z = 1.0 },
                new() { X = 1.25, Y = 2.089, Z = 1.25 },
                new() { X = 1.25, Y = 2.0538, Z = 1.5 },
                new() { X = 1.25, Y = 1.776, Z = 1.75 },
                new() { X = 1.25, Y = 1.2939, Z = 2.0 },
                new() { X = 1.25, Y = 0.7877, Z = 2.25 },
                new() { X = 1.25, Y = 0.402, Z = 2.5 },
                new() { X = 1.25, Y = 0.1731, Z = 2.75 },
                new() { X = 1.25, Y = 0.0633, Z = 3.0 },
                new() { X = 1.5, Y = -0.0298, Z = -3.0 },
                new() { X = 1.5, Y = -0.0807, Z = -2.75 },
                new() { X = 1.5, Y = -0.1841, Z = -2.5 },
                new() { X = 1.5, Y = -0.3476, Z = -2.25 },
                new() { X = 1.5, Y = -0.5293, Z = -2.0 },
                new() { X = 1.5, Y = -0.6125, Z = -1.75 },
                new() { X = 1.5, Y = -0.4405, Z = -1.5 },
                new() { X = 1.5, Y = 0.0793, Z = -1.25 },
                new() { X = 1.5, Y = 0.8834, Z = -1.0 },
                new() { X = 1.5, Y = 1.7781, Z = -0.75 },
                new() { X = 1.5, Y = 2.5595, Z = -0.5 },
                new() { X = 1.5, Y = 3.0881, Z = -0.25 },
                new() { X = 1.5, Y = 3.2695, Z = 0.0 },
                new() { X = 1.5, Y = 3.0616, Z = 0.25 },
                new() { X = 1.5, Y = 2.5576, Z = 0.5 },
                new() { X = 1.5, Y = 1.9925, Z = 0.75 },
                new() { X = 1.5, Y = 1.5813, Z = 1.0 },
                new() { X = 1.5, Y = 1.3539, Z = 1.25 },
                new() { X = 1.5, Y = 1.1853, Z = 1.5 },
                new() { X = 1.5, Y = 0.9607, Z = 1.75 },
                new() { X = 1.5, Y = 0.6771, Z = 2.0 },
                new() { X = 1.5, Y = 0.4052, Z = 2.25 },
                new() { X = 1.5, Y = 0.205, Z = 2.5 },
                new() { X = 1.5, Y = 0.0878, Z = 2.75 },
                new() { X = 1.5, Y = 0.032, Z = 3.0 },
                new() { X = 1.75, Y = -0.0123, Z = -3.0 },
                new() { X = 1.75, Y = -0.0333, Z = -2.75 },
                new() { X = 1.75, Y = -0.0753, Z = -2.5 },
                new() { X = 1.75, Y = -0.1393, Z = -2.25 },
                new() { X = 1.75, Y = -0.2022, Z = -2.0 },
                new() { X = 1.75, Y = -0.2045, Z = -1.75 },
                new() { X = 1.75, Y = -0.066, Z = -1.5 },
                new() { X = 1.75, Y = 0.266, Z = -1.25 },
                new() { X = 1.75, Y = 0.7687, Z = -1.0 },
                new() { X = 1.75, Y = 1.3458, Z = -0.75 },
                new() { X = 1.75, Y = 1.8746, Z = -0.5 },
                new() { X = 1.75, Y = 2.2453, Z = -0.25 },
                new() { X = 1.75, Y = 2.3718, Z = 0.0 },
                new() { X = 1.75, Y = 2.2178, Z = 0.25 },
                new() { X = 1.75, Y = 1.8442, Z = 0.5 },
                new() { X = 1.75, Y = 1.4018, Z = 0.75 },
                new() { X = 1.75, Y = 1.0354, Z = 1.0 },
                new() { X = 1.75, Y = 0.7907, Z = 1.25 },
                new() { X = 1.75, Y = 0.6214, Z = 1.5 },
                new() { X = 1.75, Y = 0.4686, Z = 1.75 },
                new() { X = 1.75, Y = 0.317, Z = 2.0 },
                new() { X = 1.75, Y = 0.1855, Z = 2.25 },
                new() { X = 1.75, Y = 0.0927, Z = 2.5 },
                new() { X = 1.75, Y = 0.0394, Z = 2.75 },
                new() { X = 1.75, Y = 0.0143, Z = 3.0 },

                new() { X = 2.0, Y = -0.0043, Z = -3.0 },
                new() { X = 2.0, Y = -0.0117, Z = -2.75 },
                new() { X = 2.0, Y = -0.0261, Z = -2.5 },
                new() { X = 2.0, Y = -0.0465, Z = -2.25 },
                new() { X = 2.0, Y = -0.0616, Z = -2.0 },
                new() { X = 2.0, Y = -0.0442, Z = -1.75 },
                new() { X = 2.0, Y = 0.0429, Z = -1.5 },
                new() { X = 2.0, Y = 0.2262, Z = -1.25 },
                new() { X = 2.0, Y = 0.4996, Z = -1.0 },
                new() { X = 2.0, Y = 0.82, Z = -0.75 },
                new() { X = 2.0, Y = 1.1224, Z = -0.5 },
                new() { X = 2.0, Y = 1.3388, Z = -0.25 },
                new() { X = 2.0, Y = 1.4122, Z = 0.0 },
                new() { X = 2.0, Y = 1.3193, Z = 0.25 },
                new() { X = 2.0, Y = 1.0943, Z = 0.5 },
                new() { X = 2.0, Y = 0.8204, Z = 0.75 },
                new() { X = 2.0, Y = 0.5805, Z = 1.0 },
                new() { X = 2.0, Y = 0.4093, Z = 1.25 },
                new() { X = 2.0, Y = 0.2934, Z = 1.5 },
                new() { X = 2.0, Y = 0.2057, Z = 1.75 },
                new() { X = 2.0, Y = 0.1328, Z = 2.0 },
                new() { X = 2.0, Y = 0.0757, Z = 2.25 },
                new() { X = 2.0, Y = 0.0372, Z = 2.5 },
                new() { X = 2.0, Y = 0.0157, Z = 2.75 },
                new() { X = 2.0, Y = 0.0057, Z = 3.0 },
                new() { X = 2.25, Y = -0.0013, Z = -3.0 },
                new() { X = 2.25, Y = -0.0034, Z = -2.75 },
                new() { X = 2.25, Y = -0.0075, Z = -2.5 },
                new() { X = 2.25, Y = -0.0125, Z = -2.25 },
                new() { X = 2.25, Y = -0.0135, Z = -2.0 },
                new() { X = 2.25, Y = 0.0007, Z = -1.75 },
                new() { X = 2.25, Y = 0.0454, Z = -1.5 },
                new() { X = 2.25, Y = 0.1325, Z = -1.25 },
                new() { X = 2.25, Y = 0.2611, Z = -1.0 },
                new() { X = 2.25, Y = 0.4139, Z = -0.75 },
                new() { X = 2.25, Y = 0.5609, Z = -0.5 },
                new() { X = 2.25, Y = 0.6674, Z = -0.25 },
                new() { X = 2.25, Y = 0.7034, Z = 0.0 },
                new() { X = 2.25, Y = 0.6568, Z = 0.25 },
                new() { X = 2.25, Y = 0.544, Z = 0.5 },
                new() { X = 2.25, Y = 0.4045, Z = 0.75 },
                new() { X = 2.25, Y = 0.2786, Z = 1.0 },
                new() { X = 2.25, Y = 0.1858, Z = 1.25 },
                new() { X = 2.25, Y = 0.1237, Z = 1.5 },
                new() { X = 2.25, Y = 0.081, Z = 1.75 },
                new() { X = 2.25, Y = 0.0498, Z = 2.0 },
                new() { X = 2.25, Y = 0.0275, Z = 2.25 },
                new() { X = 2.25, Y = 0.0133, Z = 2.5 },
                new() { X = 2.25, Y = 0.0055, Z = 2.75 },
                new() { X = 2.25, Y = 0.002, Z = 3.0 },
                new() { X = 2.5, Y = -0.0003, Z = -3.0 },
                new() { X = 2.5, Y = -0.0008, Z = -2.75 },
                new() { X = 2.5, Y = -0.0017, Z = -2.5 },
                new() { X = 2.5, Y = -0.0025, Z = -2.25 },
                new() { X = 2.5, Y = -0.0012, Z = -2.0 },
                new() { X = 2.5, Y = 0.0063, Z = -1.75 },
                new() { X = 2.5, Y = 0.0255, Z = -1.5 },
                new() { X = 2.5, Y = 0.0611, Z = -1.25 },
                new() { X = 2.5, Y = 0.1133, Z = -1.0 },
                new() { X = 2.5, Y = 0.176, Z = -0.75 },
                new() { X = 2.5, Y = 0.2371, Z = -0.5 },
                new() { X = 2.5, Y = 0.2817, Z = -0.25 },
                new() { X = 2.5, Y = 0.2968, Z = 0.0 },
                new() { X = 2.5, Y = 0.277, Z = 0.25 },
                new() { X = 2.5, Y = 0.2292, Z = 0.5 },
                new() { X = 2.5, Y = 0.1696, Z = 0.75 },
                new() { X = 2.5, Y = 0.1148, Z = 1.0 },
                new() { X = 2.5, Y = 0.0736, Z = 1.25 },
                new() { X = 2.5, Y = 0.0463, Z = 1.5 },
                new() { X = 2.5, Y = 0.0285, Z = 1.75 },
                new() { X = 2.5, Y = 0.0167, Z = 2.0 },
                new() { X = 2.5, Y = 0.0089, Z = 2.25 },
                new() { X = 2.5, Y = 0.0042, Z = 2.5 },
                new() { X = 2.5, Y = 0.0017, Z = 2.75 },
                new() { X = 2.5, Y = 0.0006, Z = 3.0 },
                new() { X = 2.75, Y = -0.0001, Z = -3.0 },
                new() { X = 2.75, Y = -0.0001, Z = -2.75 },
                new() { X = 2.75, Y = -0.0003, Z = -2.5 },
                new() { X = 2.75, Y = -0.0002, Z = -2.25 },
                new() { X = 2.75, Y = 0.0006, Z = -2.0 },
                new() { X = 2.75, Y = 0.0037, Z = -1.75 },
                new() { X = 2.75, Y = 0.0106, Z = -1.5 },
                new() { X = 2.75, Y = 0.0232, Z = -1.25 },
                new() { X = 2.75, Y = 0.0416, Z = -1.0 },
                new() { X = 2.75, Y = 0.0637, Z = -0.75 },
                new() { X = 2.75, Y = 0.0855, Z = -0.5 },
                new() { X = 2.75, Y = 0.1015, Z = -0.25 },
                new() { X = 2.75, Y = 0.107, Z = 0.0 },
                new() { X = 2.75, Y = 0.0998, Z = 0.25 },
                new() { X = 2.75, Y = 0.0826, Z = 0.5 },
                new() { X = 2.75, Y = 0.0609, Z = 0.75 },
                new() { X = 2.75, Y = 0.0407, Z = 1.0 },
                new() { X = 2.75, Y = 0.0254, Z = 1.25 },
                new() { X = 2.75, Y = 0.0153, Z = 1.5 },
                new() { X = 2.75, Y = 0.0089, Z = 1.75 },
                new() { X = 2.75, Y = 0.005, Z = 2.0 },
                new() { X = 2.75, Y = 0.0026, Z = 2.25 },
                new() { X = 2.75, Y = 0.0012, Z = 2.5 },
                new() { X = 2.75, Y = 0.0005, Z = 2.75 },
                new() { X = 2.75, Y = 0.0002, Z = 3.0 },

                new() { X = 3.0, Y = -0.0, Z = -3.0 },
                new() { X = 3.0, Y = -0.0, Z = -2.75 },
                new() { X = 3.0, Y = -0.0, Z = -2.5 },
                new() { X = 3.0, Y = 0.0001, Z = -2.25 },
                new() { X = 3.0, Y = 0.0004, Z = -2.0 },
                new() { X = 3.0, Y = 0.0014, Z = -1.75 },
                new() { X = 3.0, Y = 0.0036, Z = -1.5 },
                new() { X = 3.0, Y = 0.0074, Z = -1.25 },
                new() { X = 3.0, Y = 0.013, Z = -1.0 },
                new() { X = 3.0, Y = 0.0198, Z = -0.75 },
                new() { X = 3.0, Y = 0.0265, Z = -0.5 },
                new() { X = 3.0, Y = 0.0314, Z = -0.25 },
                new() { X = 3.0, Y = 0.0331, Z = 0.0 },
                new() { X = 3.0, Y = 0.0309, Z = 0.25 },
                new() { X = 3.0, Y = 0.0256, Z = 0.5 },
                new() { X = 3.0, Y = 0.0188, Z = 0.75 },
                new() { X = 3.0, Y = 0.0125, Z = 1.0 },
                new() { X = 3.0, Y = 0.0076, Z = 1.25 },
                new() { X = 3.0, Y = 0.0044, Z = 1.5 },
                new() { X = 3.0, Y = 0.0025, Z = 1.75 },
                new() { X = 3.0, Y = 0.0013, Z = 2.0 },
                new() { X = 3.0, Y = 0.0007, Z = 2.25 },
                new() { X = 3.0, Y = 0.0003, Z = 2.5 },
                new() { X = 3.0, Y = 0.0001, Z = 2.75 },
                new() { X = 3.0, Y = 0.0, Z = 3.0 },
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

Initialize the [SfSurfaceChart]() control and bind `Data` to the chart's [ItemsSource]() property from its `BindingContext`. Then, set the [XBindingPath](), [YBindingPath](), and [ZBindingPath]() properties to the names of the model properties that hold the X, Y, and Z values.

The sample also sets the chart [Title](), the axis titles with [SurfaceAxisTitle](), and the default [ColorBarSettings]().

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

You can download the Surface Chart Getting Started sample from [Gitea](https://gitea.syncfusion.com/essential-studio/vsext_maui_templatestudio/src/branch/development/SyncfusionMauiStudioUI/Resources/Net%20Maui/TemplateFiles/Maui/SurfaceChart/Xaml).
