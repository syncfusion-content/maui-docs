---
layout: post
title: Primitives in .NET MAUI AI AssistView | Syncfusion®
description: Learn how to use the Model Picker and Context Usage Indicator as standalone controls in the Syncfusion® .NET MAUI AI AssistView, with their APIs.
platform: MAUI
control: SfAIAssistView
documentation: ug
---

# Primitives in .NET MAUI AI AssistView

A primitive is a control that works on its own, outside `SfAIAssistView`. The model picker and the context usage indicator are primitives. Place either one in any layout, such as a settings page or a status bar, and configure it with its own properties, templates, and events.

## Model picker

The [SfModelPicker](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html) shows the models your app offers. It appears as a button that displays the selected model. Tapping the button opens a popup list, and the user chooses a model from it. The picker hides itself when the `Models` collection has no items.

The same picker also appears in the editor of `SfAIAssistView`. The input view page describes that use.

### Public APIs

#### Models

[Models](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_Models) is an `IList<ModelInfo>` that holds the models the user can choose from. Each [ModelInfo](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html) has these properties:

- [Id](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Id): The unique identifier of the model.
- [DisplayName](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_DisplayName): The name of the model shown in the picker.
- [Description](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Description): A short text that describes the model.
- [Provider](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Provider): The name of the model provider. Grouping uses this value.
- [Consumption](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Consumption): The usage label of the model, for example `1x`. The default row shows it.
- [Icon](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Icon): An image for the model. Your templates can bind to it.

The following example defines the models in a view model:

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="7" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public IList<ModelInfo> Models { get; } = new List<ModelInfo>
    {
        new ModelInfo { Id = "gpt-4o", DisplayName = "GPT-4o", Description = "Balanced speed and quality", Provider = "OpenAI", Consumption = "1x" },
        new ModelInfo { Id = "gpt-4o-mini", DisplayName = "GPT-4o mini", Description = "Fast answers for simple requests", Provider = "OpenAI", Consumption = "0.5x" },
        new ModelInfo { Id = "claude-sonnet", DisplayName = "Claude Sonnet", Description = "Long documents and careful reasoning", Provider = "Anthropic", Consumption = "2x" },
    };

    public ModelInfo? SelectedModel { get; set; }
}

{% endhighlight %}
{% endtabs %}

Bind the collection to the `Models` property in XAML:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="6" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfModelPicker x:Name="picker" Models="{Binding Models}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfModelPicker picker = new SfModelPicker();
        ViewModel viewModel = new ViewModel();
        picker.BindingContext = viewModel;
        picker.SetBinding(SfModelPicker.ModelsProperty, "Models");
        this.Content = picker;
    }
}

{% endhighlight %}
{% endtabs %}

#### Selected model

[SelectedModel](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_SelectedModel) holds the model the user chose. The binding is two-way. The picker updates the property when the user selects a model, and your code can set it to change the selection. The value is `null` when no model is selected.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfModelPicker x:Name="picker" Models="{Binding Models}"
                          SelectedModel="{Binding SelectedModel, Mode=TwoWay}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfModelPicker picker = new SfModelPicker();
        ViewModel viewModel = new ViewModel();
        picker.BindingContext = viewModel;
        picker.SetBinding(SfModelPicker.ModelsProperty, "Models");
        picker.SetBinding(SfModelPicker.SelectedModelProperty, new Binding("SelectedModel", BindingMode.TwoWay));
        this.Content = picker;
    }
}

{% endhighlight %}
{% endtabs %}

#### Group by provider

[GroupByProvider](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_GroupByProvider) groups the list by the `Provider` value. Each group appears in the order that its provider first occurs in `Models`. The default is `false`. With grouping on, the picker needs at least two models to show. Changing the value closes an open popup.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfModelPicker x:Name="picker" Models="{Binding Models}"
                          GroupByProvider="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfModelPicker picker = new SfModelPicker();
        ViewModel viewModel = new ViewModel();
        picker.BindingContext = viewModel;
        picker.SetBinding(SfModelPicker.ModelsProperty, "Models");
        picker.GroupByProvider = true;
        this.Content = picker;
    }
}

{% endhighlight %}
{% endtabs %}

#### Anchor view

[AnchorView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_AnchorView) sets the view that the popup positions itself against. By default, the popup appears next to the picker's own button. The picker still opens when its button is tapped. Set `AnchorView` to position the popup against another view, such as a label above the picker.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="9" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<VerticalStackLayout Spacing="12">
    <Label x:Name="modelLabel" Text="Model" />
    <syncfusion:SfModelPicker x:Name="picker" Models="{Binding Models}"
                              AnchorView="{x:Reference modelLabel}" />
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="14" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        Label modelLabel = new Label { Text = "Model" };
        SfModelPicker picker = new SfModelPicker();
        ViewModel viewModel = new ViewModel();
        picker.BindingContext = viewModel;
        picker.SetBinding(SfModelPicker.ModelsProperty, "Models");
        picker.AnchorView = modelLabel;
        VerticalStackLayout layout = new VerticalStackLayout { Spacing = 12 };
        layout.Children.Add(modelLabel);
        layout.Children.Add(picker);
        this.Content = layout;
    }
}

{% endhighlight %}
{% endtabs %}

### Templates

#### Selected model template

[SelectedModelTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_SelectedModelTemplate) replaces the content that shows the selected model on the picker button. Its binding context is the selected `ModelInfo`, or `null` when no model is selected.

{% highlight xaml tabtitle="MainPage.xaml" hl_lines="9" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfModelPicker x:Name="picker" Models="{Binding Models}">
    <syncfusion:SfModelPicker.SelectedModelTemplate>
        <DataTemplate>
            <Label Text="{Binding DisplayName}"
                   VerticalOptions="Center" />
        </DataTemplate>
    </syncfusion:SfModelPicker.SelectedModelTemplate>
</syncfusion:SfModelPicker>

{% endhighlight %}

#### Model item template

[ModelItemTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_ModelItemTemplate) replaces each row in the model list. Its binding context is the `ModelInfo` of that row, so bindings reach `DisplayName`, `Consumption`, and the other `ModelInfo` properties.

{% highlight xaml tabtitle="MainPage.xaml" hl_lines="10 11" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfModelPicker x:Name="picker" Models="{Binding Models}">
    <syncfusion:SfModelPicker.ModelItemTemplate>
        <DataTemplate>
            <Grid Padding="16,8" ColumnDefinitions="*,Auto">
                <Label Text="{Binding DisplayName}" VerticalOptions="Center" />
                <Label Grid.Column="1" Text="{Binding Consumption}" VerticalOptions="Center" />
            </Grid>
        </DataTemplate>
    </syncfusion:SfModelPicker.ModelItemTemplate>
</syncfusion:SfModelPicker>

{% endhighlight %}

### Events

#### Model changing

[ModelChanging](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_ModelChanging) is raised before the selected model changes, and it is cancellable. The [ModelChangingEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelChangingEventArgs.html) provide `PreviousModel` and `ProposedModel`. Set `Cancel` to `true` to keep the current model. The event is not raised when the user selects the model that is already selected. The following example blocks one model:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfModelPicker x:Name="picker" Models="{Binding Models}"
                          ModelChanging="OnModelChanging" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13 21" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfModelPicker picker = new SfModelPicker();
        ViewModel viewModel = new ViewModel();
        picker.BindingContext = viewModel;
        picker.SetBinding(SfModelPicker.ModelsProperty, "Models");
        picker.ModelChanging += OnModelChanging;
        this.Content = picker;
    }

    private void OnModelChanging(object sender, ModelChangingEventArgs e)
    {
        if (e.ProposedModel.Id == "claude-sonnet")
        {
            e.Cancel = true;
        }
    }
}

