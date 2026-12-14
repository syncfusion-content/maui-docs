---
layout: post
title: Primitives in .NET MAUI AI AssistView | Syncfusion®
description: Learn how to use the Model Picker, Prompt Input View, Conversation View, Context Usage Indicator, Citation Viewer, Agent Activity, Agent Selector, Agent Trace, Approval Card, and Tool Call as standalone controls in the Syncfusion® .NET MAUI AI AssistView, with their APIs.
platform: MAUI
control: SfAIAssistView
documentation: ug
---

# Primitives in .NET MAUI AI AssistView

Primitive controls provide standalone functionality without requiring SfAIAssistView. These controls can be used independently in different parts of an application and configured using their respective properties, templates, and events.

## Prompt input view

The [SfPromptInputView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html) is the editor where the user writes a prompt. It also provides the send button, the stop button, the action buttons, the attachment chips, and the context usage indicator. You can add input suggestions to it: auto suggestions, slash commands, and topic mentions. Each one is described in [Input suggestions](#input-suggestions).

The following example sets the placeholder and handles the prompt that the user sends:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3 4" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              Placeholder="Ask a question"
                              SendPrompt="OnSendPrompt" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="9 10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.Placeholder = "Ask a question";
        promptInputView.SendPrompt += OnSendPrompt;
        this.Content = promptInputView;
    }

    private void OnSendPrompt(object sender, SendPromptEventArgs e)
    {
        string prompt = e.Text;
    }
}

{% endhighlight %}
{% endtabs %}

The following table lists the properties of `SfPromptInputView`. Each property is a bindable property, so you can set it in XAML or bind it to a view model.

<table>
<tr>
<th> Property </th>
<th> Type </th>
<th> Default </th>
<th> Description </th>
</tr>
<tr>
<td> InputText </td>
<td> <code>string</code> </td>
<td> <code>string.Empty</code> </td>
<td> The text in the editor. The binding is two-way. </td>
</tr>
<tr>
<td> Placeholder </td>
<td> <code>string</code> </td>
<td> The localized default text </td>
<td> The hint shown when the editor is empty. An empty value restores the default text. </td>
</tr>
<tr>
<td> SendButtonIcon </td>
<td> <code>ImageSource</code> </td>
<td> <code>null</code> </td>
<td> The icon of the send button. </td>
</tr>
<tr>
<td> SendButtonTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> The template that replaces the content of the send button. </td>
</tr>
<tr>
<td> StopRespondingIcon </td>
<td> <code>ImageSource</code> </td>
<td> <code>null</code> </td>
<td> The icon of the stop button. </td>
</tr>
<tr>
<td> StopRespondingTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> The template that replaces the content of the stop button. </td>
</tr>
<tr>
<td> EnableStopResponding </td>
<td> <code>bool</code> </td>
<td> <code>true</code> </td>
<td> Turns the stop button on or off. </td>
</tr>
<tr>
<td> IsGeneratingResponse </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Switches between the send button and the stop button. </td>
</tr>
<tr>
<td> ShowActionButtons </td>
<td> <code>bool</code> </td>
<td> <code>true</code> </td>
<td> Shows or hides the action buttons. </td>
</tr>
<tr>
<td> ActionButtonPosition </td>
<td> <code>ActionButtonPosition</code> </td>
<td> <code>Start</code> </td>
<td> The side of the editor where the action buttons appear. The values are <code>Start</code> and <code>End</code>. </td>
</tr>
<tr>
<td> ActionButtonType </td>
<td> <code>ActionButtonType</code> </td>
<td> <code>AttachmentButton</code> </td>
<td> The type of the action button. When the value is <code>AttachmentButton</code>, the view adds an attach-file action. </td>
</tr>
<tr>
<td> ActionButtonIcon </td>
<td> <code>ImageSource</code> </td>
<td> <code>null</code> </td>
<td> The icon of the action button. </td>
</tr>
<tr>
<td> ActionButtons </td>
<td> <code>ObservableCollection&lt;ActionButton&gt;</code> </td>
<td> <code>null</code> </td>
<td> The action buttons shown in the attachment popup. </td>
</tr>
<tr>
<td> AttachmentItemTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> The template for each attachment chip. </td>
</tr>
<tr>
<td> ShowSpeechToTextButton </td>
<td> <code>bool</code> </td>
<td> <code>true</code> </td>
<td> Shows or hides the microphone button. </td>
</tr>
<tr>
<td> IsExpandable </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows or hides the expand button that opens a larger editor. </td>
</tr>
<tr>
<td> AllowMultiplePick </td>
<td> <code>bool</code> </td>
<td> <code>true</code> </td>
<td> Allows the user to pick more than one attachment at a time. </td>
</tr>
<tr>
<td> PreventDuplicateAttachments </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Stops the same attachment from being added twice. </td>
</tr>
<tr>
<td> MaxAttachmentCount </td>
<td> <code>int</code> </td>
<td> <code>10</code> </td>
<td> The maximum number of attachments. Extra attachments are removed. </td>
</tr>
<tr>
<td> MaxLines </td>
<td> <code>int</code> </td>
<td> <code>5</code> </td>
<td> The number of lines the editor shows before it scrolls vertically. </td>
</tr>
<tr>
<td> Attachments </td>
<td> <code>IList&lt;IPromptAttachment&gt;</code> </td>
<td> <code>null</code> </td>
<td> The attachments that the user added. The binding is two-way. </td>
</tr>
<tr>
<td> SendPromptCommand </td>
<td> <code>ICommand</code> </td>
<td> <code>null</code> </td>
<td> The command that runs when the user sends a prompt. See <a href="#events-and-commands">Events and commands</a>. </td>
</tr>
<tr>
<td> StopRespondingCommand </td>
<td> <code>ICommand</code> </td>
<td> <code>null</code> </td>
<td> The command that runs when the user taps the stop button. </td>
</tr>
<tr>
<td> PromptAutoSuggestionOverlay </td>
<td> <code>PromptAutoSuggestionOverlay</code> </td>
<td> A new instance </td>
<td> The settings and items of the auto suggestion overlay. See the next table. </td>
</tr>
<tr>
<td> PromptTopicItemsSource </td>
<td> <code>IEnumerable&lt;PromptTopicItem&gt;</code> </td>
<td> <code>null</code> </td>
<td> The topics that appear when the user types <code>#</code>. </td>
</tr>
<tr>
<td> PromptInputCommandItemsSource </td>
<td> <code>IEnumerable&lt;PromptInputCommand&gt;</code> </td>
<td> <code>null</code> </td>
<td> The slash commands that appear when the user types <code>/</code>. </td>
</tr>
<tr>
<td> SelectedPromptInputCommand </td>
<td> <code>PromptInputCommand</code> </td>
<td> <code>null</code> </td>
<td> The slash command that the user selected last. Only the view sets this property. </td>
</tr>
<tr>
<td> ShowTooltip </td>
<td> <code>bool</code> </td>
<td> <code>true</code> </td>
<td> Shows or hides the tooltips of the buttons. </td>
</tr>
<tr>
<td> TooltipTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> The template for the tooltip content. </td>
</tr>
</table>

