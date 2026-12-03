---
layout: post
title: About Essential Studio® .NET MAUI Licensing | Syncfusion®
description: Learn about Syncfusion® Essential Studio® .NET MAUI license keys, including how to generate, register, and manage them for your applications.
platform: MAUI
control: Essential Studio®
documentation: UG
---


<style>
#license {
    font-size: .88em!important;
margin-top: 1.5em;     margin-bottom: 1.5em;
    background-color: #fbefca;
    padding: 10px 17px 14px;
}
</style>

# Syncfusion<sup>®</sup> Licensing in .NET MAUI

Licensing changes introduced in Essential Studio<sup>®</sup> version 20.2.0.x apply to evaluators and paid customers who use NuGet packages from [nuget.org](https://www.nuget.org/). Starting with v20.2.0.x, projects that reference Syncfusion<sup>®</sup> assemblies from the evaluation installer or NuGet feed must include the corresponding platform and version license key.

## Difference between unlock key and license key

The license key is different from the installer unlock key. Generate it separately from the Syncfusion<sup>®</sup> website. For more information, refer to the [unlock key and license key](https://support.syncfusion.com/kb/article/7863/difference-between-the-unlock-key-and-licensing-key) Knowledge Base article.

The following licensing error is shown if the license key is not registered in projects that use assemblies from the evaluation installer or nuget.org.

<div id="license">

This application was built using a trial version of Syncfusion<sup>®</sup> Essential Studio<sup>®</sup>. Please include a valid license to permanently remove this license validation message. You can also obtain a free 30 day evaluation license to temporarily remove this message during the evaluation period. Please refer to this <a href="/maui/licensing/overview" aria-label="MAUI Licensing Overview">help topic</a> for more information

</div>

## Register license keys on build servers

| Source of Syncfusion<sup>®</sup> assemblies | Details | License Key needs to be registered? | Where to get license key from |
| ------------- | ------------- | ------------- | ------------- |
| **NuGet package** | If the Syncfusion<sup>®</sup> assemblies used on the build server are from Syncfusion<sup>®</sup> NuGet packages, an installer is not required. You can use the required packages from [nuget.org](https://nuget.org/). <br><br>Register the Syncfusion<sup>®</sup> license key in applications that use NuGet packages from [nuget.org](https://www.nuget.org/packages?q=syncfusion).| Yes | Use a developer license to [generate](https://help.syncfusion.com/maui/licensing/how-to-generate) keys for build environments. |
| **Trial installer** | If the Syncfusion<sup>®</sup> assemblies used in Build Server are from Trial Installer, you should register the license key in the application for the corresponding version and platforms, to avoid trial license warning. | Yes | Use any developer trial license to [generate](https://help.syncfusion.com/maui/licensing/how-to-generate) keys for Build Environments as well. |
| **Licensed installer** |If the Syncfusion<sup>®</sup> assemblies used in Build Server were from Licensed Installer, then there is no need to register the license keys.<br><br>You can [download](https://help.syncfusion.com/maui/installation/web-installer/how-to-download#download-the-license-version) and [install](https://help.syncfusion.com/maui/installation/web-installer/how-to-install) the licensed version of our installer. | No | Not applicable |

## See also

* [How to Generate Syncfusion<sup>®</sup> .NET MAUI License Key?](https://help.syncfusion.com/maui/licensing/how-to-generate)
* [How to Register Syncfusion<sup>®</sup> License Key in the Application?](https://help.syncfusion.com/maui/licensing/how-to-register-in-an-application)
