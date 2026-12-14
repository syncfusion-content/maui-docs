---
layout: post
title: Prompt input view in .NET MAUI AI AssistView | Syncfusion®
description: Learn how to use the SfPromptInputView control in the Syncfusion® .NET MAUI AI AssistView to enter prompts and attachments, with its APIs, templates, events and commands.
platform: MAUI
control: SfAIAssistView
documentation: ug
---

# Prompt input view in .NET MAUI AI AssistView

The [SfPromptInputView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html) is the editor where users type a prompt, add attachments and send the prompt. `SfAIAssistView` creates a default prompt input view. You can also place the control in your own layout when you need the editor without the conversation list.

The sections below cover the public APIs, templates, events and commands of the control. For the action buttons, the stop button, slash commands and topic mentions, see the related sections of the Customizing input view page.

## Public APIs

### Input text

[InputText](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_InputText) sets the text in the editor. It supports two-way binding, so the bound property updates as the user types.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              InputText="{Binding PromptText, Mode=TwoWay}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        ViewModel viewModel = new ViewModel();
        promptInputView.BindingContext = viewModel;
        promptInputView.SetBinding(SfPromptInputView.InputTextProperty, new Binding("PromptText", BindingMode.TwoWay));
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="13 14" %}

using System.ComponentModel;

public class ViewModel : INotifyPropertyChanged
{
    private string promptText = string.Empty;

    public string PromptText
    {
        get => promptText;
        set
        {
            promptText = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(PromptText)));
        }
    }

    public event PropertyChangedEventHandler? PropertyChanged;
}

{% endhighlight %}
{% endtabs %}

### Placeholder

[Placeholder](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_Placeholder) sets the text that the editor shows when it is empty.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              Placeholder="Ask a question" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.Placeholder = "Ask a question";
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

### Is expandable

[IsExpandable](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_IsExpandable) lets the editor grow to hold several lines of text. The default value is `false`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              IsExpandable="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.IsExpandable = true;
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

### Max lines

[MaxLines](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_MaxLines) sets the number of lines that the editor shows before it scrolls. The editor starts at one line and grows as the user types until it reaches this value. The default value is `5`. A value that is not positive is treated as `1`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              MaxLines="8" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.MaxLines = 8;
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

### Show speech to text button

[ShowSpeechToTextButton](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_ShowSpeechToTextButton) shows or hides the speech-to-text button. The default value is `true`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              ShowSpeechToTextButton="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.ShowSpeechToTextButton = true;
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

### Send button icon

[SendButtonIcon](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_SendButtonIcon) sets the image of the send button.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              SendButtonIcon="send.png" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.SendButtonIcon = ImageSource.FromFile("send.png");
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

### Stop responding icon

[StopRespondingIcon](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_StopRespondingIcon) sets the image of the stop button that appears while a response is generated.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              StopRespondingIcon="stop.png" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.StopRespondingIcon = ImageSource.FromFile("stop.png");
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

### Enable stop responding

[EnableStopResponding](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_EnableStopResponding) turns the stop button on or off. The default value is `true`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              EnableStopResponding="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.EnableStopResponding = true;
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

### Is generating response

[IsGeneratingResponse](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_IsGeneratingResponse) shows the stop button in place of the send button while the app generates a response. Set it to `true` when a request starts and to `false` when the response ends. The stop button needs `EnableStopResponding` set to `true`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              IsGeneratingResponse="{Binding IsBusy}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        ViewModel viewModel = new ViewModel();
        promptInputView.BindingContext = viewModel;
        promptInputView.SetBinding(SfPromptInputView.IsGeneratingResponseProperty, "IsBusy");
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="13 14" %}

using System.ComponentModel;

public class ViewModel : INotifyPropertyChanged
{
    private bool isBusy;

    public bool IsBusy
    {
        get => isBusy;
        set
        {
            isBusy = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(IsBusy)));
        }
    }

    public event PropertyChangedEventHandler? PropertyChanged;
}

{% endhighlight %}
{% endtabs %}

### Show tooltip

[ShowTooltip](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_ShowTooltip) shows or hides the tooltips of the built-in buttons. The default value is `true`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              ShowTooltip="False" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.ShowTooltip = false;
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

### Attachments

[Attachments](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_Attachments) sets the files that are attached to the prompt. Each item implements `IPromptAttachment`. Use an `ObservableCollection` so that the view updates when the collection changes.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              Attachments="{Binding Files}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        ViewModel viewModel = new ViewModel();
        promptInputView.BindingContext = viewModel;
        promptInputView.SetBinding(SfPromptInputView.AttachmentsProperty, "Files");
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="9 12" %}