{% endhighlight %}
{% endtabs %}

#### Model changed

[ModelChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_ModelChanged) is raised after the new model is set on `SelectedModel`. The [ModelChangedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelChangedEventArgs.html) provide `PreviousModel` and `NewModel`. The event cannot be canceled.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfModelPicker x:Name="picker" Models="{Binding Models}"
                          ModelChanged="OnModelChanged" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfModelPicker picker = new SfModelPicker();
        ViewModel viewModel = new ViewModel();
        picker.BindingContext = viewModel;
        picker.SetBinding(SfModelPicker.ModelsProperty, "Models");
        picker.ModelChanged += OnModelChanged;
        this.Content = picker;
    }

    private void OnModelChanged(object sender, ModelChangedEventArgs e)
    {
        System.Diagnostics.Debug.WriteLine($"Model: {e.NewModel?.DisplayName}");
    }
}

{% endhighlight %}
{% endtabs %}

The model picker has no commands.

## Context usage indicator

The [SfContextUsageIndicator](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html) shows how much of the model's context window the conversation uses. It displays a compact meter and count. Tapping the indicator opens a details panel. On desktop, hovering over the indicator also opens the panel. The indicator stays hidden until its `Usage` snapshot carries a context window.

`SfAIAssistView` hosts an indicator in its composer. The input view page describes that use.

#### Usage

[Usage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_Usage) holds an [AssistContextUsage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistContextUsage.html) snapshot. Assign a new snapshot when the usage changes. A snapshot with a `ContextWindow` above zero shows the indicator. A `null` value, or a snapshot without a window, hides it.

Create the snapshot with `AssistContextUsage`. Only `conversationId` is required. Pass `null` for a count that your app does not know. The constructor never throws. It replaces a negative count or a non-positive context window with zero, and it writes each replacement to the debug trace. The parameters are:

- `conversationId`: Identifies the conversation. The details panel closes when this value changes, so use a different value for each conversation. A missing value becomes an empty identity.
- `runId`: Optional. Identifies the request run that produced the counts.
- `messageId`: Optional. Identifies the message that the counts belong to.
- `providerId`: Optional. Identifies the model provider.
- `modelId`: Optional. Identifies the model that produced the counts.
- `modelDisplayName`: Optional. The model name shown in the details panel.
- `contextTokens`: The tokens that the conversation occupies now. The meter and the percentage use this value. It is not the total billed tokens across requests.
- `contextWindow`: The maximum tokens that the model accepts. The indicator needs a value above zero, and a `null` value hides it.
- `inputTokens`: The tokens sent in the request.
- `outputTokens`: The tokens the model generated.
- `cachedInputTokens`: The part of `inputTokens` that the provider served from its cache. It is included in `inputTokens`, not added to it.
- `reasoningTokens`: The tokens the model used for reasoning. The provider reports them separately from the other counts.
- `isEstimated`: Set to `true` when your app estimates the counts instead of the provider reporting them.
The following example defines a snapshot and a flag for the details panel in a view model:

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public AssistContextUsage Usage { get; } = new AssistContextUsage(
        "conversation-1",
        modelDisplayName: "GPT-4o",
        contextTokens: 2500,
        contextWindow: 128000,
        inputTokens: 1,
        outputTokens: 2528,
        cachedInputTokens: 0);

    public bool IsDetailsOpen { get; set; }
}

{% endhighlight %}
{% endtabs %}

Bind the snapshot to `Usage` in XAML:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="6" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfContextUsageIndicator x:Name="usageIndicator" Usage="{Binding Usage}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;
        usageIndicator.SetBinding(SfContextUsageIndicator.UsageProperty, "Usage");
        this.Content = usageIndicator;
    }
}

{% endhighlight %}
{% endtabs %}

#### Warning threshold

[WarningThreshold](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_WarningThreshold) is the occupancy percentage at which the indicator shows a warning. The default is `80`. The value must be finite, above zero, and below `CriticalThreshold`. Otherwise the control uses the default, and it writes the rejected value to the debug trace.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfContextUsageIndicator x:Name="usageIndicator" Usage="{Binding Usage}"
                                    WarningThreshold="70" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;
        usageIndicator.SetBinding(SfContextUsageIndicator.UsageProperty, "Usage");
        usageIndicator.WarningThreshold = 70;
        this.Content = usageIndicator;
    }
}

{% endhighlight %}
{% endtabs %}

#### Critical threshold

[CriticalThreshold](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_CriticalThreshold) is the occupancy percentage at which the indicator shows a critical state. The default is `95`. The value must be finite, above `WarningThreshold`, and at most `100`. Otherwise the control uses the default, and it writes the rejected value to the debug trace.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfContextUsageIndicator x:Name="usageIndicator" Usage="{Binding Usage}"
                                    CriticalThreshold="90" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;
        usageIndicator.SetBinding(SfContextUsageIndicator.UsageProperty, "Usage");
        usageIndicator.CriticalThreshold = 90;
        this.Content = usageIndicator;
    }
}

{% endhighlight %}
{% endtabs %}

#### Usage percentage

[UsagePercentage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_UsagePercentage) returns the occupied share of the context window as a percentage. The value can exceed `100`. It returns `null` when the occupied tokens or the window are unknown.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="8" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<VerticalStackLayout Spacing="8">
    <syncfusion:SfContextUsageIndicator x:Name="usageIndicator" Usage="{Binding Usage}" />
    <Label x:Name="percentageLabel" Text="{Binding Source={x:Reference usageIndicator}, Path=UsagePercentage}" />
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="14" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();
        Label percentageLabel = new Label();
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;
        usageIndicator.SetBinding(SfContextUsageIndicator.UsageProperty, "Usage");
        percentageLabel.SetBinding(Label.TextProperty, new Binding("UsagePercentage", source: usageIndicator));
        VerticalStackLayout layout = new VerticalStackLayout { Spacing = 8 };
        layout.Children.Add(usageIndicator);
        layout.Children.Add(percentageLabel);
        this.Content = layout;
    }
}

{% endhighlight %}
{% endtabs %}

#### Is open

