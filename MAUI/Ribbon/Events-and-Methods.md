---
layout: post
title: Events and Methods in .NET MAUI Ribbon control | Syncfusion®
description: Learn about the events and methods in the Syncfusion® .NET MAUI Ribbon (SfRibbon) control for handling user interactions and managing the Ribbon state.
platform: maui
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon events, maui ribbon methods, sfribbon events, sfribbon methods, ribbon selected tab changed, ribbon export state.
---

# Events and Methods in .NET MAUI Ribbon

N> **Prerequisite:** Ensure that the `Syncfusion.Maui.Ribbon` NuGet package is installed and the **Ribbon** control is configured in your application. For detailed setup instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/ribbon/getting-started)** guide.

The Ribbon supports the `SelectedTabChanged`, `LauncherButtonClick`, `Click`, `Checked`, `Unchecked`, `SelectionChanged`, `ItemPointerEnter`, `ItemPointerExit`, `MoreCommandsRequested`, and `BackButtonClick` events to interact with the Ribbon and its elements. It also provides the `ExportState`, `ImportState`, `SelectItem`, `Pin`, `Unpin`, and `IsPinned` methods.

The examples in this document use the following namespace declaration.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon"

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" %}

using Syncfusion.Maui.Ribbon;

{% endhighlight %}
{% endtabs %}

## Events

### SelectedTabChanged

The `SelectedTabChanged` event of the `SfRibbon` occurs when the selected tab changes. The event occurs once for each change and does not occur when the same tab is assigned again.

The following details can be obtained from the `SfRibbonSelectedTabChangedEventArgs`:

* **OldTab**: Gets the tab that was selected before the change, or `null` if no tab was selected.
* **NewTab**: Gets the tab that is selected after the change, or `null` if no tab is selected.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<ribbon:SfRibbon x:Name="ribbon"
                 SelectedTabChanged="OnSelectedTabChanged">
    <ribbon:SfRibbonTab Header="Home" />
    <ribbon:SfRibbonTab Header="Insert" />
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="1" %}

this.ribbon.SelectedTabChanged += this.OnSelectedTabChanged;
private void OnSelectedTabChanged(object? sender, SfRibbonSelectedTabChangedEventArgs e)
{
    SfRibbonTab? oldTab = e.OldTab;
    SfRibbonTab? newTab = e.NewTab;
}

{% endhighlight %}
{% endtabs %}

### LauncherButtonClick

The `LauncherButtonClick` event of the `SfRibbonGroup` occurs when the launcher button of the group is clicked. The event occurs before the `LauncherButtonCommand` is executed and does not occur when `ShowLauncherButton` is `false`.

The following details can be obtained from the `SfRibbonLauncherClickedEventArgs`:

* **Group**: Gets the group whose launcher button was activated.
* **Handled**: Gets or sets a value that indicates whether the event is handled. Set it to `true` to skip the `LauncherButtonCommand`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="4" %}

<ribbon:SfRibbonGroup x:Name="fontGroup"
                      Header="Font"
                      ShowLauncherButton="True"
                      LauncherButtonClick="OnFontLauncherButtonClick" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="1" %}

this.fontGroup.LauncherButtonClick += this.OnFontLauncherButtonClick;
private void OnFontLauncherButtonClick(object? sender, SfRibbonLauncherClickedEventArgs e)
{
    // Open the font dialog.
    e.Handled = true;
}

{% endhighlight %}
{% endtabs %}

### Click

The `Click` event occurs when a button of the Ribbon is clicked. It is available in the following elements:

