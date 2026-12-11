---
layout: post
title: Swiping in .NET MAUI Bottom Sheet | Syncfusion®
description: Learn how swipe gestures work with the Syncfusion® .NET MAUI Bottom Sheet control and configure interactions for opening and closing the sheet.
platform: maui
control: SfBottomSheet
documentation: UG
---
# Swiping in .NET MAUI Bottom Sheet

The [Bottom Sheet](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.BottomSheet.SfBottomSheet.html) supports swiping to expand the sheet.

## Enable swiping

The [EnableSwiping](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.BottomSheet.SfBottomSheet.html#Syncfusion_Maui_BottomSheet_SfBottomSheet_EnableSwiping) property allows you to enable or disable swipe functionality in the [Bottom Sheet](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.BottomSheet.SfBottomSheet.html). By default, the EnableSwiping property is set to `true`.

{% tabs %}	
{% highlight xaml %}

<bottomSheet:SfBottomSheet x:Name="bottomSheet" EnableSwiping="True">
    <bottomSheet:SfBottomSheet.BottomSheetContent>
        <!--Add your content here-->
    </bottomSheet:SfBottomSheet.BottomSheetContent>
</bottomSheet:SfBottomSheet>
	
{% endhighlight %}
{% highlight c# %}

SfBottomSheet bottomSheet = new SfBottomSheet
{
    EnableSwiping = true
};

{% endhighlight %}
{% endtabs %}

![Swiping](images/swiping.gif)
