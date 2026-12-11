---
layout: post
title: Dealing with Ribbon Items in .NET MAUI Ribbon control | Syncfusion
description: Learn how to host custom controls, control item size modes, and configure the group launcher button in Syncfusion .NET MAUI Ribbon (SfRibbon).
platform: maui
control: SfRibbon
documentation: ug
---

# Dealing with Ribbon Items in .NET MAUI Ribbon

`SfRibbon` supports built-in ribbon items as well as custom .NET MAUI controls hosted inside `RibbonGroup` sections, along with configurable size modes and group launcher buttons.

## Hosting custom controls with RibbonItemHost

Use `RibbonItemHost` to place any .NET MAUI view—such as a `Picker`, `Entry`, `Switch`, or a layout of multiple controls—inside a `RibbonGroup`. Define the hosted content inside `RibbonItemHost.ItemTemplate`.

{% tabs %}
{% highlight xaml %}
<ribbon:SfRibbon xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon">
    <ribbon:SfRibbon.Tabs>
        <ribbon:RibbonTab Header="Home">
            <ribbon:RibbonGroup Header="Font">
                <ribbon:RibbonItemHost>
                    <ribbon:RibbonItemHost.ItemTemplate>
                        <HorizontalStackLayout Spacing="4">
                            <Picker Title="Font" WidthRequest="120">
                                <Picker.ItemsSource>
                                    <x:Array Type="{x:Type x:String}">
                                        <x:String>Calibri</x:String>
                                        <x:String>Arial</x:String>
                                        <x:String>Segoe UI</x:String>
                                    </x:Array>
                                </Picker.ItemsSource>
                            </Picker>
                        </HorizontalStackLayout>
                    </ribbon:RibbonItemHost.ItemTemplate>
                </ribbon:RibbonItemHost>
            </ribbon:RibbonGroup>
        </ribbon:RibbonTab>
    </ribbon:SfRibbon.Tabs>
</ribbon:SfRibbon>
{% endhighlight %}
{% endtabs %}

## Controlling item size modes

Use the `AllowedSizeModes` property on ribbon items (`RibbonButton`, `RibbonSplitButton`, `RibbonDropDownButton`) to specify which sizes (`Large`, `Normal`, `Small`) the item can use as the ribbon resizes.

{% tabs %}
{% highlight xaml %}
<ribbon:RibbonGroup Header="Clipboard">
    <ribbon:RibbonDropDownButton Content="Paste"
                                 AllowedSizeModes="Large" />
    <ribbon:RibbonButton Content="Cut"
                         AllowedSizeModes="Normal, Small" />
    <ribbon:RibbonButton Content="Copy"
                         AllowedSizeModes="Small" />
</ribbon:RibbonGroup>
{% endhighlight %}
{% endtabs %}

## Ribbon group launcher button

The launcher button appears in the bottom-right corner of a `RibbonGroup` to open additional options or dialogs. It is hidden by default; set `ShowLauncherButton="True"` to display it.

### Launcher button click event

Handle the `LauncherButtonClick` event on `RibbonGroup` to respond when the user clicks the launcher button.

{% tabs %}
{% highlight xaml %}
<ribbon:RibbonGroup Header="Clipboard"
                    ShowLauncherButton="True"
                    LauncherButtonClick="RibbonGroup_LauncherButtonClick">
    <ribbon:RibbonDropDownButton Content="Paste"
                                 AllowedSizeModes="Large" />
</ribbon:RibbonGroup>
{% endhighlight %}
{% highlight c# %}
private void RibbonGroup_LauncherButtonClick(object sender, EventArgs e)
{
    // Open dialog or additional options
}
{% endhighlight %}
{% endtabs %}

### Launcher button command

Bind `LauncherButtonCommand` to an `ICommand` in your view model to handle launcher button clicks in MVVM applications.

{% tabs %}
{% highlight xaml %}
<ribbon:RibbonGroup Header="Clipboard"
                    ShowLauncherButton="True"
                    LauncherButtonCommand="{Binding LauncherButtonCommand}">
    <ribbon:RibbonDropDownButton Content="Paste"
                                 AllowedSizeModes="Large" />
</ribbon:RibbonGroup>
{% endhighlight %}
{% highlight c# %}
public ICommand LauncherButtonCommand { get; }

public MainViewModel()
{
    LauncherButtonCommand = new Command(ExecuteLauncherButtonCommand);
}

private void ExecuteLauncherButtonCommand()
{
    // Handle launcher command
}
{% endhighlight %}
{% endtabs %}

### Launcher button visibility

Set `ShowLauncherButton` to `True` or `False` (default) on `RibbonGroup` to control whether the launcher button is visible.

{% tabs %}
{% highlight xaml %}
<ribbon:RibbonGroup Header="Clipboard"
                    ShowLauncherButton="False">
    <ribbon:RibbonDropDownButton Content="Paste"
                                 AllowedSizeModes="Large" />
</ribbon:RibbonGroup>
{% endhighlight %}
{% endtabs %}
