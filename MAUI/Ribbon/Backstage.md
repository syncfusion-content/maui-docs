---
layout: post
title: Backstage in .NET MAUI Ribbon control | Syncfusion®
description: Learn how to add a backstage view with tab items, button items, footer items and a back button to the Syncfusion® .NET MAUI Ribbon (SfRibbon) control.
platform: maui
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon backstage, sfribbonbackstage, ribbon file menu, maui backstage view.
---

# Backstage in .NET MAUI Ribbon

The backstage is a full-size view that is displayed in place of the ribbon content. It hosts application-level tasks such as opening, saving, printing, and managing settings. In the .NET MAUI Ribbon, the backstage is defined by using the `SfRibbonBackstage` class and is assigned to the `Backstage` property of the `SfRibbon`.

N> Refer to the [Getting Started](https://help.syncfusion.com/maui/ribbon/getting-started) documentation for information on installing the NuGet package, adding the namespace, and adding the `SfRibbon` control to your application.

## Add a backstage

Set the `Backstage` property of the `SfRibbon` to an `SfRibbonBackstage` object. When the backstage is set, a menu button is displayed in the tab strip of the ribbon. Tapping or clicking this button opens the backstage. Use the `BackstageMenuButtonContent` property to set the text of the menu button.

The `SfRibbonBackstage` has two item collections:

* **Items**: Displays items in the navigation pane. The collection accepts `SfRibbonBackstageTabItem`, `SfRibbonBackstageButtonItem`, and `SfRibbonBackstageSeparator`.
* **FooterItems**: Displays items at the bottom of the navigation pane. The collection accepts `SfRibbonBackstageButtonItem` and `SfRibbonBackstageSeparator`. It does not accept tab items.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon BackstageMenuButtonContent="File">
    <ribbon:SfRibbon.Tabs>
        <ribbon:SfRibbonTab Header="Home">
            <!-- Add ribbon groups here. -->
        </ribbon:SfRibbonTab>
    </ribbon:SfRibbon.Tabs>
    <ribbon:SfRibbon.Backstage>
        <ribbon:SfRibbonBackstage>
            <ribbon:SfRibbonBackstage.Items>
                <ribbon:SfRibbonBackstageTabItem Text="Info">
                    <ribbon:SfRibbonBackstageTabItem.Content>
                        <VerticalStackLayout Padding="24" Spacing="8">
                            <Label Text="Info" FontSize="24" />
                            <Label Text="Document properties are shown here." />
                        </VerticalStackLayout>
                    </ribbon:SfRibbonBackstageTabItem.Content>
                </ribbon:SfRibbonBackstageTabItem>
                <ribbon:SfRibbonBackstageTabItem Text="Settings">
                    <ribbon:SfRibbonBackstageTabItem.Content>
                        <VerticalStackLayout Padding="24" Spacing="8">
                            <Label Text="Settings" FontSize="24" />
                            <Label Text="Application settings are shown here." />
                        </VerticalStackLayout>
                    </ribbon:SfRibbonBackstageTabItem.Content>
                </ribbon:SfRibbonBackstageTabItem>
                <ribbon:SfRibbonBackstageSeparator />
                <ribbon:SfRibbonBackstageButtonItem Text="Save" />
            </ribbon:SfRibbonBackstage.Items>
            <ribbon:SfRibbonBackstage.FooterItems>
                <ribbon:SfRibbonBackstageButtonItem Text="Options" />
            </ribbon:SfRibbonBackstage.FooterItems>
        </ribbon:SfRibbonBackstage>
    </ribbon:SfRibbon.Backstage>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

SfRibbon ribbon = new SfRibbon
{
    BackstageMenuButtonContent = "File"
};

SfRibbonBackstage backstage = new SfRibbonBackstage();

backstage.Items.Add(new SfRibbonBackstageTabItem
{
    Text = "Info",
    Content = new VerticalStackLayout
    {
        Padding = 24,
        Spacing = 8,
        Children =
        {
            new Label { Text = "Info", FontSize = 24 },
            new Label { Text = "Document properties are shown here." }
        }
    }
});

backstage.Items.Add(new SfRibbonBackstageTabItem
{
    Text = "Settings",
    Content = new VerticalStackLayout
    {
        Padding = 24,
        Spacing = 8,
        Children =
        {
            new Label { Text = "Settings", FontSize = 24 },
            new Label { Text = "Application settings are shown here." }
        }
    }
});

backstage.Items.Add(new SfRibbonBackstageSeparator());
backstage.Items.Add(new SfRibbonBackstageButtonItem { Text = "Save" });
backstage.FooterItems.Add(new SfRibbonBackstageButtonItem { Text = "Options" });

ribbon.Backstage = backstage;

{% endhighlight %}
{% endtabs %}

![Backstage in .NET MAUI Ribbon control](images/backstage/ribbon-backstage-desktop.png)

## Backstage items

### Tab item

An `SfRibbonBackstageTabItem` is a selectable entry in the navigation pane. When the tab item is selected, its `Content` is displayed in the content area of the backstage. The tab item has the following properties:

* **Text**: Specifies the text of the tab item.
* **Icon**: Specifies the icon of the tab item.
* **Content**: Specifies the view that is displayed when the tab item is selected.
* **IsEnabled**: Specifies whether the tab item can be selected. The default value is `true`.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonBackstageTabItem Text="Info"
                                 Icon="info.png">
    <ribbon:SfRibbonBackstageTabItem.Content>
        <Label Text="Document properties" Padding="24" />
    </ribbon:SfRibbonBackstageTabItem.Content>
</ribbon:SfRibbonBackstageTabItem>

{% endhighlight %}
{% highlight C# %}

SfRibbonBackstageTabItem infoTab = new SfRibbonBackstageTabItem
{
    Text = "Info",
    Icon = "info.png",
    Content = new Label { Text = "Document properties", Padding = 24 }
};

{% endhighlight %}
{% endtabs %}

### Button item

An `SfRibbonBackstageButtonItem` runs an action when it is clicked, instead of showing content. It can be added to both `Items` and `FooterItems`. The button item has the following properties:

* **Text**: Specifies the text of the button item.
* **Icon**: Specifies the icon of the button item.
* **Command**: Specifies the command that is executed when the button item is clicked.
* **CommandParameter**: Specifies the parameter that is passed to the `Command`.
* **CloseOnClick**: Specifies whether the backstage closes after the button item is clicked. The default value is `true`.
* **IsEnabled**: Specifies whether the button item can be clicked. A disabled button item does not execute the `Command` or raise the `Click` event. The default value is `true`.

The `Click` event is raised after the `Command` is executed.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonBackstageButtonItem Text="Save a Copy"
                                    CloseOnClick="False"
                                    Click="OnSaveCopyClick" />

{% endhighlight %}
{% highlight C# %}

SfRibbonBackstageButtonItem saveCopyButton = new SfRibbonBackstageButtonItem
{
    Text = "Save a Copy",
    CloseOnClick = false
};
saveCopyButton.Click += OnSaveCopyClick;

private void OnSaveCopyClick(object? sender, EventArgs e)
{
    // Save a copy of the document.
}

{% endhighlight %}
{% endtabs %}

### Separator

An `SfRibbonBackstageSeparator` draws a divider between items. It can be added to both `Items` and `FooterItems`.

## Open and close the backstage

The backstage can be opened or closed programmatically using the `IsBackstageOpen` property of the `SfRibbon` control. Set this property to `True` to open the backstage and `False` to close it.

The `IsBackstageOpen` property works only when the `Backstage` property is configured. When the backstage opens, the first enabled tab item is selected.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon x:Name="ribbon"
                 IsBackstageOpen="{Binding IsFileMenuOpen}">
    <ribbon:SfRibbon.Backstage>
        <ribbon:SfRibbonBackstage />
    </ribbon:SfRibbon.Backstage>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

ribbon.IsBackstageOpen = true;

{% endhighlight %}
{% endtabs %}

The backstage closes in the following cases:

* The back button of the backstage is clicked, unless the `BackButtonClick` event is handled.
* A button item whose `CloseOnClick` property is `true` is clicked.
* The `IsBackstageOpen` property is set to `false`.
* The `Backstage` property is set to `null`.
* The Escape key is pressed on a device with a keyboard.

To hide the menu button of the backstage, set the `ShowBackstageMenuButton` property of the `SfRibbon` to `false`. You can then open the backstage by using the `IsBackstageOpen` property.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon ShowBackstageMenuButton="False" />

{% endhighlight %}
{% highlight C# %}

SfRibbon ribbon = new SfRibbon
{
    ShowBackstageMenuButton = false
};

{% endhighlight %}
{% endtabs %}

## Selection

The `SelectedItem` property of the `SfRibbonBackstage` gets or sets the selected tab item. Only an enabled `SfRibbonBackstageTabItem` from the `Items` collection can be selected. Use the `SelectItem` method to select an item. It returns `true` if the selection changed, and `false` if the item cannot be selected.

The `SelectionChanged` event is raised when the selected item changes. The `SfRibbonBackstageSelectionChangedEventArgs` provides the following properties:

* **OldItem**: Gets the item that was selected before the change.
* **NewItem**: Gets the item that is selected after the change.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonBackstage x:Name="backstage"
                          SelectionChanged="OnBackstageSelectionChanged" />

{% endhighlight %}
{% highlight C# %}

backstage.SelectionChanged += OnBackstageSelectionChanged;

bool isSelected = backstage.SelectItem(settingsTab);

private void OnBackstageSelectionChanged(object? sender, SfRibbonBackstageSelectionChangedEventArgs e)
{
    SfRibbonBackstageTabItem? newTab = e.NewItem as SfRibbonBackstageTabItem;
}

{% endhighlight %}
{% endtabs %}

## Back button

The back button is displayed above the navigation pane and closes the backstage when it is clicked. The following properties customize the back button:

* **ShowBackButton**: Specifies whether the back button is displayed. The default value is `true`.
* **BackButtonCommand**: Specifies the command that is executed when the back button is clicked. If the command cannot execute, the backstage stays open.
* **BackButtonCommandParameter**: Specifies the parameter that is passed to the `BackButtonCommand`.

The `BackButtonClick` event is raised when the back button is clicked, after the `BackButtonCommand` is executed. This event allows you to customize the back button behavior, such as preventing the backstage from closing when there are unsaved changes. Set the `Handled` property of the `SfRibbonBackstageBackButtonEventArgs` to `true` to keep the backstage open.

By default, clicking the back button closes the backstage. To keep it open, set the `Handled` property of the `SfRibbonBackstageBackButtonEventArgs` to `true` in the event handler.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonBackstage x:Name="backstage"
                          ShowBackButton="True"
                          BackButtonClick="OnBackButtonClick" />

{% endhighlight %}
{% highlight C# %}

backstage.BackButtonClick += OnBackButtonClick;

private void OnBackButtonClick(object? sender, SfRibbonBackstageBackButtonEventArgs e)
{
    if (hasUnsavedChanges)
    {
        // Keep the backstage open.
        e.Handled = true;
    }
}

{% endhighlight %}
{% endtabs %}