* **SfRibbonButton**: Occurs when the button is clicked.
* **SfRibbonSplitButton**: Occurs when the primary part of the split button is clicked. Opening the drop-down menu does not raise the event.
* **SfRibbonBackstageButtonItem**: Occurs when the backstage button item is clicked. For more information, refer to the [Button item](https://help.syncfusion.com/maui/ribbon/backstage#button-item) section.

The event handler receives an `EventArgs` argument. For the `SfRibbonButton` and `SfRibbonSplitButton`, the event occurs before the command is executed. For the `SfRibbonBackstageButtonItem`, the event occurs after the command is executed. The event does not occur when the element is disabled.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<ribbon:SfRibbonButton x:Name="pasteButton"
                       Text="Paste"
                       Click="OnPasteButtonClick" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="1" %}

this.pasteButton.Click += this.OnPasteButtonClick;
private void OnPasteButtonClick(object? sender, EventArgs e)
{
    // Handle the click action.
}

{% endhighlight %}
{% endtabs %}

The following code samples show the `Click` event of the `SfRibbonSplitButton`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<ribbon:SfRibbonSplitButton x:Name="pasteSplitButton"
                            Text="Paste"
                            Click="OnPasteSplitButtonClick">
    <ribbon:SfRibbonMenuItem Text="Keep Source Formatting" />
    <ribbon:SfRibbonMenuItem Text="Keep Text Only" />
</ribbon:SfRibbonSplitButton>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="1" %}

this.pasteSplitButton.Click += this.OnPasteSplitButtonClick;
private void OnPasteSplitButtonClick(object? sender, EventArgs e)
{
    // Handle the primary action.
}

{% endhighlight %}
{% endtabs %}

### Checked and Unchecked

The `Checked` and `Unchecked` events of the `SfRibbonToggleButton` occur when the `IsChecked` property changes to `true` and `false` respectively. The events occur whether the user clicks the button or the property is set in code. The event handler receives an `EventArgs` argument.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4" %}

<ribbon:SfRibbonToggleButton x:Name="boldButton"
                             Text="Bold"
                             Checked="OnBoldButtonChecked"
                             Unchecked="OnBoldButtonUnchecked" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="1 2" %}

this.boldButton.Checked += this.OnBoldButtonChecked;
this.boldButton.Unchecked += this.OnBoldButtonUnchecked;
private void OnBoldButtonChecked(object? sender, EventArgs e)
{
    // Apply bold formatting.
}

private void OnBoldButtonUnchecked(object? sender, EventArgs e)
{
    // Remove bold formatting.
}

{% endhighlight %}
{% endtabs %}

### SelectionChanged

The `SelectionChanged` event occurs when the selected item changes. It is available in the `SfRibbonGallery` and the `SfRibbonBackstage`.

The following details can be obtained from the `SfRibbonGallerySelectionChangedEventArgs` and the `SfRibbonBackstageSelectionChangedEventArgs`:

* **OldItem**: Gets the item that was selected before the change, or `null` if no item was selected.
* **NewItem**: Gets the item that is selected after the change, or `null` if no item is selected.

The following code samples show the `SelectionChanged` event of the `SfRibbonGallery`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<ribbon:SfRibbonGallery x:Name="gallery"
                        SelectionChanged="OnGallerySelectionChanged" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="1" %}

this.gallery.SelectionChanged += this.OnGallerySelectionChanged;
private void OnGallerySelectionChanged(object? sender, SfRibbonGallerySelectionChangedEventArgs e)
{
    object? oldItem = e.OldItem;
    object? newItem = e.NewItem;
}

{% endhighlight %}
{% endtabs %}

The following code samples show the `SelectionChanged` event of the `SfRibbonBackstage`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<ribbon:SfRibbonBackstage x:Name="backstage"
                          SelectionChanged="OnBackstageSelectionChanged" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="1" %}

this.backstage.SelectionChanged += this.OnBackstageSelectionChanged;
private void OnBackstageSelectionChanged(object? sender, SfRibbonBackstageSelectionChangedEventArgs e)
{
    object? oldItem = e.OldItem;
    object? newItem = e.NewItem;
}

{% endhighlight %}
{% endtabs %}

