---
layout: post
title: ScreenTip in .NET MAUI Ribbon control | Syncfusion
description: Learn how to configure and customize ScreenTip for ribbon items in Syncfusion .NET MAUI Ribbon (SfRibbon).
platform: maui
control: SfRibbon
documentation: ug
---

# ScreenTip in .NET MAUI Ribbon

A `ScreenTip` displays contextual information—such as a title, description, or keyboard shortcut—when a user hovers over a ribbon item.

## Adding a ScreenTip

Assign a `ScreenTip` to the `ScreenTip` property of any ribbon item (`RibbonButton`, `RibbonSplitButton`, `RibbonDropDownButton`, etc.). Use `Title` for the heading and `Content` for the description.

{% tabs %}
{% highlight xaml %}
<ribbon:SfRibbon xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon">
    <ribbon:SfRibbon.Tabs>
        <ribbon:RibbonTab Header="Home">
            <ribbon:RibbonGroup Header="Clipboard">
                <ribbon:RibbonButton Content="Cut"
                                     Command="{Binding ButtonCommand}"
                                     CommandParameter="Cut"
                                     AllowedSizeModes="Normal, Small">
                    <ribbon:RibbonButton.ScreenTip>
                        <ribbon:ScreenTip Title="Cut"
                                          Content="Remove the selection and put it on the clipboard so you can paste it somewhere else." />
                    </ribbon:RibbonButton.ScreenTip>
                </ribbon:RibbonButton>
                <ribbon:RibbonButton Content="Copy"
                                     Command="{Binding ButtonCommand}"
                                     CommandParameter="Copy"
                                     AllowedSizeModes="Normal, Small">
                    <ribbon:RibbonButton.ScreenTip>
                        <ribbon:ScreenTip Title="Copy"
                                          Content="Put a copy of the selection on the clipboard so you can paste it somewhere else." />
                    </ribbon:RibbonButton.ScreenTip>
                </ribbon:RibbonButton>
            </ribbon:RibbonGroup>
        </ribbon:RibbonTab>
    </ribbon:SfRibbon.Tabs>
</ribbon:SfRibbon>
{% endhighlight %}
{% endtabs %}

## Customizing ScreenTip templates

Use `TitleTemplate` and `ContentTemplate` to customize the layout of the `ScreenTip` header and body, such as adding keyboard shortcuts, multi-line instructions, or separators.

{% tabs %}
{% highlight xaml %}
<ribbon:RibbonButton Content="Format Painter"
                     AllowedSizeModes="Normal, Small"
                     Command="{Binding ButtonCommand}"
                     CommandParameter="Format Painter">
    <ribbon:RibbonButton.ScreenTip>
        <ribbon:ScreenTip>
            <ribbon:ScreenTip.TitleTemplate>
                <DataTemplate>
                    <HorizontalStackLayout Spacing="6">
                        <Label Text="Format Painter" FontAttributes="Bold" />
                        <Label Text="(Ctrl+Shift+C)" />
                    </HorizontalStackLayout>
                </DataTemplate>
            </ribbon:ScreenTip.TitleTemplate>
            <ribbon:ScreenTip.ContentTemplate>
                <DataTemplate>
                    <VerticalStackLayout WidthRequest="250" Spacing="4">
                        <Label Text="Apply the formatting of one selection to other content in the document."
                               LineBreakMode="WordWrap" />
                        <BoxView HeightRequest="1" Color="LightGray" />
                        <Label Text="1. Select content with the formatting you like."
                               LineBreakMode="WordWrap" />
                        <Label Text="2. Click Format Painter."
                               LineBreakMode="WordWrap" />
                        <Label Text="3. Select target content to apply the formatting."
                               LineBreakMode="WordWrap" />
                    </VerticalStackLayout>
                </DataTemplate>
            </ribbon:ScreenTip.ContentTemplate>
        </ribbon:ScreenTip>
    </ribbon:RibbonButton.ScreenTip>
</ribbon:RibbonButton>
{% endhighlight %}
{% endtabs %}