[IsOpen](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_IsOpen) reports whether the details panel is open. The default is `false`. The binding is two-way. Setting the value to `true` opens the panel, and setting it to `false` closes the panel. The following example binds it to the view model from the previous section:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfContextUsageIndicator x:Name="usageIndicator" Usage="{Binding Usage}"
                                    IsOpen="{Binding IsDetailsOpen, Mode=TwoWay}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;
        usageIndicator.SetBinding(SfContextUsageIndicator.UsageProperty, "Usage");
        usageIndicator.SetBinding(SfContextUsageIndicator.IsOpenProperty, new Binding("IsDetailsOpen", BindingMode.TwoWay));
        this.Content = usageIndicator;
    }
}

{% endhighlight %}
{% endtabs %}

#### Open and close

`Open` shows the details panel, and `Close` hides it. Both methods are public, and you call them from code-behind. `Close` does not change the usage or any other state, and you can call it more than once.

N> `Open` does nothing until the indicator is attached, visible, enabled, and has a size. Call it after the page appears, not in the constructor.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="8 9" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<VerticalStackLayout Spacing="12">
    <syncfusion:SfContextUsageIndicator x:Name="usageIndicator" Usage="{Binding Usage}" />
    <Button x:Name="showDetailsButton" Text="Show details" Clicked="OnShowDetailsClicked" />
    <Button x:Name="hideDetailsButton" Text="Hide details" Clicked="OnHideDetailsClicked" />
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17 18" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    private SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();

    public MainPage()
    {
        InitializeComponent();
        Button showDetailsButton = new Button { Text = "Show details" };
        Button hideDetailsButton = new Button { Text = "Hide details" };
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;
        usageIndicator.SetBinding(SfContextUsageIndicator.UsageProperty, "Usage");
        showDetailsButton.Clicked += OnShowDetailsClicked;
        hideDetailsButton.Clicked += OnHideDetailsClicked;
        VerticalStackLayout layout = new VerticalStackLayout { Spacing = 12 };
        layout.Children.Add(usageIndicator);
        layout.Children.Add(showDetailsButton);
        layout.Children.Add(hideDetailsButton);
        this.Content = layout;
    }

    private void OnShowDetailsClicked(object sender, EventArgs e)
    {
        usageIndicator.Open();
    }

    private void OnHideDetailsClicked(object sender, EventArgs e)
    {
        usageIndicator.Close();
    }
}

{% endhighlight %}
{% endtabs %}

#### Restore usage

`RestoreUsage` replaces the current snapshot with a saved one. It closes the details panel, and it does not announce a threshold crossing. The method still raises the `UsageUpdated` event. The control does not store snapshots, so keep the saved value in your own storage. The method is called from code-behind.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        var indicator = new SfContextUsageIndicator();

        // Load the saved snapshot from your own storage.
        AssistContextUsage? savedUsage = new AssistContextUsage("conversation-1", contextTokens: 2500, contextWindow: 128000);
        indicator.RestoreUsage(savedUsage);

        this.Content = indicator;
    }
}

{% endhighlight %}
{% endtabs %}

### Templates

#### Indicator template

[IndicatorTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_IndicatorTemplate) replaces the compact content of the indicator. Its binding context is the indicator, so bindings start at `Usage` or another indicator property.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="9" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfContextUsageIndicator x:Name="usageIndicator" Usage="{Binding Usage}">
    <syncfusion:SfContextUsageIndicator.IndicatorTemplate>
        <DataTemplate>
            <Label Text="{Binding Usage.ContextTokens}"
                   FontSize="13" />
        </DataTemplate>
    </syncfusion:SfContextUsageIndicator.IndicatorTemplate>
</syncfusion:SfContextUsageIndicator>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="16" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;
        usageIndicator.SetBinding(SfContextUsageIndicator.UsageProperty, "Usage");
        usageIndicator.IndicatorTemplate = new DataTemplate(() =>
        {
            var label = new Label { FontSize = 13 };
            label.SetBinding(Label.TextProperty, "Usage.ContextTokens");
            return label;
        });
        this.Content = usageIndicator;
    }
}

{% endhighlight %}
{% endtabs %}

#### Popup template

[PopupTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_PopupTemplate) replaces the content of the details panel. Its binding context is the indicator.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="10 11" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfContextUsageIndicator x:Name="usageIndicator" Usage="{Binding Usage}">
    <syncfusion:SfContextUsageIndicator.PopupTemplate>
        <DataTemplate>
            <VerticalStackLayout Padding="16" Spacing="6">
                <Label Text="{Binding Usage.ModelDisplayName}" FontAttributes="Bold" />
                <Label Text="{Binding Usage.ContextWindow}" />
            </VerticalStackLayout>
        </DataTemplate>
    </syncfusion:SfContextUsageIndicator.PopupTemplate>
</syncfusion:SfContextUsageIndicator>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17 19" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;
        usageIndicator.SetBinding(SfContextUsageIndicator.UsageProperty, "Usage");
        usageIndicator.PopupTemplate = new DataTemplate(() =>
        {
            var layout = new VerticalStackLayout { Padding = new Thickness(16), Spacing = 6 };
            var modelName = new Label { FontAttributes = FontAttributes.Bold };
            modelName.SetBinding(Label.TextProperty, "Usage.ModelDisplayName");
            var contextWindow = new Label();
            contextWindow.SetBinding(Label.TextProperty, "Usage.ContextWindow");
            layout.Children.Add(modelName);
            layout.Children.Add(contextWindow);
            return layout;
        });
        this.Content = usageIndicator;
    }
}

{% endhighlight %}
{% endtabs %}

### Events

#### Usage updated

[UsageUpdated](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_UsageUpdated) is raised after the `Usage` snapshot is replaced with a different one. It is not raised when the new snapshot equals the current one. It is also skipped when `UsageUpdatedCommand` is set and can execute. The [UsageUpdatedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.UsageUpdatedEventArgs.html) provide `OldUsage` and `NewUsage`. The event cannot be canceled.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfContextUsageIndicator x:Name="usageIndicator" Usage="{Binding Usage}"
                                    UsageUpdated="OnUsageUpdated" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;
        usageIndicator.SetBinding(SfContextUsageIndicator.UsageProperty, "Usage");
        usageIndicator.UsageUpdated += OnUsageUpdated;
        this.Content = usageIndicator;
    }

    private void OnUsageUpdated(object sender, UsageUpdatedEventArgs e)
    {
        long? occupied = e.NewUsage?.ContextTokens;
        System.Diagnostics.Debug.WriteLine($"Context tokens: {occupied}");
    }
}

{% endhighlight %}
{% endtabs %}

### Commands

#### Usage updated command

[UsageUpdatedCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_UsageUpdatedCommand) runs when the `Usage` snapshot is replaced, in place of the `UsageUpdated` event. The command receives a `UsageUpdatedEventArgs` as its parameter. The control runs the command only when its `CanExecute` returns `true`. Otherwise the control raises the event.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10" %}

using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public ViewModel()
    {
        UsageUpdatedCommand = new Command<UsageUpdatedEventArgs>(OnUsageUpdated);
    }

    public ICommand UsageUpdatedCommand { get; }

    public AssistContextUsage? Usage { get; set; }

    private void OnUsageUpdated(UsageUpdatedEventArgs args)
    {
        System.Diagnostics.Debug.WriteLine($"Context tokens: {args.NewUsage?.ContextTokens}");
    }
}

