---
layout: post
title: ScreenTip in .NET MAUI Ribbon control | Syncfusion®
description: Learn how to show a ScreenTip with a title and text on items in the Syncfusion® .NET MAUI Ribbon (SfRibbon) and customize it with templates.
platform: maui
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon screentip, sfribbonscreentip, ribbon tooltip, maui ribbon hover tip.
---

# ScreenTip in .NET MAUI Ribbon

A [`ScreenTip`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_ScreenTip) is an enhanced tooltip that shows a popup when the pointer rests on a ribbon item. The popup gives a title and a short description of what the item does. In the .NET MAUI Ribbon, a screen tip is defined by using the [`SfRibbonScreenTip`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html) class.

N> The ScreenTip is supported only on desktop platforms (Windows and MacCatalyst). It is not supported on Android and iOS.

The [`SfRibbonScreenTip`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html) class has the following properties:

* **Title**: Specifies the title of the screen tip. The title is shown in bold by default.
* **Text**: Specifies the description of the screen tip. The text is also used as the help text of the item for assistive technologies. If `Text` is empty, the [`Title`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html#Syncfusion_Maui_Ribbon_SfRibbonScreenTip_Title) is used instead.
* **TitleTemplate**: Specifies a custom `DataTemplate` for the title.
* **TextTemplate**: Specifies a custom `DataTemplate` for the text.

## Add a ScreenTip to a ribbon item

Set the [`ScreenTip`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_ScreenTip) property of a ribbon item, such as [`SfRibbonButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonButton.html) or [`SfRibbonToggleButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html), to an [`SfRibbonScreenTip`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html) object. The following example shows how to define screen tips for the ribbon items.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon>
    <ribbon:SfRibbon.Tabs>
        <ribbon:SfRibbonTab Header="Home">
            <ribbon:SfRibbonGroup Header="Clipboard">
                <ribbon:SfRibbonButton Text="Paste">
                    <ribbon:SfRibbonButton.ScreenTip>
                        <ribbon:SfRibbonScreenTip Title="Paste (Ctrl+V)"
                                                  Text="Add the content on the clipboard to your document." />
                    </ribbon:SfRibbonButton.ScreenTip>
                </ribbon:SfRibbonButton>
                <ribbon:SfRibbonButton Text="Cut">
                    <ribbon:SfRibbonButton.ScreenTip>
                        <ribbon:SfRibbonScreenTip Title="Cut (Ctrl+X)"
                                                  Text="Cut the selection and put it on the clipboard." />
                    </ribbon:SfRibbonButton.ScreenTip>
                </ribbon:SfRibbonButton>
            </ribbon:SfRibbonGroup>
        </ribbon:SfRibbonTab>
    </ribbon:SfRibbon.Tabs>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

SfRibbon ribbon = new SfRibbon();
SfRibbonTab homeTab = new SfRibbonTab { Header = "Home" };
SfRibbonGroup clipboardGroup = new SfRibbonGroup { Header = "Clipboard" };

SfRibbonButton pasteButton = new SfRibbonButton
{
    Text = "Paste",
    ScreenTip = new SfRibbonScreenTip
    {
        Title = "Paste (Ctrl+V)",
        Text = "Add the content on the clipboard to your document."
    }
};

SfRibbonButton cutButton = new SfRibbonButton
{
    Text = "Cut",
    ScreenTip = new SfRibbonScreenTip
    {
        Title = "Cut (Ctrl+X)",
        Text = "Cut the selection and put it on the clipboard."
    }
};

clipboardGroup.Items.Add(pasteButton);
clipboardGroup.Items.Add(cutButton);
homeTab.Items.Add(clipboardGroup);
ribbon.Tabs.Add(homeTab);

Content = ribbon;

{% endhighlight %}
{% endtabs %}

![ScreenTip in .NET MAUI Ribbon control](images/screentip/ribbon-screentip.png)

When the pointer rests on an item for about one second, the screen tip appears below the item. It is hidden when the pointer leaves the item. An item whose screen tip has no [`Title`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html#Syncfusion_Maui_Ribbon_SfRibbonScreenTip_Title) and no `Text` does not show a tip.

## Customize the ScreenTip title and text

The appearance of the title and the text can be customized by using the [`TitleTemplate`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html#Syncfusion_Maui_Ribbon_SfRibbonScreenTip_TitleTemplate) and [`TextTemplate`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html#Syncfusion_Maui_Ribbon_SfRibbonScreenTip_TextTemplate) properties. The binding context of each template is the corresponding [`Title`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html#Syncfusion_Maui_Ribbon_SfRibbonScreenTip_Title) or `Text` string, so bind to it with `{Binding}` in XAML or `Binding.SelfPath` (or `"."`) in code-behind.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonButton Text="Paste">
    <ribbon:SfRibbonButton.ScreenTip>
        <ribbon:SfRibbonScreenTip Title="Paste (Ctrl+V)"
                                  Text="Add the content on the clipboard to your document.">
            <ribbon:SfRibbonScreenTip.TitleTemplate>
                <DataTemplate>
                    <Label Text="{Binding}"
                           FontAttributes="Bold"
                           TextColor="#2B579A" />
                </DataTemplate>
            </ribbon:SfRibbonScreenTip.TitleTemplate>
            <ribbon:SfRibbonScreenTip.TextTemplate>
                <DataTemplate>
                    <Label Text="{Binding}"
                           FontAttributes="Italic" />
                </DataTemplate>
            </ribbon:SfRibbonScreenTip.TextTemplate>
        </ribbon:SfRibbonScreenTip>
    </ribbon:SfRibbonButton.ScreenTip>
</ribbon:SfRibbonButton>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

SfRibbonButton pasteButton = new SfRibbonButton
{
    Text = "Paste",
    ScreenTip = new SfRibbonScreenTip
    {
        Title = "Paste (Ctrl+V)",
        Text = "Add the content on the clipboard to your document.",
        TitleTemplate = new DataTemplate(() =>
        {
            Label label = new Label
            {
                FontAttributes = FontAttributes.Bold,
                TextColor = Color.FromArgb("#2B579A")
            };
            label.SetBinding(Label.TextProperty, ".");
            return label;
        }),
        TextTemplate = new DataTemplate(() =>
        {
            Label label = new Label
            {
                FontAttributes = FontAttributes.Italic
            };
            label.SetBinding(Label.TextProperty, ".");
            return label;
        })
    }
};

{% endhighlight %}
{% endtabs %}

N> When [`TitleTemplate`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html#Syncfusion_Maui_Ribbon_SfRibbonScreenTip_TitleTemplate) or [`TextTemplate`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html#Syncfusion_Maui_Ribbon_SfRibbonScreenTip_TextTemplate) is not set, the title is shown as bold text and the text is shown as plain text.