N> For more information about the selection, refer to the [Gallery](https://help.syncfusion.com/maui/ribbon/gallery#selection-changed-event) and [Backstage](https://help.syncfusion.com/maui/ribbon/backstage#selection) documentation.

### ItemPointerEnter and ItemPointerExit

The `ItemPointerEnter` event of the `SfRibbonGallery` occurs when the pointer enters a gallery item, and the `ItemPointerExit` event occurs when the pointer leaves it. These events help you preview an item without changing the selection. The `ItemPointerExit` event also occurs when the preview ends without pointer movement, such as when the popup closes.

The following detail can be obtained from the `SfRibbonGalleryItemPointerEventArgs`:

* **Item**: Gets the item that the pointer entered or exited.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<ribbon:SfRibbonGallery x:Name="gallery"
                        ItemPointerEnter="OnItemPointerEnter"
                        ItemPointerExit="OnItemPointerExit" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="1 2" %}

this.gallery.ItemPointerEnter += this.OnItemPointerEnter;
this.gallery.ItemPointerExit += this.OnItemPointerExit;
private void OnItemPointerEnter(object? sender, SfRibbonGalleryItemPointerEventArgs e)
{
    // Preview the item.
    object item = e.Item;
}

private void OnItemPointerExit(object? sender, SfRibbonGalleryItemPointerEventArgs e)
{
    // Remove the preview.
    object item = e.Item;
}

{% endhighlight %}
{% endtabs %}

N> The `ItemPointerEnter` and `ItemPointerExit` events are supported only on desktop platforms (Windows and MacCatalyst). They are not applicable on Android and iOS. For more information, refer to the [Gallery](https://help.syncfusion.com/maui/ribbon/gallery#preview-an-item-on-pointer-hover) documentation.

### MoreCommandsRequested

The `MoreCommandsRequested` event of the `SfRibbonQuickAccessToolbar` occurs when the user selects the **More Commands** entry in the customize menu of the quick access toolbar. Handle this event to open a custom customization dialog. When the event is not handled, the Ribbon opens its own customize dialog. The event handler receives an `EventArgs` argument.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<ribbon:SfRibbon x:Name="ribbon">
    <ribbon:SfRibbon.QuickAccessToolbar>
        <ribbon:SfRibbonQuickAccessToolbar MoreCommandsRequested="OnMoreCommandsRequested" />
    </ribbon:SfRibbon.QuickAccessToolbar>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="1" %}

this.ribbon.QuickAccessToolbar.MoreCommandsRequested += this.OnMoreCommandsRequested;
private void OnMoreCommandsRequested(object? sender, EventArgs e)
{
    // Open the customization dialog of the application.
}

{% endhighlight %}
{% endtabs %}

N> The quick access toolbar is supported only on desktop platforms (Windows and MacCatalyst). For more information, refer to the [Quick Access Toolbar](https://help.syncfusion.com/maui/ribbon/quick-access-toolbar#handle-the-more-commands-entry) documentation.

### BackButtonClick

The `BackButtonClick` event of the `SfRibbonBackstage` occurs after the `BackButtonCommand` is executed when the back button of the backstage is clicked.

The following details can be obtained from the `SfRibbonBackstageBackButtonEventArgs`:

* **Backstage**: Gets the backstage whose back button was clicked.
* **Handled**: Gets or sets a value that indicates whether the event is handled. Set it to `true` to keep the backstage open.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<ribbon:SfRibbonBackstage x:Name="backstage"
                          BackButtonClick="OnBackButtonClick" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="1" %}

this.backstage.BackButtonClick += this.OnBackButtonClick;
private void OnBackButtonClick(object? sender, SfRibbonBackstageBackButtonEventArgs e)
{
    // Keep the backstage open.
    e.Handled = true;
}

{% endhighlight %}
{% endtabs %}

