---
layout: post
title: Properties of .NET MAUI Markdown Viewer control | Syncfusion®
description: This section explains the properties, events, and methods with Syncfusion® MAUI Markdown Viewer (SfMarkdownViewer) control.
platform: MAUI
control: SfMarkdownViewer
documentation: ug
---

# API Reference for .NET MAUI Markdown Viewer

## Properties

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_Maui_MarkdownViewer_SfMarkdownViewer_Settings" aria-label="View Settings property in API reference">Settings</a></td>
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html" aria-label="View MarkdownStyleSettings type in API reference">MarkdownStyleSettings</a></td>
    <td>Applies the provided <code>style settings</code> to control how the viewer <code>renders markdown</code> visually.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_Maui_MarkdownViewer_SfMarkdownViewer_Source" aria-label="View Source property in API reference">Source</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Renders the supplied <code>markdown</code> and displays its supported elements such as <code>headings</code>, <code>lists</code>, <code>links</code>, <code>tables</code>, and formatted text.</td>
  </tr>

   <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_Maui_MarkdownViewer_SfMarkdownViewer_IsAbbreviationsEnabled" aria-label="View Source property in API reference">IsAbbreviationsEnabled</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.boolean?view=net-11.0" aria-label="View String type in API reference">bool</a></td>
    <td>Enables or disables abbreviation parsing and tooltip rendering for abbreviation definitions in the rendered markdown.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_Maui_MarkdownViewer_SfMarkdownViewer_IsFootnotesEnabled" aria-label="View Source property in API reference">IsFootnotesEnabled</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.boolean?view=net-11.0" aria-label="View String type in API reference">bool</a></td>
    <td>Enables or disables rendering of footnote references as clickable superscripts with preview popups in the rendered markdown.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_Maui_MarkdownViewer_SfMarkdownViewer_IsTextHighlightEnabled" aria-label="View Source property in API reference">IsTextHighlightEnabled</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.boolean?view=net-11.0" aria-label="View String type in API reference">bool</a></td>
    <td>Enables or disables highlighted text rendering for the ==text== and <mark>text</mark> syntax in the rendered markdown.</td>
  </tr>
</table>

## Methods

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_Maui_MarkdownViewer_SfMarkdownViewer_GetHtmlText" aria-label="View GetHtmlText method in API reference">GetHtmlText()</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Generates the current rendered <code>markdown</code> content as an <code>HTML</code> string for reuse elsewhere.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_Maui_MarkdownViewer_SfMarkdownViewer_GetMarkdownText" aria-label="View GetMarkdownText method in API reference">GetMarkdownText()</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Exports the current content back to <code>markdown</code> form so you can read it or persist it.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_Maui_MarkdownViewer_SfMarkdownViewer_GetText" aria-label="View GetText method in API reference">GetText()</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Creates a <code>plain text</code> version of the content with <code>markdown formatting</code> removed.</td>
  </tr>
</table>

## Events

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_Maui_MarkdownViewer_SfMarkdownViewer_HyperlinkClicked" aria-label="View HyperlinkClicked event in API reference">HyperlinkClicked</a></td>
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownHyperlinkClickedEventArgs.html" aria-label="View MarkdownHyperlinkClickedEventArgs type in API reference">EventHandler&lt;MarkdownHyperlinkClickedEventArgs&gt;</a></td>
    <td>Handles taps on embedded <code>links</code> inside the rendered <code>markdown</code> so your app can decide what happens next.</td>
  </tr>
</table>

## MarkdownStyleSettings Properties

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_BodyFontSize" aria-label="View BodyFontSize property in API reference">BodyFontSize</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>font size</code> for the main <code>paragraph/body</code> text in the rendered <code>markdown</code>.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_BodyTextColor" aria-label="View BodyTextColor property in API reference">BodyTextColor</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>text color</code> for the main <code>paragraph/body</code> text in the rendered <code>markdown</code>.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_CssStyleRules" aria-label="View CssStyleRules property in API reference">CssStyleRules</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Adds <code>custom CSS rules</code> that the viewer applies on top of its built-in <code>markdown</code> styling.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_H1Color" aria-label="View H1Color property in API reference">H1Color</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>text color</code> used for <code>H1</code> headings in the rendered <code>markdown</code>.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_H1FontSize" aria-label="View H1FontSize property in API reference">H1FontSize</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>font size</code> used for <code>H1</code> headings in the rendered <code>markdown</code>.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_H2Color" aria-label="View H2Color property in API reference">H2Color</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>text color</code> used for <code>H2</code> headings in the rendered <code>markdown</code>.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_H2FontSize" aria-label="View H2FontSize property in API reference">H2FontSize</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>font size</code> used for <code>H2</code> headings in the rendered <code>markdown</code>.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_H3Color" aria-label="View H3Color property in API reference">H3Color</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>text color</code> used for <code>H3</code> headings in the rendered <code>markdown</code>.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_H3FontSize" aria-label="View H3FontSize property in API reference">H3FontSize</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>font size</code> used for <code>H3</code> headings in the rendered <code>markdown</code>.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_TableBackground" aria-label="View TableBackground property in API reference">TableBackground</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>background color</code> used behind rendered <code>markdown</code> tables.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_TableDataFontSize" aria-label="View TableDataFontSize property in API reference">TableDataFontSize</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>font size</code> used for table <code>cell (body)</code> content in the rendered <code>markdown</code>.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_TableDataTextColor" aria-label="View TableDataTextColor property in API reference">TableDataTextColor</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>text color</code> used for table <code>cell (body)</code> content in the rendered <code>markdown</code>.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_TableHeaderFontSize" aria-label="View TableHeaderFontSize property in API reference">TableHeaderFontSize</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>font size</code> used for table <code>header</code> content in the rendered <code>markdown</code>.</td>
  </tr>

  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_TableHeaderTextColor" aria-label="View TableHeaderTextColor property in API reference">TableHeaderTextColor</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/api/system.string" aria-label="View String type in API reference">string</a></td>
    <td>Controls the <code>text color</code> used for table <code>header</code> content in the rendered <code>markdown</code>.</td>
  </tr>
</table>

## MarkdownStyleSettings Methods

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr valign="top">
    <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_ResetToDefaults" aria-label="View ResetToDefaults method in API reference">ResetToDefaults()</a></td>
    <td><a href="https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/void" aria-label="View Void type in API reference">void</a></td>
    <td>Restores the markdown <code>style settings</code> back to their baseline look so the viewer returns to its standard <code>rendering</code>.</td>
  </tr>
</table>
