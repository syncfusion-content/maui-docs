---
layout: post
title: Input Types in .NET MAUI OTP Input | Syncfusion®
description: Learn about the different input types available in the Syncfusion® .NET MAUI OTP Input (SfOtpInput) control for your cross-platform applications.
platform: MAUI
control: SfOtpInput
documentation: UG
---

# Input Types in .NET MAUI OTP Input

## Types

This section explains the various types of the [.NET MAUI OTP Input](https://www.syncfusion.com/maui-controls/maui-otpinput), their default behaviors, and suitable use cases.

### Number type

The [Type](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.OtpInput.SfOtpInput.html#Syncfusion_Maui_OtpInput_SfOtpInput_Type) property can be set to `Number` , prompting the input to handle numeric-only codes. This is ideal for scenarios demanding numeric OTP's. By default, the [Type](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.OtpInput.SfOtpInput.html#Syncfusion_Maui_OtpInput_SfOtpInput_Type) property is set to `Number`.

{% tabs %}	
{% highlight xaml %}

<otpInput:SfOtpInput Value="1234" Type="Number" />
	
{% endhighlight %}
{% highlight c# %}

SfOtpInput otpInput = new SfOtpInput()
{
    Value = "1234",
    Type = OtpInputType.Number
};

{% endhighlight %}
{% endtabs %}

![Number](images/number.png)

### Text type

Set the `Type` property to `Text`  for inputs that may include both letters and numbers, making it suitable for alphanumeric OTP's.

{% tabs %}	
{% highlight xaml %}

<otpInput:SfOtpInput Value="e3c7" Type="Text" />
	
{% endhighlight %}
{% highlight c# %}

SfOtpInput otpInput = new SfOtpInput()
{
    Value = "e3c7",
    Type = OtpInputType.Text
};

{% endhighlight %}
{% endtabs %}

![Text](images/text.png)

### Password type

Set the `Type` property to `Password` to use this input type as a password in the OTP Input, hiding user input for privacy.

{% tabs %}	
{% highlight xaml %}

<otpInput:SfOtpInput Value="e3c7" Type="Password" />
	
{% endhighlight %}
{% highlight c# %}

SfOtpInput otpInput = new SfOtpInput()
{
    Value = "e3c7",
    Type = OtpInputType.Password
};

{% endhighlight %}
{% endtabs %}

![Password](images/password.png)