N> For more information, refer to the [Backstage](https://help.syncfusion.com/maui/ribbon/backstage#back-button) documentation.

## Methods

### ExportState

The `ExportState` method of the `SfRibbon` returns a `RibbonState` that contains the current customization state of the Ribbon. The state includes the position of the quick access toolbar, its pinned items, whether it displays command labels, whether the Ribbon is minimized, and the active layout mode. The selected tab is not part of the state.

Ribbon elements are identified only by their `StateKey`, and elements without a state key are not included in the pinned items.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" %}

RibbonState state = this.ribbon.ExportState();

{% endhighlight %}
{% endtabs %}

### ImportState

The `ImportState` method of the `SfRibbon` applies a saved `RibbonState` to the Ribbon. Note the following behavior:

* The pinned items replace the current ones. They are matched by state key in the saved order, and state keys that no longer exist are ignored.
* The minimized state is restored only when `AllowMinimize` is `true`.
* The quick access toolbar settings are not applied when the `QuickAccessToolbar` is set by the application.
* A `null` state changes nothing.
* An `ArgumentOutOfRangeException` is thrown when the active layout mode of the state is not allowed by `LayoutModeOptions`.

The following code sample exports the state of the Ribbon and applies it again.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="4" %}

RibbonState state = this.ribbon.ExportState();

// Apply the saved state later.
this.ribbon.ImportState(state);

{% endhighlight %}
{% endtabs %}

N> The layout mode, minimized state, and quick access toolbar settings of the state are applied only on desktop platforms (Windows and MacCatalyst). To save and load the state automatically, use the `StateStore` property.

### SelectItem

The `SelectItem` method of the `SfRibbonBackstage` selects the specified tab item in the navigation pane and returns `true` if the selection changed; otherwise, `false`. Only an enabled `SfRibbonBackstageTabItem` from the `Items` collection can be selected. Unlike setting the `SelectedItem` property, this method does not throw an exception for an item that cannot be selected.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<ribbon:SfRibbonBackstage x:Name="backstage">
    <ribbon:SfRibbonBackstageTabItem x:Name="infoItem" Text="Info" />
    <ribbon:SfRibbonBackstageTabItem x:Name="printItem" Text="Print" />
</ribbon:SfRibbonBackstage>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" %}

bool isChanged = this.backstage.SelectItem(this.printItem);

{% endhighlight %}
{% endtabs %}

N> For more information, refer to the [Backstage](https://help.syncfusion.com/maui/ribbon/backstage#selection) documentation.

### Pin, Unpin, and IsPinned

The `Pin`, `Unpin`, and `IsPinned` methods of the `SfRibbonQuickAccessToolbar` manage the copies of Ribbon items in the quick access toolbar.

* **Pin**: Pins a copy of the specified item to the end of the toolbar and returns `true` if a copy is added. It returns `false` when the item is `null`, is already pinned, cannot be pinned (such as a gallery or an item host), or has text or a header that matches a pinned item, ignoring case.
* **Unpin**: Removes the pinned copy of the specified item and returns `true` if a copy is removed; otherwise, `false`.
* **IsPinned**: Returns `true` if the specified item has a pinned copy; otherwise, `false`.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" %}

// pasteButton is an SfRibbonButton in a group of the Ribbon.
bool isPinned = this.ribbon.QuickAccessToolbar.Pin(this.pasteButton);
bool hasCopy = this.ribbon.QuickAccessToolbar.IsPinned(this.pasteButton);
bool isUnpinned = this.ribbon.QuickAccessToolbar.Unpin(this.pasteButton);

{% endhighlight %}
{% endtabs %}

N> The quick access toolbar is supported only on desktop platforms (Windows and MacCatalyst). For more information, refer to the [Quick Access Toolbar](https://help.syncfusion.com/maui/ribbon/quick-access-toolbar#pin-and-unpin-items-through-code) documentation.

## See Also

* `Properties`
* `Quick Access Toolbar`
* `Backstage`
* `Gallery`
