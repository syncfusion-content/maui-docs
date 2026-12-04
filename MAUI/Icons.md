---
layout: post
title: Material Icons in .NET MAUI - Syncfusion®
description: Learn how to use icons from the MauiMaterialAssets.ttf file in Syncfusion® .NET MAUI components.
platform: MAUI
component: Common
documentation: UG
---

# Material Icons

The Syncfusion<sup style="font-size:70%">&reg;</sup> .NET MAUI provides a comprehensive set of icons bundled in the `MauiMaterialAssets.ttf` file. These icons are readily available for use in .NET MAUI applications once the Syncfusion<sup style="font-size:70%">&reg;</sup> MAUI package is installed.

## Get started with icon integration

To use the icons, register `MauiMaterialAssets.ttf` in your application.

### Step 1: Install the Syncfusion<sup style="font-size:70%">&reg;</sup> MAUI package

When you install [Syncfusion MAUI packages](https://www.nuget.org/packages?q=Syncfusion.Maui), which depend on the [Syncfusion.MAUI.Core](https://www.nuget.org/packages/Syncfusion.Maui.Core) package, the `MauiMaterialAssets.ttf` file is automatically added to your project's font folder.

### Step 2: Register the font

Modify `MauiProgram.cs` to register the font:

{% tabs %}
{% highlight c# tabtitle="MauiProgram.cs" hl_lines="4 20" %}

//...existing code...
public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        //...existing code...
        builder.ConfigureFonts(fonts =>
        {
            //...existing code...
            fonts.AddFont("MauiMaterialAssets.ttf", "MaterialAssets");
        });
        return builder.Build();
    }
}

{% endhighlight %}
{% endtabs %}

### Step 3: Use icons in the project

To use icons in your MAUI project, simply refer to them using the designated font family. Below is an example of how you might integrate an icon into a Label.

{% tabs %}
{% highlight xaml %}

<Label  Text="&#xE70F;"
        FontFamily="MaterialAssets"
        FontSize="24"
        TextColor="Black"/>
        
{% endhighlight %}
{% highlight c# %}

Label label = new Label
{
    Text = "\ue70f", // Unicode character representation
    FontFamily = "MaterialAssets",
    FontSize = 24,
    TextColor = Colors.Black 
};

{% endhighlight %}
{% endtabs %}

The following image shows the result.

![Delete icon](Material-Icons/images/delete_icon.png)

## Material icons list

The following list shows the icons available in `MauiMaterialAssets.ttf`. These icons provide consistent interface elements across applications.

<iframe src="Material-Icons/fonts/demo.html" style="height:1000px;width:100%;"></iframe>
