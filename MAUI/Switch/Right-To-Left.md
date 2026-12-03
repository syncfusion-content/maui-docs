---
layout: post
title: Right-to-Left in .NET MAUI Switch | Syncfusion®
description: Learn how to enable right-to-left (RTL) layout in the Syncfusion® .NET MAUI Switch (SfSwitch) control.
platform: MAUI
control: SfSwitch
documentation: UG
keywords : .net maui switch, maui switch, .net maui switch rtl, maui switch flow direction.
---

# Right-to-left in .NET MAUI Switch

The [.NET MAUI Switch](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Buttons.SfSwitch.html) supports right-to-left (RTL) layout. Use `FlowDirection` to set the layout direction.

{% tabs %}

{% highlight xaml %}

<syncfusion:SfSwitch x:Name="sfSwitch" 
                     FlowDirection="RightToLeft" />

{% endhighlight %}

{% highlight c# %}

SfSwitch sfSwitch = new SfSwitch();
sfSwitch.FlowDirection = FlowDirection.RightToLeft;
this.Content = sfSwitch;

{% endhighlight %}

{% endtabs %}

The following image shows Switch in RTL mode.

![RTL flow direction](Images/RTL/RTL_Switch.png)

## See also

- [Customization in .NET MAUI Switch](https://help.syncfusion.com/maui/switch/customization)
- [States in .NET MAUI Switch](https://help.syncfusion.com/maui/switch/states)
- [Visual state manager in .NET MAUI Switch](https://help.syncfusion.com/maui/switch/visual-state-manager)