{% endhighlight %}
{% endtabs %}

Bind the command in XAML:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfContextUsageIndicator x:Name="usageIndicator" Usage="{Binding Usage}"
                                    UsageUpdatedCommand="{Binding UsageUpdatedCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;
        usageIndicator.SetBinding(SfContextUsageIndicator.UsageProperty, "Usage");
        usageIndicator.SetBinding(SfContextUsageIndicator.UsageUpdatedCommandProperty, "UsageUpdatedCommand");
        this.Content = usageIndicator;
    }
}

{% endhighlight %}
{% endtabs %}

## Citation viewer

The [SfCitationViewer](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfCitationViewer.html) shows the sources behind a response as a compact chip. The chip displays the icons of up to four sources and the total source count. It hides itself when it has no sources. Tapping the chip raises the `Clicked` event.

`SfAIAssistView` uses this chip inside its responses. This section covers the standalone chip, which you place in your own layout.

### Public APIs

#### Sources

[Sources](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfCitationViewer.html#Syncfusion_Maui_AIAssistView_SfCitationViewer_Sources) is a list of [SourceInfo](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SourceInfo.html) objects. Each source has a `Url` and a `Title`. Use an `ObservableCollection<SourceInfo>` so that the chip updates when you add, remove or reorder sources. Changing the `Url` or `Title` of a source also updates the chip. Setting `Sources` to `null` stores an empty collection.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="6" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfCitationViewer x:Name="citationViewer" Sources="{Binding Sources}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfCitationViewer citationViewer = new SfCitationViewer();
        ViewModel viewModel = new ViewModel();
        citationViewer.BindingContext = viewModel;
        citationViewer.SetBinding(SfCitationViewer.SourcesProperty, "Sources");
        this.Content = citationViewer;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="11 12" %}

using Syncfusion.Maui.AIAssistView;
using System.Collections.ObjectModel;

public class ViewModel
{
    public ViewModel()
    {
        Sources = new ObservableCollection<SourceInfo>
        {
            new SourceInfo { Title = "Quarterly report", Url = "https://learn.microsoft.com/dotnet/maui/" },
            new SourceInfo { Title = "Release notes", Url = "https://example.com/release-notes" },
        };
    }

    public ObservableCollection<SourceInfo> Sources { get; }
}

{% endhighlight %}
{% endtabs %}

#### Source preview view

[SourcePreviewView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfCitationViewer.html#Syncfusion_Maui_AIAssistView_SfCitationViewer_SourcePreviewView) is the view that lists the sources. The chip creates the view and keeps it up to date as `Sources` changes. The chip does not place the view in its own layout, so add it to your page to show the list. Tapping a source in the list raises the `Clicked` event with that source.

The XAML declares a `ContentView` to hold the list. The code-behind places the view in that host.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="8" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<VerticalStackLayout Spacing="12">
    <syncfusion:SfCitationViewer x:Name="citationViewer" Sources="{Binding Sources}" />
    <ContentView x:Name="previewHost" />
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="14" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfCitationViewer citationViewer = new SfCitationViewer();
        ViewModel viewModel = new ViewModel();
        citationViewer.BindingContext = viewModel;
        citationViewer.SetBinding(SfCitationViewer.SourcesProperty, "Sources");
        ContentView previewHost = new ContentView();
        previewHost.Content = citationViewer.SourcePreviewView;
        VerticalStackLayout layout = new VerticalStackLayout { Spacing = 12 };
        layout.Children.Add(citationViewer);
        layout.Children.Add(previewHost);
        this.Content = layout;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="11 12" %}

using Syncfusion.Maui.AIAssistView;
using System.Collections.ObjectModel;

public class ViewModel
{
    public ViewModel()
    {
        Sources = new ObservableCollection<SourceInfo>
        {
            new SourceInfo { Title = "Quarterly report", Url = "https://learn.microsoft.com/dotnet/maui/" },
            new SourceInfo { Title = "Release notes", Url = "https://example.com/release-notes" },
        };
    }

    public ObservableCollection<SourceInfo> Sources { get; }
}

{% endhighlight %}
{% endtabs %}

### Events

#### Clicked

[Clicked](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfCitationViewer.html#Syncfusion_Maui_AIAssistView_SfCitationViewer_Clicked) is raised when the user taps the chip or a source in the source list. The [SourceClickedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SourceClickedEventArgs.html) provide a `Source` property. It is `null` when the chip itself is tapped, and it is the tapped source when the user taps an item in the list.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfCitationViewer x:Name="citationViewer" Sources="{Binding Sources}"
                             Clicked="OnCitationClicked" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfCitationViewer citationViewer = new SfCitationViewer();
        ViewModel viewModel = new ViewModel();
        citationViewer.BindingContext = viewModel;
        citationViewer.SetBinding(SfCitationViewer.SourcesProperty, "Sources");
        citationViewer.Clicked += OnCitationClicked;
        this.Content = citationViewer;
    }

    private void OnCitationClicked(object sender, SourceClickedEventArgs e)
    {
        string target = e.Source == null ? "chip" : e.Source.Title;
        System.Diagnostics.Debug.WriteLine($"Citation clicked: {target}");
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="11 12" %}

using Syncfusion.Maui.AIAssistView;
using System.Collections.ObjectModel;

public class ViewModel
{
    public ViewModel()
    {
        Sources = new ObservableCollection<SourceInfo>
        {
            new SourceInfo { Title = "Quarterly report", Url = "https://learn.microsoft.com/dotnet/maui/" },
            new SourceInfo { Title = "Release notes", Url = "https://example.com/release-notes" },
        };
    }

    public ObservableCollection<SourceInfo> Sources { get; }
}

{% endhighlight %}
{% endtabs %}

#### Closed

