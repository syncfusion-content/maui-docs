---
layout: post
title: Properties of .NET MAUI Ribbon control | Syncfusion®
description: This section explains the properties available in the Syncfusion® .NET MAUI Ribbon (SfRibbon) control.
platform: MAUI
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon properties, sfribbon properties, ribbon layout mode, ribbon backstage, ribbon state.
---

# API Reference for .NET MAUI Ribbon

## Properties

### SfRibbon

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_ActiveLayoutMode" aria-label="View ActiveLayoutMode property in API reference">ActiveLayoutMode</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonLayoutMode.html" aria-label="View RibbonLayoutMode enum in API reference">RibbonLayoutMode</a></td>
<td>Gets or sets the layout in which the ribbon is displayed. Use <code>Normal</code> for the multi-row layout or <code>Simplified</code> for the single-row layout. The value must be one of the layouts allowed by <code>LayoutModeOptions</code>; otherwise, an <code>ArgumentOutOfRangeException</code> is thrown. The default value is <code>Normal</code>. This property is applied on Windows and MacCatalyst only.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_AllowMinimize" aria-label="View AllowMinimize property in API reference">AllowMinimize</a></td>
<td>bool</td>
<td>Determines whether the ribbon can be minimized to show only its tab headers. When <code>true</code>, double-clicking a tab header minimizes or restores the ribbon. Setting it to <code>false</code> restores a minimized ribbon. The default value is <code>false</code>. This property is applied on Windows and MacCatalyst only.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_Backstage" aria-label="View Backstage property in API reference">Backstage</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html" aria-label="View SfRibbonBackstage type in API reference">SfRibbonBackstage</a></td>
<td>Gets or sets the backstage that is displayed as an overlay when <code>IsBackstageOpen</code> is <code>true</code>. Setting it to <code>null</code> while the backstage is open closes it. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_BackstageMenuButtonContent" aria-label="View BackstageMenuButtonContent property in API reference">BackstageMenuButtonContent</a></td>
<td>string</td>
<td>Gets or sets the text displayed in the backstage menu button. When it is <code>null</code>, the localized default text is displayed. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_ContextualTabGroups" aria-label="View ContextualTabGroups property in API reference">ContextualTabGroups</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonContextualTabGroup.html" aria-label="View ObservableCollection&lt;SfRibbonContextualTabGroup&gt; type in API reference">ObservableCollection&lt;SfRibbonContextualTabGroup&gt;</a></td>
<td>Gets the collection of contextual tab groups. The tabs of each visible group are displayed after the tabs in <code>Tabs</code>, in the order of the groups. A <code>null</code> group, a duplicate group, or a group that already belongs to another ribbon cannot be added.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_IsBackstageOpen" aria-label="View IsBackstageOpen property in API reference">IsBackstageOpen</a></td>
<td>bool</td>
<td>Determines whether the backstage is open. It takes effect only when <code>Backstage</code> is set. The default value is <code>false</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_IsMinimized" aria-label="View IsMinimized property in API reference">IsMinimized</a></td>
<td>bool</td>
<td>Determines whether the ribbon is minimized to show only its tab headers. It takes effect only when <code>AllowMinimize</code> is <code>true</code>. While the ribbon is minimized, selecting a tab displays its groups in a popup. The default value is <code>false</code>. This property is applied on Windows and MacCatalyst only.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_LayoutModeOptions" aria-label="View LayoutModeOptions property in API reference">LayoutModeOptions</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonLayoutModeOptions.html" aria-label="View RibbonLayoutModeOptions enum in API reference">RibbonLayoutModeOptions</a></td>
<td>Gets or sets the layouts that the ribbon can use. Use <code>Normal</code>, <code>Simplified</code>, or a combination of both. The value must contain at least one layout. When the active layout is no longer allowed, the remaining layout becomes active. The default value is <code>Normal | Simplified</code>. This property is applied on Windows and MacCatalyst only.</td>
</tr>

