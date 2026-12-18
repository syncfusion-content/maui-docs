---
layout: post
title: Events in .NET MAUI OTP Input | Syncfusion®
description: Learn about event support in the Syncfusion® Essential Studio .NET MAUI OTP Input (SfOtpInput) control and more.
platform: MAUI
control: SfOtpInput
documentation: UG
---

# Events in .NET MAUI OTP Input

Events in the [.NET MAUI OTP Input](https://www.syncfusion.com/maui-controls/maui-otpinput) control allow developers to effectively respond to user interactions and input changes.

## ValueChanged event

The OTP Input component triggers the [ValueChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.OtpInput.SfOtpInput.html#Syncfusion_Maui_OtpInput_SfOtpInput_ValueChanged) event whenever the value of an input field changes. This is particularly useful for validating input in real-time or triggering further actions as the user completes their input. The OtpInputValueChangedEventArgs provides detailed information about the specific changes in value.

{% tabs %}
{% highlight xaml %}

<otpInput:SfOtpInput ValueChanged="OnValueChanged" />

{% endhighlight %}
{% highlight c# %}

SfOtpInput otpInput = new SfOtpInput();
otpInput.ValueChanged += OnValueChanged;

{% endhighlight %}
{% endtabs %}

{% highlight c# %}

private void OnValueChanged(object sender, OtpInputValueChangedEventArgs e)
{
    // Code executed when the input value changes.
    // Example: Update the interface to show the new input value.
    Console.WriteLine("New Value: " + e.NewValue);
}

{% endhighlight %}