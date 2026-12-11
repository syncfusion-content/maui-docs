---
layout: post
title: Ribbon Resizing in .NET MAUI Ribbon control | Syncfusion
description: Learn how Syncfusion .NET MAUI Ribbon (SfRibbon) automatically resizes items across Large, Normal, and Small states as available width changes.
platform: maui
control: SfRibbon
documentation: ug
---

# Ribbon Resizing in .NET MAUI Ribbon

`SfRibbon` automatically adjusts the size of items inside each `RibbonGroup` when the window or container width changes. As space shrinks, items step down through `Large`, `Normal`, and `Small` states based on their `AllowedSizeModes` configuration.

## How resizing works

When the available horizontal space decreases:

1. Items configured with `AllowedSizeModes="Large, Normal, Small"` start in `Large` mode (large icon with text below).
2. As width narrows, they transition to `Normal` mode (small icon with text beside it).
3. As width narrows further, they transition to `Small` mode (small icon only).
4. When the window expands again, items return to their larger allowed sizes.

## Restricting allowed size modes

Set `AllowedSizeModes` on individual ribbon items to prevent them from shrinking below or growing above a specific size.

{% tabs %}
{% highlight xaml %}
<ribbon:SfRibbon xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon">
    <ribbon:SfRibbon.Tabs>
        <ribbon:RibbonTab Header="Home">
            <ribbon:RibbonGroup Header="Clipboard">
                <ribbon:RibbonDropDownButton Content="Paste"
                                             AllowedSizeModes="Large" />
                <ribbon:RibbonButton Content="Cut"
                                     AllowedSizeModes="Normal, Small" />
                <ribbon:RibbonButton Content="Copy"
                                     AllowedSizeModes="Normal, Small" />
            </ribbon:RibbonGroup>
            <ribbon:RibbonGroup Header="Editing">
                <ribbon:RibbonButton Content="Find"
                                     AllowedSizeModes="Large, Normal, Small" />
                <ribbon:RibbonButton Content="Replace"
                                     AllowedSizeModes="Normal, Small" />
            </ribbon:RibbonGroup>
        </ribbon:RibbonTab>
    </ribbon:SfRibbon.Tabs>
</ribbon:SfRibbon>
{% endhighlight %}
{% endtabs %}