<tr>
<td>PersistenceId</td>
<td>string</td>
<td>Gets or sets the identifier that scopes the key of the default state store. It applies only when <code>StateStore</code> is <code>null</code>. Ribbons in the same app must use different values; otherwise, they share and overwrite one saved state. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_QuickAccessToolbar" aria-label="View QuickAccessToolbar property in API reference">QuickAccessToolbar</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html" aria-label="View SfRibbonQuickAccessToolbar type in API reference">SfRibbonQuickAccessToolbar</a></td>
<td>Gets or sets the quick access toolbar, which holds copies of the ribbon items pinned for one-click access. Setting it to <code>null</code> throws an <code>ArgumentNullException</code>. By default, the ribbon has a quick access toolbar with no items. This property is supported on Windows and MacCatalyst only.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_RightPane" aria-label="View RightPane property in API reference">RightPane</a></td>
<td>View</td>
<td>Gets or sets the custom content displayed at the end of the tab header row, such as Undo and Redo buttons. The content is displayed for every tab. The default value is <code>null</code>. This property is supported on Windows and MacCatalyst only.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_SelectedIndex" aria-label="View SelectedIndex property in API reference">SelectedIndex</a></td>
<td>int</td>
<td>Gets or sets the zero-based index of the selected tab. The index counts the tabs of visible contextual groups. The value is -1 until the ribbon is loaded and when the ribbon has no tabs. An index outside the range of the displayed tabs is ignored. The default value is -1.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_SelectedTab" aria-label="View SelectedTab property in API reference">SelectedTab</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonTab.html" aria-label="View SfRibbonTab type in API reference">SfRibbonTab</a></td>
<td>Gets or sets the selected tab. It is kept in sync with <code>SelectedIndex</code>. A tab that is not displayed in the ribbon is ignored. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_ShowBackstageMenuButton" aria-label="View ShowBackstageMenuButton property in API reference">ShowBackstageMenuButton</a></td>
<td>bool</td>
<td>Determines whether the backstage menu button is displayed. The button is displayed only when <code>Backstage</code> is set. The default value is <code>true</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_StateStore" aria-label="View StateStore property in API reference">StateStore</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.IRibbonStateStore.html" aria-label="View IRibbonStateStore type in API reference">IRibbonStateStore</a></td>
<td>Gets or sets the store used to load and save the customization state of the ribbon. When it is <code>null</code>, a store that uses the application preferences is used. The state is loaded once, when the ribbon is loaded. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html#Syncfusion_Maui_Ribbon_SfRibbon_Tabs" aria-label="View Tabs property in API reference">Tabs</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonTab.html" aria-label="View ObservableCollection&lt;SfRibbonTab&gt; type in API reference">ObservableCollection&lt;SfRibbonTab&gt;</a></td>
<td>Gets the collection of tabs in the ribbon. A <code>null</code> tab, a duplicate tab, or a tab that already belongs to another ribbon cannot be added.</td>
</tr>

</table>

### SfRibbonElement

<code>SfRibbonElement</code> is the base class of the elements in the ribbon, such as tabs, groups, items, menu items, and backstage items, so the following property is available on all of them.

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td>S</td>
<td>t</td>
<td>a</td>
</tr>

<tr>
<td>s</td>
<td>t</td>
<td>r</td>
</tr>

<tr>
<td>G</td>
<td>e</td>
<td>t</td>
</tr>

</table>

### SfRibbonTab

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonTab.html#Syncfusion_Maui_Ribbon_SfRibbonTab_Header" aria-label="View Header property in API reference">Header</a></td>
<td>object</td>
<td>Gets or sets the header of the tab. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonTab.html#Syncfusion_Maui_Ribbon_SfRibbonTab_IsEnabled" aria-label="View IsEnabled property in API reference">IsEnabled</a></td>
<td>bool</td>
<td>Determines whether the tab can be selected by the user. A disabled tab cannot be selected with the pointer or keyboard, but it can still be selected in code through <code>SelectedTab</code> or <code>SelectedIndex</code>. The default value is <code>true</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonTab.html#Syncfusion_Maui_Ribbon_SfRibbonTab_Items" aria-label="View Items property in API reference">Items</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html" aria-label="View ObservableCollection&lt;SfRibbonGroup&gt; type in API reference">ObservableCollection&lt;SfRibbonGroup&gt;</a></td>
<td>Gets the collection of groups displayed when the tab is selected. A <code>null</code> group, a duplicate group, or a group that already belongs to another tab cannot be added.</td>
</tr>

</table>

### SfRibbonGroup

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_Header" aria-label="View Header property in API reference">Header</a></td>
<td>object</td>
<td>Gets or sets the header of the group. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_Items" aria-label="View Items property in API reference">Items</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html" aria-label="View ObservableCollection&lt;SfRibbonItemBase&gt; type in API reference">ObservableCollection&lt;SfRibbonItemBase&gt;</a></td>
<td>Gets the collection of items in the group. Only <code>SfRibbonItemBase</code> instances can be added. A <code>null</code> item, a duplicate item, or an item that already belongs to another group cannot be added. To place any other control in a group, wrap it in an <code>SfRibbonItemHost</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_OverflowItemDisplayMode" aria-label="View OverflowItemDisplayMode property in API reference">OverflowItemDisplayMode</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonOverflowMode.html" aria-label="View RibbonOverflowMode enum in API reference">RibbonOverflowMode</a></td>
<td>Gets or sets where the overflow items of the group are displayed in the Simplified layout. Use <code>TabLevel</code> to list them in the overflow flyout of the tab, or <code>GroupLevel</code> to list them in an overflow flyout of the group. The default value is <code>TabLevel</code>. This property is supported on Windows and MacCatalyst only.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_Priority" aria-label="View Priority property in API reference">Priority</a></td>
<td>int?</td>
<td>Gets or sets the resize priority of the group. Groups without a priority collapse first, from the end of the tab toward the start. Groups with a priority then collapse from the lowest value to the highest, and groups with equal values collapse from the end of the tab toward the start. Groups expand in the reverse order. A value of <code>null</code> means no priority, which is different from a priority of 0. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGroup.html#Syncfusion_Maui_Ribbon_SfRibbonGroup_ShowLauncherButton" aria-label="View ShowLauncherButton property in API reference">ShowLauncherButton</a></td>
<td>bool</td>
<td>Determines whether the launcher button of the group is displayed. The default value is <code>true</code>.</td>
</tr>