using Syncfusion.Maui.AIAssistView;
using System.Collections.ObjectModel;

public class ViewModel
{
    public ViewModel()
    {
        Files = new ObservableCollection<IPromptAttachment>();
    }

    public ObservableCollection<IPromptAttachment> Files { get; }
}

{% endhighlight %}
{% endtabs %}

### Allow multiple pick

[AllowMultiplePick](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_AllowMultiplePick) lets the user pick several files at a time. The default value is `true`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              AllowMultiplePick="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.AllowMultiplePick = true;
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

### Prevent duplicate attachments

[PreventDuplicateAttachments](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_PreventDuplicateAttachments) stops the same file from being added twice. The default value is `false`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              PreventDuplicateAttachments="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.PreventDuplicateAttachments = true;
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

### Max attachment count

[MaxAttachmentCount](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_MaxAttachmentCount) sets the largest number of attachments that a prompt can hold. The default value is `10`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              MaxAttachmentCount="3" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.MaxAttachmentCount = 3;
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

### Prompt topic items source

[PromptTopicItemsSource](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_PromptTopicItemsSource) sets the topics that the user can mention with the `#` character. Each item is a `PromptTopicItem` with an `Id` and a `Text`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              PromptTopicItemsSource="{Binding Topics}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        ViewModel viewModel = new ViewModel();
        promptInputView.BindingContext = viewModel;
        promptInputView.SetBinding(SfPromptInputView.PromptTopicItemsSourceProperty, "Topics");
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="9 11" %}

using Syncfusion.Maui.AIAssistView;
using System.Collections.ObjectModel;

public class ViewModel
{
    public ViewModel()
    {
        Topics = new ObservableCollection<PromptTopicItem>
        {
            new PromptTopicItem { Id = "sales", Text = "Sales report" },
        };
    }

    public ObservableCollection<PromptTopicItem> Topics { get; }
}

{% endhighlight %}
{% endtabs %}

### Prompt input command items source

[PromptInputCommandItemsSource](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_PromptInputCommandItemsSource) sets the commands that appear when the user types `/`. Each item is a `PromptInputCommand` with a `Name`, a `Description` and a `Context`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              PromptInputCommandItemsSource="{Binding Commands}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="9 11" %}

using Syncfusion.Maui.AIAssistView;
using System.Collections.ObjectModel;

public class ViewModel
{
    public ViewModel()
    {
        Commands = new ObservableCollection<PromptInputCommand>
        {
            new PromptInputCommand { Name = "summarize", Description = "Summarize the text" },
        };
    }

    public ObservableCollection<PromptInputCommand> Commands { get; }
}

{% endhighlight %}
{% endtabs %}

### Selected prompt input command

[SelectedPromptInputCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_SelectedPromptInputCommand) returns the slash command that is active in the editor, or `null` when no command is active. The control sets the value when the user picks a command. Read it when a request is sent.

## Templates

### Send button template

[SendButtonTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_SendButtonTemplate) replaces the content of the send button. Use it when the button needs more than an image, such as a label and an image together.

