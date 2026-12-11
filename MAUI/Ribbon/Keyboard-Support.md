---
layout: post
title: Keyboard Support in .NET MAUI Ribbon | Syncfusion&reg;
description: Learn about keyboard navigation and accessibility support in Syncfusion&reg; .NET MAUI Ribbon (SfRibbon).
platform: MAUI
control: SfRibbon
documentation: ug
keywords: .net maui ribbon, maui ribbon control, sfribbon, keyboard support, keyboard navigation, accessibility
---

# Keyboard Support in .NET MAUI Ribbon (SfRibbon)

Syncfusion<sup>&reg;</sup> .NET MAUI Ribbon (`SfRibbon`) supports keyboard navigation across tab headers, ribbon items, and gallery cells on desktop platforms.

## Navigating the ribbon with the keyboard

When focus is inside the ribbon, the following keys move focus and activate items:

| Key | Action |
| --- | --- |
| `Left` / `Right` | Moves focus between enabled tab headers, items in the selected tab, or gallery cells. |
| `Up` / `Down` | On the tab strip, moves focus into the selected tab's items. On items, moves between the tab strip and items, and opens or closes a menu button's flyout. In a gallery, moves by one visual row. |
| `Home` / `End` | Moves focus to the first or last enabled tab header, item, or gallery cell. |
| `Enter` / `Space` | Selects the focused tab, activates the focused item, or invokes the focused gallery cell. |
| `Escape` | Closes the innermost open element: a key tip, screen tip, gallery focus, menu flyout, tab popup, or backstage. If none is open, releases focus from the ribbon. |

## Backstage keyboard handling

When the backstage is open, the ribbon suspends its own focus and the `Up`, `Down`, `Home`, and `End` keys move the selection between the enabled tabs of the backstage navigation pane. Closing the backstage with `Escape` returns focus to the element that had it before the backstage opened.
