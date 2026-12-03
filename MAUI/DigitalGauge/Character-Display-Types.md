---
layout: post
title: Character display types in .NET MAUI Digital Gauge | Syncfusion®
description: Learn how to display numbers, letters, and special characters in a Digital Gauge.
platform: maui
control: DigitalGauge
documentation: ug
keywords: .net maui, .net maui digital gauge, digital gauge, character segments, digital character, character types, character display types
appliesto: UI Component Suite, Chart SDK
---

# Character display types in .NET MAUI Digital Gauge

The digital gauge displays numbers, the alphabet, and special characters, which are given in the [text](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Gauges.SfDigitalGauge.html#Syncfusion_Maui_Gauges_SfDigitalGauge_Text) property.

N> **Prerequisite:** Ensure that the NuGet package is installed and the **SfDigitalGauge** control is configured. For setup instructions, refer to [Getting started](https://help.syncfusion.com/maui/digitalgauge/getting-started).

## Display numbers

Numbers can be displayed in a digital gauge in different formats using the [CharacterType](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Gauges.SfDigitalGauge.html#Syncfusion_Maui_Gauges_SfDigitalGauge_CharacterType) property.

{% tabs %}

{% highlight xaml %}

<gauge:SfDigitalGauge Text = "12 34 56"/>

{% endhighlight %}

{% highlight c# %}

SfDigitalGauge digital = new SfDigitalGauge();
digital.Text = "12 34 56";
this.Content = digital;

{% endhighlight %}

{% endtabs %}

![display-number in .NET MAUI Digital Gauge](Images\display-number.png)


## Display letters

Alphabets can be displayed in a digital gauge using any one of the character format types.

{% tabs %}

{% highlight xaml %}

<gauge:SfDigitalGauge Text = "SYNCFUSION" 
                      CharacterType = "SixteenSegment"/>

{% endhighlight %}

{% highlight c# %}

SfDigitalGauge digital = new SfDigitalGauge();
digital.Text = "SYNCFUSION";
digital.CharacterType = DigitalGaugeCharacterType.SixteenSegment;
this.Content = digital;

{% endhighlight %}

{% endtabs %}

![display-character in .NET MAUI Digital Gauge](Images\display-character.png)

## Display special characters

Special characters can also be displayed in digital gauge using the [EightCrossEightDotMatrix](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Gauges.DigitalGaugeCharacterType.html#Syncfusion_Maui_Gauges_DigitalGaugeCharacterType_EightCrossEightDotMatrix) character format type.

{% tabs %}

{% highlight xaml %}

<gauge:SfDigitalGauge Text = "@ # $ % *"
                      CharacterType = "EightCrossEightDotMatrix"/>

{% endhighlight %}

{% highlight c# %}

SfDigitalGauge digital = new SfDigitalGauge();
digital.Text = "@ # $ % *";
digital.CharacterType = DigitalGaugeCharacterType.EightCrossEightDotMatrix;
this.Content = digital;

{% endhighlight %}

{% endtabs %}

![display-special-character in .NET MAUI Digital Gauge](Images\display-special-character.png)
