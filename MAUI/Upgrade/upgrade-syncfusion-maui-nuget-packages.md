---
layout: post
title: Upgrade Syncfusion® MAUI NuGet packages to the latest version
description: Learn how to upgrade Syncfusion® MAUI NuGet packages using the Package Manager UI or CLI.
platform: MAUI
component: Common
documentation: UG
---

# Upgrade Syncfusion<sup>®</sup> MAUI NuGet packages to the latest version

Every three months, Syncfusion<sup>®</sup> releases new volumes that include exciting new features. For this volume, there will be weekly NuGet releases and a service pack. Syncfusion<sup>®</sup> MAUI NuGet packages are released on a weekly basis to address critical issue fixes.

You can upgrade from any installed Syncfusion<sup>®</sup> MAUI NuGet package version to the latest version.

## Upgrade NuGet packages through the Package Manager UI

The NuGet **Package Manager UI** in Visual Studio lets you install, uninstall, and update packages in applications and solutions. Follow these steps to upgrade Syncfusion<sup>®</sup> MAUI NuGet packages in a MAUI solution or application:

1. Right-click on the MAUI application or solution in the Solution Explorer tab and choose **Manage NuGet Packages...**

    ![Manage NuGet packages add-in](images/ManageNuGet.png)

    Alternatively, after opening the MAUI application in Visual Studio, go to the **Tools** menu, hover over **NuGet Package Manager**, select **Manage NuGet Packages for Solution...**

2. In the Manage NuGet Packages window, navigate to the **Updates** tab. Search for Syncfusion<sup>®</sup> MAUI packages and select the package to update.

    N> The [nuget.org](https://api.nuget.org/v3/index.json) package source is selected by default in the Package source drop-down. If your Visual Studio does not have nuget.org configured, follow the instructions in the [Microsoft documents](https://learn.microsoft.com/en-us/nuget/consume-packages/install-use-packages-visual-studio#package-sources) to set up the nuget.org feed URL.

3. By default, the latest version is selected. Select the required version, click **Update**, and accept the license terms.

    ![MAUI upgrade](images/NuGetUpgrade.png)

    Select multiple packages by using their checkboxes, and then click **Update**.

    ![MAUI upgrade](images/MultipleNuGetUpgrade.png)

## Upgrade NuGet packages through the .NET CLI

The .NET CLI has no separate update command. Unless you specify a package version, `dotnet add package` installs the latest available Syncfusion<sup>®</sup> MAUI package version.

To specify a version, add the -v parameter:

```dotnet add package Syncfusion.Maui.Core -v 24.1.44```

## Upgrade NuGet packages through the Package Manager Console

The **Package Manager Console** saves NuGet packages upgrade time since you don't have to search for the package to update. Simply type the command to update the appropriate Syncfusion<sup>®</sup> MAUI NuGet package. Follow the steps below to upgrade the installed Syncfusion<sup>®</sup> NuGet packages using the Package Manager Console in your MAUI application.

1. To show the Package Manager Console, open your MAUI application in Visual Studio, navigate to **Tools** in the Visual Studio menu, hover over **NuGet Package Manager**, and select **Package Manager Console**.

    ![Package Manager Console](images/console.png)

2. The Package Manager Console appears at the bottom of the screen. Use the following commands to update Syncfusion<sup>®</sup> MAUI NuGet packages.

    ***Update specified Syncfusion<sup>®</sup> MAUI NuGet package***

    The following command updates the specified Syncfusion<sup>®</sup> MAUI package in the default MAUI application:

    ```Update-Package <Package Name>```

    **For example:** Update-Package Syncfusion.Maui.Core

    ***Update specified Syncfusion<sup>®</sup> MAUI NuGet package in specified MAUI application***

    The following command updates the specified package in the given MAUI application only:

    ```Update-Package <Package Name> -ProjectName <Project Name>```

    **For example:** Update-Package Syncfusion.Maui.Grid -ProjectName MauiApplication

3. By default, the latest package version is installed. Use `-Version` to install a specific version:

    ```Update-Package Syncfusion.Maui.Core -Version 24.1.45```

    ![Package Manager Console output](images/UpdateConsole.png)

4. The NuGet package manager will update the Syncfusion<sup>®</sup> MAUI NuGet package and any dependencies it has.