[Closed](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfCitationViewer.html#Syncfusion_Maui_AIAssistView_SfCitationViewer_Closed) is raised when the user taps the close button in the source list. The example hides the host of the list in its handler. The XAML declares the host, and the code-behind places the view in it.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="8" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<VerticalStackLayout Spacing="12">
    <syncfusion:SfCitationViewer x:Name="citationViewer" Sources="{Binding Sources}"
                                 Closed="OnCitationClosed" />
    <ContentView x:Name="previewHost" />
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17 26" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    private ContentView previewHost = new ContentView();

    public MainPage()
    {
        InitializeComponent();
        SfCitationViewer citationViewer = new SfCitationViewer();
        ViewModel viewModel = new ViewModel();
        citationViewer.BindingContext = viewModel;
        citationViewer.SetBinding(SfCitationViewer.SourcesProperty, "Sources");
        previewHost.Content = citationViewer.SourcePreviewView;
        citationViewer.Closed += OnCitationClosed;
        VerticalStackLayout layout = new VerticalStackLayout { Spacing = 12 };
        layout.Children.Add(citationViewer);
        layout.Children.Add(previewHost);
        this.Content = layout;
    }

    private void OnCitationClosed(object sender, EventArgs e)
    {
        previewHost.IsVisible = false;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="11 12" %}

using Syncfusion.Maui.AIAssistView;
using System.Collections.ObjectModel;

public class ViewModel
{
    public ViewModel()
    {
        Sources = new ObservableCollection<SourceInfo>
        {
            new SourceInfo { Title = "Quarterly report", Url = "https://learn.microsoft.com/dotnet/maui/" },
            new SourceInfo { Title = "Release notes", Url = "https://example.com/release-notes" },
        };
    }

    public ObservableCollection<SourceInfo> Sources { get; }
}

{% endhighlight %}
{% endtabs %}

## Agent activity

The [AssistAgentActivityContainerView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAgentActivityContainerView.html) shows the activity of one agent message: its tool calls, approval requests, and text. Place it in any layout to show agent activity outside `SfAIAssistView`. Give the view an `x:Name` in XAML so that code-behind can call its methods.

### Public APIs

#### Render activity message

[RenderActivityMessage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAgentActivityContainerView.html#Syncfusion_Maui_AIAssistView_AssistAgentActivityContainerView_RenderActivityMessage_Syncfusion_Maui_AIAssistView_IAssistItem_System_Action_Syncfusion_Maui_AIAssistView_AssistMessagePartItem_System_String_System_Object__) draws each part of an `IAssistItem` in order. Each part is routed to the view that suits its type. The optional handler receives the part, the name of the action, and a payload when the user interacts with a part.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:AssistAgentActivityContainerView x:Name="activityView" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 12 13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        AssistAgentActivityContainerView activityView = new AssistAgentActivityContainerView();

        var message = new AssistItem();
        message.Parts.Add(new AssistTextPartItem(text: "Reviewing the project files."));
        activityView.RenderActivityMessage(message, OnPartInteraction);
        this.Content = activityView;
    }

    private void OnPartInteraction(AssistMessagePartItem part, string action, object payload)
    {
    }
}

{% endhighlight %}
{% endtabs %}

#### Show approval request

[ShowApprovalRequest](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAgentActivityContainerView.html#Syncfusion_Maui_AIAssistView_AssistAgentActivityContainerView_ShowApprovalRequest_Syncfusion_Maui_AIAssistView_AssistToolCallPartItem_System_Collections_Generic_IReadOnlyList_Syncfusion_Maui_AIAssistView_ApprovalScope__System_Nullable_System_Int32__System_Action_Syncfusion_Maui_AIAssistView_ApprovalResult_Syncfusion_Maui_AIAssistView_ApprovalScope_System_String__) adds an approval card for a tool call to the container. The `offeredScopes` argument sets the choices the user can pick. The callback runs when the user decides.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        AssistAgentActivityContainerView activityView = new AssistAgentActivityContainerView();

        var toolCall = new AssistToolCallPartItem(toolCallId: "call-1", toolName: "delete_file", displayName: "Delete file");
        activityView.ShowApprovalRequest(toolCall, new[] { ApprovalScope.Once, ApprovalScope.Always }, onApprovalResolved: OnApprovalResolved);
        this.Content = activityView;
    }

    private void OnApprovalResolved(ApprovalResult result, ApprovalScope scope, string reason)
    {
    }
}

{% endhighlight %}
{% endtabs %}

#### Clear

[Clear](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAgentActivityContainerView.html#Syncfusion_Maui_AIAssistView_AssistAgentActivityContainerView_Clear) removes all activity views from the container. Call it before the container shows a new run.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    private AssistAgentActivityContainerView activityView = new AssistAgentActivityContainerView();

    public MainPage()
    {
        InitializeComponent();
        this.Content = activityView;
    }

    private void OnNewRunClicked(object sender, EventArgs e)
    {
        activityView.Clear();
    }
}

{% endhighlight %}
{% endtabs %}

## Agent selector

The [SfAgentSelector](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html) lets the user choose an agent. It adds the built-in agents `Agent`, `Ask`, and `Plan` before the agents your app supplies. Set `Display` to `Dropdown` to show a button that opens a popup, or to `List` to show the agents as a list.

### Public APIs

#### Agents

[Agents](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_Agents) is an `IList<AssistAgent>` that holds the agents your app supplies. Each [AssistAgent](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAgent.html) has a `Name`, a `Description`, a `Role`, and other fields that the selector displays.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="4" %}

<syncfusion:SfAgentSelector x:Name="agentSelector">
    <syncfusion:SfAgentSelector.Agents>
        <syncfusion:AssistAgent Name="Research" Description="Finds and summarizes sources." Role="Researcher" />
    </syncfusion:SfAgentSelector.Agents>
</syncfusion:SfAgentSelector>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();
        agentSelector.Agents.Add(new AssistAgent { Name = "Research", Description = "Finds and summarizes sources.", Role = "Researcher" });
        this.Content = agentSelector;
    }
}

{% endhighlight %}
{% endtabs %}

#### Selected agent

[SelectedAgent](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_SelectedAgent) is the agent the user has chosen. Set it in code to choose an agent when the page opens. Bind it with two-way mode to keep the view model and the selector in step.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13" %}

using System.Linq;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfAgentSelector agentSelector = new SfAgentSelector();
        agentSelector.Agents.Add(new AssistAgent { Name = "Research", Description = "Finds and summarizes sources.", Role = "Researcher" });
        agentSelector.SelectedAgent = agentSelector.Agents.First(agent => agent.Name == "Research");
        this.Content = agentSelector;
    }
}

{% endhighlight %}
{% endtabs %}

#### Display

[Display](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_Display) sets the presentation. `Dropdown` is the default. `List` shows the agents as a list.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            Display="List" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();
        agentSelector.Display = AgentSelectorDisplay.List;
        this.Content = agentSelector;
    }
}

{% endhighlight %}
{% endtabs %}

#### Unavailable agent behavior

[UnavailableAgentBehavior](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_UnavailableAgentBehavior) sets how the selector shows an agent whose `Availability` is not `Available`. `Disable` shows the agent but does not let the user select it. `Hide` removes the agent from the list. The default is `Disable`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            UnavailableAgentBehavior="Hide" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();
        agentSelector.UnavailableAgentBehavior = UnavailableAgentBehavior.Hide;
        this.Content = agentSelector;
    }
}

{% endhighlight %}
{% endtabs %}

#### Show role

[ShowRole](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_ShowRole) shows the role of each agent. The default is `true`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            ShowRole="False" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();
        agentSelector.ShowRole = false;
        this.Content = agentSelector;
    }
}

{% endhighlight %}
{% endtabs %}

#### Show availability

[ShowAvailability](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_ShowAvailability) shows the availability of each agent. The default is `false`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            ShowAvailability="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();
        agentSelector.ShowAvailability = true;
        this.Content = agentSelector;
    }
}

{% endhighlight %}
{% endtabs %}

#### Show model

[ShowModel](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_ShowModel) shows the model that each agent uses. The default is `false`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            ShowModel="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();
        agentSelector.ShowModel = true;
        this.Content = agentSelector;
    }
}

{% endhighlight %}
{% endtabs %}

#### Show capabilities

