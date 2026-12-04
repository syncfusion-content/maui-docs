---
layout: post
title: License key errors for Essential Studio® | Syncfusion®
description: Learn how to resolve Syncfusion® license key errors.
platform: MAUI
control: Essential Studio®
documentation: UG
---

# Common licensing errors

Licensing error pop-ups can display different messages depending on the license key status. Use the solutions below to resolve common issues.

## Licensing errors

### License key not registered/trial expired

The following error message will be shown if a Syncfusion<sup>®</sup> license key has not been registered in your application or if the trial key has expired after 30 days.

**Error message:** This application was built using a trial version of Syncfusion<sup>®</sup> Essential Studio<sup>®</sup>. Include a valid license key to remove the license validation message permanently.

**Solution:**

* Generate a valid license key from [Licensed users](https://www.syncfusion.com/account/downloads) or [Trial users](https://www.syncfusion.com/account/manage-trials/downloads) for a specific version and platform. You can also generate a key from the Claim License Key page by selecting **Claim License** in the Syncfusion<sup>®</sup> licensing warning message. For more information, refer to [License key generation](https://help.syncfusion.com/maui/licensing/how-to-generate#claim-license-key).

* Register the generated license key in your application. For instructions, refer to [License key registration](https://help.syncfusion.com/maui/licensing/how-to-register-in-an-application).

![License key not registered](licensing-images/new-licensing-alert.png)

### Invalid key

If the application is registered with an invalid key, another version of license key, or another platform's license key, the following error message will pop up when launching the application. 

**Error Message:** The included Syncfusion<sup>®</sup> license key is invalid.

**Solution:**

* Generate a valid license key from [Licensed users](https://www.syncfusion.com/account/downloads) or [Trial users](https://www.syncfusion.com/account/manage-trials/downloads) for a specific version and platform. You can also generate a key from the Claim License Key page by selecting **Claim License** in the Syncfusion<sup>®</sup> licensing warning message. For more information, refer to [License key generation](https://help.syncfusion.com/maui/licensing/how-to-generate#claim-license-key).

* Register the generated license key in your application. For instructions, refer to [License key registration](https://help.syncfusion.com/maui/licensing/how-to-register-in-an-application).

![License key not registered](licensing-images/new-invalid-key.png)

## Licensing errors from version 16.2.0* to 20.3.0*

### License key not registered 

The following error message will be shown if a Syncfusion<sup>®</sup> license key has not been registered in your application. 

**Error message:** This application was built using a trial version of Syncfusion<sup>®</sup> Essential Studio<sup>®</sup>. Include a valid license to permanently remove this license validation message. You can also obtain a free 30-day evaluation license for the evaluation period. For more information, refer to [License key not registered](https://help.syncfusion.com/maui/licensing/licensing-errors#license-key-not-registered).

**Solution:**

* Generate a valid license key from [Licensed users](https://www.syncfusion.com/account/downloads) or [Trial users](https://www.syncfusion.com/account/manage-trials/downloads) for a specific version and platform.

* Register the generated license key in your application. For instructions, refer to [License key registration](https://help.syncfusion.com/maui/licensing/how-to-register-in-an-application).

![License key not registered](licensing-images/licensing-alert.png)

### Invalid key

If the application is registered with an invalid key, another version of license key, or another platform's license key, the following error message will pop up when launching the application. 

**Error message:** The included Syncfusion<sup>®</sup> license is invalid. For more information, refer to [Invalid key](https://help.syncfusion.com/maui/licensing/licensing-errors#invalid-key).

**Solution:**

* Generate a valid license key from [Licensed users](https://www.syncfusion.com/account/downloads) or [Trial users](https://www.syncfusion.com/account/manage-trials/downloads) for a specific version and platform.

* Register the generated license key in your application. For instructions, refer to [License key registration](https://help.syncfusion.com/maui/licensing/how-to-register-in-an-application).

![License key not registered](licensing-images/invalid-key.png)

### Trial expired

The following error message will be shown if the trial key has expired after 30 days.

**Error message:** Your Syncfusion<sup>®</sup> trial license has expired. For more information, refer to [Trial expired](https://help.syncfusion.com/maui/licensing/licensing-errors#trial-expired).

**Solution:** Purchase from [here](https://www.syncfusion.com/sales/products) to get a valid Syncfusion<sup>®</sup> license.

![License key not registered](licensing-images/trial-expired.png)

### Platform mismatch

If the application is registered with another platform's license key, the following error message will appear when launching the application.

**Error message:** The included Syncfusion<sup>®</sup> license is invalid (platform mismatch). For more information, refer to [Platform mismatch](https://help.syncfusion.com/maui/licensing/licensing-errors#platform-mismatch).

**Solution:**

* Generate a valid license key from [Licensed users](https://www.syncfusion.com/account/downloads) or [Trial users](https://www.syncfusion.com/account/manage-trials/downloads) for a specific version and platform.

* Register the generated license key in your application. For instructions, refer to [License key registration](https://help.syncfusion.com/maui/licensing/how-to-register-in-an-application).

![License key not registered](licensing-images/platform-mismatch.png)

### Version mismatch

If the application is registered with another version's license key, the following error message will pop up when launching the application.

**Error message:** The included Syncfusion<sup>®</sup> license ({Registered Version}) is invalid for version {Required version}. For more information, refer to [Version mismatch](https://help.syncfusion.com/maui/licensing/licensing-errors#version-mismatch).

**Solution:**

* Generate a valid license key from [Licensed users](https://www.syncfusion.com/account/downloads) or [Trial users](https://www.syncfusion.com/account/manage-trials/downloads) for a specific version and platform. Follow the [license key generation Knowledge Base article](https://support.syncfusion.com/kb/article/7898/how-to-generate-license-key-for-licensed-products).

* Register the generated license key in your application. For instructions, refer to [License key registration](https://help.syncfusion.com/maui/licensing/how-to-register-in-an-application).

![License key not registered](licensing-images/version-mismatch.png)

### Could not load Syncfusion.Licensing.dll assembly version...?

Ensure that all Syncfusion<sup>®</sup> NuGet packages, including [Syncfusion.Licensing](https://www.nuget.org/packages/Syncfusion.Licensing) are installed properly, and assembly references are upgraded to the required version. Verify that the csproj and packages.config/web.config files references have been referred with the updated version.

To avoid run-time errors, set copy local to true. Copy Local determines whether a reference is copied to the project output path.

![Set copy local to true](licensing-images/SetCopyLocalTrue.png)

Set “CopyLocal” as True for Syncfusion.Licensing.dll along with all other Syncfusion<sup>®</sup> assemblies and ensure that the Syncfusion.Licensing.dll assembly is also present in the output folder or deployment folder of the application.

![Output folder](licensing-images/OutputFolder.png)

Refer to this knowledge base articles to set [copy local](https://www.syncfusion.com/kb/4808/how-to-resolve-server-error-could-not-load-or-assembly-when-publishing-an-application) as true.








