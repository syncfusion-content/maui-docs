---
layout: post
title: Backstage in .NET MAUI Ribbon | Syncfusion&reg;
description: Learn how to configure and use the backstage view in Syncfusion&reg; .NET MAUI Ribbon (SfRibbon) with tab items, button items, footer items, and the back button.
platform: MAUI
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon control, sfribbon, backstage, sfribbonbackstage, sfribbonbackstagetabitem, sfribbonbackstagebuttonitem
---

# Backstage in .NET MAUI Ribbon (SfRibbon)

The backstage in Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon (`SfRibbon`) displays a full-overlay view with a navigation pane on the left and a content area on the right. It is typically used for file-level operations such as creating, opening, saving, printing, or configuring application options.

## Adding a backstage to SfRibbon

Assign an `SfRibbonBackstage` instance to the `Backstage` property of `SfRibbon`. When `Backstage` is set, the ribbon displays a backstage menu button in the tab strip by default.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon x:Name="ribbon">
    <ribbon:SfRibbon.Backstage>
        <ribbon:SfRibbonBackstage>
            <ribbon:SfRibbonBackstage.Items>
                <ribbon:SfRibbonBackstageTabItem Text="Info">
                    <ribbon:SfRibbonBackstageTabItem.Content>
                        <VerticalStackLayout Padding="24" Spacing="8">
                            <Label Text="Document Information" FontSize="20" FontAttributes="Bold"/>
                            <Label Text="Inspect properties and version history."/>
                        </VerticalStackLayout>
                    </ribbon:SfRibbonBackstageTabItem.Content>
                </ribbon:SfRibbonBackstageTabItem>
                <ribbon:SfRibbonBackstageSeparator/>
                <ribbon:SfRibbonBackstageButtonItem Text="Save"
                                                    Command="{Binding SaveCommand}"/>
            </ribbon:SfRibbonBackstage.Items>
        </ribbon:SfRibbonBackstage>
    </ribbon:SfRibbon.Backstage>
    <ribbon:SfRibbonTab Header="Home"/>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

SfRibbonBackstage backstage = new SfRibbonBackstage();

SfRibbonBackstageTabItem infoTab = new SfRibbonBackstageTabItem
{
    Text = "Info",
    Content = new VerticalStackLayout
    {
        Padding = 24,
        Spacing = 8,
        Children =
        {
            new Label { Text = "Document Information", FontSize = 20, FontAttributes = FontAttributes.Bold },
            new Label { Text = "Inspect properties and version history." }
        }
    }
};

backstage.Items.Add(infoTab);
backstage.Items.Add(new SfRibbonBackstageSeparator());
backstage.Items.Add(new SfRibbonBackstageButtonItem
{
    Text = "Save",
    Command = viewModel.SaveCommand
});

SfRibbon ribbon = new SfRibbon
{
    Backstage = backstage
};
ribbon.Tabs.Add(new SfRibbonTab { Header = "Home" });

{% endhighlight %}
{% endtabs %}

## Backstage items

The navigation pane renders items from two collections on `SfRibbonBackstage`:

- `Items`: Main navigation items displayed at the top of the pane.
- `FooterItems`: Secondary items anchored at the bottom of the pane (for example, Account or Options).

Each collection accepts `SfRibbonBackstageItem` elements:

- `SfRibbonBackstageTabItem`: Displays a selectable tab with `Text`, `Icon`, `IsEnabled`, and a `Content` view shown in the right-hand content area when selected.
- `SfRibbonBackstageButtonItem`: Executes a `Command` (with optional `CommandParameter`) and raises the `Click` event when tapped. By default, `CloseOnClick` is `true`, which closes the backstage automatically after the button is clicked.
- `SfRibbonBackstageSeparator`: Renders a visual divider between items in the navigation pane.

## Opening and closing the backstage

Control backstage visibility with the `IsBackstageOpen` property on `SfRibbon`:

- Setting `IsBackstageOpen` to `true` opens the backstage overlay (when `Backstage` is assigned).
- Setting `IsBackstageOpen` to `false` closes it.
- Setting `Backstage` to `null` while the backstage is open closes it automatically.

You can also customize the backstage menu button in the tab strip:

- `ShowBackstageMenuButton`: Controls whether the menu button is shown in the tab strip (default is `true`).
- `BackstageMenuButtonContent`: Sets custom text for the menu button (for example, `"File"`). When `null`, the localized default text is used.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon x:Name="ribbon"
                 BackstageMenuButtonContent="File"
                 ShowBackstageMenuButton="True"
                 IsBackstageOpen="{Binding IsFileMenuOpen}">
    <ribbon:SfRibbon.Backstage>
        <ribbon:SfRibbonBackstage/>
    </ribbon:SfRibbon.Backstage>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

ribbon.BackstageMenuButtonContent = "File";
ribbon.ShowBackstageMenuButton = true;
ribbon.IsBackstageOpen = true;

{% endhighlight %}
{% endtabs %}

## Back button and selection events

`SfRibbonBackstage` provides events and commands for navigation control:

- `ShowBackButton`: Displays or hides the back button in the navigation pane (default is `true`).
- `BackButtonCommand` and `BackButtonCommandParameter`: Command executed when the back button is clicked.
- `BackButtonClick`: Event raised when the back button is clicked (`SfRibbonBackstageBackButtonEventArgs`).
- `SelectionChanged`: Event raised when `SelectedItem` changes (`SfRibbonBackstageSelectionChangedEventArgs`). You can also select an item programmatically using `SelectItem(object? item)`.
