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

The Ribbon supports the [`SelectedTabChanged`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_SelectedTabChanged), [`LauncherButtonClick`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_LauncherButtonClick), `Click`, [`Checked`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html#Syncfusion_Maui_Ribbon_SfRibbonToggleButton_Checked), [`Unchecked`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html#Syncfusion_Maui_Ribbon_SfRibbonToggleButton_Unchecked), `SelectionChanged`, [`ItemPointerEnter`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemPointerEnter), [`ItemPointerExit`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemPointerExit), [`MoreCommandsRequested`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html#Syncfusion_Maui_Ribbon_SfRibbonQuickAccessToolbar_MoreCommandsRequested), and [`BackButtonClick`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html#Syncfusion_Maui_Ribbon_SfRibbonBackstage_BackButtonClick) events to interact with the Ribbon and its elements. It also provides the [`ExportState`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_ExportState), [`ImportState`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_ImportState_Syncfusion_Maui_Ribbon_RibbonState_), `SelectItem`, `Pin`, `Unpin`, and `IsPinned` methods.

The examples in this document use the following namespace declaration.

{% tabs %}
{% highlight XAML %}

xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon"

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

{% endhighlight %}
{% endtabs %}

## Events

### SelectedTabChanged

The [`SelectedTabChanged`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_SelectedTabChanged) event of the [`SfRibbon`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html) occurs when the selected tab changes. The event occurs once for each change and does not occur when the same tab is assigned again.

The following details can be obtained from the [`SfRibbonSelectedTabChangedEventArgs`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonSelectedTabChangedEventArgs.html):

* **OldTab**: Gets the tab that was selected before the change, or `null` if no tab was selected.
* **NewTab**: Gets the tab that is selected after the change, or `null` if no tab is selected.

{% tabs %}
{% highlight XAML hl_lines="2" %}

<ribbon:SfRibbon x:Name="ribbon"
                 SelectedTabChanged="OnSelectedTabChanged">
    <ribbon:SfRibbonTab Header="Home" />
    <ribbon:SfRibbonTab Header="Insert" />
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# hl_lines="1" %}

this.ribbon.SelectedTabChanged += this.OnSelectedTabChanged;
private void OnSelectedTabChanged(object? sender, SfRibbonSelectedTabChangedEventArgs e)
{
    SfRibbonTab? oldTab = e.OldTab;
    SfRibbonTab? newTab = e.NewTab;
}

{% endhighlight %}
{% endtabs %}

### LauncherButtonClick

The [`LauncherButtonClick`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_LauncherButtonClick) event of the [`SfRibbonGroup`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html) occurs when the launcher button of the group is clicked. The event occurs before the [`LauncherButtonCommand`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_LauncherButtonCommand) is executed and does not occur when [`ShowLauncherButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_ShowLauncherButton) is `false`.

The following details can be obtained from the [`SfRibbonLauncherClickedEventArgs`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonLauncherClickedEventArgs.html):

* **Group**: Gets the group whose launcher button was activated.
* **Handled**: Gets or sets a value that indicates whether the event is handled. Set it to `true` to skip the [`LauncherButtonCommand`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_LauncherButtonCommand).

{% tabs %}
{% highlight XAML hl_lines="4" %}

<ribbon:SfRibbonGroup x:Name="fontGroup"
                      Header="Font"
                      ShowLauncherButton="True"
                      LauncherButtonClick="OnFontLauncherButtonClick" />

{% endhighlight %}
{% highlight C# hl_lines="1" %}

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
* **SfRibbonBackstageButtonItem**: Occurs when the backstage button item is clicked. For more information, refer to the `Button item` section.

The event handler receives an `EventArgs` argument. For the [`SfRibbonButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonButton.html) and [`SfRibbonSplitButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonSplitButton.html), the event occurs before the command is executed. For the [`SfRibbonBackstageButtonItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageButtonItem.html), the event occurs after the command is executed. The event does not occur when the element is disabled.

{% tabs %}
{% highlight XAML hl_lines="3" %}

<ribbon:SfRibbonButton x:Name="pasteButton"
                       Text="Paste"
                       Click="OnPasteButtonClick" />

{% endhighlight %}
{% highlight C# hl_lines="1" %}

this.pasteButton.Click += this.OnPasteButtonClick;
private void OnPasteButtonClick(object? sender, EventArgs e)
{
    // Handle the click action.
}

{% endhighlight %}
{% endtabs %}

The following code samples show the `Click` event of the [`SfRibbonSplitButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonSplitButton.html).

{% tabs %}
{% highlight XAML hl_lines="3" %}

<ribbon:SfRibbonSplitButton x:Name="pasteSplitButton"
                            Text="Paste"
                            Click="OnPasteSplitButtonClick">
    <ribbon:SfRibbonMenuItem Text="Keep Source Formatting" />
    <ribbon:SfRibbonMenuItem Text="Keep Text Only" />
</ribbon:SfRibbonSplitButton>

{% endhighlight %}
{% highlight C# hl_lines="1" %}

this.pasteSplitButton.Click += this.OnPasteSplitButtonClick;
private void OnPasteSplitButtonClick(object? sender, EventArgs e)
{
    // Handle the primary action.
}

{% endhighlight %}
{% endtabs %}

### Checked and Unchecked

The [`Checked`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html#Syncfusion_Maui_Ribbon_SfRibbonToggleButton_Checked) and [`Unchecked`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html#Syncfusion_Maui_Ribbon_SfRibbonToggleButton_Unchecked) events of the [`SfRibbonToggleButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html) occur when the [`IsChecked`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html#Syncfusion_Maui_Ribbon_SfRibbonToggleButton_IsChecked) property changes to `true` and `false` respectively. The events occur whether the user clicks the button or the property is set in code. The event handler receives an `EventArgs` argument.

{% tabs %}
{% highlight XAML hl_lines="3 4" %}

<ribbon:SfRibbonToggleButton x:Name="boldButton"
                             Text="Bold"
                             Checked="OnBoldButtonChecked"
                             Unchecked="OnBoldButtonUnchecked" />

{% endhighlight %}
{% highlight C# hl_lines="1 2" %}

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

The `SelectionChanged` event occurs when the selected item changes. It is available in the [`SfRibbonGallery`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html) and the [`SfRibbonBackstage`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html).

The following details can be obtained from the [`SfRibbonGallerySelectionChangedEventArgs`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallerySelectionChangedEventArgs.html) and the [`SfRibbonBackstageSelectionChangedEventArgs`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageSelectionChangedEventArgs.html):

* **OldItem**: Gets the item that was selected before the change, or `null` if no item was selected.
* **NewItem**: Gets the item that is selected after the change, or `null` if no item is selected.

The following code samples show the `SelectionChanged` event of the [`SfRibbonGallery`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html).

{% tabs %}
{% highlight XAML hl_lines="2" %}

<ribbon:SfRibbonGallery x:Name="gallery"
                        SelectionChanged="OnGallerySelectionChanged" />

{% endhighlight %}
{% highlight C# hl_lines="1" %}

this.gallery.SelectionChanged += this.OnGallerySelectionChanged;
private void OnGallerySelectionChanged(object? sender, SfRibbonGallerySelectionChangedEventArgs e)
{
    object? oldItem = e.OldItem;
    object? newItem = e.NewItem;
}

{% endhighlight %}
{% endtabs %}

The following code samples show the `SelectionChanged` event of the [`SfRibbonBackstage`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html).

{% tabs %}
{% highlight XAML hl_lines="2" %}

<ribbon:SfRibbonBackstage x:Name="backstage"
                          SelectionChanged="OnBackstageSelectionChanged" />

{% endhighlight %}
{% highlight C# hl_lines="1" %}

this.backstage.SelectionChanged += this.OnBackstageSelectionChanged;
private void OnBackstageSelectionChanged(object? sender, SfRibbonBackstageSelectionChangedEventArgs e)
{
    object? oldItem = e.OldItem;
    object? newItem = e.NewItem;
}

{% endhighlight %}
{% endtabs %}

N> For more information about the selection, refer to the `Gallery` and `Backstage` documentation.

### ItemPointerEnter and ItemPointerExit

The [`ItemPointerEnter`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemPointerEnter) event of the [`SfRibbonGallery`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html) occurs when the pointer enters a gallery item, and the [`ItemPointerExit`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemPointerExit) event occurs when the pointer leaves it. These events help you preview an item without changing the selection. The `ItemPointerExit` event also occurs when the preview ends without pointer movement, such as when the popup closes.

The following detail can be obtained from the [`SfRibbonGalleryItemPointerEventArgs`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItemPointerEventArgs.html):

* **Item**: Gets the item that the pointer entered or exited.

{% tabs %}
{% highlight XAML hl_lines="2 3" %}

<ribbon:SfRibbonGallery x:Name="gallery"
                        ItemPointerEnter="OnItemPointerEnter"
                        ItemPointerExit="OnItemPointerExit" />

{% endhighlight %}
{% highlight C# hl_lines="1 2" %}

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

N> The [`ItemPointerEnter`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemPointerEnter) and [`ItemPointerExit`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemPointerExit) events are supported only on desktop platforms (Windows and MacCatalyst). They are not applicable on Android and iOS. For more information, refer to the `Gallery` documentation.

### MoreCommandsRequested

The [`MoreCommandsRequested`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html#Syncfusion_Maui_Ribbon_SfRibbonQuickAccessToolbar_MoreCommandsRequested) event of the [`SfRibbonQuickAccessToolbar`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html) occurs when the user selects the **More Commands** entry in the customize menu of the quick access toolbar. Handle this event to open a custom customization dialog. When the event is not handled, the Ribbon opens its own customize dialog. The event handler receives an `EventArgs` argument.

{% tabs %}
{% highlight XAML hl_lines="3" %}

<ribbon:SfRibbon x:Name="ribbon">
    <ribbon:SfRibbon.QuickAccessToolbar>
        <ribbon:SfRibbonQuickAccessToolbar MoreCommandsRequested="OnMoreCommandsRequested" />
    </ribbon:SfRibbon.QuickAccessToolbar>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# hl_lines="1" %}

this.ribbon.QuickAccessToolbar.MoreCommandsRequested += this.OnMoreCommandsRequested;
private void OnMoreCommandsRequested(object? sender, EventArgs e)
{
    // Open the customization dialog of the application.
}

{% endhighlight %}
{% endtabs %}

N> The quick access toolbar is supported only on desktop platforms (Windows and MacCatalyst). For more information, refer to the `Quick Access Toolbar` documentation.

### BackButtonClick

The [`BackButtonClick`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html#Syncfusion_Maui_Ribbon_SfRibbonBackstage_BackButtonClick) event of the [`SfRibbonBackstage`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html) occurs after the [`BackButtonCommand`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html#Syncfusion_Maui_Ribbon_SfRibbonBackstage_BackButtonCommand) is executed when the back button of the backstage is clicked.

The following details can be obtained from the [`SfRibbonBackstageBackButtonEventArgs`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageBackButtonEventArgs.html):

* **Backstage**: Gets the backstage whose back button was clicked.
* **Handled**: Gets or sets a value that indicates whether the event is handled. Set it to `true` to keep the backstage open.

{% tabs %}
{% highlight XAML hl_lines="2" %}

<ribbon:SfRibbonBackstage x:Name="backstage"
                          BackButtonClick="OnBackButtonClick" />

{% endhighlight %}
{% highlight C# hl_lines="1" %}

this.backstage.BackButtonClick += this.OnBackButtonClick;
private void OnBackButtonClick(object? sender, SfRibbonBackstageBackButtonEventArgs e)
{
    // Keep the backstage open.
    e.Handled = true;
}

{% endhighlight %}
{% endtabs %}

N> For more information, refer to the `Backstage` documentation.

## Methods

### ExportState

The [`ExportState`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_ExportState) method of the [`SfRibbon`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html) returns a [`RibbonState`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonState.html) that contains the current customization state of the Ribbon. The state includes the position of the quick access toolbar, its pinned items, whether it displays command labels, whether the Ribbon is minimized, and the active layout mode. The selected tab is not part of the state.

Ribbon elements are identified only by their [`StateKey`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonElement.html#Syncfusion_Maui_Ribbon_SfRibbonElement_StateKey), and elements without a state key are not included in the pinned items.

{% tabs %}
{% highlight C# %}

RibbonState state = this.ribbon.ExportState();

{% endhighlight %}
{% endtabs %}

### ImportState

The `ImportState` method of the [`SfRibbon`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html) applies a saved [`RibbonState`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonState.html) to the Ribbon. Note the following behavior:

* The pinned items replace the current ones. They are matched by state key in the saved order, and state keys that no longer exist are ignored.
* The minimized state is restored only when [`AllowMinimize`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_AllowMinimize) is `true`.
* The quick access toolbar settings are not applied when the [`QuickAccessToolbar`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_QuickAccessToolbar) is set by the application.
* A `null` state changes nothing.
* An `ArgumentOutOfRangeException` is thrown when the active layout mode of the state is not allowed by [`LayoutModeOptions`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_LayoutModeOptions).

The following code sample exports the state of the Ribbon and applies it again.

{% tabs %}
{% highlight C# hl_lines="4" %}

RibbonState state = this.ribbon.ExportState();

// Apply the saved state later.
this.ribbon.ImportState(state);

{% endhighlight %}
{% endtabs %}

N> The layout mode, minimized state, and quick access toolbar settings of the state are applied only on desktop platforms (Windows and MacCatalyst). To save and load the state automatically, use the [`StateStore`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_StateStore) property.

### SelectItem

The `SelectItem` method of the [`SfRibbonBackstage`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html) selects the specified tab item in the navigation pane and returns `true` if the selection changed; otherwise, `false`. Only an enabled [`SfRibbonBackstageTabItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageTabItem.html) from the `Items` collection can be selected. Unlike setting the `SelectedItem` property, this method does not throw an exception for an item that cannot be selected.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonBackstage x:Name="backstage">
    <ribbon:SfRibbonBackstageTabItem x:Name="infoItem" Text="Info" />
    <ribbon:SfRibbonBackstageTabItem x:Name="printItem" Text="Print" />
</ribbon:SfRibbonBackstage>

{% endhighlight %}
{% highlight C# %}

bool isChanged = this.backstage.SelectItem(this.printItem);

{% endhighlight %}
{% endtabs %}

N> For more information, refer to the `Backstage` documentation.

### Pin, Unpin, and IsPinned

The `Pin`, `Unpin`, and `IsPinned` methods of the [`SfRibbonQuickAccessToolbar`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html) manage the copies of Ribbon items in the quick access toolbar.

* **Pin**: Pins a copy of the specified item to the end of the toolbar and returns `true` if a copy is added. It returns `false` when the item is `null`, is already pinned, cannot be pinned (such as a gallery or an item host), or has text or a header that matches a pinned item, ignoring case.
* **Unpin**: Removes the pinned copy of the specified item and returns `true` if a copy is removed; otherwise, `false`.
* **IsPinned**: Returns `true` if the specified item has a pinned copy; otherwise, `false`.

{% tabs %}
{% highlight C# %}

// pasteButton is an SfRibbonButton in a group of the Ribbon.
bool isPinned = this.ribbon.QuickAccessToolbar.Pin(this.pasteButton);
bool hasCopy = this.ribbon.QuickAccessToolbar.IsPinned(this.pasteButton);
bool isUnpinned = this.ribbon.QuickAccessToolbar.Unpin(this.pasteButton);

{% endhighlight %}
{% endtabs %}

N> The quick access toolbar is supported only on desktop platforms (Windows and MacCatalyst). For more information, refer to the `Quick Access Toolbar` documentation.

## See Also

* `Properties`
* `Quick Access Toolbar`
* `Backstage`
* `Gallery`
