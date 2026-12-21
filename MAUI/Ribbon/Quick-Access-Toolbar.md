---
layout: post
title: Quick Access Toolbar in .NET MAUI Ribbon control | Syncfusion®
description: Learn how to add a Quick Access Toolbar to the Syncfusion® .NET MAUI Ribbon (SfRibbon), pin and unpin items, and customize its position and menu.
platform: maui
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon quick access toolbar, sfribbonquickaccesstoolbar, ribbon qat, maui ribbon pin items.
---

# Quick Access Toolbar in .NET MAUI Ribbon

The Quick Access Toolbar (QAT) holds copies of the ribbon items that are used most often, so users can run them with one click. It is shown above or below the ribbon. In the .NET MAUI Ribbon, the QAT is defined by using the [`SfRibbonQuickAccessToolbar`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html) class.

N> The Quick Access Toolbar is supported only on desktop platforms (Windows and MacCatalyst). It is not supported on Android and iOS.

## Add the Quick Access Toolbar to the Ribbon

The [`QuickAccessToolbar`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_QuickAccessToolbar) property of the [`SfRibbon`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html) always holds a toolbar, which has no items by default. Set the property to an [`SfRibbonQuickAccessToolbar`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html) object to configure it. A toolbar without items is not displayed.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon>
    <ribbon:SfRibbon.QuickAccessToolbar>
        <ribbon:SfRibbonQuickAccessToolbar />
    </ribbon:SfRibbon.QuickAccessToolbar>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

SfRibbon ribbon = new SfRibbon
{
    QuickAccessToolbar = new SfRibbonQuickAccessToolbar()
};

{% endhighlight %}
{% endtabs %}

## Add items to the Quick Access Toolbar

Items can be added to the Quick Access Toolbar in the following ways:

* Declaring items in the `Items` collection.
* Pinning ribbon items through code.
* Pinning ribbon items through the user interface at run time.

N> The [`SfRibbonGallery`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html), [`SfRibbonItemHost`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemHost.html), [`SfRibbonItemsHost`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemsHost.html), and [`SfRibbonComboBox`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonComboBox.html) items are not supported in the Quick Access Toolbar.

### Add items of the SfRibbonItemsHost

The items inside an [`SfRibbonItemsHost`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemsHost.html) must be added to the Quick Access Toolbar manually, by adding them to the `Items` collection of the toolbar as shown in the previous section. Note the following behavior:

* These items are not listed in the customize menu of the toolbar, so they cannot be selected there.
* These items are available in the **Customize quick access toolbar** dialog.
* If these items are removed from the toolbar, they must be added again manually.

### Add items using the Items collection

Add the ribbon items directly to the `Items` collection of the toolbar. Items declared in this collection are shown as they are.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon>
    <ribbon:SfRibbon.QuickAccessToolbar>
        <ribbon:SfRibbonQuickAccessToolbar>
            <ribbon:SfRibbonButton Text="Save"
                                   Icon="save.png"
                                   Command="{Binding SaveCommand}" />
            <ribbon:SfRibbonButton Text="Undo"
                                   Icon="undo.png"
                                   Command="{Binding UndoCommand}" />
        </ribbon:SfRibbonQuickAccessToolbar>
    </ribbon:SfRibbon.QuickAccessToolbar>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

SfRibbonQuickAccessToolbar quickAccessToolbar = new SfRibbonQuickAccessToolbar();
quickAccessToolbar.Items.Add(new SfRibbonButton
{
    Text = "Save",
    Icon = "save.png",
    Command = viewModel.SaveCommand
});
quickAccessToolbar.Items.Add(new SfRibbonButton
{
    Text = "Undo",
    Icon = "undo.png",
    Command = viewModel.UndoCommand
});

SfRibbon ribbon = new SfRibbon
{
    QuickAccessToolbar = quickAccessToolbar
};

{% endhighlight %}
{% endtabs %}

![Quick Access Toolbar in .NET MAUI Ribbon control](images/quick-access-toolbar/ribbon-qat.png)

### Pin and unpin items through code

Use the following methods of the [`SfRibbonQuickAccessToolbar`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html) to manage the items that already exist in the ribbon tabs:

* **Pin**: Adds a copy of the ribbon item to the end of the toolbar. Returns `true` if the copy is added.
* **Unpin**: Removes the copy of the ribbon item from the toolbar. Returns `true` if the copy is removed.
* **IsPinned**: Returns `true` if the ribbon item has a copy in the toolbar.

