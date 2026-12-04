---
layout: post
title: Save and load in .NET MAUI Diagram | Syncfusion®
description: Learn how to save and restore diagram state in the Syncfusion® .NET MAUI Diagram control, including nodes, connectors, ports, and annotations.
platform: maui
control: SfDiagram
documentation: ug
appliesto: UI Component Suite, Diagram SDK
---

# Save and load in .NET MAUI Diagram

JSON serialization is the process of converting the state of an SfDiagram object into JSON format so that it can be stored or transmitted. The serialized JSON can be saved to a file, database, or memory and later used to reconstruct the diagram. The reverse process of recreating the diagram from JSON is called deserialization.

The Diagram control supports saving the current diagram state and restoring it later. Serialization preserves nodes, connectors, ports, annotations, styles, and connector settings so users can resume their work after closing the application.

## Prerequisites

Refer to the [Getting started](https://help.syncfusion.com/maui/diagram/getting-started) page to create a project, install the package, and register the handler. Serialization examples assume that an [SfDiagram](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Diagram.SfDiagram.html) instance named `diagram` is available.

> **Note:** Visit the [save-load API reference](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Diagram.SfDiagram.html) for the package version you use to verify the exact `SaveDiagram` return type and the parameter accepted by `LoadDiagram`.

---

## Serialization methods

The following methods control serialization on `SfDiagram`.

| Member | Description | Status |
| --- | --- | --- |
| [SaveDiagram](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Diagram.SfDiagram.html#Syncfusion_Maui_Diagram_SfDiagram_SaveDiagram) | Returns serialized diagram data. | Implemented. |
| [LoadDiagram](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Diagram.SfDiagram.html#Syncfusion_Maui_Diagram_SfDiagram_LoadDiagram_System_String_) | Restores the diagram from serialized data. | Implemented. |

---

## What is saved

The serialized representation contains information about:

- Nodes, including position, size, rotation, shape, and style.
- Connectors, including source, target, type, decorators, and annotations.
- Ports on nodes.
- Annotations on nodes and connectors.
- Visual styling such as `ShapeStyle` and `TextStyle`.

The exact data contract is defined by the package version. Refer to the API documentation to confirm the structure.

---

## Save a diagram

Use `SaveDiagram` to serialize the diagram. Store the returned data using the persistence mechanism that suits your application, such as a file, database, or application settings.

```csharp
var serializedData = diagram.SaveDiagram();
```

A typical pattern is to save in response to a button click:

```csharp
private void SaveButton_Clicked(object sender, EventArgs e)
{
    var data = diagram.SaveDiagram();
    // Persist `data` using your storage solution.
}
```

---

## Load a diagram

Use `LoadDiagram` to restore a previously saved diagram.

```csharp

// serializedData is the saved JSON file
diagram.LoadDiagram(serializedData);
```

---

## Load on page appearing

Restore the diagram when the page appears so that users see their previous work automatically.

```csharp
protected override async void OnAppearing()
{
    base.OnAppearing();

    var savedData = await LoadDiagramDataAsync();

    if (savedData is not null)
    {
        await diagram.LoadDiagram(savedData);
    }
}
```

---

## Common scenarios

- **Workflow designers** – Save a user's workflow and reload it when the application restarts.
- **Flowchart templates** – Persist shared templates so that other users can start from a common baseline.
- **Auto-save** – Use the `CollectionChanged` event to detect changes and persist the diagram on a schedule.

---

## Best practices

- Persist [SaveDiagram](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Diagram.SfDiagram.html#Syncfusion_Maui_Diagram_SfDiagram_SaveDiagram) data using the storage mechanism that fits your platform and security requirements.
- Validate serialized data before calling [LoadDiagram](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Diagram.SfDiagram.html#Syncfusion_Maui_Diagram_SfDiagram_LoadDiagram_System_String_) to avoid restoring corrupt or outdated content.
- Subscribe to [CollectionChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Diagram.SfDiagram.html#Syncfusion_Maui_Diagram_SfDiagram_CollectionChanged) to detect modifications when implementing auto-save.
- Call [FitToPage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Diagram.SfDiagram.html#Syncfusion_Maui_Diagram_SfDiagram_FitToPage) after loading a diagram to make sure that all elements are visible.

---

## See also

- [Diagram operations](https://help.syncfusion.com/maui/diagram/getting-started)