![Syncfusion .NET MAUI AI AssistView Agents](Images/primitives/maui-assistview-primitives-promptinputview.gif)

The `PromptAutoSuggestionOverlay` class holds the settings for the auto suggestion list. The following table lists its properties.

<table>
<tr>
<th> Property </th>
<th> Type </th>
<th> Default </th>
<th> Description </th>
</tr>
<tr>
<td> AutoSuggestions </td>
<td> <code>IList&lt;IPromptSuggestion&gt;</code> </td>
<td> <code>null</code> </td>
<td> The suggestions that the overlay shows. </td>
</tr>
<tr>
<td> AutoSuggestionTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> The template for each suggestion row. </td>
</tr>
<tr>
<td> ItemSelectedCommand </td>
<td> <code>ICommand</code> </td>
<td> <code>null</code> </td>
<td> The command that runs when the user selects a suggestion. The parameter is the selected <code>IPromptSuggestion</code>. </td>
</tr>
<tr>
<td> MinimumPrefixCharacters </td>
<td> <code>int</code> </td>
<td> <code>1</code> </td>
<td> The number of characters the user types before the overlay requests suggestions. </td>
</tr>
<tr>
<td> CancelRequest </td>
<td> <code>bool</code> </td>
<td> <code>true</code> </td>
<td> When <code>true</code>, selecting a suggestion fills the editor and does not send the prompt. When <code>false</code>, selecting a suggestion sends it. </td>
</tr>
<tr>
<td> IsOpen </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows whether the overlay is open. Only the view sets this property. </td>
</tr>
<tr>
<td> SuggestionOpenDelay </td>
<td> <code>int</code> </td>
<td> <code>200</code> </td>
<td> The delay, in milliseconds, before the suggestion query runs. </td>
</tr>
<tr>
<td> AllowGrouping </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Groups the suggestions by their <code>Category</code> value. </td>
</tr>
<tr>
<td> GroupHeaderTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> The template for each group header. When <code>null</code>, the view uses its default header. </td>
</tr>
</table>

The item types have their own properties. The following table lists them.

<table>
<tr>
<th> Type </th>
<th> Properties </th>
<th> Description </th>
</tr>
<tr>
<td> <code>PromptSuggestion</code> </td>
<td> <code>Text</code> (<code>string</code>, default <code>null</code>), <code>ImageSource</code> (<code>ImageSource</code>, default <code>null</code>), <code>Category</code> (<code>string</code>, default <code>string.Empty</code>) </td>
<td> A suggestion row in the auto suggestion overlay. </td>
</tr>
<tr>
<td> <code>PromptInputCommand</code> </td>
<td> <code>Name</code> and <code>Description</code> (<code>string</code>, default <code>string.Empty</code>), <code>Context</code> (<code>string</code>) </td>
<td> A slash command. </td>
</tr>
<tr>
<td> <code>PromptTopicItem</code> </td>
<td> <code>Id</code>, <code>Text</code>, <code>Description</code>, and <code>Context</code> (<code>string</code>, default <code>string.Empty</code>) </td>
<td> A topic that the user can mention with <code>#</code>. </td>
</tr>
</table>

### Input suggestions

Input suggestions help the user while they type. The view offers three kinds: auto suggestions, slash commands, and topic mentions.

#### Auto suggestions

Auto suggestions are a list of `PromptSuggestion` items that the overlay shows while the user types. Set the list on the `AutoSuggestions` property of the `PromptAutoSuggestionOverlay`. The overlay appears when the user has typed at least the number of characters set by `MinimumPrefixCharacters`, and the request waits for `SuggestionOpenDelay` milliseconds. Selecting a suggestion runs `ItemSelectedCommand`, and then the view applies `CancelRequest`.

The example assumes that the view is named `promptInputView` in XAML.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 11" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        promptInputView.PromptAutoSuggestionOverlay.MinimumPrefixCharacters = 2;
        promptInputView.PromptAutoSuggestionOverlay.AutoSuggestions = new List<IPromptSuggestion>
        {
            new PromptSuggestion { Text = "Summarize this page", Category = "Writing" },
            new PromptSuggestion { Text = "Translate to French", Category = "Language" },
        };
    }
}

{% endhighlight %}
{% endtabs %}

#### Slash commands

A slash command is a `PromptInputCommand`. The command list opens when the user types `/` at the start of the text or after a space or a new line. Set the list on the `PromptInputCommandItemsSource` property. When the user selects a command, the view inserts `/` followed by the `Name` of the command and a space, and it sets `SelectedPromptInputCommand`.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        promptInputView.PromptInputCommandItemsSource = new List<PromptInputCommand>
        {
            new PromptInputCommand { Name = "summarize", Description = "Summarize the conversation" },
            new PromptInputCommand { Name = "translate", Description = "Translate the last reply" },
        };
    }
}

{% endhighlight %}
{% endtabs %}

#### Topic mentions

A topic mention is a `PromptTopicItem`. The topic list opens when the user types `#`. Set the list on the `PromptTopicItemsSource` property. When the user selects a topic, the view inserts the topic into the prompt in place of the `#` mention, and it raises the `TopicSelected` event.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        promptInputView.PromptTopicItemsSource = new List<PromptTopicItem>
        {
            new PromptTopicItem { Id = "sales", Text = "Sales report", Description = "Q3 sales figures" },
            new PromptTopicItem { Id = "users", Text = "User survey", Description = "Results of the July survey" },
        };
    }
}

{% endhighlight %}
{% endtabs %}

### Prompt input view customization

#### Stop responding template

Set `StopRespondingTemplate` to replace the content of the stop button. The template applies only when `EnableStopResponding` is `true`.

#### Attachment item template

Set `AttachmentItemTemplate` to replace the content of each attachment chip. Each chip uses the attachment as its binding context.

#### Tooltip template

Set `TooltipTemplate` to replace the tooltip content. The binding context of the template is the tooltip text, so the template can bind to it with `{Binding}`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="5" %}

<syncfusion:SfPromptInputView x:Name="promptInputView">
    <syncfusion:SfPromptInputView.TooltipTemplate>
        <DataTemplate>
            <Label Text="{Binding}" Padding="8,4" BackgroundColor="Black" TextColor="White" />
        </DataTemplate>
    </syncfusion:SfPromptInputView.TooltipTemplate>
</syncfusion:SfPromptInputView>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13 14" %}

using Microsoft.Maui.Graphics;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.TooltipTemplate = new DataTemplate(() =>
        {
            var label = new Label { Padding = new Thickness(8, 4), BackgroundColor = Colors.Black, TextColor = Colors.White };
            label.SetBinding(Label.TextProperty, ".");
            return label;
        });
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

