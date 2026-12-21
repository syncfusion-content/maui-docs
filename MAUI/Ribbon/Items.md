---
layout: post
title: Items in .NET MAUI Ribbon control | Syncfusion®
description: Learn about tabs, groups, buttons, toggle, split and drop-down buttons, menu items, combo boxes, and hosted controls to Syncfusion® .NET MAUI Ribbon (SfRibbon).
platform: maui
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon items, sfribbonbutton, sfribbontogglebutton, sfribbonsplitbutton, sfribbondropdownbutton, sfribbonmenuitem, sfribboncombobox, sfribbonitemhost, sfribbonitemshost.
---

# Items in .NET MAUI Ribbon

The .NET MAUI Ribbon ([`SfRibbon`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html)) is organized as a hierarchy. The ribbon holds **tabs**, each tab holds **groups**, and each group holds **items** such as buttons, combo boxes, and hosted controls. This topic explains each of these elements and shows how to use them.

The following table lists the elements and the platforms that support them.

<table>
<tr>
<th>Element</th>
<th>Purpose</th>
<th>Platforms</th>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonTab.html" aria-label="View SfRibbonTab property in API reference">SfRibbonTab</a></code></td>
<td>Holds the groups shown when the tab is selected.</td>
<td>All</td>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html" aria-label="View SfRibbonGroup property in API reference">SfRibbonGroup</a></code></td>
<td>Holds related items under a common header.</td>
<td>All</td>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonButton.html" aria-label="View SfRibbonButton property in API reference">SfRibbonButton</a></code></td>
<td>Performs an action when clicked.</td>
<td>All</td>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html" aria-label="View SfRibbonToggleButton property in API reference">SfRibbonToggleButton</a></code></td>
<td>Switches between a checked and an unchecked state.</td>
<td>All</td>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonSplitButton.html" aria-label="View SfRibbonSplitButton property in API reference">SfRibbonSplitButton</a></code></td>
<td>Combines a primary action with a drop-down menu.</td>
<td>All</td>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonDropDownButton.html" aria-label="View SfRibbonDropDownButton property in API reference">SfRibbonDropDownButton</a></code></td>
<td>Opens a flyout of menu items or custom content.</td>
<td>All</td>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html" aria-label="View SfRibbonMenuItem property in API reference">SfRibbonMenuItem</a></code></td>
<td>An entry in the flyout of a split button or drop-down button.</td>
<td>All</td>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonComboBox.html" aria-label="View SfRibbonComboBox property in API reference">SfRibbonComboBox</a></code></td>
<td>Selects a value from a list, or accepts typed text.</td>
<td>All</td>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemHost.html" aria-label="View SfRibbonItemHost property in API reference">SfRibbonItemHost</a></code></td>
<td>Places any .NET MAUI control in a group.</td>
<td>All</td>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemsHost.html" aria-label="View SfRibbonItemsHost property in API reference">SfRibbonItemsHost</a></code></td>
<td>Arranges several items in rows, so they share a group column.</td>
<td>All</td>
</tr>
</table>

N> The sample code in this topic uses the namespace `xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon"` in XAML and `using Syncfusion.Maui.Ribbon;` in C#. For the setup steps, refer to [Getting Started](https://help.syncfusion.com/maui/ribbon/getting-started).

## Ribbon tabs

A tab is an [`SfRibbonTab`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonTab.html). Add tabs to the [Tabs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_Tabs) collection of [`SfRibbon`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html). Each tab shows its own set of groups when the user selects it.

* **Header**: Specifies the text shown on the tab. The type is `object`, and the default value is `null`.
* **IsEnabled**: Determines whether the user can select the tab. The default value is `true`.
* **Items**: Contains the [`SfRibbonGroup`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html) objects of the tab. In XAML, you can add groups directly inside the [`SfRibbonTab`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonTab.html) tag.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbon>
    <ribbon:SfRibbon.Tabs>
        <ribbon:SfRibbonTab Header="Home">
            <ribbon:SfRibbonGroup Header="Clipboard">
                <ribbon:SfRibbonButton Text="Paste" />
            </ribbon:SfRibbonGroup>
        </ribbon:SfRibbonTab>
        <ribbon:SfRibbonTab Header="Review" IsEnabled="False" />
    </ribbon:SfRibbon.Tabs>