</table>

### SfRibbonContextualTabGroup

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonContextualTabGroup.html#Syncfusion_Maui_Ribbon_SfRibbonContextualTabGroup_Background" aria-label="View Background property in API reference">Background</a></td>
<td>Color</td>
<td>Gets or sets the background color of the tab headers in the group. When it is <code>null</code>, the color is taken from the theme. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonContextualTabGroup.html#Syncfusion_Maui_Ribbon_SfRibbonContextualTabGroup_Header" aria-label="View Header property in API reference">Header</a></td>
<td>string</td>
<td>Gets or sets the header text of the group. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonContextualTabGroup.html#Syncfusion_Maui_Ribbon_SfRibbonContextualTabGroup_IsVisible" aria-label="View IsVisible property in API reference">IsVisible</a></td>
<td>bool</td>
<td>Determines whether the tabs of the group are displayed. When the group of the selected tab is hidden, the previously selected tab is selected again if it is still available and enabled; otherwise, the first enabled tab of the ribbon is selected. The default value is <code>true</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonContextualTabGroup.html#Syncfusion_Maui_Ribbon_SfRibbonContextualTabGroup_SelectFirstTabOnVisible" aria-label="View SelectFirstTabOnVisible property in API reference">SelectFirstTabOnVisible</a></td>
<td>bool</td>
<td>Determines whether the first tab of the group is selected when the group becomes visible. The first tab is selected only when the group becomes visible after it is added to the ribbon, not when a visible group is added. The default value is <code>true</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonContextualTabGroup.html#Syncfusion_Maui_Ribbon_SfRibbonContextualTabGroup_Tabs" aria-label="View Tabs property in API reference">Tabs</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonTab.html" aria-label="View ObservableCollection&lt;SfRibbonTab&gt; type in API reference">ObservableCollection&lt;SfRibbonTab&gt;</a></td>
<td>Gets the collection of tabs in the group. A <code>null</code> tab, a duplicate tab, or a tab that already belongs to another parent cannot be added.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonContextualTabGroup.html#Syncfusion_Maui_Ribbon_SfRibbonContextualTabGroup_TextColor" aria-label="View TextColor property in API reference">TextColor</a></td>
<td>Color</td>
<td>Gets or sets the text color of the tab headers in the group. When it is <code>null</code>, the color is taken from the theme. The default value is <code>null</code>.</td>
</tr>

</table>

### SfRibbonItemBase

<code>SfRibbonItemBase</code> is the base class of the ribbon items, such as <code>SfRibbonButton</code>, <code>SfRibbonToggleButton</code>, <code>SfRibbonDropDownButton</code>, <code>SfRibbonSplitButton</code>, <code>SfRibbonComboBox</code>, <code>SfRibbonGallery</code>, and <code>SfRibbonItemHost</code>. The following properties are available on these items.

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_DisplayOptions" aria-label="View DisplayOptions property in API reference">DisplayOptions</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonDisplayOptions.html" aria-label="View RibbonDisplayOptions enum in API reference">RibbonDisplayOptions</a></td>
<td>Gets or sets the layouts in which the item is displayed. The Normal layout always displays the item. Without <code>Simplified</code>, the item is not displayed in the Simplified layout. With <code>Overflow</code>, the item is displayed in the overflow flyout. The default value is <code>Simplified</code>. This property is supported on Windows and MacCatalyst only.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_Icon" aria-label="View Icon property in API reference">Icon</a></td>
<td>ImageSource</td>
<td>Gets or sets the icon displayed in the item. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_IsEnabled" aria-label="View IsEnabled property in API reference">IsEnabled</a></td>
<td>bool</td>
<td>Determines whether the item is enabled. A disabled item cannot be invoked by pointer, keyboard, key tip, or automation. The default value is <code>true</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_ScreenTip" aria-label="View ScreenTip property in API reference">ScreenTip</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html" aria-label="View SfRibbonScreenTip type in API reference">SfRibbonScreenTip</a></td>
<td>Gets or sets the screen tip displayed after the pointer rests on the item for about one second. When it is <code>null</code>, no screen tip is displayed. The default value is <code>null</code>. This property is supported on Windows and MacCatalyst only.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html#Syncfusion_Maui_Ribbon_SfRibbonItemBase_Text" aria-label="View Text property in API reference">Text</a></td>
<td>string</td>
<td>Gets or sets the text displayed in the item. For an <code>SfRibbonComboBox</code>, the value is the text that the user typed or selected. The default value is <code>null</code>.</td>
</tr>