[ShowCapabilities](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_ShowCapabilities) shows the capabilities of each agent. The default is `false`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            ShowCapabilities="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();
        agentSelector.ShowCapabilities = true;
        this.Content = agentSelector;
    }
}

{% endhighlight %}
{% endtabs %}

#### Max capabilities

[MaxCapabilities](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_MaxCapabilities) sets how many capabilities the selector shows for each agent when `ShowCapabilities` is `true`. The default is `3`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="4" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            ShowCapabilities="True"
                            MaxCapabilities="5" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();
        agentSelector.ShowCapabilities = true;
        agentSelector.MaxCapabilities = 5;
        this.Content = agentSelector;
    }
}

{% endhighlight %}
{% endtabs %}

#### Placeholder

[Placeholder](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_Placeholder) sets the text the selector shows before the user chooses an agent.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            Placeholder="Choose an agent" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();
        agentSelector.Placeholder = "Choose an agent";
        this.Content = agentSelector;
    }
}

{% endhighlight %}
{% endtabs %}

#### Anchor view

[AnchorView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_AnchorView) sets the view that the popup opens beside. It changes only the position of the popup.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfAgentSelector agentSelector = new SfAgentSelector();
        Button anchorButton = new Button { Text = "Agents" };
        agentSelector.AnchorView = anchorButton;
        VerticalStackLayout layout = new VerticalStackLayout();
        layout.Children.Add(anchorButton);
        layout.Children.Add(agentSelector);
        this.Content = layout;
    }
}

{% endhighlight %}
{% endtabs %}

#### Is open

[IsOpen](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_IsOpen) returns `true` while the popup is open. Check it before you open or close the popup.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17 19" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    private SfAgentSelector agentSelector = new SfAgentSelector();

    public MainPage()
    {
        InitializeComponent();
        this.Content = agentSelector;
    }

    private void OnToggleClicked(object sender, EventArgs e)
    {
        if (agentSelector.IsOpen)
        {
            agentSelector.Close();
        }
    }
}

{% endhighlight %}
{% endtabs %}

#### Open and close

[Open](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_Open) shows the popup, and [Close](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_Close) hides it.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17 22" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    private SfAgentSelector agentSelector = new SfAgentSelector();

    public MainPage()
    {
        InitializeComponent();
        this.Content = agentSelector;
    }

    private void OnOpenClicked(object sender, EventArgs e)
    {
        agentSelector.Open();
    }

    private void OnCloseClicked(object sender, EventArgs e)
    {
        agentSelector.Close();
    }
}

{% endhighlight %}
{% endtabs %}

### Events

#### Agent changing

[AgentChanging](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_AgentChanging) is raised before the selected agent changes. The [AgentChangingEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AgentChangingEventArgs.html) gives the previous agent, the proposed agent, and whether the user made the change. Set `Cancel` to `true` to keep the current agent.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            AgentChanging="OnAgentChanging" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();

        agentSelector.AgentChanging += OnAgentChanging;
        this.Content = agentSelector;
    }

    private void OnAgentChanging(object sender, AgentChangingEventArgs e)
    {
        e.Cancel = e.ProposedAgent.Name == "Plan";
    }
}

{% endhighlight %}
{% endtabs %}

#### Agent changed

[AgentChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_AgentChanged) is raised after the selected agent changes. The [AgentChangedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AgentChangedEventArgs.html) gives the previous agent and the new agent.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            AgentChanged="OnAgentChanged" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();

        agentSelector.AgentChanged += OnAgentChanged;
        this.Content = agentSelector;
    }

    private void OnAgentChanged(object sender, AgentChangedEventArgs e)
    {
        string name = e.NewAgent?.Name;
    }
}

{% endhighlight %}
{% endtabs %}

#### Unavailable agent selected

[UnavailableAgentSelected](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_UnavailableAgentSelected) is raised when the user picks an agent that is not available. The [UnavailableAgentSelectedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.UnavailableAgentSelectedEventArgs.html) gives the agent, its availability, and the reason.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            UnavailableAgentSelected="OnUnavailableAgentSelected" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();

        agentSelector.UnavailableAgentSelected += OnUnavailableAgentSelected;
        this.Content = agentSelector;
    }

    private void OnUnavailableAgentSelected(object sender, UnavailableAgentSelectedEventArgs e)
    {
        string reason = e.Reason;
    }
}

{% endhighlight %}
{% endtabs %}

#### Opening

[Opening](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_Opening) is raised before the popup opens. Set `Cancel` to `true` to keep it closed.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            Opening="OnOpening" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="14 20" %}

using System.ComponentModel;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    private bool isBusy;

    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();

        agentSelector.Opening += OnOpening;
        this.Content = agentSelector;
    }

    private void OnOpening(object sender, CancelEventArgs e)
    {
        e.Cancel = this.isBusy;
    }
}

{% endhighlight %}
{% endtabs %}

#### Opened

[Opened](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_Opened) is raised after the popup opens.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            Opened="OnOpened" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12 16" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();

        agentSelector.Opened += OnOpened;
        this.Content = agentSelector;
    }

    private void OnOpened(object sender, EventArgs e)
    {
    }
}

{% endhighlight %}
{% endtabs %}

#### Closed

[Closed](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html#Syncfusion_Maui_AIAssistView_SfAgentSelector_Closed) is raised after the popup closes.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfAgentSelector x:Name="agentSelector"
                            Closed="OnClosed" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12 16" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentSelector agentSelector = new SfAgentSelector();

        agentSelector.Closed += OnClosed;
        this.Content = agentSelector;
    }

    private void OnClosed(object sender, EventArgs e)
    {
    }
}

{% endhighlight %}
{% endtabs %}

## Agent trace

The [SfAgentTrace](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html) shows the steps of one agent run as a list of spans. A span is one step, such as a model call, a tool call, or an approval. The user opens a span to see its details.

### Public APIs

#### Trace

[Trace](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_Trace) is the [AgentTrace](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AgentTrace.html) that the view shows. The trace holds the run status, the token counts, and a list of [AgentTraceSpan](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AgentTraceSpan.html) items.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="19 20" %}

using System;
using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();

        agentTrace.Trace = new AgentTrace
        {
            RunId = "run-1",
            Status = AgentTraceStatus.Completed,
            Spans = new List<AgentTraceSpan>
            {
                new AgentTraceSpan { Id = "span-1", Name = "Plan", Kind = AgentTraceSpanKind.Agent, Status = AgentTraceStatus.Completed, Duration = TimeSpan.FromSeconds(2) },
                new AgentTraceSpan { Id = "span-2", Name = "Search files", Kind = AgentTraceSpanKind.Tool, Status = AgentTraceStatus.Completed, Duration = TimeSpan.FromMilliseconds(800) },
            },
        };
        this.Content = agentTrace;
    }
}

{% endhighlight %}
{% endtabs %}

#### Show content

[ShowContent](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_ShowContent) shows the input, output, and error previews of each span. Set it to `true` to show the previews. The default is `false`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         ShowContent="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();
        agentTrace.ShowContent = true;
        this.Content = agentTrace;
    }
}

{% endhighlight %}
{% endtabs %}

#### Is loading

