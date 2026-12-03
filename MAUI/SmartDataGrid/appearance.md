---
layout: post
title: Appearance in .NET MAUI Smart Data Grid control | Syncfusion®
description: Learn how to customize the appearance of Syncfusion® .NET MAUI Smart Data Grid including styling options, themes, colors, and visual enhancements.
platform: MAUI
control: SfSmartDataGrid
documentation: UG
keywords : maui datagrid, appearance, styling, assistview, toolbar, templates
appliesto: UI Component Suite, Grid SDK
---

# Appearance in .NET MAUI Smart Data Grid

The [SfSmartDataGrid](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SfSmartDataGrid.html) provides options to customize the appearance of its toolbar, AssistView button, and AssistView popup. You can style elements such as background, stroke, and thickness, or replace default visuals with templates for complete control over the layout and design.

## Toolbar

### Styling

The toolbar’s visual style is driven by the following [SmartAssistStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html) properties:

- [ToolbarBackground](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_ToolbarBackground): Background color for the toolbar.
- [ToolbarStroke](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_ToolbarStroke): Border color of the toolbar.
- [ToolbarStrokeThickness](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_ToolbarStrokeThickness): Border thickness of the toolbar.

{% tabs %}
{% highlight xaml %}
<smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}">
  <smart:SfSmartDataGrid.AssistViewSettings>
    <smart:DataGridAssistViewSettings>
      <smart:DataGridAssistViewSettings.AssistStyle>
        <smart:SmartAssistStyle
          ToolbarBackground="#F7F2FB"
          ToolbarStroke="#CAC4D0"
          ToolbarStrokeThickness="1" />
      </smart:SmartAssistStyle>
    </smart:DataGridAssistViewSettings.AssistStyle>
    </smart:DataGridAssistViewSettings>
  </smart:SfSmartDataGrid.AssistViewSettings>
</smart:SfSmartDataGrid>
{% endhighlight %}

