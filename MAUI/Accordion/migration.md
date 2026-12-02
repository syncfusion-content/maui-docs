---
layout: post
title: Migrate from Xamarin to .NET MAUI Accordion | Syncfusion® 
description: Learn here all about Migrating from Syncfusion® Xamarin Accordion to Syncfusion® .NET MAUI Accordion control and more.
platform: MAUI
control: SfAccordion
documentation: ug
---

# Migrate from Xamarin.Forms Accordion to .NET MAUI Accordion

To make migration easier from Xamarin.Forms Accordion to .NET MAUI Accordion, we kept most of the APIs from Xamarin Accordion in MAUI Accordion. However, to maintain the consistency of API naming in MAUI Accordion, we renamed some of the APIs. This guide applies to migrating from Xamarin Accordion v5.0+ to MAUI Accordion v1.0+. The APIs that have been changed in MAUI Accordion from Xamarin Accordion are detailed as follows.

## Namespaces

<table>
<tr>
<th>Xamarin Accordion </th>
<th>.NET MAUI Accordion</th></tr>
<tr>
<td>Syncfusion.XForms.Accordion</td>
<td>Syncfusion.Maui.Accordion</td></tr>
</table>

## Properties

N> `DynamicSizeMode` property from the Xamarin Accordion is not moved to the MAUI Accordion.

<table> 
<tr>
<th>Xamarin Accordion</th>
<th>.NET MAUI Accordion</th>
<th>Description</th>
</tr>

<tr>
<td>{{'[HeaderBackgroundColor](https://help.syncfusion.com/cr/xamarin/Syncfusion.XForms.Accordion.AccordionItem.html#Syncfusion_XForms_Accordion_AccordionItem_HeaderBackgroundColor)'| markdownify }}</td>
<td>{{'[HeaderBackground](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Accordion.AccordionItem.html#Syncfusion_Maui_Accordion_AccordionItem_HeaderBackground)'| markdownify }}</td>
<td>Gets or sets the background color of the header in the Accordion control.</td>
</tr>

<tr>
<td>{{'[IconColor](https://help.syncfusion.com/cr/xamarin/Syncfusion.XForms.Accordion.AccordionItem.html#Syncfusion_XForms_Accordion_AccordionItem_IconColor)'| markdownify }}</td>
<td>{{'[HeaderIconColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Accordion.AccordionItem.html#Syncfusion_Maui_Accordion_AccordionItem_HeaderIconColor)'| markdownify }}</td>
<td>Gets or sets the color of the header icon in the Accordion control.</td>
</tr>
</table>

## Enums

<table>
<tr>
<th>Xamarin Accordion</th>
<th>.NET MAUI Accordion</th>
<th>Description</th>
</tr>

<tr>
<td>{{'[AutoScrollPosition](https://help.syncfusion.com/cr/xamarin/Syncfusion.XForms.Accordion.AutoScrollPosition.html)'| markdownify }}</td>
<td>{{'[AccordionAutoScrollPosition](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Accordion.AccordionAutoScrollPosition.html)'| markdownify }}</td>
<td>Specifies the auto-scroll positions for the Accordion control.</td>
</tr>

<tr>
<td>{{'[ExpandMode](https://help.syncfusion.com/cr/xamarin/Syncfusion.XForms.Accordion.ExpandMode.html)'| markdownify }}</td>
<td>{{'[AccordionExpandMode](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Accordion.AccordionExpandMode.html)'| markdownify }}</td>
<td>Specifies the expand mode for the items in the Accordion control.</td>
</tr>
</table>
