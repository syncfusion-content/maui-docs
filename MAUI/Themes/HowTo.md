---
layout: post
title: Switch themes in Syncfusion® controls
description: Learn how to switch between light and dark themes in Syncfusion® MAUI controls.
platform: MAUI
control: General
documentation: UG
---

# Switching between light and dark themes

Refer to the following example code to switch between light and dark themes in Syncfusion<sup>®</sup> MAUI controls.

{% highlight C# %} 
void UpdateTheme(object sender, System.EventArgs e)
{
    ICollection<ResourceDictionary> mergedDictionaries = Application.Current.Resources.MergedDictionaries;
    if (mergedDictionaries != null)
    {
        var theme = mergedDictionaries.OfType<SyncfusionThemeResourceDictionary>().FirstOrDefault();
        if (theme != null)
        {
            if (theme.VisualTheme is SfVisuals.MaterialDark)
            {
                theme.VisualTheme = SfVisuals.MaterialLight;
            }
            else
            {
                theme.VisualTheme = SfVisuals.MaterialDark;
            }
        }
     }
}

{% endhighlight %}

Download the complete [theme switch sample](https://github.com/SyncfusionExamples/Switching-between-light-and-dark-themes-in-.NET-Maui).