</table>

### SfRibbonResizableItem

<code>SfRibbonResizableItem</code> is the base class of the items that can be resized, such as <code>SfRibbonButton</code>, <code>SfRibbonToggleButton</code>, <code>SfRibbonDropDownButton</code>, <code>SfRibbonSplitButton</code>, and <code>SfRibbonGallery</code>.

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonResizableItem.html#Syncfusion_Maui_Ribbon_SfRibbonResizableItem_ActiveSizeMode" aria-label="View ActiveSizeMode property in API reference">ActiveSizeMode</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonItemSizeMode.html" aria-label="View RibbonItemSizeMode enum in API reference">RibbonItemSizeMode</a></td>
<td>Gets the size mode in which the item is currently displayed. The value is set by the ribbon layout, and it is always one of the <code>AllowedSizeModes</code>. The default value is <code>Large</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonResizableItem.html#Syncfusion_Maui_Ribbon_SfRibbonResizableItem_AllowedSizeModes" aria-label="View AllowedSizeModes property in API reference">AllowedSizeModes</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonItemSizeModes.html" aria-label="View RibbonItemSizeModes enum in API reference">RibbonItemSizeModes</a></td>
<td>Gets or sets the size modes that the item can take. The item is never displayed in a size mode outside this set, and the value must contain at least one size mode. The Simplified layout does not use the <code>Large</code> size mode. The default value is <code>Small | Medium | Large</code>.</td>
</tr>

</table>

### SfRibbonToggleButton

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td>I</td>
<td>s</td>
<td>C</td>
</tr>

<tr>
<td>b</td>
<td>o</td>
<td>o</td>
</tr>

<tr>
<td>D</td>
<td>e</td>
<td>t</td>
</tr>

</table>

### SfRibbonDropDownButton and SfRibbonSplitButton

The following properties are available on <code>SfRibbonDropDownButton</code> and <code>SfRibbonSplitButton</code>.

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuButtonBase.html#Syncfusion_Maui_Ribbon_SfRibbonMenuButtonBase_Content" aria-label="View Content property in API reference">Content</a></td>
<td>View</td>
<td>Gets or sets the custom view displayed in the flyout instead of the <code>MenuItems</code>. When it is <code>null</code>, the flyout displays the <code>MenuItems</code>. On Android and iOS, the content fills a drill-in page. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuButtonBase.html#Syncfusion_Maui_Ribbon_SfRibbonMenuButtonBase_IsFlyoutOpen" aria-label="View IsFlyoutOpen property in API reference">IsFlyoutOpen</a></td>
<td>bool</td>
<td>Determines whether the flyout of the button is open. The default value is <code>false</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuButtonBase.html#Syncfusion_Maui_Ribbon_SfRibbonMenuButtonBase_MenuItems" aria-label="View MenuItems property in API reference">MenuItems</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html" aria-label="View ObservableCollection&lt;SfRibbonMenuItem&gt; type in API reference">ObservableCollection&lt;SfRibbonMenuItem&gt;</a></td>
<td>Gets the collection of menu items displayed in the flyout. A <code>null</code> item, a duplicate item, or an item that already belongs to another parent cannot be added.</td>
</tr>

</table>

### SfRibbonMenuItem

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html#Syncfusion_Maui_Ribbon_SfRibbonMenuItem_Icon" aria-label="View Icon property in API reference">Icon</a></td>
<td>ImageSource</td>
<td>Gets or sets the icon displayed in the menu item. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html#Syncfusion_Maui_Ribbon_SfRibbonMenuItem_IsEnabled" aria-label="View IsEnabled property in API reference">IsEnabled</a></td>
<td>bool</td>
<td>Determines whether the menu item is enabled. A disabled menu item cannot be clicked. The default value is <code>true</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html#Syncfusion_Maui_Ribbon_SfRibbonMenuItem_Items" aria-label="View Items property in API reference">Items</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html" aria-label="View ObservableCollection&lt;SfRibbonMenuItem&gt; type in API reference">ObservableCollection&lt;SfRibbonMenuItem&gt;</a></td>
<td>Gets the collection of menu items nested in the menu item. A <code>null</code> item, a duplicate item, or an item that already belongs to another parent cannot be added.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html#Syncfusion_Maui_Ribbon_SfRibbonMenuItem_Text" aria-label="View Text property in API reference">Text</a></td>
<td>string</td>
<td>Gets or sets the text displayed in the menu item. The default value is <code>null</code>.</td>
</tr>

