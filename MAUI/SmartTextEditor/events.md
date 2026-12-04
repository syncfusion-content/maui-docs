---
layout: post
title: Events in .NET MAUI Smart Text Editor | Syncfusion®
description: Learn about events in Syncfusion® .NET MAUI Smart Text Editor control including TextChanged event and event arguments for text change notifications.
platform: maui
control: SfSmartTextEditor
documentation: ug
---

# Events in .NET MAUI Smart Text Editor

The AI-powered Text Editor provides the `TextChanged` event, which is triggered whenever the text in the Smart Text Editor changes.

## TextChanged

The [TextChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SfSmartTextEditor.html#Syncfusion_Maui_SmartComponents_SfSmartTextEditor_TextChanged) event is triggered whenever the text in the Smart Text Editor changes.

- `Sender`: Contains the `SfSmartTextEditor` object.
- `EventArgs`: Uses [TextChangedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.TextChangedEventArgs.html), which provides details about the text change.
  - [NewTextValue](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.TextChangedEventArgs.html#Syncfusion_Maui_SmartComponents_TextChangedEventArgs_NewTextValue): Returns the new text.
  - [OldTextValue](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.TextChangedEventArgs.html#Syncfusion_Maui_SmartComponents_TextChangedEventArgs_OldTextValue): Returns the previous text.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<smarttexteditor:SfSmartTextEditor x:Name="smarttexteditor" 
                      TextChanged="OnTextChanged">
</smarttexteditor:SfSmartTextEditor>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="1" %}

this.smarttexteditor.TextChanged += OnTextChanged;
private void OnTextChanged(object sender, Syncfusion.Maui.SmartComponents.TextChangedEventArgs e)
{
    var oldValue = e.OldTextValue;
    var newValue = e.NewTextValue;
}

{% endhighlight %}
{% endtabs %}

### TextChanged command

The [SfSmartTextEditor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SfSmartTextEditor.html) includes a `TextChangedCommand` property that is invoked whenever the text changes.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<smarttexteditor:SfSmartTextEditor x:Name="smarttexteditor"
                    TextChangedCommand="{Binding TextChangedCommand}">
<ContentPage.BindingContext>
    <local:SmartTextEditorViewModel/>
</ContentPage.BindingContext>
</smarttexteditor:SfSmartTextEditor>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="3,6,8" %}

public class SmartTextEditorViewModel
{
    public ICommand TextChangedCommand { get; set; }
    public SmartTextEditorViewModel()
    {
        TextChangedCommand = new Command(TextChangedCommand);
    }
    private void TextChangedCommand()
    {
        // To do your requirement here.
    }
}

{% endhighlight %}
{% endtabs %}