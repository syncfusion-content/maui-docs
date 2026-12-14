---
layout: post
title: Events and Methods in .NET MAUI Ribbon control | Syncfusion®
description: Learn about the events and methods available in the Syncfusion® .NET MAUI Ribbon (SfRibbon) control and how to handle them.
platform: maui
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon events, maui ribbon methods, sfribbon events, sfribbon methods, ribbon selected tab changed, ribbon export state.
---

# Events and Methods in .NET MAUI Ribbon

This section explains the public events and methods of the Syncfusion® [.NET MAUI Ribbon](https://www.syncfusion.com/maui-controls) (SfRibbon) control and the elements that it contains.

## Events

The following table lists the events available in the Ribbon control and its elements.

<table>
<tr>
<th>Event</th>
<th>Element</th>
<th>Event data</th>
<th>Platforms</th>
</tr>

<tr>
<td><a href="" aria-label="View SelectedTabChanged event in API reference">SelectedTabChanged</a></td>
<td><code>SfRibbon</code></td>
<td><code>SfRibbonSelectedTabChangedEventArgs</code></td>
<td>Windows, MacCatalyst, Android, and iOS</td>
</tr>

<tr>
<td><a href="" aria-label="View LauncherButtonClick event in API reference">LauncherButtonClick</a></td>
<td><code>SfRibbonGroup</code></td>
<td><code>SfRibbonLauncherClickedEventArgs</code></td>
<td>Windows, MacCatalyst, Android, and iOS</td>
</tr>

<tr>
<td><a href="" aria-label="View Click event in API reference">Click</a></td>
<td><code>SfRibbonButton</code>, <code>SfRibbonSplitButton</code></td>
<td><code>EventArgs</code></td>
<td>Windows, MacCatalyst, Android, and iOS</td>
</tr>

<tr>
<td><a href="" aria-label="View Checked event in API reference">Checked</a></td>
<td><code>SfRibbonToggleButton</code></td>
<td><code>EventArgs</code></td>
<td>Windows, MacCatalyst, Android, and iOS</td>
</tr>

<tr>
<td><a href="" aria-label="View Unchecked event in API reference">Unchecked</a></td>
<td><code>SfRibbonToggleButton</code></td>
<td><code>EventArgs</code></td>
<td>Windows, MacCatalyst, Android, and iOS</td>
</tr>

<tr>
<td><a href="" aria-label="View SelectionChanged event in API reference">SelectionChanged</a></td>
<td><code>SfRibbonGallery</code></td>
<td><code>SfRibbonGallerySelectionChangedEventArgs</code></td>
<td>Windows, MacCatalyst, Android, and iOS</td>
</tr>

<tr>
<td><a href="" aria-label="View ItemPointerEnter event in API reference">ItemPointerEnter</a></td>
<td><code>SfRibbonGallery</code></td>
<td><code>SfRibbonGalleryItemPointerEventArgs</code></td>
<td>Windows and MacCatalyst</td>
</tr>

<tr>
<td><a href="" aria-label="View ItemPointerExit event in API reference">ItemPointerExit</a></td>
<td><code>SfRibbonGallery</code></td>
<td><code>SfRibbonGalleryItemPointerEventArgs</code></td>
<td>Windows and MacCatalyst</td>
</tr>

<tr>
<td><a href="" aria-label="View MoreCommandsRequested event in API reference">MoreCommandsRequested</a></td>
<td><code>SfRibbonQuickAccessToolbar</code></td>
<td><code>EventArgs</code></td>
<td>Windows and MacCatalyst</td>
</tr>

<tr>
<td><a href="" aria-label="View SelectionChanged event in API reference">SelectionChanged</a></td>
<td><code>SfRibbonBackstage</code></td>
<td><code>SfRibbonBackstageSelectionChangedEventArgs</code></td>
<td>Windows, MacCatalyst, Android, and iOS</td>
</tr>

<tr>
<td><a href="" aria-label="View BackButtonClick event in API reference">BackButtonClick</a></td>
<td><code>SfRibbonBackstage</code></td>
<td><code>SfRibbonBackstageBackButtonEventArgs</code></td>
<td>Windows, MacCatalyst, Android, and iOS</td>
</tr>

<tr>
<td><a href="" aria-label="View Click event in API reference">Click</a></td>
<td><code>SfRibbonBackstageButtonItem</code></td>
<td><code>EventArgs</code></td>
<td>Windows, MacCatalyst, Android, and iOS</td>
</tr>
</table>

The examples in this section use the following namespace declaration.

{% tabs %}
{% highlight xaml %}

xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon"

{% endhighlight %}
{% highlight c# %}

using Syncfusion.Maui.Ribbon;

{% endhighlight %}
{% endtabs %}

### SelectedTabChanged

The `SelectedTabChanged` event of the `SfRibbon` is raised when the selected tab changes. The event is raised once for each change and is not raised when the same tab is assigned again. The `SfRibbonSelectedTabChangedEventArgs` provides the following information:

* `OldTab`: Gets the tab that was selected before the change, or `null` if no tab was selected.
* `NewTab`: Gets the tab that is selected after the change, or `null` if no tab is selected.

{% tabs %}
{% highlight xaml %}

<ribbon:SfRibbon x:Name="ribbon"
                 SelectedTabChanged="OnSelectedTabChanged">
    <ribbon:SfRibbonTab Header="Home" />
    <ribbon:SfRibbonTab Header="Insert" />
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight c# %}

ribbon.SelectedTabChanged += OnSelectedTabChanged;

private void OnSelectedTabChanged(object? sender, SfRibbonSelectedTabChangedEventArgs e)
{
    SfRibbonTab? oldTab = e.OldTab;
    SfRibbonTab? newTab = e.NewTab;
}

{% endhighlight %}
{% endtabs %}

### LauncherButtonClick

The `LauncherButtonClick` event of the `SfRibbonGroup` is raised when the launcher button of the group is clicked. The event is raised before the `LauncherButtonCommand` is executed and is not raised when `ShowLauncherButton` is `false`. The `SfRibbonLauncherClickedEventArgs` provides the following information:

* `Group`: Gets the group whose launcher button was activated.
* `Handled`: Gets or sets a value that indicates whether the event is handled. Set it to `true` to skip the `LauncherButtonCommand`.

{% tabs %}
{% highlight xaml %}

<ribbon:SfRibbonGroup x:Name="fontGroup"
                      Header="Font"
                      ShowLauncherButton="True"
                      LauncherButtonClick="OnFontLauncherButtonClick" />

{% endhighlight %}
{% highlight c# %}

fontGroup.LauncherButtonClick += OnFontLauncherButtonClick;

private void OnFontLauncherButtonClick(object? sender, SfRibbonLauncherClickedEventArgs e)
{
    // Open the font dialog.
    e.Handled = true;
}

{% endhighlight %}
{% endtabs %}

### Click

The `Click` event is raised when a button of the Ribbon is clicked. It is available in the following elements:

* `SfRibbonButton`: Raised when the button is clicked.
* `SfRibbonSplitButton`: Raised when the primary part of the split button is clicked. Opening the drop-down menu does not raise the event.
* `SfRibbonBackstageButtonItem`: Raised when the backstage button item is clicked. See [Button item](https://help.syncfusion.com/maui/ribbon/backstage#button-item) for a sample.

The event handler receives an `EventArgs` argument. For `SfRibbonButton` and `SfRibbonSplitButton`, the event is raised before the command is executed. For `SfRibbonBackstageButtonItem`, the event is raised after the command is executed. The event is not raised when the element is disabled.

{% tabs %}
{% highlight xaml %}

<ribbon:SfRibbonButton x:Name="pasteButton"
                       Text="Paste"
                       Click="OnPasteButtonClick" />

{% endhighlight %}
{% highlight c# %}

pasteButton.Click += OnPasteButtonClick;

private void OnPasteButtonClick(object? sender, EventArgs e)
{
    // Handle the click action.
}

{% endhighlight %}
{% endtabs %}

The following code samples show the `Click` event of the `SfRibbonSplitButton`.

{% tabs %}
{% highlight xaml %}

<ribbon:SfRibbonSplitButton x:Name="pasteSplitButton"
                            Text="Paste"
                            Click="OnPasteSplitButtonClick">
    <ribbon:SfRibbonMenuItem Text="Keep Source Formatting" />
    <ribbon:SfRibbonMenuItem Text="Keep Text Only" />
</ribbon:SfRibbonSplitButton>

{% endhighlight %}
{% highlight c# %}

pasteSplitButton.Click += OnPasteSplitButtonClick;

private void OnPasteSplitButtonClick(object? sender, EventArgs e)
{
    // Handle the primary action.
}

{% endhighlight %}
{% endtabs %}

### Checked and Unchecked

The `Checked` and `Unchecked` events of the `SfRibbonToggleButton` are raised when the `IsChecked` property changes to `true` and `false` respectively. The events are raised whether the user clicks the button or the property is set in code. The event handler receives an `EventArgs` argument.

{% tabs %}
{% highlight xaml %}

<ribbon:SfRibbonToggleButton x:Name="boldButton"
                             Text="Bold"
                             Checked="OnBoldButtonChecked"
                             Unchecked="OnBoldButtonUnchecked" />

{% endhighlight %}
{% highlight c# %}

boldButton.Checked += OnBoldButtonChecked;
boldButton.Unchecked += OnBoldButtonUnchecked;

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

The `SelectionChanged` event is raised when the selected item changes. It is available in the `SfRibbonGallery` and the `SfRibbonBackstage`. Both events provide the previous item in `OldItem` and the new item in `NewItem`. For more information, refer to the following topics:

* `SfRibbonGallery`: [Selection changed event](https://help.syncfusion.com/maui/ribbon/gallery#selection-changed-event)
* `SfRibbonBackstage`: [Selection](https://help.syncfusion.com/maui/ribbon/backstage#selection)

### ItemPointerEnter and ItemPointerExit

The `ItemPointerEnter` and `ItemPointerExit` events of the `SfRibbonGallery` are raised when the pointer enters or leaves a gallery item, and are used to preview an item without changing the selection. They are supported only on Windows and MacCatalyst. For more information, refer to [Preview an item on pointer hover](https://help.syncfusion.com/maui/ribbon/gallery#preview-an-item-on-pointer-hover).

### MoreCommandsRequested

The `MoreCommandsRequested` event of the `SfRibbonQuickAccessToolbar` is raised when the user selects the **More Commands** entry in the customize menu. Handle it to open a custom customization dialog. It is supported only on Windows and MacCatalyst. For more information, refer to [Handle the More Commands entry](https://help.syncfusion.com/maui/ribbon/quick-access-toolbar#handle-the-more-commands-entry).

### BackButtonClick

The `BackButtonClick` event of the `SfRibbonBackstage` is raised after the `BackButtonCommand` is executed. Set the `Handled` property of the `SfRibbonBackstageBackButtonEventArgs` to `true` to keep the backstage open. For more information, refer to [Back button](https://help.syncfusion.com/maui/ribbon/backstage#back-button).

## Methods

The following table lists the public methods available in the Ribbon control and its elements.

<table>
<tr>
<th>Method</th>
<th>Element</th>
<th>Return type</th>
<th>Description</th>
<th>Platforms</th>
</tr>

<tr>
<td><a href="" aria-label="View ExportState method in API reference">ExportState</a></td>
<td><code>SfRibbon</code></td>
<td><code>RibbonState</code></td>
<td>Exports the current customization state of the Ribbon.</td>
<td>Windows, MacCatalyst, Android, and iOS</td>
</tr>

<tr>
<td><a href="" aria-label="View ImportState method in API reference">ImportState</a></td>
<td><code>SfRibbon</code></td>
<td><code>void</code></td>
<td>Applies a saved customization state to the Ribbon.</td>
<td>Windows, MacCatalyst, Android, and iOS</td>
</tr>

<tr>
<td><a href="" aria-label="View SelectItem method in API reference">SelectItem</a></td>
<td><code>SfRibbonBackstage</code></td>
<td><code>bool</code></td>
<td>Selects the specified item in the navigation pane of the backstage.</td>
<td>Windows, MacCatalyst, Android, and iOS</td>
</tr>

<tr>
<td><a href="" aria-label="View Pin method in API reference">Pin</a></td>
<td><code>SfRibbonQuickAccessToolbar</code></td>
<td><code>bool</code></td>
<td>Pins a copy of the specified Ribbon item to the end of the quick access toolbar.</td>
<td>Windows and MacCatalyst</td>
</tr>

<tr>
<td><a href="" aria-label="View Unpin method in API reference">Unpin</a></td>
<td><code>SfRibbonQuickAccessToolbar</code></td>
<td><code>bool</code></td>
<td>Removes the pinned copy of the specified Ribbon item from the quick access toolbar.</td>
<td>Windows and MacCatalyst</td>
</tr>

<tr>
<td><a href="" aria-label="View IsPinned method in API reference">IsPinned</a></td>
<td><code>SfRibbonQuickAccessToolbar</code></td>
<td><code>bool</code></td>
<td>Determines whether the specified Ribbon item has a pinned copy in the quick access toolbar.</td>
<td>Windows and MacCatalyst</td>
</tr>
</table>

### ExportState

The `ExportState` method returns a `RibbonState` that contains the current customization state of the `SfRibbon`. The state includes the position of the quick access toolbar, its pinned items, whether it displays command labels, whether the Ribbon is minimized, and the active layout mode. The selected tab is not part of the state.

Ribbon elements are identified only by their `StateKey`, and elements without a state key are not included in the pinned items.

{% tabs %}
{% highlight c# %}

RibbonState state = ribbon.ExportState();

{% endhighlight %}
{% endtabs %}

### ImportState

The `ImportState` method applies a saved `RibbonState` to the `SfRibbon`. Note the following behavior:

* The pinned items replace the current ones. They are matched by state key in the saved order, and state keys that no longer exist are ignored.
* The minimized state is restored only when `AllowMinimize` is `true`.
* The quick access toolbar settings are not applied when the `QuickAccessToolbar` is set by the application.
* A `null` state changes nothing.
* An `ArgumentOutOfRangeException` is thrown when the active layout mode of the state is not allowed by `LayoutModeOptions`.

The following code samples export the state of the Ribbon and apply it again.

{% tabs %}
{% highlight c# %}

RibbonState state = ribbon.ExportState();

// Apply the saved state later.
ribbon.ImportState(state);

{% endhighlight %}
{% endtabs %}

N> The layout mode, minimized state, and quick access toolbar settings of the state are applied only on desktop platforms (Windows and MacCatalyst). To save and load the state automatically, use the `StateStore` property.

### SelectItem

The `SelectItem` method of the `SfRibbonBackstage` selects the specified tab item and returns `true` if the selection changed; otherwise, `false`. For more information, refer to [Selection](https://help.syncfusion.com/maui/ribbon/backstage#selection).

### Pin, Unpin, and IsPinned

The `Pin`, `Unpin`, and `IsPinned` methods of the `SfRibbonQuickAccessToolbar` pin, remove, and check the copy of a Ribbon item in the quick access toolbar. They are supported only on Windows and MacCatalyst. For more information, refer to [Pin and unpin items through code](https://help.syncfusion.com/maui/ribbon/quick-access-toolbar#pin-and-unpin-items-through-code).

## See Also

* `Properties`
* `Quick Access Toolbar`
* `Backstage`
* `Gallery`
