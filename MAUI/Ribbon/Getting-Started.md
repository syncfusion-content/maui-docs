---
layout: post
title: Getting Started with .NET MAUI Ribbon | Syncfusion®
description: Learn how to get started with the Syncfusion® .NET MAUI Ribbon control. Explore setup, tabs, groups, command items, and click handling.
platform: MAUI
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon control, sfribbon, maui tabbed command bar.
---

# Getting Started with .NET MAUI Ribbon

This section provides a quick overview of how to get started with the .NET MAUI Ribbon ([`SfRibbon`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html)) and a walkthrough to build a basic ribbon with tabs, groups, and command items. Follow the steps below to add the .NET MAUI Ribbon control to a project.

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

## Step 2: Install the Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon NuGet package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for `Syncfusion.Maui.Ribbon` and install the latest version.
3. Ensure the necessary dependencies are installed correctly and the project is restored.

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

## Step 2: Install the Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon NuGet package

1. Press <kbd>Ctrl</kbd> + <kbd>`</kbd> (backtick) to open the integrated terminal in Visual Studio Code.
2. Navigate to the project root directory, where the `.csproj` file is located.
3. Run the command `dotnet add package Syncfusion.Maui.Ribbon` to install the Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon NuGet package.
4. To ensure all dependencies are installed, run `dotnet restore`.

{% endtabcontent %}
{% tabcontent JetBrains Rider %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later.
2. Set up a .NET MAUI environment with JetBrains Rider 2024.3 or later.
3. Make sure the .NET MAUI workloads are installed and configured as described [here](https://www.jetbrains.com/help/rider/MAUI.html#before-you-start).

## Step 1: Create a new .NET MAUI project

1. Go to **File > New Solution**, select **.NET (C#)**, and choose the **.NET MAUI App** template.
2. Enter the project name, solution name, and location.
3. Select the .NET framework version and click **Create**.

## Step 2: Install the Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon NuGet package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for `Syncfusion.Maui.Ribbon` and install the latest version.
3. Ensure the necessary dependencies are installed correctly and the project is restored. If not, open the terminal in Rider and run `dotnet restore`.

{% endtabcontent %}
{% endtabcontents %}

## Step 3: Register the Syncfusion handler

Add the following namespace to the `MauiProgram.cs` file.

{% tabs %}
{% highlight C# %}
using Syncfusion.Maui.Core.Hosting;
{% endhighlight %}
{% endtabs %}

Register the Syncfusion core handler in the `CreateMauiApp` method of the `MauiProgram.cs` file to use Syncfusion controls.

{% tabs %}
{% highlight C# hl_lines="6" %}
public static MauiApp CreateMauiApp()
{
    var builder = MauiApp.CreateBuilder();
    builder
        .UseMauiApp<App>()
        .ConfigureSyncfusionCore();

    return builder.Build();
}
{% endhighlight %}
{% endtabs %}

## Step 4: Import the Ribbon namespace

Add the following namespace in XAML or C#.

{% tabs %}
{% highlight XAML %}

xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon"

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

{% endhighlight %}
{% endtabs %}

## Step 5: Add the Ribbon control

Initialize [`SfRibbon`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html) and add tabs ([`SfRibbonTab`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonTab.html)), groups ([`SfRibbonGroup`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html)), and command items such as [`SfRibbonButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonButton.html) and [`SfRibbonToggleButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html). Place the ribbon in the first row of a `Grid` so that the page content fills the remaining space below it.

{% tabs %}
{% highlight XAML %}

<Grid RowDefinitions="Auto,*">
    <ribbon:SfRibbon>
        <ribbon:SfRibbon.Tabs>
            <ribbon:SfRibbonTab Header="Home">
                <ribbon:SfRibbonGroup Header="Clipboard">
                    <ribbon:SfRibbonButton Text="Paste" Click="OnPasteClick" />
                    <ribbon:SfRibbonButton Text="Copy" Click="OnCopyClick" />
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
</Grid>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

SfRibbon ribbon = new SfRibbon();

// Home tab with Clipboard and Font groups.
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

// Insert tab with a Tables group.
SfRibbonTab insertTab = new SfRibbonTab { Header = "Insert" };
SfRibbonGroup tablesGroup = new SfRibbonGroup { Header = "Tables" };
tablesGroup.Items.Add(new SfRibbonButton { Text = "Table" });
insertTab.Items.Add(tablesGroup);

ribbon.Tabs.Add(homeTab);
ribbon.Tabs.Add(insertTab);

Grid grid = new Grid
{
    RowDefinitions =
    {
        new RowDefinition { Height = GridLength.Auto },
        new RowDefinition { Height = GridLength.Star }
    }
};

grid.Add(ribbon, 0, 0);
this.Content = grid;

{% endhighlight %}
{% endtabs %}

## Step 6: Handle the button clicks

Handle the `Click` event of each button in the code-behind. The [Click](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonButton.html#Syncfusion_Maui_Ribbon_SfRibbonButton_Click) event is raised before the button's [Command](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_Command) runs.

{% tabs %}
{% highlight C# %}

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

![Getting started in .NET MAUI Ribbon](images/getting-started/ribbon-getting-started-desktop.png)

When the application runs, the ribbon selects the first enabled tab and shows its groups. On Android and iOS, the ribbon shows a compact bar with the selected tab's name and opens a sheet with that tab's commands.