#### Auto suggestion template

Set `AutoSuggestionTemplate` on the `PromptAutoSuggestionOverlay` to replace the content of each suggestion row. The binding context of each row is the `PromptSuggestion` for that row. Set `GroupHeaderTemplate` to replace the group header when `AllowGrouping` is `true`.

#### Full customization

The following example sets every template on the prompt input view. Each template keeps the binding context described above.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="35 36" %}

<syncfusion:SfPromptInputView x:Name="promptInputView">
    <syncfusion:SfPromptInputView.SendButtonTemplate>
        <DataTemplate>
            <Label Text="Send" VerticalOptions="Center" />
        </DataTemplate>
    </syncfusion:SfPromptInputView.SendButtonTemplate>
    <syncfusion:SfPromptInputView.StopRespondingTemplate>
        <DataTemplate>
            <Label Text="Stop" VerticalOptions="Center" />
        </DataTemplate>
    </syncfusion:SfPromptInputView.StopRespondingTemplate>
    <syncfusion:SfPromptInputView.AttachmentItemTemplate>
        <DataTemplate>
            <Label Text="{Binding FileName}" VerticalOptions="Center" />
        </DataTemplate>
    </syncfusion:SfPromptInputView.AttachmentItemTemplate>
    <syncfusion:SfPromptInputView.TooltipTemplate>
        <DataTemplate>
            <Label Text="{Binding}" Padding="8,4" BackgroundColor="Black" TextColor="White" />
        </DataTemplate>
    </syncfusion:SfPromptInputView.TooltipTemplate>

    <syncfusion:SfPromptInputView.PromptAutoSuggestionOverlay>
        <syncfusion:PromptAutoSuggestionOverlay>
            <syncfusion:PromptAutoSuggestionOverlay.AutoSuggestionTemplate>
                <DataTemplate>
                    <Label Text="{Binding Text}" />
                </DataTemplate>
            </syncfusion:PromptAutoSuggestionOverlay.AutoSuggestionTemplate>
            <syncfusion:PromptAutoSuggestionOverlay.GroupHeaderTemplate>
                <DataTemplate>
                    <Label Text="{Binding}" FontAttributes="Bold" />
                </DataTemplate>
            </syncfusion:PromptAutoSuggestionOverlay.GroupHeaderTemplate>
        </syncfusion:PromptAutoSuggestionOverlay>
    </syncfusion:SfPromptInputView.PromptAutoSuggestionOverlay>
</syncfusion:SfPromptInputView>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="26 39" %}

using Microsoft.Maui.Graphics;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.SendButtonTemplate = new DataTemplate(() => new Label { Text = "Send", VerticalOptions = LayoutOptions.Center });
        promptInputView.StopRespondingTemplate = new DataTemplate(() => new Label { Text = "Stop", VerticalOptions = LayoutOptions.Center });
        promptInputView.AttachmentItemTemplate = new DataTemplate(() =>
        {
            var label = new Label { VerticalOptions = LayoutOptions.Center };
            label.SetBinding(Label.TextProperty, "FileName");
            return label;
        });
        promptInputView.TooltipTemplate = new DataTemplate(() =>
        {
            var label = new Label { Padding = new Thickness(8, 4), BackgroundColor = Colors.Black, TextColor = Colors.White };
            label.SetBinding(Label.TextProperty, ".");
            return label;
        });

        PromptAutoSuggestionOverlay overlay = new PromptAutoSuggestionOverlay();
        overlay.AutoSuggestionTemplate = new DataTemplate(() =>
        {
            var label = new Label();
            label.SetBinding(Label.TextProperty, "Text");
            return label;
        });
        overlay.GroupHeaderTemplate = new DataTemplate(() =>
        {
            var label = new Label { FontAttributes = FontAttributes.Bold };
            label.SetBinding(Label.TextProperty, ".");
            return label;
        });
        promptInputView.PromptAutoSuggestionOverlay = overlay;
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

### Events and commands

#### Events

The control raises these events.

##### Send prompt event

The `SendPrompt` event is raised when the user sends a prompt. The `SendPromptEventArgs` object provides `Text`, the submitted text, and `Attachments`, the list of `IPromptAttachment` objects, which can be `null`. The event is raised only when `SendPromptCommand` is not set or its `CanExecute` method returns `false`. The event cannot be cancelled.

##### Stop responding event

The `StopResponding` event is raised when the user taps the stop button. The view runs `StopRespondingCommand` first, only when its `CanExecute` method returns `true`, and then raises the event whether or not the command ran. The handler receives a plain `EventArgs` object, and the event cannot be cancelled.

##### Topic selected event

The `TopicSelected` event is raised when the user selects a topic from the `#` topic mention list. The `PromptTopicSelectedEventArgs` object provides `Topic`, the selected `PromptTopicItem`. The event has no matching command and cannot be cancelled.

##### Prompt input command selected event

The `PromptInputCommandSelected` event is raised when the selected slash command changes. The `PromptInputCommandSelectedEventArgs` object provides `Command`, the selected `PromptInputCommand`. `Command` is `null` when the selection is cleared. The event has no matching command and cannot be cancelled.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3 4 5 6" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              SendPrompt="OnSendPrompt"
                              StopResponding="OnStopResponding"
                              TopicSelected="OnTopicSelected"
                              PromptInputCommandSelected="OnPromptInputCommandSelected" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="9 10 20 25" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    private void OnSendPrompt(object sender, SendPromptEventArgs e)
    {
        string prompt = e.Text;
        var attachments = e.Attachments;
    }

    private void OnStopResponding(object sender, EventArgs e)
    {
        System.Diagnostics.Debug.WriteLine("Stop responding requested.");
    }

    private void OnTopicSelected(object sender, PromptTopicSelectedEventArgs e)
    {
        PromptTopicItem topic = e.Topic;
    }

    private void OnPromptInputCommandSelected(object sender, PromptInputCommandSelectedEventArgs e)
    {
        PromptInputCommand? command = e.Command;
    }
}

{% endhighlight %}
{% endtabs %}

#### Commands

The command parameter is the EventArgs object or value named in each entry.

##### Send prompt command

The `SendPromptCommand` runs when the user sends a prompt, and its parameter is a `SendPromptEventArgs` object. The view runs the command only when its `CanExecute` method returns `true` for that object. The command runs in place of the `SendPrompt` event, so the event is raised only when the command does not run.

##### Stop responding command

The `StopRespondingCommand` runs when the user taps the stop button, and its parameter is `null`. The view runs the command only when its `CanExecute` method returns `true`. It runs before the `StopResponding` event.

##### Prompt autosuggestion overlay item selected command

The `ItemSelectedCommand` of the `PromptAutoSuggestionOverlay` runs when the user selects a suggestion, and its parameter is the selected `IPromptSuggestion`. The view runs it only when its `CanExecute` method returns `true`, and it runs before any prompt is sent. It does not run for slash command suggestions, which select the command instead. The view sends the suggestion as a prompt only when `CancelRequest` is `false`. When `CancelRequest` is `true`, which is the default, the view places the suggestion text in the editor instead.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5 7" %}

