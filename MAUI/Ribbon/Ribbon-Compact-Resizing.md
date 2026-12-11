---
layout: post
title: Ribbon Compact Resizing in .NET MAUI Ribbon control | Syncfusion
description: Learn how compact resizing works in Syncfusion .NET MAUI Ribbon (SfRibbon) when groups collapse into compact dropdown buttons.
platform: maui
control: SfRibbon
documentation: ug
---

# Ribbon Compact Resizing in .NET MAUI Ribbon

When the `SfRibbon` width becomes too narrow to display all `RibbonGroup` items even in their `Small` state, groups automatically collapse into compact dropdown buttons. Clicking a collapsed group button opens a popup containing that group's items.

## How compact resizing works

1. `SfRibbon` first shrinks items according to their `AllowedSizeModes` (`Large` to `Normal` to `Small`).
2. Once items reach their smallest allowed size and space is still insufficient, `RibbonGroup` containers collapse into compact group buttons showing the group header and icon.
3. Expanding the window restores the collapsed groups back to their full inline layout.

## Configuring groups for compact resizing

Each `RibbonGroup` participates in compact resizing automatically. Provide a clear `Header` on each `RibbonGroup` so the collapsed button remains identifiable.

{% tabs %}
{% highlight xaml %}
<ribbon:SfRibbon xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon">
    <ribbon:SfRibbon.Tabs>
        <ribbon:RibbonTab Header="Home">
            <ribbon:RibbonGroup Header="Clipboard">
                <ribbon:RibbonDropDownButton Content="Paste"
                                             AllowedSizeModes="Large, Normal, Small" />
                <ribbon:RibbonButton Content="Cut"
                                     AllowedSizeModes="Normal, Small" />
                <ribbon:RibbonButton Content="Copy"
                                     AllowedSizeModes="Normal, Small" />
            </ribbon:RibbonGroup>
            <ribbon:RibbonGroup Header="Alignment">
                <ribbon:RibbonButton Content="Left"
                                     AllowedSizeModes="Normal, Small" />
                <ribbon:RibbonButton Content="Center"
                                     AllowedSizeModes="Normal, Small" />
                <ribbon:RibbonButton Content="Right"
                                     AllowedSizeModes="Normal, Small" />
            </ribbon:RibbonGroup>
        </ribbon:RibbonTab>
    </ribbon:SfRibbon.Tabs>
</ribbon:SfRibbon>
{% endhighlight %}
{% endtabs %}