{% highlight c# %}
var style = SmartGrid.AssistViewSettings.AssistStyle;
style.ToolbarBackground = Color.FromArgb("#F7F2FB");
style.ToolbarStroke = Colors.Red;
style.ToolbarStrokeThickness = 2f;
{% endhighlight %}
{% endtabs %}

<img alt="maui-smart-datagrid-toolbar-style" src="Images\Appearance\maui-smart-datagrid-toolbar-style.png" width="600"/>

### Toolbar template

The `SfSmartDataGrid` control allows you to fully customize the toolbar appearance by using the [ToolbarTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SfSmartDataGrid.html#Syncfusion_Maui_SmartComponents_SfSmartDataGrid_ToolbarTemplate) property. This property lets you define a custom layout and style for the toolbar.

{% tabs %}
{% highlight xaml %}
<smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}">
    <smart:SfSmartDataGrid.ToolbarTemplate>
      <DataTemplate>
          <Grid BackgroundColor="LightGray" Padding="8,8" ColumnDefinitions="*,Auto">
              <Label Text="My Custom Toolbar" 
                     VerticalTextAlignment="Center"
                     FontAttributes="Bold" >
              </Label>
              <Button Text="Ask AI" 
                      Grid.Column="1" 
                      Clicked="OnAskAIClicked" >
              </Button>
          </Grid>
      </DataTemplate>
    </smart:SfSmartDataGrid.ToolbarTemplate>
</smart:SfSmartDataGrid>
{% endhighlight %}

{% highlight c# %}
SmartGrid.ToolbarTemplate = new DataTemplate(() =>
{
    var grid = new Grid
    {
        BackgroundColor = Colors.LightGray,
        Padding = new Thickness(8, 8),
        ColumnDefinitions =
        {
            new ColumnDefinition { Width = GridLength.Star },
            new ColumnDefinition { Width = GridLength.Auto }
        }
    };

    var label = new Label
    {
        Text = "My Custom Toolbar",
        VerticalTextAlignment = TextAlignment.Center,
        FontAttributes = FontAttributes.Bold
    };

    var button = new Button
    {
        Text = "Ask AI"
    };

    Grid.SetColumn(button, 1);

    button.Clicked += OnAskAIClicked;

    grid.Add(label, 0, 0);
    grid.Add(button, 1, 0);

    return grid;
});
{% endhighlight %}
{% endtabs %}


## AssistView button

### Styling

The AssistView button’s visual style is driven by the following `SmartAssistStyle` properties:

-  [AssistButtonBackground](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_AssistButtonBackground): Background color for the AssistView button.
- [AssistButtonIconColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_AssistButtonIconColor): Color applied to the AssistView button icon.
- [AssistButtonCornerRadius](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_AssistButtonCornerRadius): Corner radius for the button shape.

{% tabs %}
{% highlight xaml %}
<smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}">
  <smart:SfSmartDataGrid.AssistViewSettings>
    <smart:DataGridAssistViewSettings>
      <smart:DataGridAssistViewSettings.AssistStyle>
        <smart:SmartAssistStyle
          AssistButtonBackground="#6750A4"
          AssistButtonIconColor="#FFFFFF"
          AssistButtonCornerRadius="10" />
      </smart:SmartAssistStyle>
    </smart:DataGridAssistViewSettings.AssistStyle>
    </smart:DataGridAssistViewSettings>
  </smart:SfSmartDataGrid.AssistViewSettings>
</smart:SfSmartDataGrid>
{% endhighlight %}

{% highlight c# %}
var style = SmartGrid.AssistViewSettings.AssistStyle;
style.AssistButtonBackground   = Color.FromArgb("#6750A4");
style.AssistButtonIconColor    = Colors.White;
style.AssistButtonCornerRadius = 10;
{% endhighlight %}
{% endtabs %}

<img alt="maui-smart-datagrid-assist-button-style" src="Images\Appearance\maui-smart-datagrid-assist-button-style.png" width="600"/>

> **Tip:** To customize the chat appearance and message styling within the AssistView, refer to the [.NET MAUI AIAssistView documentation](https://help.syncfusion.com/maui/aiassistview/styles).

### AssistView button icon visibility

The [SfSmartDataGrid.ShowAssistButtonIcon](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SfSmartDataGrid.html#Syncfusion_Maui_SmartComponents_SfSmartDataGrid_ShowAssistButtonIcon) property determines whether the AssistView button icon is displayed. By default, ShowAssistButtonIcon is set to `true`. To hide the icon, set this property to false.

{% tabs %}
{% highlight xaml %}
    <smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}"
                        ShowAssistButtonIcon="False">
    </smart:SfSmartDataGrid>
{% endhighlight %}

{% highlight c# %}
// Hide the AssistView icon
SmartGrid.ShowAssistButtonIcon = false;
{% endhighlight %}
{% endtabs %}

### AssistView button template

Use the [AssistButtonTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SfSmartDataGrid.html#Syncfusion_Maui_SmartComponents_SfSmartDataGrid_AssistButtonTemplate) property to replace the entire button with a custom layout. To customize only the icon, use `AssistButtonIconTemplate` instead (see below).

{% tabs %}
{% highlight xaml %}  
<smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}">
    <smart:SfSmartDataGrid.AssistButtonTemplate>
        <DataTemplate>
            <Button Text="Ask" BackgroundColor="#6750A4" TextColor="White" CornerRadius="20" >
            </Button>
        </DataTemplate>
    </smart:SfSmartDataGrid.AssistButtonTemplate>
</smart:SfSmartDataGrid>

{% endhighlight %}

{% highlight c# %}
SmartGrid.AssistButtonTemplate = new DataTemplate(() =>
{
    return new Button
    {
        Text = "Ask",
        BackgroundColor = Color.FromArgb("#6750A4"),
        TextColor = Colors.White,
        CornerRadius = 20
    };
});
{% endhighlight %}
{% endtabs %}

### AssistView icon template

Use the [AssistButtonIconTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SfSmartDataGrid.html#Syncfusion_Maui_SmartComponents_SfSmartDataGrid_AssistButtonIconTemplate) property to customize only the button's icon. Place icon image files in the `Resources/Images` folder of your project.

> **Note:** `AssistButtonIconTemplate` only applies when `AssistButtonTemplate` is not set. If both are defined, `AssistButtonTemplate` takes precedence.

{% tabs %}
{% highlight xaml %}  
<smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}">
    <smart:SfSmartDataGrid.AssistButtonIconTemplate>
        <DataTemplate>
            <Image Source="assistant_icon.png"
                   HeightRequest="20"
                   WidthRequest="20"/>
        </DataTemplate>
    </smart:SfSmartDataGrid.AssistButtonIconTemplate>
</smart:SfSmartDataGrid>

{% endhighlight %}

{% highlight c# %}
SmartGrid.AssistButtonIconTemplate = new DataTemplate(() =>
{
    return new Image
    {
        Source = "assistant_icon.png",
        HeightRequest = 20,
        WidthRequest = 20
    };
});
{% endhighlight %}
{% endtabs %}

## AssistView

### Styling

Use the [SmartAssistStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html) class to customize the AssistView popup appearance, header styling, and default highlight color.

- [AssistPopupStroke](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_AssistPopupStroke): Border color of the AssistView popup.
- [AssistPopupStrokeThickness](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_AssistPopupStrokeThickness): Border thickness of the AssistView popup.
- [AssistViewHeaderTextColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_AssistViewHeaderTextColor):Text color of the header.
- [AssistViewHeaderFontFamily](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_AssistViewHeaderFontFamily): Font family used for the header text.
- [AssistViewHeaderFontAttributes](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_AssistViewHeaderFontAttributes): Font attributes (e.g., Bold, Italic).
- [AssistViewHeaderFontSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_AssistViewHeaderFontSize): Font size for header text.
- [AssistViewHeaderBackground](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_AssistViewHeaderBackground): Background color of the header.
- [HighlightColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.SmartAssistStyle.html#Syncfusion_Maui_SmartComponents_SmartAssistStyle_HighlightColor): Fallback color used by row/cell highlight actions when the prompt doesn’t specify a color.

{% tabs %}
{% highlight xaml %}
<smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}">
  <smart:SfSmartDataGrid.AssistViewSettings>
    <smart:DataGridAssistViewSettings>
      <smart:DataGridAssistViewSettings.AssistStyle>
        <smart:SmartAssistStyle 
            AssistPopupStroke="#CAC4D0"
            AssistPopupStrokeThickness="1"
            AssistViewHeaderTextColor="#6750A4"
            AssistViewHeaderFontFamily="TimesNewRoman"
            AssistViewHeaderFontAttributes="Bold"
            AssistViewHeaderFontSize="16"
            AssistViewHeaderBackground="#FFFBFE" 
            HighlightColor="Red" />
      </smart:DataGridAssistViewSettings.AssistStyle>
    </smart:DataGridAssistViewSettings>
  </smart:SfSmartDataGrid.AssistViewSettings>
</smart:SfSmartDataGrid>
{% endhighlight %}

{% highlight c# %}
var style = SmartGrid.AssistViewSettings.AssistStyle;
style.AssistPopupStroke          = Color.FromArgb("#CAC4D0");
style.AssistPopupStrokeThickness = 2;
style.AssistViewHeaderTextColor  = Color.FromArgb("#6750A4");
style.AssistViewHeaderFontFamily = "TimesNewRoman";
style.AssistViewHeaderFontAttributes = FontAttributes.Bold;
style.AssistViewHeaderFontSize   = 16d;
style.AssistViewHeaderBackground = Color.FromArgb("#FFFBFE");
style.HighlightColor = Colors.Red;
{% endhighlight %}
{% endtabs %}

<img alt="maui-smart-datagrid-assist-view-style" src="Images\Appearance\maui-smart-datagrid-assist-view-style.png" width="600"/>

### AssistView header text

The [AssistViewHeaderText](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.DataGridAssistViewSettings.html#Syncfusion_Maui_SmartComponents_DataGridAssistViewSettings_AssistViewHeaderText) property in [DataGridAssistViewSettings](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.DataGridAssistViewSettings.html) is used to change the default text displayed in the AssistView header. By default, the header text is "AI Assistant".

{% tabs %}
{% highlight xaml %}
<smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}">
    <smart:SfSmartDataGrid.AssistViewSettings>
        <smart:DataGridAssistViewSettings AssistViewHeaderText="Smart Assistant" />
    </smart:SfSmartDataGrid.AssistViewSettings>
</smart:SfSmartDataGrid>
{% endhighlight %}

{% highlight c# %}
SmartGrid.AssistViewSettings.AssistViewHeaderText = "Smart Assistant";
{% endhighlight %}
{% endtabs %}

### Show AssistView close button

The [ShowAssistViewCloseButton](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.DataGridAssistViewSettings.html#Syncfusion_Maui_SmartComponents_DataGridAssistViewSettings_ShowAssistViewCloseButton) property in [DataGridAssistViewSettings](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.DataGridAssistViewSettings.html) determines whether the close button in the AssistView header is displayed. By default, this property is set to `true`. To hide the close button, set this property to false.

{% tabs %}
{% highlight xaml %}
<smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}">
    <smart:SfSmartDataGrid.AssistViewSettings>
        <smart:DataGridAssistViewSettings ShowAssistViewCloseButton="False" />
    </smart:SfSmartDataGrid.AssistViewSettings>
</smart:SfSmartDataGrid>
{% endhighlight %}

{% highlight c# %}
SmartGrid.AssistViewSettings.ShowAssistViewCloseButton = false;
{% endhighlight %}
{% endtabs %}

### Show AssistView banner

The [ShowAssistViewBanner](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.DataGridAssistViewSettings.html#Syncfusion_Maui_SmartComponents_DataGridAssistViewSettings_ShowAssistViewBanner) property in [DataGridAssistViewSettings](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.DataGridAssistViewSettings.html) determines whether the banner area and suggestions are displayed in the AssistView. By default, this property is set to `true`.

> **Note:** To display the content defined in `AssistViewBannerTemplate` and suggestions, `ShowAssistViewBanner` must be set to `true`.

{% tabs %}
{% highlight xaml %}
<smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}">
    <smart:SfSmartDataGrid.AssistViewSettings>
        <smart:DataGridAssistViewSettings ShowAssistViewBanner="True" />
    </smart:SfSmartDataGrid.AssistViewSettings>
</smart:SfSmartDataGrid>
{% endhighlight %}
{% highlight c# %}
SmartGrid.AssistViewSettings.ShowAssistViewBanner = true;
{% endhighlight %}
{% endtabs %}

### AssistView header template

Use the [AssistViewHeaderTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.DataGridAssistViewSettings.html#Syncfusion_Maui_SmartComponents_DataGridAssistViewSettings_AssistViewHeaderTemplate) property to replace the header with a custom layout. The example below demonstrates how to add a close button using the `CloseAssistView()` method.

{% tabs %}
{% highlight xaml %}
<smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}">
        <smart:AssistViewSettings>
            <smart:DataGridAssistViewSettings.AssistViewHeaderTemplate>
                <DataTemplate>
                    <Grid Padding="10" BackgroundColor="#F5F5F5">
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition Width="*" />
                            <ColumnDefinition Width="Auto" />
                        </Grid.ColumnDefinitions>
                        <Label Text="My AI Assistant"
                               FontAttributes="Bold"
                               FontSize="18"
                               VerticalOptions="Center"
                               HorizontalOptions="Start" >
                        </Label>
                        <Button Grid.Column="1"
                                Text="✕"
                                TranslationY="-4"
                                TextColor="Red"
                                FontSize="16"
                                HeightRequest="18"
                                WidthRequest="18"
                                BackgroundColor="Transparent"
                                Clicked="OnAssistViewCloseClicked" >
                        </Button>
                    </Grid>
                </DataTemplate>
            </smart:DataGridAssistViewSettings.AssistViewHeaderTemplate>
        </smart:AssistViewSettings>
</smart:SfSmartDataGrid>
{% endhighlight %}
{% highlight c# %}
SmartGrid.AssistViewSettings.AssistViewHeaderTemplate = new DataTemplate(() =>
{
    var grid = new Grid
    {
        Padding = new Thickness(10),
        BackgroundColor = Color.FromArgb("#F5F5F5"),
        ColumnDefinitions =
        {
            new ColumnDefinition { Width = GridLength.Star },
            new ColumnDefinition { Width = GridLength.Auto }
        }
    };

    var titleLabel = new Label
    {
        Text = "My AI Assistant",
        FontAttributes = FontAttributes.Bold,
        FontSize = 18,
        VerticalOptions = LayoutOptions.Center,
        HorizontalOptions = LayoutOptions.Start
    };

    var closeButton = new Button
    {
        Text = "✕",
        TranslationY = -4,
        TextColor = Colors.Red,
        FontSize = 16,
        HeightRequest = 18,
        WidthRequest = 18,
        BackgroundColor = Colors.Transparent
    };

    closeButton.Clicked += (s, args) =>
    {
        SmartGrid.CloseAssistView();
    };
    grid.Add(titleLabel, 0, 0);
    grid.Add(closeButton, 1, 0);

    return grid;
});
{% endhighlight %}
{% endtabs %}

### AssistView banner template

Use the [AssistViewBannerTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.DataGridAssistViewSettings.html#Syncfusion_Maui_SmartComponents_DataGridAssistViewSettings_AssistViewBannerTemplate) property to customize the banner area. Set `ShowAssistViewBanner` to `true` to display this custom banner content.

> **Note:** To display the content defined in `AssistViewBannerTemplate`, you must set `ShowAssistViewBanner` to true.

{% tabs %}
{% highlight xaml %}
<smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}">
        <smart:AssistViewSettings>
            <smart:DataGridAssistViewSettings.AssistViewBannerTemplate>
                <DataTemplate>
                    <Label Text="I'm Sync AI for you"
                        FontAttributes="Bold"
                        HorizontalOptions="Center"
                        VerticalOptions="Center"
                        HorizontalTextAlignment="Center"
                        VerticalTextAlignment="Center" >
                    </Label>
                </DataTemplate>
            </smart:DataGridAssistViewSettings.AssistViewBannerTemplate>
        </smart:AssistViewSettings>
</smart:SfSmartDataGrid>
{% endhighlight %}

{% highlight c# %}
SmartGrid.AssistViewSettings.AssistViewBannerTemplate = new DataTemplate(() =>
{
    return new Label
    {
        Text = "I'm Sync AI for you",
        FontAttributes = FontAttributes.Bold,
        HorizontalOptions = LayoutOptions.Center,
        VerticalOptions = LayoutOptions.Center,
        HorizontalTextAlignment = TextAlignment.Center,
        VerticalTextAlignment = TextAlignment.Center
    };
});
{% endhighlight %}
{% endtabs %}

### AssistView editor template

Use the [AssistViewEditorTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SmartComponents.DataGridAssistViewSettings.html#Syncfusion_Maui_SmartComponents_DataGridAssistViewSettings_AssistViewEditorTemplate) property to customize the text input editor area where users enter AI commands.

{% tabs %}
{% highlight xaml %}
<smart:SfSmartDataGrid ItemsSource="{Binding OrderInfoCollection}">
        <smart:AssistViewSettings>
            <smart:DataGridAssistViewSettings.AssistViewEditorTemplate>
                <DataTemplate>
                    <Grid Padding="8" ColumnDefinitions="*,Auto">
                        <Entry x:Name="entry"
                                Placeholder="Ask the grid..."
                                Completed="Entry_Completed" >
                        </Entry>
                        <Button Text="Send"
                                Grid.Column="1"
                                Clicked="Button_Clicked" >
                        </Button>
                    </Grid>
                </DataTemplate>
            </smart:DataGridAssistViewSettings.AssistViewEditorTemplate>
        </smart:AssistViewSettings>
</smart:SfSmartDataGrid>
{% endhighlight %}

{% highlight c# %}
SmartGrid.AssistViewSettings.AssistViewEditorTemplate = new DataTemplate(() =>
{
    var grid = new Grid
    {
        Padding = new Thickness(8),
        ColumnDefinitions =
        {
            new ColumnDefinition { Width = GridLength.Star },
            new ColumnDefinition { Width = GridLength.Auto }
        }
    };

    var entry = new Entry
    {
        Placeholder = "Ask the grid..."
    };

    entry.Completed += Entry_Completed;

    var sendButton = new Button
    {
        Text = "Send"
    };

    Grid.SetColumn(sendButton, 1);

    sendButton.Clicked += Button_Clicked;

    grid.Add(entry, 0, 0);
    grid.Add(sendButton, 1, 0);

    return grid;
});
{% endhighlight %}
{% endtabs %}