<!-- In the code-behind, set BindingContext to a new ViewModel. -->
<syncfusion:SfPromptInputView x:Name="promptInputView"
                              SendPromptCommand="{Binding SendPromptCommand}"
                              StopRespondingCommand="{Binding StopRespondingCommand}">
    <syncfusion:SfPromptInputView.PromptAutoSuggestionOverlay>
        <syncfusion:PromptAutoSuggestionOverlay ItemSelectedCommand="{Binding Source={x:Reference promptInputView}, Path=BindingContext.ItemSelectedCommand}" />
    </syncfusion:SfPromptInputView.PromptAutoSuggestionOverlay>
</syncfusion:SfPromptInputView>

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10 11 12 21 31" %}

using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public ViewModel()
    {
        SendPromptCommand = new Command<SendPromptEventArgs>(OnSendPrompt);
        StopRespondingCommand = new Command(OnStopResponding);
        ItemSelectedCommand = new Command<IPromptSuggestion>(OnItemSelected);
    }

    public ICommand SendPromptCommand { get; }
    public ICommand StopRespondingCommand { get; }
    public ICommand ItemSelectedCommand { get; }

    private void OnSendPrompt(SendPromptEventArgs? args)
    {
        string? prompt = args?.Text;
    }

    private void OnStopResponding()
    {
        System.Diagnostics.Debug.WriteLine("Stop responding requested.");
    }

    private void OnItemSelected(IPromptSuggestion? suggestion)
    {
        string? text = suggestion?.Text;
    }
}

{% endhighlight %}
{% endtabs %}

## Conversation view

The [SfConversationView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html) shows a drawer with the list of conversations, the agents, and the search and new chat buttons. The user taps a conversation to open it, and the view raises events and runs commands for each action.

The following example handles a conversation that the user taps:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemSelected="OnConversationItemSelected" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="7" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    private void OnConversationItemSelected(object sender, ConversationItemSelectedEventArgs e)
    {
        AssistConversationItem item = e.Item;
    }
}

{% endhighlight %}
{% endtabs %}

The following table lists the properties of `SfConversationView`.

<table>
<tr>
<th> Property </th>
<th> Type </th>
<th> Default </th>
<th> Description </th>
</tr>
<tr>
<td> ConversationItemsSource </td>
<td> <code>IList&lt;AssistConversationItem&gt;</code> </td>
<td> <code>null</code> </td>
<td> The conversations that the drawer lists. The binding is two-way. </td>
</tr>
<tr>
<td> Agents </td>
<td> <code>IList&lt;AssistAgent&gt;</code> </td>
<td> <code>null</code> </td>
<td> The agents that the drawer lists. See <a href="#agents">Agents</a>. </td>
</tr>
<tr>
<td> EnableLiquidGlassEffect </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Enables the liquid glass effect of the view. </td>
</tr>
<tr>
<td> DefaultConversationDrawerViewWidthRequest </td>
<td> <code>double</code> </td>
<td> <code>72</code> </td>
<td> The default width request of the drawer view. </td>
</tr>
<tr>
<td> DrawerWidth </td>
<td> <code>double</code> </td>
<td> <code>320</code> </td>
<td> The width of the drawer. </td>
</tr>
<tr>
<td> ConversationEmptyView </td>
<td> <code>object</code> </td>
<td> <code>null</code> </td>
<td> The content that the view shows when there are no conversations. </td>
</tr>
<tr>
<td> ShowTooltip </td>
<td> <code>bool</code> </td>
<td> <code>true</code> </td>
<td> Shows or hides the tooltips of the built-in elements. </td>
</tr>
<tr>
<td> TooltipTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> The template for the tooltip content. See the templates subsection of this view. </td>
</tr>
<tr>
<td> ConversationItemSelectedCommand </td>
<td> <code>ICommand</code> </td>
<td> <code>null</code> </td>
<td> Runs when the user taps a conversation. See the events and commands subsection of this view. </td>
</tr>
<tr>
<td> ConversationHistoryItemSelectedCommand </td>
<td> <code>ICommand</code> </td>
<td> <code>null</code> </td>
<td> Runs when the user taps a result in the search popup. </td>
</tr>
<tr>
<td> AgentItemSelectedCommand </td>
<td> <code>ICommand</code> </td>
<td> <code>null</code> </td>
<td> Runs when the user taps an agent. </td>
</tr>
<tr>
<td> ConversationItemDeletedCommand </td>
<td> <code>ICommand</code> </td>
<td> <code>null</code> </td>
<td> Runs after the user deletes a conversation. </td>
</tr>
<tr>
<td> ConversationItemPinnedCommand </td>
<td> <code>ICommand</code> </td>
<td> <code>null</code> </td>
<td> Runs after the user pins or unpins a conversation. </td>
</tr>
<tr>
<td> ConversationItemRenamedCommand </td>
<td> <code>ICommand</code> </td>
<td> <code>null</code> </td>
<td> Runs after the user renames a conversation. </td>
</tr>
<tr>
<td> NewChatModeSelectedCommand </td>
<td> <code>ICommand</code> </td>
<td> <code>null</code> </td>
<td> Runs when the user taps the new chat button. </td>
</tr>
<tr>
<td> SearchHistorySelectedCommand </td>
<td> <code>ICommand</code> </td>
<td> <code>null</code> </td>
<td> Runs when the user taps the search button. </td>
</tr>
</table>

The view also has these methods.

<table>
<tr>
<th> Method </th>
<th> Description </th>
</tr>
<tr>
<td> <code>AddItem(IList&lt;IAssistItem&gt;? assistItem)</code> </td>
<td> Adds a conversation for the given items to <code>ConversationItemsSource</code>. When a conversation already holds the first item, the method updates its date instead. </td>
</tr>
<tr>
<td> <code>RemoveSelection()</code> </td>
<td> Clears the selection in the drawer, including the agent selection. </td>
</tr>
<tr>
<td> <code>ClearSelection()</code> </td>
<td> Clears the selection in the conversation list. </td>
</tr>
<tr>
<td> <code>ClearAgentSelection()</code> </td>
<td> Clears the selection in the agent list. </td>
</tr>
<tr>
<td> <code>ClearConversationItemSelection()</code> </td>
<td> Clears the selected conversation item. </td>
</tr>
</table>

![Syncfusion .NET MAUI AI AssistView Agents](Images/primitives/maui-assistview-primitives-conversationhistory.gif)

### Agents

An agent is an `AssistAgent`. The `Agents` property lists the agents that the user can choose from in the drawer. Each agent has these properties:

