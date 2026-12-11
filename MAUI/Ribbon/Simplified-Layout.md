---
layout: post
title: Simplified Layout in .NET MAUI Ribbon | Syncfusion&reg;
description: Learn how to switch between Normal and Simplified layout modes in Syncfusion&reg; .NET MAUI Ribbon (SfRibbon) and control item visibility and sizing.
platform: MAUI
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon control, sfribbon, simplified layout, ribbonlayoutmode, ribbonlayoutmodeoptions, ribbondisplayoptions
---

# Simplified Layout in .NET MAUI Ribbon (SfRibbon)

Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon (`SfRibbon`) supports two layout modes:

- `Normal`: Displays items in multiple rows (up to three rows per group).
- `Simplified`: Displays items in a single compact row to save vertical space.

## Switching layout modes

Use `ActiveLayoutMode` (`RibbonLayoutMode`) to set or bind the current layout mode, and `LayoutModeOptions` (`RibbonLayoutModeOptions`) to restrict which modes are allowed. By default, `LayoutModeOptions` allows both `Normal` and `Simplified`, and `ActiveLayoutMode` is `RibbonLayoutMode.Normal`.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon x:Name="ribbon"
                 LayoutModeOptions="Normal, Simplified"
                 ActiveLayoutMode="Simplified">
    <ribbon:SfRibbonTab Header="Home">
        <ribbon:SfRibbonGroup Header="Clipboard">
            <ribbon:SfRibbonButton Text="Paste"
                                   Icon="paste.png"/>
            <ribbon:SfRibbonButton Text="Copy"
                                   Icon="copy.png"/>
        </ribbon:SfRibbonGroup>
    </ribbon:SfRibbonTab>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

SfRibbon ribbon = new SfRibbon
{
    LayoutModeOptions = RibbonLayoutModeOptions.Normal | RibbonLayoutModeOptions.Simplified,
    ActiveLayoutMode = RibbonLayoutMode.Simplified
};

{% endhighlight %}
{% endtabs %}

If `LayoutModeOptions` is changed so that the current `ActiveLayoutMode` is no longer allowed, `SfRibbon` automatically switches to the remaining allowed mode. Changing `ActiveLayoutMode` does not raise `SelectedTabChanged`.

## Controlling item visibility in Simplified mode

Each `SfRibbonItemBase` has a `DisplayOptions` property (`RibbonDisplayOptions`) that controls whether the item appears in `Normal` mode, `Simplified` mode, or both:

- `RibbonDisplayOptions.Normal`: The default value. Displays the item in the Normal layout only.
- `RibbonDisplayOptions.Simplified`: Displays the item in the Simplified layout.
- `RibbonDisplayOptions.Overflow`: Displays the item in the overflow flyout of the Simplified layout.

The Normal layout always displays every item, so an item cannot be hidden from it.

## Resizable items

Items deriving from `SfRibbonResizableItem` (such as `SfRibbonButton` and `SfRibbonToggleButton`) expose `AllowedSizeModes` (`RibbonItemSizeModes`) and `ActiveSizeMode` (`RibbonItemSizeMode`: `Small`, `Medium`, `Large`). When space is constrained in either `Normal` or `Simplified` mode, the ribbon steps items down through their allowed size modes before moving them to overflow.