{% tabs %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

SfRibbonButton pasteButton = new SfRibbonButton { Text = "Paste", Icon = "paste.png" };

// Pin a copy of the Paste button.
bool isPinned = ribbon.QuickAccessToolbar.Pin(pasteButton);

// Check whether the Paste button is pinned.
bool hasCopy = ribbon.QuickAccessToolbar.IsPinned(pasteButton);

// Remove the copy of the Paste button.
bool isUnpinned = ribbon.QuickAccessToolbar.Unpin(pasteButton);

{% endhighlight %}
{% endtabs %}

The copy uses the command of the source item. It also stays in sync with the `Text`, `Icon`, and `IsEnabled` values of the source item. For a toggle button, the [`IsChecked`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html#Syncfusion_Maui_Ribbon_SfRibbonToggleButton_IsChecked) state is kept in sync in both directions.

N> An item is not pinned when it is already pinned, when its type is not supported, or when its text matches the text of a pinned item (ignoring case). Set the `Text` property on the items to avoid duplicates.

### Pin and unpin items using the context menu

At run time, users can right-click a ribbon item and select **Add to Quick Access Toolbar** to pin it. To remove it, right-click the item in the toolbar and select **Remove from Quick Access Toolbar**. These entries are offered only when the toolbar is not hidden.

### Pin and unpin items using the customize menu

The Quick Access Toolbar has a customize menu. The menu lists the pinnable ribbon items that have text. Selecting an entry pins the item, or unpins it if it is already pinned.

A check mark is shown beside the items that are already pinned.

The menu can also contain the following entries:

* The items of the `MenuItems` collection, which are shown after the ribbon item entries.
* The **More Commands** entry, which is shown when the [`ShowMoreCommands`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html#Syncfusion_Maui_Ribbon_SfRibbonQuickAccessToolbar_ShowMoreCommands) property is `true`. This is the default value.

#### Add custom menu items

Add [`SfRibbonMenuItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html) objects to the `MenuItems` collection to show application-specific entries in the customize menu.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonQuickAccessToolbar>
    <ribbon:SfRibbonQuickAccessToolbar.MenuItems>
        <ribbon:SfRibbonMenuItem Text="Reset Toolbar"
                                 Command="{Binding ResetToolbarCommand}" />
    </ribbon:SfRibbonQuickAccessToolbar.MenuItems>
</ribbon:SfRibbonQuickAccessToolbar>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

SfRibbonQuickAccessToolbar quickAccessToolbar = new SfRibbonQuickAccessToolbar();
quickAccessToolbar.MenuItems.Add(new SfRibbonMenuItem
{
    Text = "Reset Toolbar",
    Command = viewModel.ResetToolbarCommand
});

{% endhighlight %}
{% endtabs %}

#### Handle the More Commands entry

When the user selects **More Commands**, the ribbon opens its own **Customize quick access toolbar** dialog. In this dialog, users can choose commands from the ribbon, add or remove them by using the **Add** and **Remove** buttons, change their order by using the **Up** and **Down** buttons, restore the toolbar by using **Reset**, and change the toolbar position and the **Always show command labels** option. The changes are applied when the user selects **OK**. To open your own dialog instead, handle the [`MoreCommandsRequested`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html#Syncfusion_Maui_Ribbon_SfRibbonQuickAccessToolbar_MoreCommandsRequested) event. To hide the entry, set the [`ShowMoreCommands`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html#Syncfusion_Maui_Ribbon_SfRibbonQuickAccessToolbar_ShowMoreCommands) property to `false`.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon>
    <ribbon:SfRibbon.QuickAccessToolbar>
        <ribbon:SfRibbonQuickAccessToolbar MoreCommandsRequested="OnMoreCommandsRequested" />
    </ribbon:SfRibbon.QuickAccessToolbar>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

ribbon.QuickAccessToolbar.MoreCommandsRequested += OnMoreCommandsRequested;

private void OnMoreCommandsRequested(object? sender, EventArgs e)
{
    // Open the customization dialog of the application.
}

{% endhighlight %}
{% endtabs %}

## Change the position of the Quick Access Toolbar

Use the [`Position`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html#Syncfusion_Maui_Ribbon_SfRibbonQuickAccessToolbar_Position) property of the [`SfRibbonQuickAccessToolbar`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html) to change where the toolbar is shown. The property is of type [`RibbonQatPosition`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonQatPosition.html), which has the following values:

* **AboveRibbon**: Shows the toolbar above the ribbon. This is the default value.
* **BelowRibbon**: Shows the toolbar below the ribbon.
* **Hide**: Hides the toolbar. The items are retained and are shown again when the position is changed.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon>
    <ribbon:SfRibbon.QuickAccessToolbar>
        <ribbon:SfRibbonQuickAccessToolbar Position="BelowRibbon">
            <ribbon:SfRibbonButton Text="Save"
                                   Icon="save.png" />
        </ribbon:SfRibbonQuickAccessToolbar>
    </ribbon:SfRibbon.QuickAccessToolbar>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

ribbon.QuickAccessToolbar.Position = RibbonQatPosition.BelowRibbon;

{% endhighlight %}
{% endtabs %}

## Show command labels

By default, the toolbar items show only their icons. Set the `ShowCommandLabels` property to `true` to show the text beside the icon.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonQuickAccessToolbar ShowCommandLabels="True" />

{% endhighlight %}
{% highlight C# %}

using Syncfusion.Maui.Ribbon;

ribbon.QuickAccessToolbar.ShowCommandLabels = true;

{% endhighlight %}
{% endtabs %}

## Remove items from the Quick Access Toolbar

Items can be removed in the following ways:

* Call the `Unpin` method with the source ribbon item.
* Remove the item from the `Items` collection.
* Select **Remove from Quick Access Toolbar** in the context menu of the toolbar item.
* Select the pinned entry in the customize menu to unpin it.
