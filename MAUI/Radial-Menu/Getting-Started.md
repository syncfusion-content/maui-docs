---
layout: post
title: Getting started with .NET MAUI Radial Menu | Syncfusion®
description: Learn how to get started with the Syncfusion® .NET MAUI Radial Menu (SfRadialMenu) control, its elements, and more.
platform: MAUI
control: SfRadialMenu
documentation: UG
---

# Getting started with .NET MAUI Radial Menu

This section guides you through setting up and configuring a [Radial Menu](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.RadialMenu.html) in your .NET MAUI application. Follow the steps below to add a basic [Radial Menu](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.RadialMenu.html) to your project.

To quickly get started with the .NET MAUI Radial Menu, watch this video.

<style>#MAUIRadialMenuVideoTutorial{width : 90% !important; height: 400px !important }</style> <iframe id='MAUIRadialMenuVideoTutorial' src='https://www.youtube.com/embed/VxufXFzSh0M'></iframe>

{% tabcontents %}
{% tabcontent Visual Studio %}

## Prerequisites
Before proceeding, ensure the following are set up:

1. Install [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later.
2. Set up a .NET MAUI environment with Visual Studio 2022 v17.12 or later.

## Step 1: Create a new .NET MAUI project

1. Go to **File > New > Project** and choose the **.NET MAUI App** template.
2. Name the project and choose a location. Then, click **Next**.
3. Select the .NET framework version and click **Create**.

## Step 2: Install the Syncfusion<sup>®</sup> MAUI Radial Menu NuGet package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for [Syncfusion.Maui.RadialMenu](https://www.nuget.org/packages/Syncfusion.Maui.RadialMenu/) and install the latest version.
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
4. Then choose **Create project**.

## Step 2: Install the Syncfusion<sup>®</sup> MAUI Radial Menu NuGet package

1. Press <kbd>Ctrl</kbd> + <kbd>`</kbd> (backtick) to open the integrated terminal in Visual Studio Code.
2. Ensure you're in the project root directory where your .csproj file is located.
3. Run the command `dotnet add package Syncfusion.Maui.RadialMenu` to install the Syncfusion<sup>®</sup> .NET MAUI Radial Menu package.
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

## Step 2: Install the Syncfusion<sup>®</sup> MAUI Radial Menu NuGet package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for [Syncfusion.Maui.RadialMenu](https://www.nuget.org/packages/Syncfusion.Maui.RadialMenu/) and install the latest version.
3. Ensure the necessary dependencies are installed correctly, and the project is restored. If not, open the Terminal in Rider and manually run: `dotnet restore`.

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
builder.ConfigureSyncfusionCore();
{% endhighlight %} 
{% endtabs %}

## Step 4: Import Radial Menu namespace

Add the following namespace in your XAML or C#.

{% tabs %}
{% highlight xaml %}

xmlns:radialMenu="clr-namespace:Syncfusion.Maui.RadialMenu;assembly=Syncfusion.Maui.RadialMenu"

{% endhighlight %}
{% highlight c# %}

using Syncfusion.Maui.RadialMenu;

{% endhighlight %}
{% endtabs %}

## Step 5: Add the Radial Menu component

Configure the `Radial Menu` component to provide a circular, gesture-friendly interface for accessing commands and actions. It helps improve user experience by offering quick and intuitive navigation.

{% tabs %}

{% highlight xaml %}

<radialMenu:SfRadialMenu x:Name="radialMenu" 
                         CenterButtonText="Edit"
                         CenterButtonFontSize="15">
    <radialMenu:SfRadialMenu.Items>
        <radialMenu:SfRadialMenuItem Text="Cut"/>
        <radialMenu:SfRadialMenuItem Text="Copy"/>
        <radialMenu:SfRadialMenuItem Text="Paste"/>
        <radialMenu:SfRadialMenuItem Text="Crop"/>
        <radialMenu:SfRadialMenuItem Text="Paint"/>
    </radialMenu:SfRadialMenu.Items>
</radialMenu:SfRadialMenu>

{% endhighlight %}

{% highlight c# %}

SfRadialMenu radialMenu = new SfRadialMenu()
{
    CenterButtonText = "Edit",
    CenterButtonFontSize = 15
};

RadialMenuItemsCollection itemCollection = new RadialMenuItemsCollection();
itemCollection.Add(new SfRadialMenuItem()
{
    Text = "Cut",
    FontSize = 15
});
itemCollection.Add(new SfRadialMenuItem()
{
    Text = "Copy",
    FontSize = 15
});
itemCollection.Add(new SfRadialMenuItem()
{
    Text = "Paste",
    FontSize = 15
});
itemCollection.Add(new SfRadialMenuItem()
{
    Text = "Crop",
    FontSize = 15
});
itemCollection.Add(new SfRadialMenuItem()
{
    Text = "Paint",
    FontSize = 15
});
radialMenu.Items = itemCollection;
this.Content = radialMenu;

{% endhighlight %}

{% endtabs %}

![Getting started with .NET MAUI Radial Menu.](images/getting-started/maui-radialmenu-getting-started.png)

You can download the Radial Menu Getting Started sample from [GitHub](https://github.com/SyncfusionExamples/Getting-Started-with-.NET-MAUI-Radial-Menu).

N> You can refer to our [.NET MAUI Radial Menu](https://www.syncfusion.com/maui-controls/maui-radial-menu) feature tour page for its groundbreaking feature representations. You can also explore our [.NET MAUI Radial Menu example](https://github.com/syncfusion/maui-demos/tree/master/MAUI/Radialmenu) that shows you how to render the Effects View in .NET MAUI.
