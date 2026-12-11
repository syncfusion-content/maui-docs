---
layout: post
title: KeyTip in .NET MAUI Ribbon control | Syncfusion
description: Learn how to configure KeyTip keyboard shortcuts for tabs, items, launcher buttons, and backstage in Syncfusion .NET MAUI Ribbon (SfRibbon).
platform: maui
control: SfRibbon
documentation: ug
---

# KeyTip in .NET MAUI Ribbon

KeyTips provide keyboard-only navigation for `SfRibbon` on desktop platforms. Pressing the `Alt` key displays access text badges on tabs, items, launcher buttons, and the backstage button so users can activate commands without a mouse.

## Setting KeyTips on tabs and ribbon items

Use the `KeyTipService.AccessText` attached property to assign an access key to `RibbonTab`, `RibbonButton`, `RibbonSplitButton`, `RibbonDropDownButton`, and right-pane items.

{% tabs %}
{% highlight xaml %}
<ribbon:SfRibbon xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon">
    <ribbon:SfRibbon.Tabs>
        <ribbon:RibbonTab Header="Home"
                          ribbon:KeyTipService.AccessText="H">
            <ribbon:RibbonGroup Header="Clipboard">
                <ribbon:RibbonSplitButton Content="Paste"
                                          ribbon:KeyTipService.AccessText="V"
                                          Command="{Binding ButtonCommand}"
                                          CommandParameter="Paste" />
                <ribbon:RibbonButton Content="Cut"
                                     ribbon:KeyTipService.AccessText="X"
                                     Command="{Binding ButtonCommand}"
                                     CommandParameter="Cut" />
                <ribbon:RibbonButton Content="Copy"
                                     ribbon:KeyTipService.AccessText="C"
                                     Command="{Binding ButtonCommand}"
                                     CommandParameter="Copy" />
            </ribbon:RibbonGroup>
        </ribbon:RibbonTab>
        <ribbon:RibbonTab Header="Insert"
                          ribbon:KeyTipService.AccessText="N" />
    </ribbon:SfRibbon.Tabs>
    <ribbon:SfRibbon.RightPane>
        <HorizontalStackLayout>
            <ribbon:RibbonButton Content="Undo"
                                 ribbon:KeyTipService.AccessText="UD"
                                 Command="{Binding ButtonCommand}"
                                 CommandParameter="Undo" />
            <ribbon:RibbonButton Content="Redo"
                                 ribbon:KeyTipService.AccessText="DO"
                                 Command="{Binding ButtonCommand}"
                                 CommandParameter="Redo" />
        </HorizontalStackLayout>
    </ribbon:SfRibbon.RightPane>
</ribbon:SfRibbon>
{% endhighlight %}
{% endtabs %}

## Launcher button KeyTip

Use the `KeyTipService.LauncherButtonAccessText` attached property on a `RibbonGroup` to assign access text to its launcher button.

{% tabs %}
{% highlight xaml %}
<ribbon:RibbonGroup Header="Clipboard"
                    ShowLauncherButton="True"
                    ribbon:KeyTipService.LauncherButtonAccessText="CB"
                    LauncherButtonClick="RibbonGroup_LauncherButtonClick">
    <!-- Add group items here... -->
</ribbon:RibbonGroup>
{% endhighlight %}
{% endtabs %}

## Backstage KeyTip

Use `KeyTipService.AccessText` on `RibbonBackstage` to assign an access key to the backstage menu button, and on `BackstageViewTabItem` and `BackstageViewButtonItem` for individual backstage items.

{% tabs %}
{% highlight xaml %}
<ribbon:SfRibbon.Backstage>
    <ribbon:RibbonBackstage ribbon:KeyTipService.AccessText="F">
        <ribbon:BackstageView>
            <ribbon:BackstageView.Items>
                <ribbon:BackstageViewTabItem Header="New"
                                             ribbon:KeyTipService.AccessText="N" />
                <ribbon:BackstageViewTabItem Header="Open"
                                             ribbon:KeyTipService.AccessText="OW" />
                <ribbon:BackstageViewItemSeparator />
                <ribbon:BackstageViewButtonItem Header="Save"
                                                ribbon:KeyTipService.AccessText="S"
                                                Command="{Binding SaveCommand}" />
                <ribbon:BackstageViewButtonItem Header="Close"
                                                ribbon:KeyTipService.AccessText="C"
                                                Command="{Binding CloseCommand}" />
            </ribbon:BackstageView.Items>
        </ribbon:BackstageView>
    </ribbon:RibbonBackstage>
</ribbon:SfRibbon.Backstage>
{% endhighlight %}
{% endtabs %}

## Rules for defining KeyTips

* Access text can contain a maximum of three letters. Longer values throw an exception.
* Avoid assigning the same access text to multiple elements in the same layer. If two elements share `H` or `HF`, only the first element activates and the second is ignored.
* Do not reuse the first letter of a single-character KeyTip for a multi-character KeyTip in the same layer. For example, if one element uses `F` and another uses `FP`, pressing `F` activates the first element and `FP` is never reached.
* Disabled ribbon items can still have `KeyTipService.AccessText` assigned. Their KeyTip badge appears visually disabled and cannot be executed.
