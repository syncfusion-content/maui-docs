---
layout: post
title: Range in .NET MAUI Linear Progress Bar | Syncfusion®
description: Learn how to define the minimum and maximum range in the Syncfusion® .NET MAUI Linear Progress Bar (SfLinearProgressBar) control.
platform: MAUI
control: SfLinearProgressBar
documentation: ug
---

# Range in .NET MAUI Linear Progress Bar

The range represents the entire span of the Linear Progress Bar. It can be defined using the [`Minimum`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.ProgressBar.ProgressBarBase.html#Syncfusion_Maui_ProgressBar_ProgressBarBase_Minimum) and [`Maximum`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.ProgressBar.ProgressBarBase.html#Syncfusion_Maui_ProgressBar_ProgressBarBase_Maximum) properties. By default, the range is 0 to 100.

The following example demonstrates how to customize the range to use values from 0 to 1.

{% tabs %}

{% highlight XAML %}

<progressBar:SfLinearProgressBar Minimum="0"
                                 Progress="0.5"
                                 Maximum="1"/>


{% endhighlight %}

{% highlight C# %}

using Syncfusion.Maui.ProgressBar;

SfLinearProgressBar linearProgressBar = new SfLinearProgressBar();
linearProgressBar.Minimum = 0;
linearProgressBar.Maximum = 1;
linearProgressBar.Progress = 0.5;
this.Content = linearProgressBar;

{% endhighlight %}

{% endtabs %}

![.NET MAUI Linear Progress Bar with range customization](images/define-range/range.png)

N> Refer to our [.NET MAUI Linear Progress Bar](https://www.syncfusion.com/maui-controls/maui-progressbar) feature tour page for its groundbreaking feature representations. Also explore our [.NET MAUI Linear Progress Bar example](https://github.com/syncfusion/maui-demos/) that shows how to configure a SfLinearProgressBar in .NET MAUI.