</table>

### SfRibbonComboBox

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonComboBox.html#Syncfusion_Maui_Ribbon_SfRibbonComboBox_Header" aria-label="View Header property in API reference">Header</a></td>
<td>string</td>
<td>Gets or sets the header text displayed with the combo box. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonComboBox.html#Syncfusion_Maui_Ribbon_SfRibbonComboBox_IsEditable" aria-label="View IsEditable property in API reference">IsEditable</a></td>
<td>bool</td>
<td>Determines whether users can type text in the combo box. The typed text is available through <code>Text</code>. The default value is <code>false</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonComboBox.html#Syncfusion_Maui_Ribbon_SfRibbonComboBox_ItemsSource" aria-label="View ItemsSource property in API reference">ItemsSource</a></td>
<td>IEnumerable</td>
<td>Gets or sets the collection of items displayed in the combo box. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonComboBox.html#Syncfusion_Maui_Ribbon_SfRibbonComboBox_SelectedIndex" aria-label="View SelectedIndex property in API reference">SelectedIndex</a></td>
<td>int</td>
<td>Gets or sets the zero-based index of the selected item. A value of -1 indicates that no item is selected. The default value is -1.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonComboBox.html#Syncfusion_Maui_Ribbon_SfRibbonComboBox_Width" aria-label="View Width property in API reference">Width</a></td>
<td>double</td>
<td>Gets or sets the width of the combo box in device-independent units. When the value is -1, the combo box is sized to its content. The default value is -1.</td>
</tr>

</table>

### SfRibbonGallery

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_IsExpanded" aria-label="View IsExpanded property in API reference">IsExpanded</a></td>
<td>bool</td>
<td>Determines whether the popup that displays all items of the gallery is open. The default value is <code>false</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemHeight" aria-label="View ItemHeight property in API reference">ItemHeight</a></td>
<td>double</td>
<td>Gets or sets the height of each item in device-independent units. The value must be greater than zero and finite. The default value is 28.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_Items" aria-label="View Items property in API reference">Items</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html" aria-label="View ObservableCollection&lt;SfRibbonGalleryItem&gt; type in API reference">ObservableCollection&lt;SfRibbonGalleryItem&gt;</a></td>
<td>Gets the collection of items declared as children of the gallery. The items are displayed only when <code>ItemsSource</code> is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemsSource" aria-label="View ItemsSource property in API reference">ItemsSource</a></td>
<td>IEnumerable</td>
<td>Gets or sets the collection of data displayed in the gallery. When it is set, the data is displayed with <code>ItemTemplate</code> instead of <code>Items</code>. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemTemplate" aria-label="View ItemTemplate property in API reference">ItemTemplate</a></td>
<td>DataTemplate</td>
<td>Gets or sets the template used to display each data item of <code>ItemsSource</code>. When it is <code>null</code>, the text of each data item is displayed. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_ItemWidth" aria-label="View ItemWidth property in API reference">ItemWidth</a></td>
<td>double</td>
<td>Gets or sets the width of each item in device-independent units. The value must be greater than zero and finite. The default value is 88.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_MaxColumnCount" aria-label="View MaxColumnCount property in API reference">MaxColumnCount</a></td>
<td>int</td>
<td>Gets or sets the maximum number of columns displayed in the inline grid of the gallery. The value must be at least 1. The default value is 5.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_SelectedItem" aria-label="View SelectedItem property in API reference">SelectedItem</a></td>
<td>object</td>
<td>Gets or sets the selected item. The value is an <code>SfRibbonGalleryItem</code>, or a data item from <code>ItemsSource</code>. A value of <code>null</code> indicates that no item is selected. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_SelectedItemBackground" aria-label="View SelectedItemBackground property in API reference">SelectedItemBackground</a></td>
<td>Color</td>
<td>Gets or sets the background color of the selected item. When it is <code>null</code>, the color is taken from the theme. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGallery.html#Syncfusion_Maui_Ribbon_SfRibbonGallery_SelectedItemTextColor" aria-label="View SelectedItemTextColor property in API reference">SelectedItemTextColor</a></td>
<td>Color</td>
<td>Gets or sets the text color of the selected item. When it is <code>null</code>, the color is taken from the theme. The default value is <code>null</code>.</td>
</tr>

</table>