- `Name`: The name of the agent. The default is `string.Empty`.
- `Description`: A short text that describes the agent. The default is `string.Empty`.
- `Instructions`: The instructions that the agent follows. The default is `string.Empty`.
- `Icon`: An `ImageSource` for the agent. The default is `null`.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        conversationView.Agents = new List<AssistAgent>
        {
            new AssistAgent { Name = "Writer", Description = "Drafts and edits text", Instructions = "Write short, clear sentences." },
            new AssistAgent { Name = "Analyst", Description = "Explains data and trends", Instructions = "Show the key numbers first." },
        };
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation view customization

#### Tooltip template

Set `TooltipTemplate` to replace the default tooltip content. When it is `null`, the view uses a label that shows the tooltip text. The tooltip appears on hover on the desktop. Set `ShowTooltip` to `false` to turn off the tooltips.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="5" %}

<syncfusion:SfConversationView x:Name="conversationView">
    <syncfusion:SfConversationView.TooltipTemplate>
        <DataTemplate>
            <Label Text="{Binding}" Padding="8,4" BackgroundColor="Black" TextColor="White" />
        </DataTemplate>
    </syncfusion:SfConversationView.TooltipTemplate>
</syncfusion:SfConversationView>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13 14" %}

using Microsoft.Maui.Graphics;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfConversationView conversationView = new SfConversationView();
        conversationView.TooltipTemplate = new DataTemplate(() =>
        {
            var label = new Label { Padding = new Thickness(8, 4), BackgroundColor = Colors.Black, TextColor = Colors.White };
            label.SetBinding(Label.TextProperty, ".");
            return label;
        });
        this.Content = conversationView;
    }
}

{% endhighlight %}
{% endtabs %}

### Events and commands

#### Events

The control raises these events.

##### Conversation item selected event

The `ConversationItemSelected` event is raised when the user taps a conversation in the drawer. The `ConversationItemSelectedEventArgs` object provides `Item`, the tapped `AssistConversationItem`. The event cannot be cancelled.

##### Conversation history item selected event

The `ConversationHistoryItemSelected` event is raised when the user taps a result in the search popup. It uses the same `ConversationItemSelectedEventArgs` object, so `Item` is the tapped conversation. The event cannot be cancelled.

##### Agent item selected event

The `AgentItemSelected` event is raised when the user taps an agent in the agent list. The `AgentItemSelectedEventArgs` object provides `Agent`, the tapped `AssistAgent`. The event cannot be cancelled.

##### Conversation item deleted event

The `ConversationItemDeleted` event is raised when the user deletes a conversation. The delete action is in the context menu of a conversation item, which opens from the more button on the item or from a long press on the item. The `ConversationItemDeletedEventArgs` object provides `Item`, the deleted conversation. The event cannot be cancelled.

##### Conversation item pinned event

The `ConversationItemPinned` event is raised when the user pins or unpins a conversation from its context menu. The `ConversationItemPinChangedEventArgs` object provides `Item`, the conversation, and `IsPinned`, the new pin state. The event cannot be cancelled.

##### Conversation item renamed event

The `ConversationItemRenamed` event is raised when the user renames a conversation from its context menu. The `ConversationItemRenamedEventArgs` object provides `Item`, `OldTitle`, and `NewTitle`. The event cannot be cancelled.

##### New chat mode selected event

The `NewChatModeSelected` event is raised when the user taps the new chat option. The view switches to the new chat mode before the event is raised. The handler receives a plain `EventArgs` object, and the event cannot be cancelled.

##### Search history selected event

The `SearchHistorySelected` event is raised when the user taps the search button, and the view then opens the search popup. The handler receives a plain `EventArgs` object, and the event cannot be cancelled.

##### Conversation item archive changed event

The `ConversationItemArchiveChanged` event is raised after a conversation is archived or restored. The `ConversationArchiveChangedEventArgs` object provides `Item`, the conversation, and `IsArchived`, the new state. The view also raises it with `IsArchived` set to `false` when the user taps an archived conversation to open it. The event has no matching command and cannot be cancelled.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5 6 7 8 9 10 11 12" %}

<!-- In the code-behind, set BindingContext to a new ViewModel. -->
<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemSelected="OnConversationItemSelected"
                               ConversationHistoryItemSelected="OnConversationHistoryItemSelected"
                               AgentItemSelected="OnAgentItemSelected"
                               ConversationItemDeleted="OnConversationItemDeleted"
                               ConversationItemPinned="OnConversationItemPinned"
                               ConversationItemRenamed="OnConversationItemRenamed"
                               NewChatModeSelected="OnNewChatModeSelected"
                               SearchHistorySelected="OnSearchHistorySelected"
                               ConversationItemArchiveChanged="OnConversationItemArchiveChanged" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="9 14 19 24 29 30 35 36 51 52" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    private void OnConversationItemSelected(object sender, ConversationItemSelectedEventArgs e)
    {
        AssistConversationItem item = e.Item;
    }

    private void OnConversationHistoryItemSelected(object sender, ConversationItemSelectedEventArgs e)
    {
        AssistConversationItem item = e.Item;
    }

    private void OnAgentItemSelected(object sender, AgentItemSelectedEventArgs e)
    {
        AssistAgent agent = e.Agent;
    }

    private void OnConversationItemDeleted(object sender, ConversationItemDeletedEventArgs e)
    {
        AssistConversationItem item = e.Item;
    }

    private void OnConversationItemPinned(object sender, ConversationItemPinChangedEventArgs e)
    {
        AssistConversationItem item = e.Item;
        bool isPinned = e.IsPinned;
    }

    private void OnConversationItemRenamed(object sender, ConversationItemRenamedEventArgs e)
    {
        string oldTitle = e.OldTitle;
        string newTitle = e.NewTitle;
    }

    private void OnNewChatModeSelected(object sender, EventArgs e)
    {
        System.Diagnostics.Debug.WriteLine("New chat mode selected.");
    }

    private void OnSearchHistorySelected(object sender, EventArgs e)
    {
        System.Diagnostics.Debug.WriteLine("Search history selected.");
    }

    private void OnConversationItemArchiveChanged(object sender, ConversationArchiveChangedEventArgs e)
    {
        AssistConversationItem item = e.Item;
        bool isArchived = e.IsArchived;
    }
}

{% endhighlight %}
{% endtabs %}

#### Commands

The command parameter is the EventArgs object or value named in each entry. The archive changed event has no command.

##### Conversation item selected command

The `ConversationItemSelectedCommand` runs when the user taps a conversation in the drawer. Its parameter is a `ConversationItemSelectedEventArgs` object, and the view runs the command only when its `CanExecute` method returns `true` for that object. It runs before the `ConversationItemSelected` event.

##### Conversation history item selected command

The `ConversationHistoryItemSelectedCommand` runs when the user taps a result in the search popup. Its parameter is a `ConversationItemSelectedEventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `ConversationHistoryItemSelected` event.

##### Agent item selected command

The `AgentItemSelectedCommand` runs when the user taps an agent. Its parameter is an `AgentItemSelectedEventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `AgentItemSelected` event.

