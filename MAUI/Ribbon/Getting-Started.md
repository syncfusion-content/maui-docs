---
layout: post
title: Getting Started with .NET MAUI Ribbon | Syncfusion®
description: Learn how to get started with the Syncfusion® .NET MAUI Ribbon (SfRibbon) control in your cross-platform applications.
platform: MAUI
control: SfRibbon
documentation: UG
---

# Getting Started with .NET MAUI Ribbon

This guide walks you through adding the Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon (`SfRibbon`) control to a .NET MAUI project and building a basic ribbon with tabs, groups, and commands.

{% tabcontents %}
{% tabcontent Visual Studio %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install [.NET 11 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/11.0) or later.
2. Set up a .NET MAUI environment with Visual Studio 2022 v17.12 or later.

## Step 1: Create a new .NET MAUI project

1. Go to **File > New > Project** and choose the **.NET MAUI App** template.
2. Name the project and choose a location, then click **Next**.
3. Select **.NET 11.0** as the framework and click **Create**.

## Step 2: Install the Syncfusion<sup>&reg;</sup> .NET MAUI NuGet package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for `Syncfusion.Maui.Ribbon` and install the latest version.
3. Restore the project to ensure all dependencies are installed.

{% endtabcontent %}
{% tabcontent Visual Studio Code %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install [.NET 11 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/11.0) or later.
2. Set up a .NET MAUI environment with Visual Studio Code.
3. Ensure that the .NET MAUI workloads are installed and configured as described [here](https://learn.microsoft.com/en-us/dotnet/maui/get-started/installation?tabs=visual-studio-code).

## Step 1: Create a new .NET MAUI project

1. Open the command palette (`Ctrl+Shift+P`), type **.NET: New Project**, and press **Enter**.
2. Choose the **.NET MAUI App** template.
3. Select the project location, enter the project name, and press **Enter**.
4. Choose **Create project**.

## Step 2: Install the Syncfusion<sup>&reg;</sup> .NET MAUI NuGet package

1. Press <kbd>Ctrl</kbd> + <kbd>`</kbd> to open the integrated terminal in Visual Studio Code.
2. Navigate to the project root directory where the `.csproj` file is located.
3. Run `dotnet add package Syncfusion.Maui.Ribbon` to install the Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon NuGet package.
4. Run `dotnet restore` to restore all dependencies.

{% endtabcontent %}
{% tabcontent JetBrains Rider %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install [.NET 11 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/11.0) or later.
2. Set up a .NET MAUI environment with JetBrains Rider 2024.3 or later.
3. Ensure that the .NET MAUI workloads are installed and configured as described [here](https://www.jetbrains.com/help/rider/MAUI.html#before-you-start).

## Step 1: Create a new .NET MAUI project

1. Go to **File > New Solution**, select **.NET (C#)**, and choose the **.NET MAUI App** template.
2. Enter the project name, solution name, and location.
3. Select **.NET 11.0** as the framework and click **Create**.

## Step 2: Install the Syncfusion<sup>&reg;</sup> .NET MAUI NuGet package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for `Syncfusion.Maui.Ribbon` and install the latest version.
3. Restore the project to ensure all dependencies are installed. If needed, open the terminal in Rider and run `dotnet restore`.

{% endtabcontent %}
{% endtabcontents %}

## Step 3: Register the Syncfusion handler

Import the Syncfusion core hosting namespace in `MauiProgram.cs`:

{% tabs %}
{% highlight c# %}
using Syncfusion.Maui.Core.Hosting;
{% endhighlight %}
{% endtabs %}

Register the Syncfusion core handler in the `CreateMauiApp` method of `MauiProgram.cs`:

{% tabs %}
{% highlight c# %}
builder.ConfigureSyncfusionCore();
{% endhighlight %}
{% endtabs %}

## Step 4: Import the Ribbon namespace

Add the `Syncfusion.Maui.Ribbon` namespace to your XAML page or C# file:

{% tabs %}
{% highlight xaml %}
xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon"
{% endhighlight %}
{% highlight c# %}
using Syncfusion.Maui.Ribbon;
{% endhighlight %}
{% endtabs %}

## Step 5: Initialize the Ribbon control

Add `SfRibbon` to your page with `SfRibbonTab`, `SfRibbonGroup`, and command items such as `SfRibbonButton` and `SfRibbonToggleButton`:

{% tabs %}
{% highlight xaml %}
<ribbon:SfRibbon x:Name="ribbon">
    <ribbon:SfRibbon.Tabs>
        <ribbon:SfRibbonTab Header="Home">
            <ribbon:SfRibbonGroup Header="Clipboard">
                <ribbon:SfRibbonButton Text="Paste"
                                       Click="OnPasteClick" />
                <ribbon:SfRibbonButton Text="Copy"
                                       Click="OnCopyClick" />
            </ribbon:SfRibbonGroup>
            <ribbon:SfRibbonGroup Header="Font">
                <ribbon:SfRibbonToggleButton Text="Bold" />
                <ribbon:SfRibbonToggleButton Text="Italic" />
            </ribbon:SfRibbonGroup>
        </ribbon:SfRibbonTab>
        <ribbon:SfRibbonTab Header="Insert">
            <ribbon:SfRibbonGroup Header="Tables">
                <ribbon:SfRibbonButton Text="Table" />
            </ribbon:SfRibbonGroup>
        </ribbon:SfRibbonTab>
    </ribbon:SfRibbon.Tabs>
</ribbon:SfRibbon>
{% endhighlight %}
{% highlight c# %}
SfRibbon ribbon = new SfRibbon();

SfRibbonTab homeTab = new SfRibbonTab { Header = "Home" };

SfRibbonGroup clipboardGroup = new SfRibbonGroup { Header = "Clipboard" };
SfRibbonButton pasteButton = new SfRibbonButton { Text = "Paste" };
pasteButton.Click += OnPasteClick;
SfRibbonButton copyButton = new SfRibbonButton { Text = "Copy" };
copyButton.Click += OnCopyClick;
clipboardGroup.Items.Add(pasteButton);
clipboardGroup.Items.Add(copyButton);

SfRibbonGroup fontGroup = new SfRibbonGroup { Header = "Font" };
fontGroup.Items.Add(new SfRibbonToggleButton { Text = "Bold" });
fontGroup.Items.Add(new SfRibbonToggleButton { Text = "Italic" });

homeTab.Items.Add(clipboardGroup);
homeTab.Items.Add(fontGroup);

SfRibbonTab insertTab = new SfRibbonTab { Header = "Insert" };
SfRibbonGroup tablesGroup = new SfRibbonGroup { Header = "Tables" };
tablesGroup.Items.Add(new SfRibbonButton { Text = "Table" });
insertTab.Items.Add(tablesGroup);

ribbon.Tabs.Add(homeTab);
ribbon.Tabs.Add(insertTab);
{% endhighlight %}
{% endtabs %}

Handle the button `Click` events in your page's code-behind:

{% tabs %}
{% highlight c# %}
private void OnPasteClick(object? sender, EventArgs e)
{
    // Handle the Paste action.
}

private void OnCopyClick(object? sender, EventArgs e)
{
    // Handle the Copy action.
}
{% endhighlight %}
{% endtabs %}
