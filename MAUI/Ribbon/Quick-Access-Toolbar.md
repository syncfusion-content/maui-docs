---
layout: post
title: Quick Access Toolbar in .NET MAUI Ribbon | Syncfusion&reg;
description: Learn how to configure and customize the Quick Access Toolbar (QAT) in Syncfusion&reg; .NET MAUI Ribbon (SfRibbon), including pinning items, positioning, and command labels.
platform: MAUI
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon control, sfribbon, quick access toolbar, qat, sfribbonquickaccesstoolbar, ribbonqatposition
---

# Quick Access Toolbar in .NET MAUI Ribbon (SfRibbon)

The Quick Access Toolbar (QAT) in Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon (`SfRibbon`) provides one-click access to frequently used commands regardless of which ribbon tab is currently selected. Access it through the `QuickAccessToolBar` property of `SfRibbon` (`SfRibbonQuickAccessToolBar`).

## Adding items to the Quick Access Toolbar

You can declare items directly in `SfRibbonQuickAccessToolBar.Items` or pin existing ribbon items at runtime.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon x:Name="ribbon">
    <ribbon:SfRibbon.QuickAccessToolBar>
        <ribbon:SfRibbonQuickAccessToolBar Position="AboveRibbon">
            <ribbon:SfRibbonButton Text="Save"
                                   Icon="save.png"
                                   Command="{Binding SaveCommand}"/>
            <ribbon:SfRibbonButton Text="Undo"
                                   Icon="undo.png"
                                   Command="{Binding UndoCommand}"/>
        </ribbon:SfRibbonQuickAccessToolBar>
    </ribbon:SfRibbon.QuickAccessToolBar>
    <ribbon:SfRibbonTab Header="Home"/>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

SfRibbon ribbon = new SfRibbon
{
    QuickAccessToolBar = new SfRibbonQuickAccessToolBar
    {
        Position = RibbonQatPosition.AboveRibbon
    }
};

ribbon.QuickAccessToolBar.Items.Add(new SfRibbonButton
{
    Text = "Save",
    Icon = "save.png",
    Command = viewModel.SaveCommand
});

{% endhighlight %}
{% endtabs %}

## Pinning and unpinning ribbon items

Use `Pin`, `Unpin`, and `IsPinned` on `QuickAccessToolBar` to manage copies of existing ribbon items:

- `Pin(SfRibbonItemBase item)`: Adds a cloned copy of the item to the end of the QAT. Returns `false` if the item is `null`, already pinned, cannot be pinned (such as a gallery or item host), or has the same text or header as an already pinned item.
- `Unpin(SfRibbonItemBase item)`: Removes the pinned copy of the specified item.
- `IsPinned(SfRibbonItemBase item)`: Returns `true` if the item currently has a pinned copy in the QAT.

{% tabs %}
{% highlight C# %}

if (!ribbon.QuickAccessToolBar.IsPinned(pasteButton))
{
    ribbon.QuickAccessToolBar.Pin(pasteButton);
}

// Later, to remove it:
ribbon.QuickAccessToolBar.Unpin(pasteButton);

{% endhighlight %}
{% endtabs %}

## Positioning and command labels

Configure where the QAT appears and whether item labels are shown:

- `Position`: Accepts a `RibbonQatPosition` value:
  - `AboveRibbon` (default): Displays the QAT above the ribbon tab strip.
  - `BelowRibbon`: Displays the QAT below the ribbon body.
  - `Hide`: Hides the QAT while retaining its pinned items.
- `ShowCommandLabels`: When `true`, displays each item's text beside its icon (default is `false`).

## Customizing the QAT menu

The QAT includes a customize menu that lists pinnable ribbon items and an optional **More Commands** entry:

- `MenuItems`: Add custom `SfRibbonMenuItem` entries to appear after the pinnable items and before **More Commands**.
- `ShowMoreCommands`: Controls whether the **More Commands** entry is shown (default is `true`).
- `MoreCommandsRequested`: Event raised when the user selects **More Commands**. Handle this event to open a custom dialog; when unhandled, the ribbon opens its built-in customize dialog.