##### Conversation item deleted command

The `ConversationItemDeletedCommand` runs when the user deletes a conversation. Its parameter is a `ConversationItemDeletedEventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `ConversationItemDeleted` event.

##### Conversation item pinned command

The `ConversationItemPinnedCommand` runs when the user pins or unpins a conversation. Its parameter is a `ConversationItemPinChangedEventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `ConversationItemPinned` event.

##### Conversation item renamed command

The `ConversationItemRenamedCommand` runs when the user renames a conversation. Its parameter is a `ConversationItemRenamedEventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `ConversationItemRenamed` event.

##### New chat mode selected command

The `NewChatModeSelectedCommand` runs when the user taps the new chat option. Its parameter is a plain `EventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `NewChatModeSelected` event.

##### Search history selected command

The `SearchHistorySelectedCommand` runs when the user taps the search button. Its parameter is a plain `EventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `SearchHistorySelected` event.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5 6 7 8 9 10" %}

<!-- In the code-behind, set BindingContext to a new ViewModel. -->
<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemSelectedCommand="{Binding ConversationItemSelectedCommand}"
                               ConversationHistoryItemSelectedCommand="{Binding ConversationHistoryItemSelectedCommand}"
                               AgentItemSelectedCommand="{Binding AgentItemSelectedCommand}"
                               ConversationItemDeletedCommand="{Binding ConversationItemDeletedCommand}"
                               ConversationItemPinnedCommand="{Binding ConversationItemPinnedCommand}"
                               ConversationItemRenamedCommand="{Binding ConversationItemRenamedCommand}"
                               NewChatModeSelectedCommand="{Binding NewChatModeSelectedCommand}"
                               SearchHistorySelectedCommand="{Binding SearchHistorySelectedCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="11 12 13 14 15 16 17 18 32 37 42 47 52 57" %}

using System;
using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public ViewModel()
    {
        ConversationItemSelectedCommand = new Command<ConversationItemSelectedEventArgs>(OnConversationItemSelected);
        ConversationHistoryItemSelectedCommand = new Command<ConversationItemSelectedEventArgs>(OnConversationHistoryItemSelected);
        AgentItemSelectedCommand = new Command<AgentItemSelectedEventArgs>(OnAgentItemSelected);
        ConversationItemDeletedCommand = new Command<ConversationItemDeletedEventArgs>(OnConversationItemDeleted);
        ConversationItemPinnedCommand = new Command<ConversationItemPinChangedEventArgs>(OnConversationItemPinned);
        ConversationItemRenamedCommand = new Command<ConversationItemRenamedEventArgs>(OnConversationItemRenamed);
        NewChatModeSelectedCommand = new Command<EventArgs>(OnNewChatModeSelected);
        SearchHistorySelectedCommand = new Command<EventArgs>(OnSearchHistorySelected);
    }

    public ICommand ConversationItemSelectedCommand { get; }
    public ICommand ConversationHistoryItemSelectedCommand { get; }
    public ICommand AgentItemSelectedCommand { get; }
    public ICommand ConversationItemDeletedCommand { get; }
    public ICommand ConversationItemPinnedCommand { get; }
    public ICommand ConversationItemRenamedCommand { get; }
    public ICommand NewChatModeSelectedCommand { get; }
    public ICommand SearchHistorySelectedCommand { get; }

    private void OnConversationItemSelected(ConversationItemSelectedEventArgs? args)
    {
        AssistConversationItem? item = args?.Item;
    }

    private void OnConversationHistoryItemSelected(ConversationItemSelectedEventArgs? args)
    {
        AssistConversationItem? item = args?.Item;
    }

    private void OnAgentItemSelected(AgentItemSelectedEventArgs? args)
    {
        AssistAgent? agent = args?.Agent;
    }

    private void OnConversationItemDeleted(ConversationItemDeletedEventArgs? args)
    {
        AssistConversationItem? item = args?.Item;
    }

    private void OnConversationItemPinned(ConversationItemPinChangedEventArgs? args)
    {
        bool isPinned = args?.IsPinned ?? false;
    }

    private void OnConversationItemRenamed(ConversationItemRenamedEventArgs? args)
    {
        string? newTitle = args?.NewTitle;
    }

    private void OnNewChatModeSelected(EventArgs? args)
    {
        System.Diagnostics.Debug.WriteLine("New chat mode selected.");
    }

    private void OnSearchHistorySelected(EventArgs? args)
    {
        System.Diagnostics.Debug.WriteLine("Search history selected.");
    }
}

{% endhighlight %}
{% endtabs %}

## Model picker

The [SfModelPicker](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html) shows the models your app offers. It appears as a button that displays the selected model. Tapping the button opens a popup list, and the user chooses a model from it. The picker hides itself when the `Models` collection has no items. When `GroupByProvider` is `true`, it also hides when it has fewer than two models.

The same picker also appears in the editor of `SfAIAssistView`. The input view customization page describes that use.

### Models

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

![Syncfusion .NET MAUI AI AssistView Agents](Images/primitives/maui-assistview-primitives-modelselector.gif)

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

### Model picker customization

#### Selected model template

[SelectedModelTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_SelectedModelTemplate) replaces the content that shows the selected model on the picker button. Its binding context is the selected `ModelInfo`, or `null` when no model is selected.

{% tabs %}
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
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="16" %}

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
        picker.SelectedModelTemplate = new DataTemplate(() =>
        {
            var label = new Label { VerticalOptions = LayoutOptions.Center };
            label.SetBinding(Label.TextProperty, "DisplayName");
            return label;
        });
        this.Content = picker;
    }
}

{% endhighlight %}
{% endtabs %}

#### Model item template

[ModelItemTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_ModelItemTemplate) replaces each row in the model list. Its binding context is the `ModelInfo` of that row, so bindings reach `DisplayName`, `Consumption`, and the other `ModelInfo` properties.

{% tabs %}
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
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="19 21 22" %}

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
        picker.ModelItemTemplate = new DataTemplate(() =>
        {
            var grid = new Grid { Padding = new Thickness(16, 8) };
            grid.ColumnDefinitions.Add(new ColumnDefinition(GridLength.Star));
            grid.ColumnDefinitions.Add(new ColumnDefinition(GridLength.Auto));
            var nameLabel = new Label { VerticalOptions = LayoutOptions.Center };
            nameLabel.SetBinding(Label.TextProperty, "DisplayName");
            var consumptionLabel = new Label { VerticalOptions = LayoutOptions.Center };
            consumptionLabel.SetBinding(Label.TextProperty, "Consumption");
            Grid.SetColumn(consumptionLabel, 1);
            grid.Children.Add(nameLabel);
            grid.Children.Add(consumptionLabel);
            return grid;
        });
        this.Content = picker;
    }
}

{% endhighlight %}
{% endtabs %}

### Events and commands

#### Events

The control raises these events.

##### Model changing event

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

##### Model changed event

[ModelChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_ModelChanged) is raised after the new model is set on `SelectedModel`. The [ModelChangedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelChangedEventArgs.html) provide `PreviousModel` and `NewModel`. The event cannot be cancelled.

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

#### Commands

The model picker has no commands.

## Context usage indicator

The [SfContextUsageIndicator](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html) shows how much of the model's context window the conversation uses. It displays a compact meter and count. Tapping the indicator opens a details panel. When the user has a pointer, such as a mouse, hovering over the indicator also opens the panel. The indicator stays hidden until its `Usage` snapshot carries a context window.

`SfAIAssistView` hosts an indicator in its composer. The input view customization page describes that use.

### Usage

[Usage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_Usage) holds an [AssistContextUsage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistContextUsage.html) snapshot. Assign a new snapshot when the usage changes. A snapshot with a `ContextWindow` above zero shows the indicator. A `null` value, or a snapshot without a window, hides it and closes the details panel.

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

### Warning threshold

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

### Critical threshold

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

### Usage percentage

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

### Is open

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

### Open and close

`Open` shows the details panel, and `Close` hides it. Both methods are public, and you call them from code-behind. `Close` does not change the usage or any other state, and you can call it more than once.

N> `Open` does nothing until the indicator is attached, visible, enabled, and measured. Call it after the page appears, not in the constructor.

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

### Restore usage

`RestoreUsage` replaces the current snapshot with a saved one. It closes the details panel, and it does not announce a threshold crossing. The method still raises the `UsageUpdated` event. The control does not store snapshots, so keep the saved value in your own storage. The method is called from code-behind.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        var indicator = new SfContextUsageIndicator();

        AssistContextUsage? savedUsage = new AssistContextUsage("conversation-1", contextTokens: 2500, contextWindow: 128000);
        indicator.RestoreUsage(savedUsage);

        this.Content = indicator;
    }
}

{% endhighlight %}
{% endtabs %}

### Context usage indicator customization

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

### Events and commands

#### Events

The control raises these events.

##### Usage updated event

[UsageUpdated](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_UsageUpdated) is raised after the `Usage` snapshot is replaced with a different one. It is not raised when the new snapshot equals the current one. It is also skipped when `UsageUpdatedCommand` is set and can execute. The [UsageUpdatedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.UsageUpdatedEventArgs.html) provide `OldUsage` and `NewUsage`. The event cannot be cancelled.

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

#### Commands

The context usage indicator has one command.

##### Usage updated command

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

### Sources

[Sources](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfCitationViewer.html#Syncfusion_Maui_AIAssistView_SfCitationViewer_Sources) is a list of [SourceInfo](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SourceInfo.html) objects. Each source has a `Url` and a `Title`. Use an `ObservableCollection<SourceInfo>` so that the chip updates when you add or remove sources. Setting `Sources` to `null` stores an empty collection.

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

### Source preview view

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

![Syncfusion .NET MAUI AI AssistView Agents](Images/primitives/maui-assistview-primitives-citationviewer.gif)

### Events and commands

#### Events

The control raises these events.

##### Clicked event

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

##### Closed event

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

#### Commands

The citation viewer has no commands.

## Agent activity

The [AssistAgentActivityContainerView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAgentActivityContainerView.html) shows the activity of one agent message: its tool calls, approval requests, and text. Place it in any layout to show agent activity outside `SfAIAssistView`. Give the view an `x:Name` in XAML so that code-behind can call its methods.

### Render activity message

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

### Show approval request

[ShowApprovalRequest](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAgentActivityContainerView.html#Syncfusion_Maui_AIAssistView_AssistAgentActivityContainerView_ShowApprovalRequest_Syncfusion_Maui_AIAssistView_AssistToolCallPartItem_System_Collections_Generic_IReadOnlyList_Syncfusion_Maui_AIAssistView_ApprovalScope__System_Nullable_System_Int32__System_Action_Syncfusion_Maui_AIAssistView_ApprovalResult_Syncfusion_Maui_AIAssistView_ApprovalScope_System_String__) adds an approval card for a tool call to the container. The `offeredScopes` argument sets the choices the user can pick. The optional `timeoutSeconds` argument sets how long the request waits for a decision, and it defaults to 20 seconds. The callback runs when the user decides.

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

### Clear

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

![Syncfusion .NET MAUI AI AssistView Agents](Images/primitives/maui-assistview-primitives-agentactivity.gif)

### Safe template presenter

The [SafeTemplatePresenterView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SafeTemplatePresenterView.html) wraps a custom template or dynamic content. When the content fails to render, the view shows its `FallbackContent` in place of the content. `HasFailed` reports whether the last render failed, and `TryRecover()` renders the original content again. Set `SuppressErrors` to `true` to show the fallback without reporting the error.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12 13" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SafeTemplatePresenterView presenter = new SafeTemplatePresenterView
        {
            SuppressErrors = true,
            FallbackContent = new Label { Text = "Activity is unavailable" },
        };
        presenter.Content = new Label { Text = "Agent activity" };
        this.Content = presenter;
    }
}

{% endhighlight %}
{% endtabs %}

### Events and commands

#### Events

The agent activity view raises no events.

#### Commands

The agent activity view has no commands.

## Agent selector
The [SfAgentSelector](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html) lets the user choose an agent. It adds the built-in agents `Agent`, `Ask`, and `Plan` before the agents your app supplies. Set `Display` to `Dropdown` to show a button that opens a popup, or to `List` to show the agents as a list.

### Agents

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

### Selected agent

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

### Display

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

### Unavailable agent behavior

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

### Show role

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

### Show availability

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

### Show model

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

### Show capabilities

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

### Max capabilities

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

### Placeholder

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

### Anchor view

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

### Is open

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

### Open and close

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

![Syncfusion .NET MAUI AI AssistView Agents](Images/primitives/maui-assistview-primitives-agentselector.gif)

### Events and commands

#### Events

The control raises these events.

##### Agent changing event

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

##### Agent changed event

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

##### Unavailable agent selected event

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

##### Opening event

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

##### Opened event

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

##### Closed event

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

#### Commands

The agent selector has no commands.

## Agent trace

The [SfAgentTrace](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html) shows the steps of one agent run as a list of spans. A span is one step, such as a model call, a tool call, or an approval. The user opens a span to see its details.

### Trace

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

### Show content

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

### Is loading

[IsLoading](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_IsLoading) shows a loading state while the spans of a run arrive. When the trace is expanded and has no spans, it shows a skeleton. When it is expanded and has spans, it shows a progress strip at the bottom.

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

### Follow live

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

### Motion enabled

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

### Title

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

### Expanded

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

### Show slowest span marker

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

### Is details open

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

### Show span details

[ShowSpanDetails](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_ShowSpanDetails_System_String_) opens the details panel for the span with the given `Id`. It returns `true` when the span exists.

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

### Hide span details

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

### Merge spans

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

### Scroll to span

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

### Select span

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

### Next error

[NextError](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_NextError) moves to the next span that has an error and returns `true` when it finds one. After the last error, it wraps around to the first.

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

### Expand all and collapse all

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

![Syncfusion .NET MAUI AI AssistView Agents](Images/primitives/maui-assistview-primitives-agenttrace.gif)

### Agent trace customization

#### Row template

[RowTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_RowTemplate) replaces the content of each span row. Its binding context is the [AgentTraceSpan](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AgentTraceSpan.html) of the row.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5 6 7" %}

<syncfusion:SfAgentTrace x:Name="agentTrace">
    <syncfusion:SfAgentTrace.RowTemplate>
        <DataTemplate>
            <Label Text="{Binding Name}" />
        </DataTemplate>
    </syncfusion:SfAgentTrace.RowTemplate>
</syncfusion:SfAgentTrace>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 11 12 13 14 15" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();
        agentTrace.RowTemplate = new DataTemplate(() =>
        {
            var label = new Label();
            label.SetBinding(Label.TextProperty, "Name");
            return label;
        });
        this.Content = agentTrace;
    }
}

{% endhighlight %}
{% endtabs %}

#### Details template

[DetailsTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_DetailsTemplate) replaces the details panel that opens for a span. Its binding context is the [AgentTraceSpan](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AgentTraceSpan.html) that the user opened.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5 6 7" %}

<syncfusion:SfAgentTrace x:Name="agentTrace">
    <syncfusion:SfAgentTrace.DetailsTemplate>
        <DataTemplate>
            <Label Text="{Binding Detail}" />
        </DataTemplate>
    </syncfusion:SfAgentTrace.DetailsTemplate>
</syncfusion:SfAgentTrace>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 11 12 13 14 15" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();
        agentTrace.DetailsTemplate = new DataTemplate(() =>
        {
            var label = new Label();
            label.SetBinding(Label.TextProperty, "Detail");
            return label;
        });
        this.Content = agentTrace;
    }
}

{% endhighlight %}
{% endtabs %}

#### Empty template

[EmptyTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html#Syncfusion_Maui_AIAssistView_SfAgentTrace_EmptyTemplate) replaces the view that the trace shows when it has no spans. Its binding context is an [AgentTraceTemplateContext](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AgentTraceTemplateContext.html), which gives the trace data and its state.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5 6 7" %}

<syncfusion:SfAgentTrace x:Name="agentTrace">
    <syncfusion:SfAgentTrace.EmptyTemplate>
        <DataTemplate>
            <Label Text="No activity yet." />
        </DataTemplate>
    </syncfusion:SfAgentTrace.EmptyTemplate>
</syncfusion:SfAgentTrace>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAgentTrace agentTrace = new SfAgentTrace();
        agentTrace.EmptyTemplate = new DataTemplate(() => new Label { Text = "No activity yet." });
        this.Content = agentTrace;
    }
}

{% endhighlight %}
{% endtabs %}

### Events and commands

#### Events

The control raises these events.

##### Span details opening event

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

##### Span details opened event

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

##### Span toggling event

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

##### Span toggled event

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

##### Details closed event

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

##### Filter changing event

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

#### Commands

The agent trace has no commands.

## Approval card

The [ToolApprovalCardView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolApprovalCardView.html) asks the user to approve or deny a tool call. It shows the tool name, the risk, and the fields that the tool will change. The user picks one of the scopes the app offers: `Once`, `ThisConversation`, or `Always`.

### Bind to approval request

[BindToApprovalRequest](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolApprovalCardView.html#Syncfusion_Maui_AIAssistView_ToolApprovalCardView_BindToApprovalRequest_Syncfusion_Maui_AIAssistView_AssistToolCallPartItem_System_Collections_Generic_IReadOnlyList_Syncfusion_Maui_AIAssistView_ApprovalScope__System_Nullable_System_Int32__System_Action_Syncfusion_Maui_AIAssistView_ApprovalResult_Syncfusion_Maui_AIAssistView_ApprovalScope_System_String__) connects the card to a tool call. The `offeredScopes` argument sets the choices. The optional `timeoutSeconds` argument sets how long the request waits for a decision, and it defaults to 20 seconds. The callback receives the result, the scope, and the reason when the user decides.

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

![Syncfusion .NET MAUI AI AssistView Agents](Images/primitives/maui-assistview-primitives-approvalcard.gif)

### Group view

The [ToolApprovalGroupView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolApprovalGroupView.html) shows several pending tool calls in one card. Its `ItemsSource` takes the tool calls to show, and its `Clear()` method removes them from the card. The card also offers one action to allow all the requests and one action to deny all of them.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:ToolApprovalGroupView x:Name="approvalGroup"
                                  ItemsSource="{Binding PendingToolCalls}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 12 13 14 15" %}

using Syncfusion.Maui.AIAssistView;
using System.Collections.ObjectModel;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        ToolApprovalGroupView approvalGroup = new ToolApprovalGroupView();
        approvalGroup.ItemsSource = new ObservableCollection<AssistToolCallPartItem>
        {
            new AssistToolCallPartItem(toolCallId: "call-3", toolName: "delete_file", displayName: "Delete file"),
            new AssistToolCallPartItem(toolCallId: "call-4", toolName: "send_email", displayName: "Send email"),
        };
        this.Content = approvalGroup;
    }
}

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="9 10 11 12" %}

using Syncfusion.Maui.AIAssistView;
using System.Collections.ObjectModel;

public class ViewModel
{
    public ViewModel()
    {
        PendingToolCalls = new ObservableCollection<AssistToolCallPartItem>
        {
            new AssistToolCallPartItem(toolCallId: "call-3", toolName: "delete_file", displayName: "Delete file"),
            new AssistToolCallPartItem(toolCallId: "call-4", toolName: "send_email", displayName: "Send email"),
        };
    }

    public ObservableCollection<AssistToolCallPartItem> PendingToolCalls { get; }
}

{% endhighlight %}
{% endtabs %}

### Events and commands

#### Events

The approval card raises no events.

#### Commands

The approval card has no commands.

## Tool call
The [ToolCallCardView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolCallCardView.html) shows one tool call: the tool name, its arguments, its state, and its result. The data comes from an [AssistToolCallPartItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistToolCallPartItem.html), which describes the call.

### Assist tool call part item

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

### Bind to tool call part

[BindToToolCallPart](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolCallCardView.html#Syncfusion_Maui_AIAssistView_ToolCallCardView_BindToToolCallPart_Syncfusion_Maui_AIAssistView_AssistToolCallPartItem_) shows the tool call in the card.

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

![Syncfusion .NET MAUI AI AssistView Agents](Images/primitives/maui-assistview-primitives-toolcall.gif)

### Events and commands

#### Events

The tool call card raises no events.

#### Commands

The tool call card has no commands.