### SfRibbonGalleryItem

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html#Syncfusion_Maui_Ribbon_SfRibbonGalleryItem_Background" aria-label="View Background property in API reference">Background</a></td>
<td>Color</td>
<td>Gets or sets the background color of the item when it is not selected. When it is <code>null</code>, the color is taken from the theme. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html#Syncfusion_Maui_Ribbon_SfRibbonGalleryItem_GroupName" aria-label="View GroupName property in API reference">GroupName</a></td>
<td>string</td>
<td>Gets or sets the name of the group under which the item is listed in the popup. A <code>null</code> value is treated as an empty string. The default value is an empty string.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html#Syncfusion_Maui_Ribbon_SfRibbonGalleryItem_Icon" aria-label="View Icon property in API reference">Icon</a></td>
<td>ImageSource</td>
<td>Gets or sets the icon displayed in the item. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html#Syncfusion_Maui_Ribbon_SfRibbonGalleryItem_IsEnabled" aria-label="View IsEnabled property in API reference">IsEnabled</a></td>
<td>bool</td>
<td>Determines whether the item can be invoked. A disabled item cannot be selected by the user. The default value is <code>true</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html#Syncfusion_Maui_Ribbon_SfRibbonGalleryItem_IsSelected" aria-label="View IsSelected property in API reference">IsSelected</a></td>
<td>bool</td>
<td>Determines whether the item is selected in its gallery. Setting it to <code>true</code> selects the item in the gallery, and setting it to <code>false</code> on the selected item clears the selection. The default value is <code>false</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html#Syncfusion_Maui_Ribbon_SfRibbonGalleryItem_SelectsOnInvoked" aria-label="View SelectsOnInvoked property in API reference">SelectsOnInvoked</a></td>
<td>bool</td>
<td>Determines whether the item is selected when it is invoked. When it is <code>false</code>, the item can be invoked but is never selected. The default value is <code>true</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html#Syncfusion_Maui_Ribbon_SfRibbonGalleryItem_Text" aria-label="View Text property in API reference">Text</a></td>
<td>string</td>
<td>Gets or sets the text displayed in the item. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonGalleryItem.html#Syncfusion_Maui_Ribbon_SfRibbonGalleryItem_TextColor" aria-label="View TextColor property in API reference">TextColor</a></td>
<td>Color</td>
<td>Gets or sets the text color of the item when it is not selected. When it is <code>null</code>, the color is taken from the theme. The default value is <code>null</code>.</td>
</tr>

</table>

### SfRibbonItemHost

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemHost.html#Syncfusion_Maui_Ribbon_SfRibbonItemHost_Content" aria-label="View Content property in API reference">Content</a></td>
<td>object</td>
<td>Gets or sets the content hosted in the item. The value can be a view, or data that is displayed with <code>ItemTemplate</code>. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemHost.html#Syncfusion_Maui_Ribbon_SfRibbonItemHost_ItemTemplate" aria-label="View ItemTemplate property in API reference">ItemTemplate</a></td>
<td>DataTemplate</td>
<td>Gets or sets the template used to display the <code>Content</code>. The default value is <code>null</code>.</td>
</tr>

</table>

### SfRibbonItemsHost

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemsHost.html#Syncfusion_Maui_Ribbon_SfRibbonItemsHost_Children" aria-label="View Children property in API reference">Children</a></td>
<td>ObservableCollection&lt;BindableObject&gt;</td>
<td>Gets the collection of controls arranged in the items host.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemsHost.html#Syncfusion_Maui_Ribbon_SfRibbonItemsHost_ItemsArrangement" aria-label="View ItemsArrangement property in API reference">ItemsArrangement</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonItemsArrangement.html" aria-label="View RibbonItemsArrangement enum in API reference">RibbonItemsArrangement</a></td>
<td>Gets or sets how the columns use the available width. <code>Start</code> places the columns at the start of the available width, and <code>Fill</code> divides the full width into equal cells. The default value is <code>Start</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemsHost.html#Syncfusion_Maui_Ribbon_SfRibbonItemsHost_MaxRowCount" aria-label="View MaxRowCount property in API reference">MaxRowCount</a></td>
<td>int</td>
<td>Gets or sets the maximum number of rows in the Normal layout. The value must be from 1 to 3. The default value is 3.</td>
</tr>

</table>

### SfRibbonScreenTip