{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5 6 7 8" %}

<syncfusion:SfPromptInputView x:Name="promptInputView">
    <syncfusion:SfPromptInputView.SendButtonTemplate>
        <DataTemplate>
            <HorizontalStackLayout Spacing="4">
                <Image Source="send.png" WidthRequest="16" HeightRequest="16" />
                <Label Text="Send" VerticalOptions="Center" />
            </HorizontalStackLayout>
        </DataTemplate>
    </syncfusion:SfPromptInputView.SendButtonTemplate>
</syncfusion:SfPromptInputView>

{% endhighlight %}

### Stop responding template

[StopRespondingTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_StopRespondingTemplate) replaces the content of the stop button that appears while a response is generated.

{% highlight xaml tabtitle="MainPage.xaml" hl_lines="4 5 6 7" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              EnableStopResponding="True">
    <syncfusion:SfPromptInputView.StopRespondingTemplate>
        <DataTemplate>
            <Label Text="Stop" VerticalOptions="Center" />
        </DataTemplate>
    </syncfusion:SfPromptInputView.StopRespondingTemplate>
</syncfusion:SfPromptInputView>

{% endhighlight %}

### Attachment item template

[AttachmentItemTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_AttachmentItemTemplate) replaces the view of each attachment. Each item is a `PromptAttachment`. Bind to its `FileName` and `FileSize` properties.

{% highlight xaml tabtitle="MainPage.xaml" hl_lines="4 5 6 7 8" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              Attachments="{Binding Files}">
    <syncfusion:SfPromptInputView.AttachmentItemTemplate>
        <DataTemplate>
            <Label Text="{Binding FileName}"
                   VerticalOptions="Center" />
        </DataTemplate>
    </syncfusion:SfPromptInputView.AttachmentItemTemplate>
</syncfusion:SfPromptInputView>

{% endhighlight %}

### Tooltip template

[TooltipTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_TooltipTemplate) replaces the default tooltip of each built-in button. The tooltips appear when `ShowTooltip` is `true`.

{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5 6 7 8" %}

<syncfusion:SfPromptInputView x:Name="promptInputView">
    <syncfusion:SfPromptInputView.TooltipTemplate>
        <DataTemplate>
            <Border Padding="8,4" StrokeShape="RoundRectangle 6">
                <Label Text="Help" TextColor="White" />
            </Border>
        </DataTemplate>
    </syncfusion:SfPromptInputView.TooltipTemplate>
</syncfusion:SfPromptInputView>

{% endhighlight %}

## Events

### Send prompt event

[SendPrompt](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_SendPrompt) is raised when the user sends a prompt. The event arguments give the `Text` of the prompt and its `Attachments`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              SendPrompt="OnSendPrompt" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17 18" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();

        promptInputView.SendPrompt += OnSendPrompt;
        this.Content = promptInputView;
    }

    private void OnSendPrompt(object sender, SendPromptEventArgs e)
    {
        string text = e.Text;
        int attachmentCount = e.Attachments?.Count ?? 0;
    }
}

{% endhighlight %}
{% endtabs %}

### Stop responding event

[StopResponding](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_StopResponding) is raised when the user taps the stop button. The event has no custom arguments. Cancel the request in your app when this event is raised.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              StopResponding="OnStopResponding" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12 16" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();

        promptInputView.StopResponding += OnStopResponding;
        this.Content = promptInputView;
    }

    private void OnStopResponding(object sender, EventArgs e)
    {
        // Cancel the running request here.
    }
}

{% endhighlight %}
{% endtabs %}

### Topic selected event

[TopicSelected](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_TopicSelected) is raised when the user selects a topic after typing `#`. The event arguments give the selected `Topic`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              TopicSelected="OnTopicSelected" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();

        promptInputView.TopicSelected += OnTopicSelected;
        this.Content = promptInputView;
    }

    private void OnTopicSelected(object sender, PromptTopicSelectedEventArgs e)
    {
        string text = e.Topic.Text;
    }
}

{% endhighlight %}
{% endtabs %}

### Prompt input command selected event

[PromptInputCommandSelected](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_PromptInputCommandSelected) is raised when the user selects a slash command, and when the active command is cleared. The event arguments give the `Command`, which is `null` when the command is cleared.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              PromptInputCommandSelected="OnCommandSelected" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();

        promptInputView.PromptInputCommandSelected += OnCommandSelected;
        this.Content = promptInputView;
    }

    private void OnCommandSelected(object sender, PromptInputCommandSelectedEventArgs e)
    {
        string? name = e.Command?.Name;
    }
}

{% endhighlight %}
{% endtabs %}

## Commands

### Send prompt command

[SendPromptCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_SendPromptCommand) runs when the user sends a prompt. The command parameter is the `SendPromptEventArgs` object, which gives the `Text` and the `Attachments`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              SendPromptCommand="{Binding SendCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10 17" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;
using System.Windows.Input;

public class ViewModel
{
    public ViewModel()
    {
        SendCommand = new Command<SendPromptEventArgs>(OnSend);
    }

    public ICommand SendCommand { get; }

    private void OnSend(SendPromptEventArgs args)
    {
        string text = args.Text;
    }
}

{% endhighlight %}
{% endtabs %}

### Stop responding command

[StopRespondingCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html#Syncfusion_Maui_AIAssistView_SfPromptInputView_StopRespondingCommand) runs when the user taps the stop button. The control passes no command parameter.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              StopRespondingCommand="{Binding StopCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="9 14" %}

using Microsoft.Maui.Controls;
using System.Windows.Input;

public class ViewModel
{
    public ViewModel()
    {
        StopCommand = new Command(OnStop);
    }

    public ICommand StopCommand { get; }

    private void OnStop()
    {
        // Cancel the running request here.
    }
}

{% endhighlight %}
{% endtabs %}
