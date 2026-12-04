---
layout: post
title: Orientation in .NET MAUI Step Progress Bar | Syncfusion®
description: Learn about horizontal and vertical orientation in Syncfusion® .NET MAUI Step Progress Bar (SfStepProgressBar) control.
platform: maui
control: SfStepProgressBar
documentation: ug
---

# Orientation in .NET MAUI Step Progress Bar

The Step Progress Bar control provides horizontal and vertical orientations for multi-step processes.

## Horizontal

By default, StepProgressBar step views are displayed in [Horizontal](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.ProgressBar.StepProgressBarOrientation.html#Syncfusion_Maui_ProgressBar_StepProgressBarOrientation_Horizontal) orientation.

{% tabs %}
{% highlight XAML tabtitle="XAML" hl_lines="2" %}

<stepProgressBar:SfStepProgressBar  Orientation="Horizontal">
</stepProgressBar:SfStepProgressBar>

{% endhighlight %}
{% highlight C# tabtitle="C#" hl_lines="2" %}

SfStepProgressBar stepProgressBar = new SfStepProgressBar();
stepProgressBar.Orientation = StepProgressBarOrientation.Horizontal;

{% endhighlight %}
{% endtabs %}

![Horizontal orientation in .NET MAUI SfStepProgressBar.](images/orientation/maui-stepprogressbar-orientation-horizontal.png)

## Vertical

To display the Step Progress Bar in [Vertical](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.ProgressBar.StepProgressBarOrientation.html#Syncfusion_Maui_ProgressBar_StepProgressBarOrientation_Vertical) orientation, use the following example.

{% tabs %}
{% highlight XAML tabtitle="XAML" hl_lines="2" %}

<stepProgressBar:SfStepProgressBar  Orientation="Vertical">
</stepProgressBar:SfStepProgressBar>

{% endhighlight %}
{% highlight C# tabtitle="C#" hl_lines="2" %}

SfStepProgressBar stepProgressBar = new SfStepProgressBar();
stepProgressBar.Orientation = StepProgressBarOrientation.Vertical;

{% endhighlight %}
{% endtabs %}

![Vertical orientation in .NET MAUI SfStepProgressBar.](images/orientation/maui-stepprogressbar-orientation-vertical.png)