The screen tip is supported on Windows and MacCatalyst only.

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html#Syncfusion_Maui_Ribbon_SfRibbonScreenTip_Text" aria-label="View Text property in API reference">Text</a></td>
<td>string</td>
<td>Gets or sets the text displayed in the screen tip. A <code>null</code> value is treated as an empty string. The text is also used as the help text of the item for assistive technologies. The default value is an empty string.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html#Syncfusion_Maui_Ribbon_SfRibbonScreenTip_TextTemplate" aria-label="View TextTemplate property in API reference">TextTemplate</a></td>
<td>DataTemplate</td>
<td>Gets or sets the template used to display the <code>Text</code>. The binding context of the template is the <code>Text</code> value. When it is <code>null</code>, the text is displayed as plain text. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html#Syncfusion_Maui_Ribbon_SfRibbonScreenTip_Title" aria-label="View Title property in API reference">Title</a></td>
<td>string</td>
<td>Gets or sets the title displayed in the screen tip. A <code>null</code> value is treated as an empty string. The default value is an empty string.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonScreenTip.html#Syncfusion_Maui_Ribbon_SfRibbonScreenTip_TitleTemplate" aria-label="View TitleTemplate property in API reference">TitleTemplate</a></td>
<td>DataTemplate</td>
<td>Gets or sets the template used to display the <code>Title</code>. The binding context of the template is the <code>Title</code> value. When it is <code>null</code>, the title is displayed as bold text. The default value is <code>null</code>.</td>
</tr>

</table>

### SfRibbonQuickAccessToolbar

The quick access toolbar is supported on Windows and MacCatalyst only.

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html#Syncfusion_Maui_Ribbon_SfRibbonQuickAccessToolbar_Items" aria-label="View Items property in API reference">Items</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonItemBase.html" aria-label="View ObservableCollection&lt;SfRibbonItemBase&gt; type in API reference">ObservableCollection&lt;SfRibbonItemBase&gt;</a></td>
<td>Gets the collection of items pinned to the toolbar, in toolbar order. Use the <code>Pin</code> and <code>Unpin</code> methods to pin and unpin copies of ribbon items. Items without a <code>StateKey</code> are kept when the saved state is restored.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html#Syncfusion_Maui_Ribbon_SfRibbonQuickAccessToolbar_MenuItems" aria-label="View MenuItems property in API reference">MenuItems</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonMenuItem.html" aria-label="View ObservableCollection&lt;SfRibbonMenuItem&gt; type in API reference">ObservableCollection&lt;SfRibbonMenuItem&gt;</a></td>
<td>Gets the collection of additional menu items displayed in the customize menu. The menu items are displayed after the entries for the pinnable ribbon items, and before the More Commands entry.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html#Syncfusion_Maui_Ribbon_SfRibbonQuickAccessToolbar_Position" aria-label="View Position property in API reference">Position</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonQatPosition.html" aria-label="View RibbonQatPosition enum in API reference">RibbonQatPosition</a></td>
<td>Gets or sets the position of the toolbar. Use <code>AboveRibbon</code>, <code>BelowRibbon</code>, or <code>Hide</code>. <code>Hide</code> hides the toolbar and keeps its items. A toolbar without items is not displayed. The default value is <code>AboveRibbon</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html#Syncfusion_Maui_Ribbon_SfRibbonQuickAccessToolbar_ShowCommandLabels" aria-label="View ShowCommandLabels property in API reference">ShowCommandLabels</a></td>
<td>bool</td>
<td>Determines whether the items of the toolbar display their text beside the icon. The default value is <code>false</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonQuickAccessToolbar.html#Syncfusion_Maui_Ribbon_SfRibbonQuickAccessToolbar_ShowMoreCommands" aria-label="View ShowMoreCommands property in API reference">ShowMoreCommands</a></td>
<td>bool</td>
<td>Determines whether the customize menu displays the More Commands entry. The default value is <code>true</code>.</td>
</tr>

</table>

### SfRibbonBackstage

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html#Syncfusion_Maui_Ribbon_SfRibbonBackstage_FooterItems" aria-label="View FooterItems property in API reference">FooterItems</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageItem.html" aria-label="View ObservableCollection&lt;SfRibbonBackstageItem&gt; type in API reference">ObservableCollection&lt;SfRibbonBackstageItem&gt;</a></td>
<td>Gets the collection of items displayed at the bottom of the navigation pane. The collection does not accept tab items.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html#Syncfusion_Maui_Ribbon_SfRibbonBackstage_Items" aria-label="View Items property in API reference">Items</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageItem.html" aria-label="View ObservableCollection&lt;SfRibbonBackstageItem&gt; type in API reference">ObservableCollection&lt;SfRibbonBackstageItem&gt;</a></td>
<td>Gets the collection of items displayed in the navigation pane. The collection accepts tab items and button items.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html#Syncfusion_Maui_Ribbon_SfRibbonBackstage_SelectedItem" aria-label="View SelectedItem property in API reference">SelectedItem</a></td>
<td>object</td>
<td>Gets or sets the selected item in the navigation pane. Only an enabled <code>SfRibbonBackstageTabItem</code> in <code>Items</code> can be selected. When the backstage opens, the first enabled tab item is selected. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html#Syncfusion_Maui_Ribbon_SfRibbonBackstage_ShowBackButton" aria-label="View ShowBackButton property in API reference">ShowBackButton</a></td>
<td>bool</td>
<td>Determines whether the back button is displayed above the navigation pane. The default value is <code>true</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstage.html#Syncfusion_Maui_Ribbon_SfRibbonBackstage_Target" aria-label="View Target property in API reference">Target</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbon.html" aria-label="View SfRibbon type in API reference">SfRibbon</a></td>
<td>Gets or sets the ribbon that displays the backstage. This property is set automatically when the backstage is assigned to the <code>Backstage</code> property of the ribbon. The default value is <code>null</code>.</td>
</tr>

