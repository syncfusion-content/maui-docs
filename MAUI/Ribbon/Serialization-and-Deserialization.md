---
layout: post
title: Serialization and Deserialization in .NET MAUI Ribbon | Syncfusion&reg;
description: Learn how to save and restore customization state in Syncfusion&reg; .NET MAUI Ribbon (SfRibbon) using StateKey, ExportState, ImportState, and IRibbonStateStore.
platform: MAUI
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon control, sfribbon, serialization, deserialization, ribbonstate, iribbonstatestore, statekey
---

# Serialization and Deserialization in .NET MAUI Ribbon (SfRibbon)

Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon (`SfRibbon`) can save and restore user customizations—such as Quick Access Toolbar (QAT) position, pinned items, command label visibility, minimized state, and active layout mode—across application sessions.

## Assigning StateKey to ribbon elements

Ribbon elements are identified in saved state by their `StateKey` property (`SfRibbonElement.StateKey`). Elements without a `StateKey` are excluded from the saved state. Keep `StateKey` values stable across application versions.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonButton Text="Paste"
                       StateKey="Home.Clipboard.Paste"
                       Command="{Binding PasteCommand}"/>

{% endhighlight %}
{% highlight C# %}

SfRibbonButton pasteButton = new SfRibbonButton
{
    Text = "Paste",
    StateKey = "Home.Clipboard.Paste",
    Command = viewModel.PasteCommand
};

{% endhighlight %}
{% endtabs %}

## Exporting and importing state manually

Use `ExportState()` and `ImportState(RibbonState?)` on `SfRibbon` to capture and apply `RibbonState` directly:

- `ExportState()` returns a `RibbonState` containing `QatPosition`, `PinnedItemKeys`, `ShowCommandLabels`, `IsMinimized`, and `ActiveLayoutMode`. The selected tab is not part of `RibbonState`.
- `ImportState(RibbonState? state)` applies the saved state. Unknown `StateKey` values are ignored, `IsMinimized` is applied only when `AllowMinimize` is `true`, and QAT settings are not overwritten if `QuickAccessToolBar` was explicitly declared in XAML or code. Passing `null` does nothing.

{% tabs %}
{% highlight C# %}

// Save current customization state
RibbonState state = ribbon.ExportState();

// Restore customization state
ribbon.ImportState(state);

{% endhighlight %}
{% endtabs %}

## Using IRibbonStateStore

By default, when `StateStore` is `null`, `SfRibbon` persists state automatically to .NET MAUI `Preferences` using an internal store. To customize storage (for example, saving to a file, database, or custom preferences key), implement `IRibbonStateStore` and assign it to `SfRibbon.StateStore`.

`StateStore` is loaded once when the ribbon loads; assigning a new `StateStore` later is used for subsequent saves.

{% tabs %}
{% highlight C# %}

public class PreferencesRibbonStateStore : IRibbonStateStore
{
    private const string Key = "RibbonState";

    public Task<RibbonState?> LoadAsync(CancellationToken cancellationToken)
    {
        string? json = Preferences.Default.Get<string?>(Key, null);
        RibbonState? state = json is null ? null : JsonSerializer.Deserialize<RibbonState>(json);
        return Task.FromResult(state);
    }

    public Task SaveAsync(RibbonState state, CancellationToken cancellationToken)
    {
        Preferences.Default.Set(Key, JsonSerializer.Serialize(state));
        return Task.CompletedTask;
    }
}

{% endhighlight %}
{% endtabs %}

Assign the store in XAML or C#:

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon x:Name="ribbon"
                 StateStore="{Binding RibbonStateStore}"/>

{% endhighlight %}
{% highlight C# %}

SfRibbon ribbon = new SfRibbon
{
    StateStore = new PreferencesRibbonStateStore()
};

{% endhighlight %}
{% endtabs %}
