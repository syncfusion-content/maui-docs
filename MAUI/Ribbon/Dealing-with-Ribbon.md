---
layout: post
title: Dealing with Ribbon in .NET MAUI Ribbon | Syncfusion&reg;
description: Learn how to manage tabs, minimization, right pane content, and contextual tab groups in Syncfusion&reg; .NET MAUI Ribbon (SfRibbon).
platform: MAUI
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon control, sfribbon, minimize, selectedtab, rightpane, contextualtabgroups
---

# Dealing with Ribbon in .NET MAUI Ribbon (SfRibbon)

This guide covers common runtime operations on Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon (`SfRibbon`), including tab selection, minimizing the ribbon, adding right-pane content, and organizing contextual tab groups.

## Selecting tabs

`SfRibbon` keeps `SelectedIndex` and `SelectedTab` synchronized and raises `SelectedTabChanged` (`SfRibbonSelectedTabChangedEventArgs`) whenever the active tab changes.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon x:Name="ribbon"
                 SelectedIndex="1"
                 SelectedTabChanged="OnSelectedTabChanged">
    <ribbon:SfRibbonTab Header="Home"/>
    <ribbon:SfRibbonTab Header="Insert"/>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

SfRibbonTab insertTab = new SfRibbonTab { Header = "Insert" };
SfRibbon ribbon = new SfRibbon();
ribbon.Tabs.Add(new SfRibbonTab { Header = "Home" });
ribbon.Tabs.Add(insertTab);
ribbon.SelectedTab = insertTab;

{% endhighlight %}
{% endtabs %}

## Minimizing the ribbon

Set `AllowMinimize` to `true` to let users collapse the ribbon to its tab headers by double-clicking a tab header. Use `IsMinimized` to collapse or restore the ribbon programmatically.

When `IsMinimized` is `true`, selecting a tab displays its groups in a popup. Restoring the ribbon returns it to the layout mode that was active before minimization.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon x:Name="ribbon"
                 AllowMinimize="True"
                 IsMinimized="{Binding IsRibbonMinimized}"/>

{% endhighlight %}
{% highlight C# %}

ribbon.AllowMinimize = true;
ribbon.IsMinimized = true;

{% endhighlight %}
{% endtabs %}

## Adding right-pane content

Use `RightPane` to place custom views (such as Undo/Redo buttons or a search box) at the trailing end of the tab header row. `RightPane` is displayed across all tabs on desktop platforms and is not shown in the mobile presentation.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon x:Name="ribbon">
    <ribbon:SfRibbon.RightPane>
        <HorizontalStackLayout Spacing="4">
            <Button Text="Undo"/>
            <Button Text="Redo"/>
        </HorizontalStackLayout>
    </ribbon:SfRibbon.RightPane>
    <ribbon:SfRibbonTab Header="Home"/>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

ribbon.RightPane = new HorizontalStackLayout
{
    Spacing = 4,
    Children =
    {
        new Button { Text = "Undo" },
        new Button { Text = "Redo" }
    }
};

{% endhighlight %}
{% endtabs %}

## Contextual tab groups

Use `ContextualTabGroups` to group tabs that are relevant only in a specific context (for example, Table Tools or Picture Tools). Contextual tab groups are shown or hidden based on application state without recreating their controls.