[IsLoading](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_IsLoading) shows a loading state while the spans of a run arrive. With no spans, the trace shows a skeleton. With spans, it shows a progress strip at the bottom.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         IsLoading="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();
        agentTrace.IsLoading = true;
        this.Content = agentTrace;
    }
}

{% endhighlight %}
{% endtabs %}

#### Follow live

[FollowLive](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_FollowLive) scrolls a newly added span of a running trace into view. The default is `true`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         FollowLive="False" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();
        agentTrace.FollowLive = false;
        this.Content = agentTrace;
    }
}

{% endhighlight %}
{% endtabs %}

#### Motion enabled

[MotionEnabled](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_MotionEnabled) turns the trace animations on or off. Set it to `false` when the user asks for reduced motion. The default is `true`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         MotionEnabled="False" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();
        agentTrace.MotionEnabled = false;
        this.Content = agentTrace;
    }
}

{% endhighlight %}
{% endtabs %}

#### Title

[Title](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_Title) sets the text in the header. When it is empty, the header shows the name of the first top-level span.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         Title="Run trace" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();
        agentTrace.Title = "Run trace";
        this.Content = agentTrace;
    }
}

{% endhighlight %}
{% endtabs %}

#### Expanded

[Expanded](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_Expanded) shows the spans. When it is `false`, the trace shows only the header totals and the toolbar. The default is `true`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         Expanded="False" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();
        agentTrace.Expanded = false;
        this.Content = agentTrace;
    }
}

{% endhighlight %}
{% endtabs %}

#### Show slowest span marker

[ShowSlowestSpanMarker](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_ShowSlowestSpanMarker) marks the slowest finished model or tool span. The default is `false`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         ShowSlowestSpanMarker="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();
        agentTrace.ShowSlowestSpanMarker = true;
        this.Content = agentTrace;
    }
}

{% endhighlight %}
{% endtabs %}

#### Row template

[RowTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_RowTemplate) replaces the content of each span row. Its binding context is the [AgentTraceSpan](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AgentTraceSpan.html) of the row.

{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5 6 7" %}

<syncfusion:SfAgentTrace x:Name="agentTrace">
    <syncfusion:SfAgentTrace.RowTemplate>
        <DataTemplate>
            <Label Text="{Binding Name}" />
        </DataTemplate>
    </syncfusion:SfAgentTrace.RowTemplate>
</syncfusion:SfAgentTrace>

{% endhighlight %}

#### Details template

[DetailsTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_DetailsTemplate) replaces the details panel that opens for a span. Its binding context is the [AgentTraceSpan](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AgentTraceSpan.html) that the user opened.

{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5 6 7" %}

<syncfusion:SfAgentTrace x:Name="agentTrace">
    <syncfusion:SfAgentTrace.DetailsTemplate>
        <DataTemplate>
            <Label Text="{Binding Detail}" />
        </DataTemplate>
    </syncfusion:SfAgentTrace.DetailsTemplate>
</syncfusion:SfAgentTrace>

{% endhighlight %}

#### Empty template

[EmptyTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_EmptyTemplate) replaces the view that the trace shows when it has no spans. Its binding context is an [AgentTraceTemplateContext](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AgentTraceTemplateContext.html), which gives the trace data and its state.

{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5 6 7" %}

<syncfusion:SfAgentTrace x:Name="agentTrace">
    <syncfusion:SfAgentTrace.EmptyTemplate>
        <DataTemplate>
            <Label Text="No activity yet." />
        </DataTemplate>
    </syncfusion:SfAgentTrace.EmptyTemplate>
</syncfusion:SfAgentTrace>

{% endhighlight %}

#### Is details open

[IsDetailsOpen](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_IsDetailsOpen) returns `true` while the details panel shows a span.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    SfAgentTrace agentTrace = new SfAgentTrace();

    public MainPage()
    {
        InitializeComponent();
        this.Content = agentTrace;
    }

    private void OnCheckClicked(object sender, EventArgs e)
    {
        if (agentTrace.IsDetailsOpen)
        {
        }
    }
}

{% endhighlight %}
{% endtabs %}

#### Show span details

[ShowSpanDetails](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_ShowSpanDetails_System_String_) opens the details panel for the span with the given `Id`. It returns `true` when the span is found.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    SfAgentTrace agentTrace = new SfAgentTrace();

    public MainPage()
    {
        InitializeComponent();
        this.Content = agentTrace;
    }

    private void OnShowClicked(object sender, EventArgs e)
    {
        agentTrace.ShowSpanDetails("span-2");
    }
}

{% endhighlight %}
{% endtabs %}

#### Hide span details

[HideSpanDetails](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_HideSpanDetails) closes the details panel.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    SfAgentTrace agentTrace = new SfAgentTrace();

    public MainPage()
    {
        InitializeComponent();
        this.Content = agentTrace;
    }

    private void OnHideClicked(object sender, EventArgs e)
    {
        agentTrace.HideSpanDetails();
    }
}

{% endhighlight %}
{% endtabs %}

#### Merge spans

[MergeSpans](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_MergeSpans_System_Collections_Generic_IEnumerable_Syncfusion_Maui_AIAssistView_AgentTraceSpan__) adds new spans to the trace and updates the spans that already exist. Use it to show a run as it progresses, without replacing the whole trace.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    SfAgentTrace agentTrace = new SfAgentTrace();

    public MainPage()
    {
        InitializeComponent();
        this.Content = agentTrace;
    }

    private void OnSpanReceived(IEnumerable<AgentTraceSpan> spans)
    {
        agentTrace.MergeSpans(spans);
    }
}

{% endhighlight %}
{% endtabs %}

#### Scroll to span

[ScrollToSpan](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_ScrollToSpan_System_String_) scrolls the span with the given `Id` into view. It returns `true` when the span is found.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    SfAgentTrace agentTrace = new SfAgentTrace();

    public MainPage()
    {
        InitializeComponent();
        this.Content = agentTrace;
    }

    private void OnScrollClicked(object sender, EventArgs e)
    {
        agentTrace.ScrollToSpan("span-2");
    }
}

{% endhighlight %}
{% endtabs %}

#### Select span

[SelectSpan](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_SelectSpan_System_String_) selects the span with the given `Id` and opens its details. It has the same effect as `ShowSpanDetails`.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    SfAgentTrace agentTrace = new SfAgentTrace();

    public MainPage()
    {
        InitializeComponent();
        this.Content = agentTrace;
    }

    private void OnSelectClicked(object sender, EventArgs e)
    {
        agentTrace.SelectSpan("span-2");
    }
}

{% endhighlight %}
{% endtabs %}

#### Next error

[NextError](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_NextError) moves to the next span that has an error and returns `true` when it finds one.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    SfAgentTrace agentTrace = new SfAgentTrace();

    public MainPage()
    {
        InitializeComponent();
        this.Content = agentTrace;
    }

    private void OnNextErrorClicked(object sender, EventArgs e)
    {
        agentTrace.NextError();
    }
}

{% endhighlight %}
{% endtabs %}

#### Expand all and collapse all

