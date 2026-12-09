---
layout: post
title: About Syncfusion® .NET MAUI Ribbon Control | Syncfusion®
description: Learn about the Syncfusion® .NET MAUI Ribbon (SfRibbon) control, its purpose, benefits, common use cases, and key features.
platform: MAUI
control: SfRibbon
documentation: UG
---

# About Syncfusion® .NET MAUI Ribbon Control

The Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon (`SfRibbon`) control is a command bar that organizes application commands into tabs, groups, and galleries. Users find actions by tab and group, and frequently used commands stay visible in the Quick Access Toolbar (QAT). The control works on desktop and mobile platforms, so one command layout can serve users on Windows, Android, and iOS.

## Purpose and benefits

Applications with many features often expose dozens of commands. When those commands sit in flat toolbars or deeply nested menus, users spend time searching for them. The Ribbon control places related commands under a tab and a labeled group. Users scan the tab headers to find a workflow, then scan the groups to find a command.

- **Command discoverability.** Commands appear on the main command bar, not inside nested menus. Users see what the application can do without opening a menu.
- **Structured organization.** Tabs represent workflows, such as Home, Insert, or Review. Groups keep related commands together inside each tab.
- **Faster access to frequent actions.** The Quick Access Toolbar keeps common commands visible on every tab.
- **Consistent experience across platforms.** The Ribbon adjusts its layout to the available space, so the same command structure works on desktop windows and on phone or tablet screens.
- **Keyboard access.** KeyTips show a short key sequence on each command, so users can operate the Ribbon without a pointer.

## Common use cases

- **Document and text editors** place formatting, paragraph, insert, and review commands on separate tabs.
- **Spreadsheet and data analysis tools** group calculation, chart, sort, and data connection commands.
- **Design and diagramming applications** present drawing tools, shape libraries, alignment options, and canvas settings in context.
- **Enterprise and line-of-business applications** show task-specific tabs for records, reports, and approvals, so each role sees the commands it uses.
- **Applications with contextual tools** display a tab only when the user selects a related object, such as an image or table.

## Key features

- **Command organization with tabs and groups.** Commands are arranged in tabs, groups, and galleries. Contextual tab groups appear only when a matching object is selected. Users can change the display options to hide the command area and keep more of the workspace visible.
- **Quick Access Toolbar (QAT).** The QAT sits in a fixed position and shows the commands that users need on every tab. Users can add or remove commands and choose where the QAT appears relative to the Ribbon.
- **Support for multiple command types.** The Ribbon supports buttons, toggle buttons, split buttons, drop-down buttons, combo boxes, check menu items, and gallery items. Each type matches a different kind of action, such as running a command, switching a setting, or choosing from a set of options.
- **Platform-specific Ribbon experiences.** The Ribbon uses a desktop layout on Windows and a touch-oriented layout on Android and iOS. Command sizes, spacing, and the way users open a tab adapt to each platform.
- **Screen tips.** A screen tip shows a command's name and a short description. It appears when the user points at a command, so users can confirm what a command does before they use it.
- **Dropdowns and pop-ups.** Drop-down buttons, galleries, and menus open as pop-ups anchored to their command. Pop-ups keep the main command bar uncluttered while still giving access to extended options.
- **Backstage view.** The backstage area holds file-level actions and settings, such as opening, saving, or changing options. It keeps these actions separate from the editing commands on the tabs.
- **Theming.** The Ribbon uses theme resources to set colors, fonts, and item styles. A high-contrast theme is included for users who need stronger visual separation between elements.
- **Right-to-left (RTL) support.** The Ribbon mirrors its layout for right-to-left languages, including tab order, group arrangement, and command alignment.
- **Custom control hosting.** Ribbon groups and the QAT can host custom views, such as a search field or a zoom slider. This lets an application place a control that is not a standard Ribbon command in the command bar.

## Related controls

- [Toolbar](../Toolbar/Overview.md) for a simpler command bar with a single row of actions.
- [TabView](../TabView/Overview.md) for switching between content panels without a command area.
