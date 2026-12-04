---
layout: post
title: Range in .NET MAUI Circular Progress Bar | Syncfusion®
description: Learn about defining range with minimum and maximum values in Syncfusion® .NET MAUI Circular Progress Bar (SfCircularProgressBar) control.
platform: MAUI
control: SfCircularProgressBar
documentation: ug
---

# Range in .NET MAUI Circular Progress Bar

The Range represents the entire span of the Circular Progress Bar and can be defined using the [`Minimum`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.ProgressBar.ProgressBarBase.html#Syncfusion_Maui_ProgressBar_ProgressBarBase_Minimum) and [`Maximum`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.ProgressBar.ProgressBarBase.html#Syncfusion_Maui_ProgressBar_ProgressBarBase_Maximum) properties. By default, the range is from 0 to 100.

The following code sample demonstrates how to customize the range as factor value to the Circular Progress Bar.

{% tabs %}

{% highlight XAML %}

<progressBar:SfCircularProgressBar Minimum="0"
                                   Progress="0.5"
                                   Maximum="1"/>

{% endhighlight %}

{% highlight C# %}

using Syncfusion.Maui.ProgressBar;

SfCircularProgressBar circularProgressBar = new SfCircularProgressBar();
circularProgressBar.Minimum = 0;
circularProgressBar.Maximum = 1;
circularProgressBar.Progress = 0.5;
this.Content = circularProgressBar;

{% endhighlight %}

{% endtabs %}

![.NET MAUI Circular Progress Bar with range customization](images/define-range/range.png)

N> Explore the [.NET MAUI Circular Progress Bar demos](https://github.com/syncfusion/maui-demos/) for examples of configuring `SfCircularProgressBar`.