[ExpandAll](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_ExpandAll) opens every span that has child spans. [CollapseAll](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_CollapseAll) closes them.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17 22" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    SfAgentTrace agentTrace = new SfAgentTrace();

    public MainPage()
    {
        InitializeComponent();
        this.Content = agentTrace;
    }

    private void OnExpandClicked(object sender, EventArgs e)
    {
        agentTrace.ExpandAll();
    }

    private void OnCollapseClicked(object sender, EventArgs e)
    {
        agentTrace.CollapseAll();
    }
}

{% endhighlight %}
{% endtabs %}

### Events

#### Span details opening

[SpanDetailsOpening](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_SpanDetailsOpening) is raised before the details panel opens for a span. Set `Cancel` to `true` to keep the panel closed. The [SfAgentTraceSpanCancelEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTraceSpanCancelEventArgs.html) gives the span `Id`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         SpanDetailsOpening="OnSpanDetailsOpening" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();

        agentTrace.SpanDetailsOpening += OnSpanDetailsOpening;
        this.Content = agentTrace;
    }

    private void OnSpanDetailsOpening(object sender, SfAgentTraceSpanCancelEventArgs e)
    {
        e.Cancel = e.SpanId == "span-1";
    }
}

{% endhighlight %}
{% endtabs %}

#### Span details opened

[SpanDetailsOpened](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_SpanDetailsOpened) is raised after the details panel opens for a span. The [SfAgentTraceSpanEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTraceSpanEventArgs.html) gives the span `Id`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         SpanDetailsOpened="OnSpanDetailsOpened" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();

        agentTrace.SpanDetailsOpened += OnSpanDetailsOpened;
        this.Content = agentTrace;
    }

    private void OnSpanDetailsOpened(object sender, SfAgentTraceSpanEventArgs e)
    {
        string spanId = e.SpanId;
    }
}

{% endhighlight %}
{% endtabs %}

#### Span toggling

[SpanToggling](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_SpanToggling) is raised before a span expands or collapses. Set `Cancel` to `true` to keep the span as it is.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         SpanToggling="OnSpanToggling" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();

        agentTrace.SpanToggling += OnSpanToggling;
        this.Content = agentTrace;
    }

    private void OnSpanToggling(object sender, SfAgentTraceSpanCancelEventArgs e)
    {
        e.Cancel = e.IsExpanded;
    }
}

{% endhighlight %}
{% endtabs %}

#### Span toggled

[SpanToggled](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_SpanToggled) is raised after a span expands or collapses. The [SfAgentTraceSpanEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTraceSpanEventArgs.html) gives the span `Id` and whether it is expanded.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         SpanToggled="OnSpanToggled" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();

        agentTrace.SpanToggled += OnSpanToggled;
        this.Content = agentTrace;
    }

    private void OnSpanToggled(object sender, SfAgentTraceSpanEventArgs e)
    {
        bool expanded = e.IsExpanded;
    }
}

{% endhighlight %}
{% endtabs %}

#### Details closed

[DetailsClosed](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_DetailsClosed) is raised after the details panel closes.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         DetailsClosed="OnDetailsClosed" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12 16" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();

        agentTrace.DetailsClosed += OnDetailsClosed;
        this.Content = agentTrace;
    }

    private void OnDetailsClosed(object sender, EventArgs e)
    {
    }
}

{% endhighlight %}
{% endtabs %}

#### Filter changing

[FilterChanging](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_FilterChanging) is raised before the span filter changes. The [AgentTraceFilterChangingEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AgentTraceFilterChangingEventArgs.html) gives the span kinds, the failed-only flag, and the open-only flag. Set `Cancel` to `true` to keep the current filter.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfAgentTrace x:Name="agentTrace"
                         FilterChanging="OnFilterChanging" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();

        agentTrace.FilterChanging += OnFilterChanging;
        this.Content = agentTrace;
    }

    private void OnFilterChanging(object sender, AgentTraceFilterChangingEventArgs e)
    {
        e.Cancel = e.Failed;
    }
}

{% endhighlight %}
{% endtabs %}

## Approval card

The [ToolApprovalCardView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolApprovalCardView.html) asks the user to approve or deny a tool call. It shows the tool name, the risk, and the fields that the tool will change. The user picks one of the scopes the app offers: `Once`, `ThisConversation`, or `Always`.

### Public APIs

#### Bind to approval request

[BindToApprovalRequest](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolApprovalCardView.html#Syncfusion_Maui_AIAssistView_ToolApprovalCardView_BindToApprovalRequest_Syncfusion_Maui_AIAssistView_AssistToolCallPartItem_System_Collections_Generic_IReadOnlyList_Syncfusion_Maui_AIAssistView_ApprovalScope__System_Nullable_System_Int32__System_Action_Syncfusion_Maui_AIAssistView_ApprovalResult_Syncfusion_Maui_AIAssistView_ApprovalScope_System_String__) connects the card to a tool call. The `offeredScopes` argument sets the choices. The callback receives the result, the scope, and the reason when the user decides.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:ToolApprovalCardView x:Name="approvalCard" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        ToolApprovalCardView approvalCard = new ToolApprovalCardView();

        var toolCall = new AssistToolCallPartItem(toolCallId: "call-2", toolName: "delete_file", displayName: "Delete file");
        approvalCard.BindToApprovalRequest(toolCall, new[] { ApprovalScope.Once, ApprovalScope.Always }, onApprovalResolved: OnApprovalResolved);
        this.Content = approvalCard;
    }

    private void OnApprovalResolved(ApprovalResult result, ApprovalScope scope, string reason)
    {
    }
}

{% endhighlight %}
{% endtabs %}

## Tool call

The [ToolCallCardView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolCallCardView.html) shows one tool call: the tool name, its arguments, its state, and its result. The data comes from an [AssistToolCallPartItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistToolCallPartItem.html), which describes the call.

### Public APIs

#### Assist tool call part item

Create an [AssistToolCallPartItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistToolCallPartItem.html) with the tool call ID, the tool name, and the display name. Pass it to a card, or add it to the `Parts` of an assist item.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        ToolCallCardView toolCard = new ToolCallCardView();

        var toolCall = new AssistToolCallPartItem(toolCallId: "call-1", toolName: "search_files", displayName: "Search files");
        toolCard.BindToToolCallPart(toolCall);
        this.Content = toolCard;
    }
}

{% endhighlight %}
{% endtabs %}

#### Bind to tool call part

[BindToToolCallPart](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolCallCardView.html#Syncfusion_Maui_AIAssistView_ToolCallCardView_BindToToolCallPart_Syncfusion_Maui_AIAssistView_AssistToolCallPartItem_) shows the tool call in the card. The card updates as the properties of the tool call change.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:ToolCallCardView x:Name="toolCard" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        ToolCallCardView toolCard = new ToolCallCardView();

        var toolCall = new AssistToolCallPartItem(toolCallId: "call-1", toolName: "search_files", displayName: "Search files");
        toolCard.BindToToolCallPart(toolCall);
        this.Content = toolCard;
    }
}

{% endhighlight %}
{% endtabs %}
