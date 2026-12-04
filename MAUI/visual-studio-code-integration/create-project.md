---
layout: post
title: Create projects using templates in Visual Studio Code | Syncfusion®
description: Learn how to create a Syncfusion® .NET MAUI application using the Visual Studio Code extension.
platform: MAUI
component: Common
documentation: ug
---

# Create a Syncfusion<sup>®</sup> .NET MAUI application

Syncfusion<sup>®</sup> provides a .NET MAUI Project Template for building applications with Syncfusion<sup>®</sup> components in Visual Studio Code. This template includes all the necessary components, NuGet references, namespaces, and code snippets needed for development. It also features a project wizard that streamlines the process of creating .NET MAUI applications using Syncfusion<sup>®</sup> components.

N> Syncfusion<sup>®</sup> Visual Studio Code project templates now support .NET MAUI project templates starting from `v25.1.35`.

Follow these steps to create a **Syncfusion<sup>®</sup> .NET MAUI application** in **Visual Studio Code**:

1.	To create a Syncfusion<sup>®</sup> .NET MAUI application, open the Command Palette by pressing **Ctrl+Shift+P**, and search for **Syncfusion<sup>®</sup>**.

    ![CreateProjectPalette](images/CreateProjectPalette.png)

2.	Select **Syncfusion<sup>®</sup> .NET MAUI Template Studio: Launch** and press **Enter**. Enter a unique **Project Name** and **Project Location** in the Template Studio wizard.

    ![TemplateStudioWizard](images/TemplateStudioWizard.png)

3.	Click **Next** or open the **Components** tab, and select the required Syncfusion<sup>®</sup> .NET MAUI components.

    ![SelectComponents](images/MAUIControlSelection.gif)

    Select the required component(s) by clicking on the corresponding checkbox.

    To unselect a component, use either option:

    **Option 1:** Click the corresponding selected component checkbox.

    **Option 2:** Click the **X** button for the corresponding component in the **Components Selected** list.

    N> **Note:** Select at least one control to enable the **Features** tab.

4. The features for the selected controls will be displayed when you click the **Next** button or the **Features** tab. From there, you can select or unselect the desired features for your selected components.

    ![SelectFeatures](images/MAUIControlFeatureSelection.gif)

    **Project Summary section**

    In the **Project Summary** section, you can customize the **Project Name** to uniquely identify your application and specify the **Project Location**, which is the directory where your project files will be saved. You can also adjust the **Configuration Settings** by removing one or more controls from the **Components Selected** list. Additionally, choose your preferred **Core Version** (.NET 10.0 or .NET 11.0) and **Theme** (Material Light or Material Dark).

    ![ProjectSummary](images/MAUIProjectSummary.png)

5.	Click the **Create** button to generate the Syncfusion<sup>®</sup> .NET MAUI application. The created application includes the necessary Syncfusion<sup>®</sup> NuGet packages and rendering code for the selected Syncfusion<sup>®</sup>components.

6.  To view the Syncfusion<sup>®</sup> components in your application, run it by pressing **F5** or selecting **Run > Start Debugging**. In the debugger dropdown that appears, search for **.NET MAUI** and select it to launch the application.

    ![Debug](images/Debug.gif)

    N> **Note:** If the .NET MAUI extension (Microsoft) is a preview version, the debugger will be listed as **.NET MAUI**. However, if the .NET MAUI extension is stable, this configuration will be replaced with **C#**.

7.	The Syncfusion<sup>®</sup> .NET MAUI application is configured with the latest NuGet package versions, namespaces, and component rendering code for Syncfusion<sup>®</sup> components.

8.	If you installed the trial setup or NuGet packages from nuget.org you must register the Syncfusion<sup>®</sup> license key to your application since Syncfusion<sup>®</sup> introduced the licensing system from 2018 Volume 2 (v16.2.0.41) Essential Studio<sup>®</sup> release. Navigate to the [help topic](https://help.syncfusion.com/common/essential-studio/licensing/overview#how-to-generate-syncfusion-license-key) to generate and register the Syncfusion<sup>®</sup> license key to your application. Refer to this [blog](https://www.syncfusion.com/blogs/post/whats-new-in-2018-volume-2.aspx) post for understanding the licensing changes introduced in Essential Studio<sup>®</sup>.

