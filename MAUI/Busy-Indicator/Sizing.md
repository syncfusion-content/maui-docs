---
layout: post
title: Sizing in .NET MAUI Busy Indicator | Syncfusion®
description: Learn how to configure the size of the Syncfusion® .NET MAUI Busy Indicator control to fit your app layout and loading scenarios.
platform: MAUI
control: SfBusyIndicator
documentation: UG
keywords : .net maui busy indicator size, maui busy indicator size
---
# Sizing in .NET MAUI Busy Indicator

The `.NET MAUI Busy Indicator` allows you customize the size of the indicator using the [SizeFactor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Core.SfBusyIndicator.html#Syncfusion_Maui_Core_SfBusyIndicator_SizeFactor) property. It sets both the height and width of the indicator. The default value is `0.5`, and the valid range is `0` to `1` (where `0` is the smallest and `1` is the largest).

{% tabs %}

{% highlight xaml %}

<core:SfBusyIndicator x:Name="busyIndicator"
                      IsRunning="True"
                      AnimationType="CircularMaterial"
                      Title="Loading..."
                      SizeFactor="0.7" />

{% endhighlight %}

{% highlight C# %}

SfBusyIndicator busyIndicator = new SfBusyIndicator()
{
    IsRunning = true,
    AnimationType = AnimationType.CircularMaterial,
    Title = "Loading...",
    SizeFactor = 0.7,
};
this.Content = busyIndicator;

{% endhighlight %}

{% endtabs %}

The following screenshot illustrates the result of the above code.

![SizeFactor](Images/Sizing/Sizefactor.png)

**Using a smaller SizeFactor**

The following example sets `SizeFactor` to `0.3` to make the indicator smaller.

{% tabs %}

{% highlight xaml %}

<core:SfBusyIndicator x:Name="busyIndicator"
                      IsRunning="True"
                      AnimationType="CircularMaterial"
                      Title="Loading..."
                      SizeFactor="0.3" />

{% endhighlight %}

{% highlight C# %}

SfBusyIndicator busyIndicator = new SfBusyIndicator()
{
    IsRunning = true,
    AnimationType = AnimationType.CircularMaterial,
    Title = "Loading...",
    SizeFactor = 0.3,
};

{% endhighlight %}

{% endtabs %}

## See also

- [Header in .NET MAUI Busy Indicator](https://help.syncfusion.com/maui/busy-indicator/set-header)
- [Animation duration in .NET MAUI Busy Indicator](https://help.syncfusion.com/maui/busy-indicator/duration)
- [Animation types in .NET MAUI Busy Indicator](https://help.syncfusion.com/maui/busy-indicator/animationtype)