</table>

### SfRibbonBackstageTabItem

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageTabItem.html#Syncfusion_Maui_Ribbon_SfRibbonBackstageTabItem_Content" aria-label="View Content property in API reference">Content</a></td>
<td>View</td>
<td>Gets or sets the content displayed in the content area of the backstage when the tab item is selected. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageTabItem.html#Syncfusion_Maui_Ribbon_SfRibbonBackstageTabItem_Icon" aria-label="View Icon property in API reference">Icon</a></td>
<td>ImageSource</td>
<td>Gets or sets the icon displayed in the tab item. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageTabItem.html#Syncfusion_Maui_Ribbon_SfRibbonBackstageTabItem_IsEnabled" aria-label="View IsEnabled property in API reference">IsEnabled</a></td>
<td>bool</td>
<td>Determines whether the tab item is enabled. A disabled tab item cannot be selected. The default value is <code>true</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageTabItem.html#Syncfusion_Maui_Ribbon_SfRibbonBackstageTabItem_Text" aria-label="View Text property in API reference">Text</a></td>
<td>string</td>
<td>Gets or sets the text displayed in the tab item. The default value is <code>null</code>.</td>
</tr>

</table>

### SfRibbonBackstageButtonItem

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageButtonItem.html#Syncfusion_Maui_Ribbon_SfRibbonBackstageButtonItem_CloseOnClick" aria-label="View CloseOnClick property in API reference">CloseOnClick</a></td>
<td>bool</td>
<td>Determines whether the backstage closes after the button item is clicked. The default value is <code>true</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageButtonItem.html#Syncfusion_Maui_Ribbon_SfRibbonBackstageButtonItem_Icon" aria-label="View Icon property in API reference">Icon</a></td>
<td>ImageSource</td>
<td>Gets or sets the icon displayed in the button item. The default value is <code>null</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageButtonItem.html#Syncfusion_Maui_Ribbon_SfRibbonBackstageButtonItem_IsEnabled" aria-label="View IsEnabled property in API reference">IsEnabled</a></td>
<td>bool</td>
<td>Determines whether the button item is enabled. A disabled item cannot be clicked. The default value is <code>true</code>.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.SfRibbonBackstageButtonItem.html#Syncfusion_Maui_Ribbon_SfRibbonBackstageButtonItem_Text" aria-label="View Text property in API reference">Text</a></td>
<td>string</td>
<td>Gets or sets the text displayed in the button item. The default value is <code>null</code>.</td>
</tr>

</table>

### RibbonState

<code>RibbonState</code> holds the customization state returned by <code>ExportState</code> and applied by <code>ImportState</code>. All of its properties are read-only.

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonState.html#Syncfusion_Maui_Ribbon_RibbonState_ActiveLayoutMode" aria-label="View ActiveLayoutMode property in API reference">ActiveLayoutMode</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonLayoutMode.html" aria-label="View RibbonLayoutMode enum in API reference">RibbonLayoutMode</a></td>
<td>Gets the layout mode that was active when the state was captured.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonState.html#Syncfusion_Maui_Ribbon_RibbonState_IsMinimized" aria-label="View IsMinimized property in API reference">IsMinimized</a></td>
<td>bool</td>
<td>Gets a value indicating whether the ribbon was minimized when the state was captured.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonState.html#Syncfusion_Maui_Ribbon_RibbonState_PinnedItemKeys" aria-label="View PinnedItemKeys property in API reference">PinnedItemKeys</a></td>
<td>IReadOnlyList&lt;string&gt;</td>
<td>Gets the state keys of the items pinned to the quick access toolbar, in toolbar order.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonState.html#Syncfusion_Maui_Ribbon_RibbonState_QatPosition" aria-label="View QatPosition property in API reference">QatPosition</a></td>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonQatPosition.html" aria-label="View RibbonQatPosition enum in API reference">RibbonQatPosition</a></td>
<td>Gets the position of the quick access toolbar when the state was captured.</td>
</tr>

<tr>
<td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Ribbon.RibbonState.html#Syncfusion_Maui_Ribbon_RibbonState_ShowCommandLabels" aria-label="View ShowCommandLabels property in API reference">ShowCommandLabels</a></td>
<td>bool</td>
<td>Gets a value indicating whether the quick access toolbar showed command labels when the state was captured.</td>
</tr>

</table>