</ribbon:SfRibbon>

{% endhighlight %}
{% highlight C# %}

SfRibbon ribbon = new SfRibbon();

SfRibbonTab homeTab = new SfRibbonTab { Header = "Home" };
SfRibbonGroup clipboardGroup = new SfRibbonGroup { Header = "Clipboard" };
clipboardGroup.Items.Add(new SfRibbonButton { Text = "Paste" });
homeTab.Items.Add(clipboardGroup);

SfRibbonTab reviewTab = new SfRibbonTab { Header = "Review", IsEnabled = false };

ribbon.Tabs.Add(homeTab);
ribbon.Tabs.Add(reviewTab);

{% endhighlight %}
{% endtabs %}

N> A disabled tab cannot be selected with the pointer or keyboard. You can still select it in code by setting [`SelectedTab`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_SelectedTab) or [SelectedIndex](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_SelectedIndex) of [`SfRibbon`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html).

N> A group cannot be added to a tab twice, and a group that already belongs to another tab cannot be added to a second tab. The same rule applies to tabs in the ribbon.

To group tabs under a colored header that appears only when needed, such as a picture editing tab, refer to the contextual tab group properties in [API Reference](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.html).

## Ribbon groups

A group is an [`SfRibbonGroup`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html). It collects related commands in a tab under a header, for example, **Clipboard** or **Font**.

* **Header**: Specifies the text shown below the items of the group. The type is `object`, and the default value is `null`.
* **Items**: Contains the items of the group. Only classes derived from [`SfRibbonItemBase`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html) can be added. To place any other control in a group, wrap it in an [`SfRibbonItemHost`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemHost.html).
* **ShowLauncherButton**: Determines whether the launcher button of the group is displayed. The default value is `true`.
* **LauncherButtonCommand** and **LauncherButtonCommandParameter**: Specify the command to run, and its parameter, when the launcher button is clicked.
* **Priority**: Specifies the order in which groups collapse when the ribbon runs out of space. The default value is `null`, which means no priority. Groups without a priority collapse first, from the end of the tab toward the start.
* **OverflowItemDisplayMode**: Specifies whether overflow items of the group appear in the overflow flyout of the tab ([`TabLevel`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonOverflowMode.html#Syncfusion_Maui_Ribbon_RibbonOverflowMode_TabLevel)) or in a flyout of the group ([`GroupLevel`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonOverflowMode.html#Syncfusion_Maui_Ribbon_RibbonOverflowMode_GroupLevel)). The default value is [TabLevel](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonOverflowMode.html#Syncfusion_Maui_Ribbon_RibbonOverflowMode_TabLevel).

The group raises the [`LauncherButtonClick`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_LauncherButtonClick) event when the launcher button is clicked.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGroup Header="Font"
                      Priority="1"
                      LauncherButtonClick="OnFontLauncherClick">
    <ribbon:SfRibbonToggleButton Text="Bold" />
    <ribbon:SfRibbonToggleButton Text="Italic" />
</ribbon:SfRibbonGroup>

{% endhighlight %}
{% highlight C# %}

SfRibbonGroup fontGroup = new SfRibbonGroup
{
    Header = "Font",
    Priority = 1
};
fontGroup.LauncherButtonClick += OnFontLauncherClick;
fontGroup.Items.Add(new SfRibbonToggleButton { Text = "Bold" });
fontGroup.Items.Add(new SfRibbonToggleButton { Text = "Italic" });

private void OnFontLauncherClick(object? sender, SfRibbonLauncherClickedEventArgs e)
{
    // Open the font dialog.
}

{% endhighlight %}
{% endtabs %}

N> [`Priority`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_Priority) and [`OverflowItemDisplayMode`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_OverflowItemDisplayMode) apply to the resizing and Simplified layout behavior of the ribbon on Windows and MacCatalyst. For details, refer to [Layouts](https://helpstaging.syncfusion.com/maui/ribbon/layouts).

## Common item properties

All the ribbon items, from [`SfRibbonButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonButton.html) to [`SfRibbonItemsHost`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemsHost.html), derive from [`SfRibbonItemBase`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html), so they share the following properties.

* **Text**: Specifies the text of the item.
* **Icon**: Specifies the `ImageSource` shown in the item.
* **IsEnabled**: Determines whether the item can be used. A disabled item cannot be invoked by pointer, keyboard, or key tip. The default value is `true`.
* **Command** and **CommandParameter**: Specify the command to run when the item is invoked, and its parameter. The command runs only when its `CanExecute` method returns `true`. The quick access toolbar copy of an item runs the same command.
* **DisplayOptions**: Specifies where the item is shown in the Simplified layout. This property is supported on Windows and MacCatalyst only. Refer to [Layouts](https://helpstaging.syncfusion.com/maui/ribbon/layouts) for details.
* **ScreenTip**: Specifies the tooltip popup of the item. This property is supported on Windows and MacCatalyst only. Refer to [`ScreenTip`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_ScreenTip) for details.

### Item size modes

The buttons, split buttons, drop-down buttons, and galleries also derive from [`SfRibbonResizableItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonResizableItem.html). The ribbon changes the size of these items to fit the available space.

* **AllowedSizeModes**: Specifies the size modes that the item can take. The default value is `Small | Medium | Large`. The value must contain at least one mode.
* **ActiveSizeMode**: Gets the size mode in which the item is shown now. The ribbon sets it, and you cannot change it.

The size modes are:

* `Small`: Shows only the icon.
* `Medium`: Shows the icon beside the text. On Android and iOS, only the text is shown in this mode. Use `Small` to show only the icon.
* `Large`: Shows the icon above the text.

The following example keeps a button in the `Large` mode so it never shrinks.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonButton Text="Paste"
                       Icon="paste.png"
                       AllowedSizeModes="Large" />

{% endhighlight %}
{% highlight C# %}

SfRibbonButton pasteButton = new SfRibbonButton
{
    Text = "Paste",
    Icon = "paste.png",
    AllowedSizeModes = RibbonItemSizeModes.Large
};

{% endhighlight %}
{% endtabs %}

N> The Simplified layout does not use the `Large` size mode.

## SfRibbonButton

[`SfRibbonButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonButton.html) is the basic command item. Use it for actions that run once when clicked, such as **Paste**, **Cut**, or **Save**.

The button raises the [Click](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonButton.html#Syncfusion_Maui_Ribbon_SfRibbonButton_Click) event, and then runs its [Command](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_Command). Neither happens when the button is disabled. Use [Click](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonButton.html#Syncfusion_Maui_Ribbon_SfRibbonButton_Click) for code-behind handlers, or [Command](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_Command) for MVVM.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGroup Header="Clipboard">
    <ribbon:SfRibbonButton Text="Paste"
                           Icon="paste.png"
                           Click="OnPasteClick" />
    <ribbon:SfRibbonButton Text="Cut"
                           Icon="cut.png"
                           Command="{Binding CutCommand}"
                           CommandParameter="Selection" />
</ribbon:SfRibbonGroup>

{% endhighlight %}
{% highlight C# %}

SfRibbonGroup clipboardGroup = new SfRibbonGroup { Header = "Clipboard" };

SfRibbonButton pasteButton = new SfRibbonButton { Text = "Paste", Icon = "paste.png" };
pasteButton.Click += OnPasteClick;

SfRibbonButton cutButton = new SfRibbonButton
{
    Text = "Cut",
    Icon = "cut.png",
    Command = viewModel.CutCommand,
    CommandParameter = "Selection"
};

clipboardGroup.Items.Add(pasteButton);
clipboardGroup.Items.Add(cutButton);

private void OnPasteClick(object? sender, EventArgs e)
{
    // Paste the clipboard content.
}

{% endhighlight %}
{% endtabs %}

## SfRibbonToggleButton

[`SfRibbonToggleButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html) is a button that keeps a checked or unchecked state, for example, **Bold** or **Italic**. Each click flips [`IsChecked`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html#Syncfusion_Maui_Ribbon_SfRibbonToggleButton_IsChecked) and then runs the [Command](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_Command).

* **IsChecked**: Gets or sets the checked state. It is a two-way binding, so you can bind it to a view model property. The default value is `false`.
* **Checked**: Raised whenever [`IsChecked`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html#Syncfusion_Maui_Ribbon_SfRibbonToggleButton_IsChecked) changes to `true`, whether by a click or by code.
* **Unchecked**: Raised whenever [`IsChecked`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonToggleButton.html#Syncfusion_Maui_Ribbon_SfRibbonToggleButton_IsChecked) changes to `false`, whether by a click or by code.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGroup Header="Font">
    <ribbon:SfRibbonToggleButton Text="Bold"
                                 IsChecked="{Binding IsBold}"
                                 Checked="OnBoldChanged"
                                 Unchecked="OnBoldChanged" />
    <ribbon:SfRibbonToggleButton Text="Italic"
                                 IsChecked="True" />
</ribbon:SfRibbonGroup>

{% endhighlight %}
{% highlight C# %}

SfRibbonToggleButton boldButton = new SfRibbonToggleButton { Text = "Bold" };
boldButton.SetBinding(SfRibbonToggleButton.IsCheckedProperty, nameof(ViewModel.IsBold));
boldButton.Checked += OnBoldChanged;
boldButton.Unchecked += OnBoldChanged;

SfRibbonToggleButton italicButton = new SfRibbonToggleButton { Text = "Italic", IsChecked = true };

private void OnBoldChanged(object? sender, EventArgs e)
{
    bool isBold = ((SfRibbonToggleButton)sender!).IsChecked;
}

{% endhighlight %}
{% endtabs %}

## SfRibbonSplitButton

[`SfRibbonSplitButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonSplitButton.html) has two parts. The primary part runs a default action, and the secondary part opens a flyout with more related options. For example, **Paste** pastes immediately, and its arrow lists **Paste Special**.

The split button raises [Click](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonSplitButton.html#Syncfusion_Maui_Ribbon_SfRibbonSplitButton_Click) and runs its [Command](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_Command) when the primary part is clicked. Add [`SfRibbonMenuItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html) objects to [MenuItems](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuButtonBase.html#Syncfusion_Maui_Ribbon_SfRibbonMenuButtonBase_MenuItems) to fill the flyout. For more information, refer to [`SfRibbonMenuItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html).

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonSplitButton Text="Paste"
                            Icon="paste.png"
                            Click="OnPasteClick">
    <ribbon:SfRibbonSplitButton.MenuItems>
        <ribbon:SfRibbonMenuItem Text="Keep Source Formatting"
                                 Command="{Binding PasteCommand}"
                                 CommandParameter="KeepSource" />
        <ribbon:SfRibbonMenuItem Text="Paste Special"
                                 Command="{Binding PasteCommand}"
                                 CommandParameter="Special" />
    </ribbon:SfRibbonSplitButton.MenuItems>
</ribbon:SfRibbonSplitButton>

{% endhighlight %}
{% highlight C# %}

SfRibbonSplitButton pasteSplitButton = new SfRibbonSplitButton
{
    Text = "Paste",
    Icon = "paste.png"
};
pasteSplitButton.Click += OnPasteClick;
pasteSplitButton.MenuItems.Add(new SfRibbonMenuItem
{
    Text = "Keep Source Formatting",
    Command = viewModel.PasteCommand,
    CommandParameter = "KeepSource"
});
pasteSplitButton.MenuItems.Add(new SfRibbonMenuItem
{
    Text = "Paste Special",
    Command = viewModel.PasteCommand,
    CommandParameter = "Special"
});

{% endhighlight %}
{% endtabs %}

On Android and iOS, a split button is shown as a full-width row in the ribbon sheet.

## SfRibbonDropDownButton

[`SfRibbonDropDownButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonDropDownButton.html) opens a flyout when clicked. It has no primary action of its own, so use it when every option lives in the flyout, such as **Find** or **Table**.

The flyout can show either of the following:

* **MenuItems**: A list of [`SfRibbonMenuItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html) objects.
* **Content**: A custom `View`, such as a color palette. When [Content](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuButtonBase.html#Syncfusion_Maui_Ribbon_SfRibbonMenuButtonBase_Content) is set, the flyout shows it instead of [MenuItems](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuButtonBase.html#Syncfusion_Maui_Ribbon_SfRibbonMenuButtonBase_MenuItems). On Android and iOS, the content fills a drill-in page.

You can open or close the flyout in code with [`IsFlyoutOpen`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuButtonBase.html#Syncfusion_Maui_Ribbon_SfRibbonMenuButtonBase_IsFlyoutOpen). The default value is `false`.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGroup Header="Editing">
    <ribbon:SfRibbonDropDownButton Text="Find" Icon="find.png">
        <ribbon:SfRibbonDropDownButton.MenuItems>
            <ribbon:SfRibbonMenuItem Text="Find" />
            <ribbon:SfRibbonMenuItem Text="Advanced Find" />
        </ribbon:SfRibbonDropDownButton.MenuItems>
    </ribbon:SfRibbonDropDownButton>

    <ribbon:SfRibbonDropDownButton Text="Font Color" Icon="font_color.png">
        <ribbon:SfRibbonDropDownButton.Content>
            <VerticalStackLayout Padding="12" Spacing="8">
                <Label Text="Choose a color" />
                <Button Text="Red" Clicked="OnColorClicked" />
                <Button Text="Blue" Clicked="OnColorClicked" />
            </VerticalStackLayout>
        </ribbon:SfRibbonDropDownButton.Content>
    </ribbon:SfRibbonDropDownButton>
</ribbon:SfRibbonGroup>

{% endhighlight %}
{% highlight C# %}

SfRibbonDropDownButton findButton = new SfRibbonDropDownButton { Text = "Find", Icon = "find.png" };
findButton.MenuItems.Add(new SfRibbonMenuItem { Text = "Find" });
findButton.MenuItems.Add(new SfRibbonMenuItem { Text = "Advanced Find" });

Button redButton = new Button { Text = "Red" };
redButton.Clicked += OnColorClicked;
Button blueButton = new Button { Text = "Blue" };
blueButton.Clicked += OnColorClicked;

SfRibbonDropDownButton colorButton = new SfRibbonDropDownButton
{
    Text = "Font Color",
    Icon = "font_color.png",
    Content = new VerticalStackLayout
    {
        Padding = 12,
        Spacing = 8,
        Children =
        {
            new Label { Text = "Choose a color" },
            redButton,
            blueButton
        }
    }
};

{% endhighlight %}
{% endtabs %}

## SfRibbonMenuItem

[`SfRibbonMenuItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html) is an entry in the flyout of an [`SfRibbonSplitButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonSplitButton.html) or [`SfRibbonDropDownButton`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonDropDownButton.html). It is not a ribbon item, so it cannot be added directly to a group.

* **Text** and **Icon**: Specify the text and the image of the entry.
* **IsEnabled**: Determines whether the entry can be clicked. The default value is `true`.
* **Command** and **CommandParameter**: Specify the command to run when the entry is clicked, and its parameter. The command runs only when `CanExecute` returns `true`.
* **Items**: Contains nested [`SfRibbonMenuItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html) objects, which creates a sub-menu.

N> [`SfRibbonMenuItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html) has no `Click` event. Use [Command](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_Command) to react to a click.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonDropDownButton Text="Shapes">
    <ribbon:SfRibbonDropDownButton.MenuItems>
        <ribbon:SfRibbonMenuItem Text="Lines">
            <ribbon:SfRibbonMenuItem Text="Straight Line"
                                     Command="{Binding InsertShapeCommand}"
                                     CommandParameter="Line" />
            <ribbon:SfRibbonMenuItem Text="Arrow"
                                     Command="{Binding InsertShapeCommand}"
                                     CommandParameter="Arrow" />
        </ribbon:SfRibbonMenuItem>
        <ribbon:SfRibbonMenuItem Text="Rectangle"
                                 Command="{Binding InsertShapeCommand}"
                                 CommandParameter="Rectangle" />
        <ribbon:SfRibbonMenuItem Text="Flow Chart"
                                 IsEnabled="False" />
    </ribbon:SfRibbonDropDownButton.MenuItems>
</ribbon:SfRibbonDropDownButton>

{% endhighlight %}
{% highlight C# %}

SfRibbonMenuItem linesItem = new SfRibbonMenuItem { Text = "Lines" };
linesItem.Items.Add(new SfRibbonMenuItem
{
    Text = "Straight Line",
    Command = viewModel.InsertShapeCommand,
    CommandParameter = "Line"
});
linesItem.Items.Add(new SfRibbonMenuItem
{
    Text = "Arrow",
    Command = viewModel.InsertShapeCommand,
    CommandParameter = "Arrow"
});

SfRibbonDropDownButton shapesButton = new SfRibbonDropDownButton { Text = "Shapes" };
shapesButton.MenuItems.Add(linesItem);
shapesButton.MenuItems.Add(new SfRibbonMenuItem
{
    Text = "Rectangle",
    Command = viewModel.InsertShapeCommand,
    CommandParameter = "Rectangle"
});
shapesButton.MenuItems.Add(new SfRibbonMenuItem { Text = "Flow Chart", IsEnabled = false });

{% endhighlight %}
{% endtabs %}

N> A `null` menu item, a duplicate menu item, or a menu item that already belongs to another parent cannot be added to [MenuItems](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuButtonBase.html#Syncfusion_Maui_Ribbon_SfRibbonMenuButtonBase_MenuItems) or `Items`.

## SfRibbonComboBox

[`SfRibbonComboBox`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonComboBox.html) lets users pick a value from a list, for example, a font name or a font size. When [`IsEditable`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonComboBox.html#Syncfusion_Maui_Ribbon_SfRibbonComboBox_IsEditable) is `true`, users can also type their own value.

* **ItemsSource**: Specifies the collection of values shown in the list.
* **SelectedIndex**: Gets or sets the zero-based index of the selected value. The value `-1` means nothing is selected. This property supports two-way binding. The default value is `-1`.
* **Text**: Gets or sets the text shown in the combo box. It holds the selected value, or the text that the user typed.
* **IsEditable**: Determines whether users can type text. The default value is `false`.
* **Header**: Specifies a label shown with the combo box.
* **Width**: Specifies the width in device-independent units. The default value is `-1`, which sizes the combo box to its content.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonComboBox Header="Font"
                         Width="160"
                         IsEditable="True"
                         SelectedIndex="0"
                         ItemsSource="{Binding FontFamilies}" />

{% endhighlight %}
{% highlight C# %}

SfRibbonComboBox fontComboBox = new SfRibbonComboBox
{
    Header = "Font",
    Width = 160,
    IsEditable = true,
    SelectedIndex = 0,
    ItemsSource = new List<string> { "Arial", "Calibri", "Times New Roman", "Verdana" }
};

{% endhighlight %}
{% endtabs %}

To react to a change, bind [SelectedIndex](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_SelectedIndex) or `Text` to a view model property, or read them from code when needed.

N> [`SfRibbonComboBox`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonComboBox.html) does not derive from [`SfRibbonResizableItem`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonResizableItem.html), so it has no [`AllowedSizeModes`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonResizableItem.html#Syncfusion_Maui_Ribbon_SfRibbonResizableItem_AllowedSizeModes). Use [`Width`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonComboBox.html#Syncfusion_Maui_Ribbon_SfRibbonComboBox_Width) to control its width.

## SfRibbonItemHost

[`SfRibbonItemHost`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemHost.html) places any .NET MAUI control in a ribbon group. Group [Items](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_Items) accepts only ribbon items, so use this host for controls such as a color picker, a slider, or an entry.

* **Content**: Specifies the hosted content. The value can be a view, or data that is shown with [ItemTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemHost.html#Syncfusion_Maui_Ribbon_SfRibbonItemHost_ItemTemplate).
* **ItemTemplate**: Specifies the `DataTemplate` that displays [Content](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemHost.html#Syncfusion_Maui_Ribbon_SfRibbonItemHost_Content) when `Content` is data and not a view.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGroup Header="Zoom">
    <ribbon:SfRibbonItemHost>
        <Slider Minimum="10"
                Maximum="400"
                Value="100"
                WidthRequest="140" />
    </ribbon:SfRibbonItemHost>

    <ribbon:SfRibbonItemHost Content="{Binding CurrentZoom}">
        <ribbon:SfRibbonItemHost.ItemTemplate>
            <DataTemplate>
                <Label Text="{Binding ., StringFormat='{0}%'}"
                       VerticalOptions="Center" />
            </DataTemplate>
        </ribbon:SfRibbonItemHost.ItemTemplate>
    </ribbon:SfRibbonItemHost>
</ribbon:SfRibbonGroup>

{% endhighlight %}
{% highlight C# %}

SfRibbonItemHost sliderHost = new SfRibbonItemHost
{
    Content = new Slider
    {
        Minimum = 10,
        Maximum = 400,
        Value = 100,
        WidthRequest = 140
    }
};

SfRibbonItemHost zoomHost = new SfRibbonItemHost
{
    ItemTemplate = new DataTemplate(() =>
    {
        Label label = new Label { VerticalOptions = LayoutOptions.Center };
        label.SetBinding(Label.TextProperty, new Binding(".", stringFormat: "{0}%"));
        return label;
    })
};
zoomHost.SetBinding(SfRibbonItemHost.ContentProperty, nameof(ViewModel.CurrentZoom));

{% endhighlight %}
{% endtabs %}

## SfRibbonItemsHost

[`SfRibbonItemsHost`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemsHost.html) arranges several items in rows inside one group, so small items sit together in a compact block instead of each taking a full-height column. It is the way to build the stacked rows seen in the **Font** and **Paragraph** groups of many ribbons.

* **Children**: Contains the controls to arrange. The collection accepts ribbon items, other [`SfRibbonItemsHost`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemsHost.html) objects, and regular .NET MAUI views. In XAML, add the children directly inside the tag.
* **MaxRowCount**: Specifies the maximum number of rows in the Normal layout. The value must be from 1 to 3. The default value is 3.
* **ItemsArrangement**: Specifies how the columns use the available width. [`Start`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonItemsArrangement.html#Syncfusion_Maui_Ribbon_RibbonItemsArrangement_Start) places the columns at the start. [`Fill`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonItemsArrangement.html#Syncfusion_Maui_Ribbon_RibbonItemsArrangement_Fill) divides the full width into equal cells. The default value is `Start`.

To build more than one row, nest [`SfRibbonItemsHost`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemsHost.html) objects. Each inner host is one row. The following example creates a two-row block. The first row has two combo boxes, and the second row has toggle buttons.

{% tabs %}
{% highlight XAML %}

<ribbon:SfRibbonGroup Header="Font">
    <ribbon:SfRibbonItemsHost MaxRowCount="2">
        <ribbon:SfRibbonItemsHost MaxRowCount="1">
            <ribbon:SfRibbonComboBox Width="150"
                                     SelectedIndex="0"
                                     ItemsSource="{Binding FontFamilies}" />
            <ribbon:SfRibbonComboBox Width="70"
                                     SelectedIndex="0"
                                     ItemsSource="{Binding FontSizes}" />
        </ribbon:SfRibbonItemsHost>
        <ribbon:SfRibbonItemsHost MaxRowCount="1">
            <ribbon:SfRibbonToggleButton Text="Bold" Icon="bold.png" />
            <ribbon:SfRibbonToggleButton Text="Italic" Icon="italic.png" />
            <ribbon:SfRibbonToggleButton Text="Underline" Icon="underline.png" />
        </ribbon:SfRibbonItemsHost>
    </ribbon:SfRibbonItemsHost>
</ribbon:SfRibbonGroup>

{% endhighlight %}
{% highlight C# %}

SfRibbonItemsHost fontRow = new SfRibbonItemsHost { MaxRowCount = 1 };
fontRow.Children.Add(new SfRibbonComboBox { Width = 150, SelectedIndex = 0, ItemsSource = viewModel.FontFamilies });
fontRow.Children.Add(new SfRibbonComboBox { Width = 70, SelectedIndex = 0, ItemsSource = viewModel.FontSizes });

SfRibbonItemsHost styleRow = new SfRibbonItemsHost { MaxRowCount = 1 };
styleRow.Children.Add(new SfRibbonToggleButton { Text = "Bold", Icon = "bold.png" });
styleRow.Children.Add(new SfRibbonToggleButton { Text = "Italic", Icon = "italic.png" });
styleRow.Children.Add(new SfRibbonToggleButton { Text = "Underline", Icon = "underline.png" });

SfRibbonItemsHost fontBlock = new SfRibbonItemsHost { MaxRowCount = 2 };
fontBlock.Children.Add(fontRow);
fontBlock.Children.Add(styleRow);

SfRibbonGroup fontGroup = new SfRibbonGroup { Header = "Font" };
fontGroup.Items.Add(fontBlock);

{% endhighlight %}
{% endtabs %}

N> Items inside an [`SfRibbonItemsHost`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemsHost.html) are drawn in the `Medium` size, with the icon beside the text. They do not use the `Large` size mode.

## Desktop and mobile behavior

The same item classes work on every platform, but the ribbon presents them differently.

<table>
<tr>
<th>Feature</th>
<th>Windows and MacCatalyst</th>
<th>Android and iOS</th>
</tr>
<tr>
<td>Presentation</td>
<td>Items appear in the ribbon strip below the tabs.</td>
<td>Items appear as rows in a ribbon sheet.</td>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_ScreenTip" aria-label="View ScreenTip property in API reference">ScreenTip</a></code></td>
<td>Supported.</td>
<td>Not supported.</td>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_DisplayOptions" aria-label="View DisplayOptions property in API reference">DisplayOptions</a></code>, group <code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_Priority" aria-label="View Priority property in API reference">Priority</a></code>, and <code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_OverflowItemDisplayMode" aria-label="View OverflowItemDisplayMode property in API reference">OverflowItemDisplayMode</a></code></td>
<td>Supported.</td>
<td>Not supported.</td>
</tr>
<tr>
<td><code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonSplitButton.html" aria-label="View SfRibbonSplitButton in API reference">SfRibbonSplitButton</a></code> and <code><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonDropDownButton.html" aria-label="View SfRibbonDropDownButton in API reference">SfRibbonDropDownButton</a></code></td>
<td>The flyout opens as a popup.</td>
<td>Shown as full-width rows. The drop-down <code><a  href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuButtonBase.html#Syncfusion_Maui_Ribbon_SfRibbonMenuButtonBase_Content" aria-label="View Content property in API reference">Content</a></code> fills a drill-in page.</td>
</tr>
<tr>
<td><code>Medium</code> size mode</td>
<td>Icon beside the text.</td>
<td>Text only. Use <code>Small</code> to show only the icon.</td>
</tr>
</table>

## See also

* [Gallery in .NET MAUI Ribbon](https://help.syncfusion.com/maui/ribbon/gallery)
* [ScreenTip in .NET MAUI Ribbon](https://help.syncfusion.com/maui/ribbon/screentip)
* [Simplified Layout in .NET MAUI Ribbon](https://help.syncfusion.com/maui/ribbon/layouts)
* [API Reference for .NET MAUI Ribbon](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.html)
