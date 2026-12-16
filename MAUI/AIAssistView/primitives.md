---
layout: post
title: Primitives in .NET MAUI AI AssistView | Syncfusion®
description: Learn how to use standalone controls in Syncfusion® .NET MAUI AI AssistView, including Model Picker, Conversation View, Agent Selector, and their APIs.
platform: MAUI
control: SfAIAssistView
documentation: ug
---

# Primitives in .NET MAUI AI AssistView

Primitive controls provide standalone functionality without requiring SfAIAssistView. These controls can be used independently in different parts of an application and configured using their respective properties, templates, and events.

## Prompt input view

The [SfPromptInputView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfPromptInputView.html) is the editor where the user writes a prompt. It also provides the send button, the stop button, the action buttons and the attachment chips. You can add input suggestions to it: auto suggestions, slash commands, and topic mentions. Each one is described in [Input suggestions](#input-suggestions).

The following example configures a standalone `SfPromptInputView` to set a placeholder, limit the editor to four lines, make the editor expandable, and limit attachments to three; for the prompt that the user sends, see [Send prompt event](#send-prompt-event).

{% tabs %}
{% highlight xaml hl_lines="2 3 4 5 6" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              Placeholder="Ask a question"
                              MaxLines="4"
                              IsExpandable="True"
                              ShowSpeechToTextButton="False"
                              MaxAttachmentCount="3" />

{% endhighlight %}
{% highlight c# hl_lines="11 12 13 14 15" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfPromptInputView promptInputView = new SfPromptInputView
        {
            Placeholder = "Ask a question",
            MaxLines = 4,
            IsExpandable = true,
            ShowSpeechToTextButton = false,
            MaxAttachmentCount = 3,
        };
        this.Content = promptInputView;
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
<td> The command that runs when the user sends a prompt.</td>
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

### Input suggestions

Input suggestions help the user while they type. The view offers three kinds: auto suggestions, slash commands, and topic mentions.

#### Auto suggestions

Auto suggestions are a list of `PromptSuggestion` items that the overlay shows while the user types. Set the list on the `AutoSuggestions` property of the `PromptAutoSuggestionOverlay`. The overlay appears when the user has typed at least the number of characters set by `MinimumPrefixCharacters`, and the request waits for `SuggestionOpenDelay` milliseconds. Selecting a suggestion runs `ItemSelectedCommand`. When `CancelRequest` is `true`, which is the default, the view places the suggestion text in the editor. When it is `false`, the view sends the suggestion as the prompt.

The XAML and C# examples configure the same prompt input view.

{% tabs %}
{% highlight xaml hl_lines="3 4 5 6 7" %}

<syncfusion:SfPromptInputView>
    <syncfusion:SfPromptInputView.PromptAutoSuggestionOverlay>
        <syncfusion:PromptAutoSuggestionOverlay MinimumPrefixCharacters="2">
            <syncfusion:PromptAutoSuggestionOverlay.AutoSuggestions>
                <x:Array Type="{x:Type syncfusion:IPromptSuggestion}">
                    <syncfusion:PromptSuggestion Text="Summarize this page" Category="Writing" />
                    <syncfusion:PromptSuggestion Text="Translate to French" Category="Language" />
                </x:Array>
            </syncfusion:PromptAutoSuggestionOverlay.AutoSuggestions>
        </syncfusion:PromptAutoSuggestionOverlay>
    </syncfusion:SfPromptInputView.PromptAutoSuggestionOverlay>
</syncfusion:SfPromptInputView>

{% endhighlight %}
{% highlight c# hl_lines="11 12 14 15" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.PromptAutoSuggestionOverlay.MinimumPrefixCharacters = 2;
        promptInputView.PromptAutoSuggestionOverlay.AutoSuggestions = new List<IPromptSuggestion>
        {
            new PromptSuggestion { Text = "Summarize this page", Category = "Writing" },
            new PromptSuggestion { Text = "Translate to French", Category = "Language" },
        };
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

#### Slash commands

A slash command is a `PromptInputCommand`. The command list opens when the user types `/` at the start of the text or after a space or a new line. Set the list on the `PromptInputCommandItemsSource` property. When the user selects a command, the view replaces the typed command text with `/` followed by the `Name` of the command, and it sets `SelectedPromptInputCommand`.

{% tabs %}
{% highlight xaml hl_lines="2 3 4 5" %}

<syncfusion:SfPromptInputView>
    <syncfusion:SfPromptInputView.PromptInputCommandItemsSource>
        <x:Array Type="{x:Type syncfusion:PromptInputCommand}">
            <syncfusion:PromptInputCommand Name="summarize" Description="Summarize the conversation" />
            <syncfusion:PromptInputCommand Name="translate" Description="Translate the last reply" />
        </x:Array>
    </syncfusion:SfPromptInputView.PromptInputCommandItemsSource>
</syncfusion:SfPromptInputView>

{% endhighlight %}
{% highlight c# hl_lines="11 13 14" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.PromptInputCommandItemsSource = new List<PromptInputCommand>
        {
            new PromptInputCommand { Name = "summarize", Description = "Summarize the conversation" },
            new PromptInputCommand { Name = "translate", Description = "Translate the last reply" },
        };
        this.Content = promptInputView;
    }
}

{% endhighlight %}
{% endtabs %}

#### Topic mentions

A topic mention is a `PromptTopicItem`. The topic list opens when the user types `#`. Set the list on the `PromptTopicItemsSource` property. When the user selects a topic, the view inserts the topic into the prompt in place of the `#` mention, and it raises the `TopicSelected` event.

{% tabs %}
{% highlight xaml hl_lines="2 3 4 5" %}

<syncfusion:SfPromptInputView>
    <syncfusion:SfPromptInputView.PromptTopicItemsSource>
        <x:Array Type="{x:Type syncfusion:PromptTopicItem}">
            <syncfusion:PromptTopicItem Id="sales" Text="Sales report" Description="Q3 sales figures" />
            <syncfusion:PromptTopicItem Id="users" Text="User survey" Description="Results of the July survey" />
        </x:Array>
    </syncfusion:SfPromptInputView.PromptTopicItemsSource>
</syncfusion:SfPromptInputView>

{% endhighlight %}
{% highlight c# hl_lines="11 13 14" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfPromptInputView promptInputView = new SfPromptInputView();
        promptInputView.PromptTopicItemsSource = new List<PromptTopicItem>
        {
            new PromptTopicItem { Id = "sales", Text = "Sales report", Description = "Q3 sales figures" },
            new PromptTopicItem { Id = "users", Text = "User survey", Description = "Results of the July survey" },
        };
        this.Content = promptInputView;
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

Set `TooltipTemplate` to customize the tooltip content displayed by SfPromptInputView. This property allows you to define a custom layout and appearance for tooltips.

#### Auto suggestion template

Set `AutoSuggestionTemplate` on the `PromptAutoSuggestionOverlay` to replace the content of each suggestion row. The binding context of each row is the `PromptSuggestion` for that row. Set `GroupHeaderTemplate` to replace the group header when `AllowGrouping` is `true`.

The following example sets every template on the prompt input view. Each template keeps the binding context described above.

{% tabs %}
{% highlight xaml hl_lines="7 8 9 17 18 19" %}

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
{% highlight c# hl_lines="13 20 22 23" %}

using Microsoft.Maui;
using Microsoft.Maui.Controls;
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

#### Send prompt event

The `SendPrompt` event is raised when the user sends a prompt. The `SendPromptEventArgs` object provides `Text`, the submitted text, and `Attachments`, the list of `IPromptAttachment` objects, which can be `null`. The event is raised only when `SendPromptCommand` is not set or its `CanExecute` method returns `false`. The event cannot be cancelled.

#### Stop responding event

The `StopResponding` event is raised when the user taps the stop button. The view runs `StopRespondingCommand` first, only when its `CanExecute` method returns `true`, and then raises the event whether or not the command ran. The handler receives a plain `EventArgs` object, and the event cannot be cancelled.

#### Topic selected event

The `TopicSelected` event is raised when the user selects a topic from the `#` topic mention list. The `PromptTopicSelectedEventArgs` object provides `Topic`, the selected `PromptTopicItem`. The event has no matching command and cannot be cancelled.

#### Prompt input command selected event

The `PromptInputCommandSelected` event is raised when the selected slash command changes. The `PromptInputCommandSelectedEventArgs` object provides `Command`, the selected `PromptInputCommand`. `Command` is `null` when the selection is cleared. The event has no matching command and cannot be cancelled.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3 4 5" %}

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              SendPrompt="OnSendPrompt"
                              StopResponding="OnStopResponding"
                              TopicSelected="OnTopicSelected"
                              PromptInputCommandSelected="OnPromptInputCommandSelected" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17 22 27" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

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

#### Send prompt command

The `SendPromptCommand` runs when the user sends a prompt, and its parameter is a `SendPromptEventArgs` object. The view runs the command only when its `CanExecute` method returns `true` for that object. The command runs in place of the `SendPrompt` event, so the event is raised only when the command does not run.

#### Stop responding command

The `StopRespondingCommand` runs when the user taps the stop button, and its parameter is `null`. The view runs the command only when its `CanExecute` method returns `true`. It runs before the `StopResponding` event.

#### Prompt auto suggestion overlay item selected command

The `ItemSelectedCommand` of the `PromptAutoSuggestionOverlay` runs when the user selects a suggestion, and its parameter is the selected `IPromptSuggestion`. The view runs it only when its `CanExecute` method returns `true`, and it runs before any prompt is sent. It does not run for slash command suggestions, which select the command instead. The view sends the suggestion as a prompt only when `CancelRequest` is `false`. When `CancelRequest` is `true`, which is the default, the view places the suggestion text in the editor instead.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="6 7 9" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfPromptInputView x:Name="promptInputView"
                              SendPromptCommand="{Binding SendPromptCommand}"
                              StopRespondingCommand="{Binding StopRespondingCommand}">
    <syncfusion:SfPromptInputView.PromptAutoSuggestionOverlay>
        <syncfusion:PromptAutoSuggestionOverlay ItemSelectedCommand="{Binding Source={x:Reference promptInputView}, Path=BindingContext.ItemSelectedCommand}" />
    </syncfusion:SfPromptInputView.PromptAutoSuggestionOverlay>
</syncfusion:SfPromptInputView>

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="11 12 13" %}

using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

namespace MyApp;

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

The following example configures a standalone `SfConversationView` to set the drawer width, the default width request of the drawer view, and the text that the drawer shows when there are no conversations; to handle a conversation that the user taps, see [Conversation item selected event](#conversation-item-selected-event).

{% tabs %}
{% highlight xaml hl_lines="2 3 4" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               DrawerWidth="360"
                               DefaultConversationDrawerViewWidthRequest="80"
                               ConversationEmptyView="No conversations available" />

{% endhighlight %}
{% highlight c# hl_lines="11 12 13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView
        {
            DrawerWidth = 360,
            DefaultConversationDrawerViewWidthRequest = 80,
            ConversationEmptyView = "No conversations available",
        };
        this.Content = conversationView;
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
<td> The agents that the drawer lists.</td>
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
<td> ConversationHistoryPanel </td>
<td> <code>ConversationHistoryPanel</code> </td>
<td> Created by the view </td>
<td> The history panel of the drawer. The view creates it, and you can read it to reach the panel. </td>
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

The following example lists two conversations in the drawer. Set `Title` and `DateTime` on each item. The view uses `DateTime` to group and sort the conversations by time.

{% tabs %}
{% highlight xaml hl_lines="5" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfConversationView ConversationItemsSource="{Binding ConversationItems}" />

{% endhighlight %}
{% highlight c# hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfConversationView conversationView = new SfConversationView();
        ViewModel viewModel = new ViewModel();
        conversationView.ConversationItemsSource = viewModel.ConversationItems;
        this.Content = conversationView;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# hl_lines="9" %}

using System;
using System.Collections.ObjectModel;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public ViewModel()
    {
        ConversationItems = new ObservableCollection<AssistConversationItem>
        {
            new AssistConversationItem { Title = "Trip planning", DateTime = DateTime.Now.AddDays(-1) },
            new AssistConversationItem { Title = "Release notes", DateTime = DateTime.Now },
        };
    }

    public ObservableCollection<AssistConversationItem> ConversationItems { get; }
}

{% endhighlight %}
{% endtabs %}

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

### Agents

An agent is an `AssistAgent`. The `Agents` property lists the agents that the user can choose from in the drawer. Each agent has these properties:

- `Name`: The name of the agent. The default is `string.Empty`.
- `Description`: A short text that describes the agent. The default is `string.Empty`.
- `Instructions`: The instructions that the agent follows. The default is `string.Empty`.
- `Icon`: An `ImageSource` for the agent. The default is `null`.

{% tabs %}
{% highlight xaml hl_lines="2 3 4 5" %}

<syncfusion:SfConversationView x:Name="conversationView">
    <syncfusion:SfConversationView.Agents>
        <x:Array Type="{x:Type syncfusion:AssistAgent}">
            <syncfusion:AssistAgent Name="Writer" Description="Drafts and edits text" Instructions="Write short, clear sentences." />
            <syncfusion:AssistAgent Name="Analyst" Description="Explains data and trends" Instructions="Show the key numbers first." />
        </x:Array>
    </syncfusion:SfConversationView.Agents>
</syncfusion:SfConversationView>

{% endhighlight %}
{% highlight c# hl_lines="12" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView
        {
            Agents = new List<AssistAgent>
            {
                new AssistAgent { Name = "Writer", Description = "Drafts and edits text", Instructions = "Write short, clear sentences." },
                new AssistAgent { Name = "Analyst", Description = "Explains data and trends", Instructions = "Show the key numbers first." },
            },
        };
        this.Content = conversationView;
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation view customization

#### Tooltip template

Set `TooltipTemplate` to replace the default tooltip content. When it is `null`, the view uses a label that shows the tooltip text. The tooltip appears on hover on the desktop. Set `ShowTooltip` to `false` to turn off the tooltips.

{% tabs %}
{% highlight xaml hl_lines="2 3 4" %}

<syncfusion:SfConversationView x:Name="conversationView">
    <syncfusion:SfConversationView.TooltipTemplate>
        <DataTemplate>
            <Label Text="{Binding}" Padding="8,4" BackgroundColor="Black" TextColor="White" />
        </DataTemplate>
    </syncfusion:SfConversationView.TooltipTemplate>
</syncfusion:SfConversationView>

{% endhighlight %}
{% highlight c# hl_lines="12 14 15" %}

using Microsoft.Maui;
using Microsoft.Maui.Controls;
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

#### Conversation item selected event

The `ConversationItemSelected` event is raised when the user taps a conversation in the drawer. The `ConversationItemSelectedEventArgs` object provides `Item`, the tapped `AssistConversationItem`. The event cannot be cancelled.

#### Conversation history item selected event

The `ConversationHistoryItemSelected` event is raised when the user taps a result in the search popup. It uses the same `ConversationItemSelectedEventArgs` object, so `Item` is the tapped conversation. The event cannot be cancelled.

#### Agent item selected event

The `AgentItemSelected` event is raised when the user taps an agent in the agent list. The `AgentItemSelectedEventArgs` object provides `Agent`, the tapped `AssistAgent`. The event cannot be cancelled.

#### Conversation item deleted event

The `ConversationItemDeleted` event is raised when the user deletes a conversation. The delete action is in the context menu of a conversation item, which opens from the more button on the item or from a long press on the item. The `ConversationItemDeletedEventArgs` object provides `Item`, the deleted conversation. The event cannot be cancelled.

#### Conversation item pinned event

The `ConversationItemPinned` event is raised when the user pins or unpins a conversation from its context menu. The `ConversationItemPinChangedEventArgs` object provides `Item`, the conversation, and `IsPinned`, the new pin state. The event cannot be cancelled.

#### Conversation item renamed event

The `ConversationItemRenamed` event is raised when the user renames a conversation from its context menu. The `ConversationItemRenamedEventArgs` object provides `Item`, `OldTitle`, and `NewTitle`. The event cannot be cancelled.

#### New chat mode selected event

The `NewChatModeSelected` event is raised when the user taps the new chat option. The view switches to the new chat mode before the event is raised. The handler receives a plain `EventArgs` object, and the event cannot be cancelled.

#### Search history selected event

The `SearchHistorySelected` event is raised when the user taps the search button, and the view then opens the search popup. The handler receives a plain `EventArgs` object, and the event cannot be cancelled.

#### Conversation item archive changed event

The `ConversationItemArchiveChanged` event is raised after a conversation is archived or restored. The `ConversationArchiveChangedEventArgs` object provides `Item`, the conversation, and `IsArchived`, the new state. The view also raises it with `IsArchived` set to `false` when the user taps an archived conversation to open it. The event has no matching command and cannot be cancelled.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 3 4 5 6 7 8 9 10" %}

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
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 16 21 26 31 37 43 48 53" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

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

### Commands

The command parameter is the EventArgs object or value named in each entry. The archive changed event has no command.

#### Conversation item selected command

The `ConversationItemSelectedCommand` runs when the user taps a conversation in the drawer. Its parameter is a `ConversationItemSelectedEventArgs` object, and the view runs the command only when its `CanExecute` method returns `true` for that object. It runs before the `ConversationItemSelected` event.

#### Conversation history item selected command

The `ConversationHistoryItemSelectedCommand` runs when the user taps a result in the search popup. Its parameter is a `ConversationItemSelectedEventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `ConversationHistoryItemSelected` event.

#### Agent item selected command

The `AgentItemSelectedCommand` runs when the user taps an agent. Its parameter is an `AgentItemSelectedEventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `AgentItemSelected` event.

#### Conversation item deleted command

The `ConversationItemDeletedCommand` runs when the user deletes a conversation. Its parameter is a `ConversationItemDeletedEventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `ConversationItemDeleted` event.

#### Conversation item pinned command

The `ConversationItemPinnedCommand` runs when the user pins or unpins a conversation. Its parameter is a `ConversationItemPinChangedEventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `ConversationItemPinned` event.

#### Conversation item renamed command

The `ConversationItemRenamedCommand` runs when the user renames a conversation. Its parameter is a `ConversationItemRenamedEventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `ConversationItemRenamed` event.

#### New chat mode selected command

The `NewChatModeSelectedCommand` runs when the user taps the new chat option. Its parameter is a plain `EventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `NewChatModeSelected` event.

#### Search history selected command

The `SearchHistorySelectedCommand` runs when the user taps the search button. Its parameter is a plain `EventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `SearchHistorySelected` event.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="6 7 8 9 10 11 12 13" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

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
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="12 13 14 15 16 17 18 19" %}

using System;
using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

namespace MyApp;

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

The following table lists the public members of `SfModelPicker`.

<table>
<tr>
<th> Member </th>
<th> Type </th>
<th> Default </th>
<th> Description </th>
</tr>
<tr>
<td> Models </td>
<td> <code>IList&lt;ModelInfo&gt;</code> </td>
<td> <code>null</code> </td>
<td> The models the user can choose from. See Model info. </td>
</tr>
<tr>
<td> SelectedModel </td>
<td> <code>ModelInfo</code> </td>
<td> <code>null</code> </td>
<td> The model the user chose. The binding is two-way. Your code can set it to change the selection. The value is <code>null</code> when no model is selected. </td>
</tr>
<tr>
<td> GroupByProvider </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Groups the list by the <code>Provider</code> value. Each group appears in the order that its provider first occurs in <code>Models</code>. With grouping on, the picker needs at least two models to show. Changing the value closes an open popup. </td>
</tr>
<tr>
<td> AnchorView </td>
<td> <code>View</code> </td>
<td> <code>null</code> </td>
<td> The view that the popup positions itself against. By default, the popup appears next to the picker's own button. The picker still opens when its button is tapped. Set it to position the popup against another view, such as a label above the picker. </td>
</tr>
<tr>
<td> SelectedModelTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> Replaces the content that shows the selected model on the picker button. Its binding context is the selected <code>ModelInfo</code>, or <code>null</code> when no model is selected. </td>
</tr>
<tr>
<td> ModelItemTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> Replaces each row in the model list. Its binding context is the <code>ModelInfo</code> of that row, so bindings reach <code>DisplayName</code>, <code>Consumption</code>, and the other <code>ModelInfo</code> properties. </td>
</tr>
<tr>
<td> ModelChanging </td>
<td> <code>EventHandler&lt;ModelChangingEventArgs&gt;</code> </td>
<td> Event </td>
<td> Raised before the selected model changes, and it is cancelable. The ModelChangingEventArgs provide <code>PreviousModel</code> and <code>ProposedModel</code>. Set <code>Cancel</code> to <code>true</code> to keep the current model. The event is not raised when the user selects the model that is already selected. </td>
</tr>
<tr>
<td> ModelChanged </td>
<td> <code>EventHandler&lt;ModelChangedEventArgs&gt;</code> </td>
<td> Event </td>
<td> Raised after the new model is set on <code>SelectedModel</code>. The ModelChangedEventArgs provide <code>PreviousModel</code> and <code>NewModel</code>. The event cannot be cancelled. </td>
</tr>
</table>

### Model info

Each [ModelInfo](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html) has these properties:

- [Id](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Id): The unique identifier of the model.
- [DisplayName](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_DisplayName): The name of the model shown in the picker.
- [Description](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Description): A short text that describes the model.
- [Provider](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Provider): The name of the model provider. Grouping uses this value.
- [Consumption](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Consumption): The usage label of the model, for example `1x`. The default row shows it.
- [Icon](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Icon): An image for the model. Your templates can bind to it.

The following example defines the models in a view model:

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="6 8 9 10 11" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public IList<ModelInfo> Models { get; } = new List<ModelInfo>
    {
        new ModelInfo { Id = "gpt-4o", DisplayName = "GPT-4o", Description = "Balanced speed and quality", Provider = "OpenAI", Consumption = "1x" },
        new ModelInfo { Id = "gpt-4o-mini", DisplayName = "GPT-4o mini", Description = "Fast answers for simple requests", Provider = "OpenAI", Consumption = "0.5x" },
        new ModelInfo { Id = "claude-sonnet", DisplayName = "Claude Sonnet", Description = "Long documents and careful reasoning", Provider = "Anthropic", Consumption = "2x" },
        new ModelInfo { Id = "gemini-2.0-flash", DisplayName = "Gemini 2.0 Flash", Provider = "Google", Consumption = "2x" },
    };

    public ModelInfo? SelectedModel { get; set; }

    public ViewModel()
    {
        this.SelectedModel = this.Models[0];
    }
}

{% endhighlight %}
{% endtabs %}

Bind the collection to the `Models` property in XAML:

{% tabs %}
{% highlight xaml hl_lines="5 6" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfModelPicker x:Name="picker" Models="{Binding Models}"
                          SelectedModel="{Binding SelectedModel}" />

{% endhighlight %}
{% highlight c# hl_lines="11 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfModelPicker picker = new SfModelPicker();
        ViewModel viewModel = new ViewModel();
        picker.BindingContext = viewModel;
        picker.Models = viewModel.Models;
        picker.SelectedModel = viewModel.SelectedModel;
        this.Content = picker;
    }
}

{% endhighlight %}
{% endtabs %}

#### Anchor view

[AnchorView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_AnchorView) sets the view that the popup positions itself against. By default, the popup appears next to the picker's own button. The picker still opens when its button is tapped. Set `AnchorView` to position the popup against another view, such as a label above the picker.

{% tabs %}
{% highlight xaml hl_lines="8 9" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>
    
<VerticalStackLayout Spacing="12">
    <syncfusion:SfModelPicker x:Name="picker"
                              Models="{Binding Models}"
                              AnchorView="{x:Reference modelLabel}" />
    <Label x:Name="modelLabel" Text="Model" />
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# hl_lines="13" %}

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
        picker.Models = viewModel.Models;
        picker.AnchorView = modelLabel;
        VerticalStackLayout layout = new VerticalStackLayout { Spacing = 12 };
        layout.Children.Add(picker);
        layout.Children.Add(modelLabel);
        this.Content = layout;
    }
}

{% endhighlight %}
{% endtabs %}

### Model picker customization

{% tabs %}
{% highlight xaml hl_lines="7 14" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfModelPicker x:Name="picker" Models="{Binding Models}"
                          SelectedModel="{Binding SelectedModel}">
    <syncfusion:SfModelPicker.SelectedModelTemplate>
        <DataTemplate>
            <Label Text="{Binding DisplayName}"
                   VerticalOptions="Center" TextColor="Black" />
        </DataTemplate>
    </syncfusion:SfModelPicker.SelectedModelTemplate>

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
{% highlight c# hl_lines="13 21" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfModelPicker picker = new SfModelPicker();
        ViewModel viewModel = new ViewModel();
        picker.BindingContext = viewModel;
        picker.Models = viewModel.Models;
        picker.SelectedModel = viewModel.SelectedModel;
        picker.SelectedModelTemplate = new DataTemplate(() =>
        {
            var label = new Label { VerticalOptions = LayoutOptions.Center, TextColor = Colors.Black };
            label.SetBinding(Label.TextProperty, "DisplayName");
            return label;
        });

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

### Events

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7 8" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfModelPicker x:Name="picker"
                          Models="{Binding Models}"
                          ModelChanging="OnModelChanging"
                          ModelChanged="OnModelChanged"/>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 18" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnModelChanging(object sender, ModelChangingEventArgs e)
    {
        if (e.ProposedModel.Id == "claude-sonnet")
        {
            e.Cancel = true;
        }
    }

    private void OnModelChanged(object sender, ModelChangedEventArgs e)
    {
        System.Diagnostics.Debug.WriteLine($"Model: {e.NewModel?.DisplayName}");
    }
}

{% endhighlight %}
{% endtabs %}

## Context usage indicator

The [SfContextUsageIndicator](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html) shows how much of the model's context window the conversation uses. It displays a compact meter and count. Tapping the indicator opens a details panel. When the user has a pointer, such as a mouse, hovering over the indicator also opens the panel. The indicator stays hidden until its `Usage` snapshot carries a context window.

`SfAIAssistView` hosts an indicator in its composer. The input view customization page describes that use.

The following table lists the public members of `SfContextUsageIndicator`.

<table>
<tr>
<th> Member </th>
<th> Type </th>
<th> Default </th>
<th> Description </th>
</tr>
<tr>
<td> Usage </td>
<td> <code>AssistContextUsage</code> </td>
<td> <code>null</code> </td>
<td> The usage snapshot. Assign a new snapshot when the usage changes. A snapshot with a <code>ContextWindow</code> above zero shows the indicator. A <code>null</code> value, or a snapshot without a window, hides it and closes the details panel. See Usage snapshot. </td>
</tr>
<tr>
<td> WarningThreshold </td>
<td> <code>double</code> </td>
<td> <code>80</code> </td>
<td> The occupancy percentage at which the indicator shows a warning. The value must be finite, above zero, and below <code>CriticalThreshold</code>. Otherwise the control uses the default, and it writes the rejected value to the debug trace. </td>
</tr>
<tr>
<td> CriticalThreshold </td>
<td> <code>double</code> </td>
<td> <code>95</code> </td>
<td> The occupancy percentage at which the indicator shows a critical state. The value must be finite, above <code>WarningThreshold</code>, and at most <code>100</code>. Otherwise the control uses the default, and it writes the rejected value to the debug trace. </td>
</tr>
<tr>
<td> UsagePercentage </td>
<td> <code>double?</code> </td>
<td> Computed </td>
<td> The occupied share of the context window as a percentage. The value can exceed <code>100</code>. It is <code>null</code> when the occupied tokens or the window are unknown. </td>
</tr>
<tr>
<td> IsOpen </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Reports whether the details panel is open. The binding is two-way. Setting the value to <code>true</code> opens the panel, and setting it to <code>false</code> closes the panel. </td>
</tr>
<tr>
<td> IndicatorTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> Replaces the compact content of the indicator. Its binding context is the indicator, so bindings start at <code>Usage</code> or another indicator property. </td>
</tr>
<tr>
<td> PopupTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> Replaces the content of the details panel. Its binding context is the indicator. </td>
</tr>
<tr>
<td> UsageUpdated </td>
<td> <code>EventHandler&lt;UsageUpdatedEventArgs&gt;</code> </td>
<td> Event </td>
<td> Raised after the <code>Usage</code> snapshot is replaced with a different one. It is not raised when the new snapshot equals the current one. It is also skipped when <code>UsageUpdatedCommand</code> is set and can execute. The UsageUpdatedEventArgs provide <code>OldUsage</code> and <code>NewUsage</code>. The event cannot be cancelled. </td>
</tr>
<tr>
<td> UsageUpdatedCommand </td>
<td> <code>ICommand</code> </td>
<td> <code>null</code> </td>
<td> Runs when the <code>Usage</code> snapshot is replaced, in place of the <code>UsageUpdated</code> event. The command receives a <code>UsageUpdatedEventArgs</code> as its parameter. The control runs the command only when its <code>CanExecute</code> returns <code>true</code>. Otherwise the control raises the event. </td>
</tr>
<tr>
<td> Open() </td>
<td> <code>void</code> </td>
<td> Method </td>
<td> Shows the details panel. Call it from code-behind. </td>
</tr>
<tr>
<td> Close() </td>
<td> <code>void</code> </td>
<td> Method </td>
<td> Hides the details panel. It does not change the usage or any other state, and you can call it more than once. </td>
</tr>
<tr>
<td> RestoreUsage(AssistContextUsage?) </td>
<td> <code>void</code> </td>
<td> Method </td>
<td> Replaces the current snapshot with a saved one. It closes the details panel, and it does not announce a threshold crossing. The method still raises the <code>UsageUpdated</code> event. The control does not store snapshots, so keep the saved value in your own storage. </td>
</tr>
</table>

N> `Open` does nothing until the indicator is attached, visible, enabled, and measured. Call it after the page appears, not in the constructor.

### Usage snapshot

Create the snapshot with [AssistContextUsage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistContextUsage.html). Only `conversationId` is required. Pass `null` for a count that your app does not know. The constructor never throws. It replaces a negative count or a non-positive context window with zero, and it writes each replacement to the debug trace. The parameters are:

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

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="5 6 7 8 9 10 11 12" %}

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
{% highlight xaml hl_lines="5 7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<VerticalStackLayout HorizontalOptions="Start"  Padding="250">
    <syncfusion:SfContextUsageIndicator x:Name="usageIndicator"
                                        Usage="{Binding Usage}" />
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# hl_lines="11 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;
        usageIndicator.Usage = viewModel.Usage;

        VerticalStackLayout stackLayout = new VerticalStackLayout
        {
            HorizontalOptions = LayoutOptions.Start,
            Padding = new Thickness(250)
        };
        stackLayout.Children.Add(usageIndicator);
        this.Content = stackLayout;
    }
}

{% endhighlight %}
{% endtabs %}

### Open and close

`Open` shows the details panel, and `Close` hides it. Both methods are public, and you call them from code-behind. `Close` does not change the usage or any other state, and you can call it more than once.

N> `Open` does nothing until the indicator is attached, visible, enabled, and measured. Call it after the page appears, not in the constructor.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7 8" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<VerticalStackLayout Spacing="12" HorizontalOptions="Start" Padding="250">
    <syncfusion:SfContextUsageIndicator x:Name="usageIndicator" Usage="{Binding Usage}" />
    <Button x:Name="showDetailsButton" Text="Show details" Clicked="OnShowDetailsClicked" />
    <Button x:Name="hideDetailsButton" Text="Hide details" Clicked="OnHideDetailsClicked" />
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 13 16 18" %}

using System;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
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
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;

        AssistContextUsage? savedUsage = new AssistContextUsage("conversation-1", contextTokens: 2500, contextWindow: 128000);
        usageIndicator.RestoreUsage(savedUsage);

        VerticalStackLayout stackLayout = new VerticalStackLayout
        {
            HorizontalOptions = LayoutOptions.Start,
            Padding = new Thickness(250)
        };
        stackLayout.Children.Add(usageIndicator);
        this.Content = stackLayout;
    }
}

{% endhighlight %}
{% endtabs %}

### Usage percentage

[UsagePercentage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_UsagePercentage) returns the occupied share of the context window as a percentage. The value can exceed `100`. It returns `null` when the occupied tokens or the window are unknown.

{% tabs %}
{% highlight xaml hl_lines="6 7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<VerticalStackLayout Spacing="8" HorizontalOptions="Start"  Padding="250">
    <syncfusion:SfContextUsageIndicator x:Name="usageIndicator" Usage="{Binding Usage}" />
    <Label x:Name="percentageLabel" Text="{Binding Source={x:Reference usageIndicator}, Path=UsagePercentage}" />
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# hl_lines="13" %}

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
        VerticalStackLayout layout = new VerticalStackLayout { Spacing = 8,HorizontalOptions = LayoutOptions.Start, Padding = new Thickness(250) };
        layout.Children.Add(usageIndicator);
        layout.Children.Add(percentageLabel);
        this.Content = layout;
    }
}

{% endhighlight %}
{% endtabs %}

### Context usage indicator customization

{% tabs %}
{% highlight xaml hl_lines="6 7 8 9 10 11" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<VerticalStackLayout HorizontalOptions="Start" Padding="250">
    <syncfusion:SfContextUsageIndicator x:Name="usageIndicator"
                                        Usage="{Binding Usage}">
        <syncfusion:SfContextUsageIndicator.IndicatorTemplate>
            <DataTemplate>
                <Label Text="{Binding Usage.ContextTokens}"
                   FontSize="13" />
            </DataTemplate>
        </syncfusion:SfContextUsageIndicator.IndicatorTemplate>

        <syncfusion:SfContextUsageIndicator.PopupTemplate>
            <DataTemplate>
                <VerticalStackLayout Padding="16" Spacing="6">
                    <Label Text="{Binding Usage.ModelDisplayName}" FontAttributes="Bold" />
                    <Label Text="{Binding Usage.ContextWindow}" />
                </VerticalStackLayout>
            </DataTemplate>
        </syncfusion:SfContextUsageIndicator.PopupTemplate>
    </syncfusion:SfContextUsageIndicator>
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# hl_lines="12 13 14 15 16 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfContextUsageIndicator usageIndicator = new SfContextUsageIndicator();
        ViewModel viewModel = new ViewModel();
        usageIndicator.BindingContext = viewModel;
        usageIndicator.Usage = viewModel.Usage;
        usageIndicator.IndicatorTemplate = new DataTemplate(() =>
        {
            var label = new Label { FontSize = 13 };
            label.SetBinding(Label.TextProperty, "Usage.ContextTokens");
            return label;
        });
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

        VerticalStackLayout stackLayout = new VerticalStackLayout
        {
            HorizontalOptions = LayoutOptions.Start,
            Padding = new Thickness(250)
        };
        stackLayout.Children.Add(usageIndicator);
        this.Content = stackLayout;
    }
}

{% endhighlight %}
{% endtabs %}

### Events and commands

##### Usage updated event

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="6" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<VerticalStackLayout HorizontalOptions="Start" Padding="250">
    <syncfusion:SfContextUsageIndicator x:Name="usageIndicator"
                                    Usage="{Binding Usage}"
                                    UsageUpdated="OnUsageUpdated" />
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnUsageUpdated(object sender, UsageUpdatedEventArgs e)
    {
        long? occupied = e.NewUsage?.ContextTokens;
        System.Diagnostics.Debug.WriteLine($"Context tokens: {occupied}");
    }
}

{% endhighlight %}
{% endtabs %}

##### Usage updated command

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="9" %}

using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel : INotifyPropertyChanged
{
    private AssistContextUsage? usage;

    private int tokens = 0;

    public AssistContextUsage? Usage
    {
        get => usage;
        set { usage = value; OnPropertyChanged("Usage"); }
    }

    public ViewModel()
    {
        usage = new AssistContextUsage(
        "conversation-1",
        modelDisplayName: "GPT-4o",
        contextTokens: 64000,
        contextWindow: 128000,
        inputTokens: 1,
        outputTokens: 2528,
        cachedInputTokens: 0);
        UsageUpdatedCommand = new Command<UsageUpdatedEventArgs>(OnUsageUpdated);
        GrowUsageCommand = new Command(GrowUsage);
    }

    public ICommand UsageUpdatedCommand { get; }
    public ICommand GrowUsageCommand { get; }

    private void OnUsageUpdated(UsageUpdatedEventArgs args)
    {
        System.Diagnostics.Debug.WriteLine($"old tokens: {args.OldUsage?.ContextTokens} \nnew tokens: {args.NewUsage?.ContextTokens}");
    }

    private void GrowUsage()
    {
        tokens += 10000;
        Usage = new AssistContextUsage("conversation-1",
        modelDisplayName: "GPT-4o",
        contextTokens: 64000 + tokens,
        contextWindow: 128000,
        inputTokens: 1,
        outputTokens: 2528,
         cachedInputTokens: 0);
    }
}

{% endhighlight %}
{% endtabs %}

Bind the command in XAML:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="6" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<VerticalStackLayout x:Name="layout" HorizontalOptions="Start" Padding="250">
    <syncfusion:SfContextUsageIndicator x:Name="usageIndicator"
                                        Usage="{Binding Usage}"
                                        UsageUpdatedCommand="{Binding UsageUpdatedCommand}" />
    <Button Text="Increase Context Tokens"
            Command="{Binding GrowUsageCommand}" />
</VerticalStackLayout>

{% endhighlight %}
{% endtabs %}


## Citation viewer

The [SfCitationViewer](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfCitationViewer.html) shows the sources behind a response as a compact chip. The chip displays the icons of up to four sources and the total source count. It hides itself when it has no sources. Tapping the chip raises the `Clicked` event.

`SfAIAssistView` uses this chip inside its responses. This section covers the standalone chip, which you place in your own layout.

### Sources

[Sources](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfCitationViewer.html#Syncfusion_Maui_AIAssistView_SfCitationViewer_Sources) is a list of [SourceInfo](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SourceInfo.html) objects. Each source has a `Url` and a `Title`. Use an `ObservableCollection<SourceInfo>` so that the chip updates when you add or remove sources. Setting `Sources` to `null` stores an empty collection.

### Source preview view

[SourcePreviewView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfCitationViewer.html#Syncfusion_Maui_AIAssistView_SfCitationViewer_SourcePreviewView) is the view that lists the sources. The chip creates the view and keeps it up to date as `Sources` changes. The chip does not place the view in its own layout, so add it to your page to show the list. Tapping a source in the list raises the `Clicked` event with that source.

The XAML and the code-behind each declare a `ContentView` below the chip. XAML cannot assign the view, so the code-behind sets the host content to `SourcePreviewView`.

### Events

#### Clicked event

[Clicked](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfCitationViewer.html#Syncfusion_Maui_AIAssistView_SfCitationViewer_Clicked) is raised when the user taps the chip or a source in the source list. The [SourceClickedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SourceClickedEventArgs.html) provide a `Source` property. It is `null` when the chip itself is tapped, and it is the tapped source when the user taps an item in the list.

#### Closed event

[Closed](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfCitationViewer.html#Syncfusion_Maui_AIAssistView_SfCitationViewer_Closed) is raised when the user taps the close button in the source list. The example hides the host of the list in its handler. The XAML declares the host, and the code-behind places the view in it.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="6 7 8 9" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>
    
<VerticalStackLayout>
    <syncfusion:SfCitationViewer x:Name="citationChip"
                     Sources="{Binding Sources}"
                     Clicked="CitationChip_Clicked"
                     Closed="CitationChip_Closed"/>

    <popup:SfPopup x:Name="popup"
                   ShowHeader="False"
                   ShowFooter="False"
                   WidthRequest="420"
                   HeightRequest="520">
        <popup:SfPopup.ContentTemplate>
            <DataTemplate>
                <ContentView Content="{Binding SourcePreviewView, Source={x:Reference citationChip}}" />
            </DataTemplate>
        </popup:SfPopup.ContentTemplate>
    </popup:SfPopup>
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="14 19" %}

using Syncfusion.Maui.AIAssistView;
using Syncfusion.Maui.Popup;

public partial class MainPage : ContentPage
{
    SfPopup? citationPopup;

    public MainPage()
	{
        InitializeComponent();
        this.citationPopup = popup;
    }

    private void CitationChip_Clicked(object sender, SourceClickedEventArgs e)
    {
        citationPopup.IsOpen = true;
    }

    private void CitationChip_Closed(object sender, EventArgs e)
    {
        citationPopup.IsOpen = false;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="8 10 12 16" %}

using Syncfusion.Maui.AIAssistView;
using System.Collections.ObjectModel;

public class ViewModel
{
    public ViewModel()
    {
        Sources = new ObservableCollection<Syncfusion.Maui.AIAssistView.SourceInfo>
        {
            new Syncfusion.Maui.AIAssistView.SourceInfo { Title = "Quarterly report", Url = "https://learn.microsoft.com/dotnet/maui/" },
            new Syncfusion.Maui.AIAssistView.SourceInfo { Title = "Release notes", Url = "https://example.com/release-notes" },
            new Syncfusion.Maui.AIAssistView.SourceInfo { Title = "API documentation", Url = "https://learn.microsoft.com/dotnet/api/" },
        };
    }

    public ObservableCollection<Syncfusion.Maui.AIAssistView.SourceInfo> Sources { get; }
}

{% endhighlight %}
{% endtabs %}

## Agent selector

The [SfAgentSelector](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentSelector.html) lets the user choose an agent. It adds the built-in agents `Agent`, `Ask`, and `Plan` before the agents your app supplies. Set `Display` to `Dropdown` to show a trigger that opens a popup, or to `List` to show the agents as a list.

The following table lists the public members of `SfAgentSelector`.

<table>
<tr>
<th> Member </th>
<th> Type </th>
<th> Default </th>
<th> Description </th>
</tr>
<tr>
<td> Agents </td>
<td> <code>IList&lt;AssistAgent&gt;</code> </td>
<td> Empty collection </td>
<td> The agents that your app supplies. Each AssistAgent has a <code>Name</code>, a <code>Description</code>, a <code>Role</code>, and other fields that the selector displays. </td>
</tr>
<tr>
<td> SelectedAgent </td>
<td> <code>AssistAgent</code> </td>
<td> <code>null</code> </td>
<td> The agent the user has chosen. Set it in code to choose an agent when the page opens. The binding is two-way by default, so the view model and the selector stay in step. </td>
</tr>
<tr>
<td> Display </td>
<td> <code>AgentSelectorDisplay</code> </td>
<td> <code>Dropdown</code> </td>
<td> The presentation. <code>Dropdown</code> shows a trigger that opens a popup. <code>List</code> shows the agents as a list. </td>
</tr>
<tr>
<td> UnavailableAgentBehavior </td>
<td> <code>UnavailableAgentBehavior</code> </td>
<td> <code>Disable</code> </td>
<td> How the selector shows an agent whose <code>Availability</code> is not <code>Available</code>. <code>Disable</code> shows the agent but does not let the user select it. <code>Hide</code> removes the agent from the list. </td>
</tr>
<tr>
<td> ShowRole </td>
<td> <code>bool</code> </td>
<td> <code>true</code> </td>
<td> Shows the role of each agent. </td>
</tr>
<tr>
<td> ShowAvailability </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows the availability of each agent. </td>
</tr>
<tr>
<td> ShowModel </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows the model that each agent uses. </td>
</tr>
<tr>
<td> ShowCapabilities </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows the capabilities of each agent. </td>
</tr>
<tr>
<td> MaxCapabilities </td>
<td> <code>int</code> </td>
<td> <code>3</code> </td>
<td> The number of capabilities shown for each agent when <code>ShowCapabilities</code> is <code>true</code>. </td>
</tr>
<tr>
<td> Placeholder </td>
<td> <code>string</code> </td>
<td> Empty string </td>
<td> The text the selector shows before the user chooses an agent. </td>
</tr>
<tr>
<td> AnchorView </td>
<td> <code>View</code> </td>
<td> <code>null</code> </td>
<td> The view that the popup opens beside. It changes only the position of the popup. </td>
</tr>
<tr>
<td> IsOpen </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> <code>true</code> while the popup is open. Check it before you open or close the popup. </td>
</tr>
<tr>
<td> Open() </td>
<td> <code>void</code> </td>
<td> Method </td>
<td> Shows the popup. </td>
</tr>
<tr>
<td> Close() </td>
<td> <code>void</code> </td>
<td> Method </td>
<td> Hides the popup. </td>
</tr>
<tr>
<td> AgentChanging </td>
<td> <code>EventHandler&lt;AgentChangingEventArgs&gt;</code> </td>
<td> Event </td>
<td> Raised before the selected agent changes. The AgentChangingEventArgs gives the previous agent, the proposed agent, and whether the user made the change. Set <code>Cancel</code> to <code>true</code> to keep the current agent. </td>
</tr>
<tr>
<td> AgentChanged </td>
<td> <code>EventHandler&lt;AgentChangedEventArgs&gt;</code> </td>
<td> Event </td>
<td> Raised after the selected agent changes. The AgentChangedEventArgs gives the previous agent and the new agent. </td>
</tr>
<tr>
<td> UnavailableAgentSelected </td>
<td> <code>EventHandler&lt;UnavailableAgentSelectedEventArgs&gt;</code> </td>
<td> Event </td>
<td> Raised when the user picks an agent that is not available. The UnavailableAgentSelectedEventArgs gives the agent, its availability, and the reason. </td>
</tr>
<tr>
<td> Opening </td>
<td> <code>EventHandler&lt;CancelEventArgs&gt;</code> </td>
<td> Event </td>
<td> Raised before the popup opens. Set <code>Cancel</code> to <code>true</code> to keep it closed. </td>
</tr>
<tr>
<td> Opened </td>
<td> <code>EventHandler</code> </td>
<td> Event </td>
<td> Raised after the popup opens. </td>
</tr>
<tr>
<td> Closed </td>
<td> <code>EventHandler</code> </td>
<td> Event </td>
<td> Raised after the popup closes. </td>
</tr>
</table>

![Syncfusion .NET MAUI AI AssistView Agents](Images/primitives/maui-assistview-primitives-agentselector.gif)

## Agent trace

The [SfAgentTrace](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAgentTrace.html) shows the steps of one agent run as a list of spans. A span is one step, such as a model call, a tool call, or an approval. The user opens a span to see its details.

The following table lists the public members of `SfAgentTrace`.

<table>
<tr>
<th> Member </th>
<th> Type </th>
<th> Default </th>
<th> Description </th>
</tr>
<tr>
<td> Trace </td>
<td> <code>AgentTrace</code> </td>
<td> <code>null</code> </td>
<td> The AgentTrace that the view shows. The trace holds the run status, the token counts, and a list of AgentTraceSpan items. </td>
</tr>
<tr>
<td> ShowContent </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows the input, output, and error previews of each span. </td>
</tr>
<tr>
<td> IsLoading </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows a loading state while the spans of a run arrive. When the trace is expanded and has no spans, it shows a skeleton. When it is expanded and has spans, it shows a progress strip at the bottom. </td>
</tr>
<tr>
<td> FollowLive </td>
<td> <code>bool</code> </td>
<td> <code>true</code> </td>
<td> Scrolls a newly added span of a running trace into view. </td>
</tr>
<tr>
<td> MotionEnabled </td>
<td> <code>bool</code> </td>
<td> <code>true</code> </td>
<td> Turns the trace animations on or off. Set it to <code>false</code> when the user asks for reduced motion. </td>
</tr>
<tr>
<td> Title </td>
<td> <code>string</code> </td>
<td> Empty string </td>
<td> The text in the header. When it is empty, the header shows the name of the first top-level span. </td>
</tr>
<tr>
<td> Expanded </td>
<td> <code>bool</code> </td>
<td> <code>true</code> </td>
<td> Shows the spans. When it is <code>false</code>, the trace shows only the header totals and the toolbar. </td>
</tr>
<tr>
<td> ShowSlowestSpanMarker </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Marks the slowest finished model or tool span. </td>
</tr>
<tr>
<td> IsDetailsOpen </td>
<td> <code>bool</code> </td>
<td> Computed </td>
<td> <code>true</code> while the details panel shows a span. </td>
</tr>
<tr>
<td> RowTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> Replaces the content of each span row. Its binding context is the AgentTraceSpan of the row. </td>
</tr>
<tr>
<td> DetailsTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> Replaces the details panel that opens for a span. Its binding context is the AgentTraceSpan that the user opened. </td>
</tr>
<tr>
<td> EmptyTemplate </td>
<td> <code>DataTemplate</code> </td>
<td> <code>null</code> </td>
<td> Replaces the view that the trace shows when it has no spans. Its binding context is an AgentTraceTemplateContext, which gives the trace data and its state. </td>
</tr>
<tr>
<td> ShowSpanDetails(string) </td>
<td> <code>bool</code> </td>
<td> Method </td>
<td> Opens the details panel for the span with the given <code>Id</code>. It returns <code>true</code> when the span exists. </td>
</tr>
<tr>
<td> HideSpanDetails() </td>
<td> <code>void</code> </td>
<td> Method </td>
<td> Closes the details panel. </td>
</tr>
<tr>
<td> MergeSpans(IEnumerable&lt;AgentTraceSpan&gt;) </td>
<td> <code>void</code> </td>
<td> Method </td>
<td> Adds new spans to the trace and updates the spans that already exist. Use it to show a run as it progresses, without replacing the whole trace. </td>
</tr>
<tr>
<td> ScrollToSpan(string) </td>
<td> <code>bool</code> </td>
<td> Method </td>
<td> Scrolls the span with the given <code>Id</code> into view. It returns <code>true</code> when the span is found. </td>
</tr>
<tr>
<td> SelectSpan(string) </td>
<td> <code>bool</code> </td>
<td> Method </td>
<td> Selects the span with the given <code>Id</code> and opens its details. It has the same effect as <code>ShowSpanDetails</code>. </td>
</tr>
<tr>
<td> NextError() </td>
<td> <code>bool</code> </td>
<td> Method </td>
<td> Moves to the next span that has an error and returns <code>true</code> when it finds one. After the last error, it wraps around to the first. </td>
</tr>
<tr>
<td> ExpandAll() </td>
<td> <code>void</code> </td>
<td> Method </td>
<td> Opens every span that has child spans. </td>
</tr>
<tr>
<td> CollapseAll() </td>
<td> <code>void</code> </td>
<td> Method </td>
<td> Closes every span that has child spans. </td>
</tr>
<tr>
<td> SpanDetailsOpening </td>
<td> <code>EventHandler&lt;SfAgentTraceSpanCancelEventArgs&gt;</code> </td>
<td> Event </td>
<td> Raised before the details panel opens for a span. Set <code>Cancel</code> to <code>true</code> to keep the panel closed. The SfAgentTraceSpanCancelEventArgs gives the span <code>Id</code>. </td>
</tr>
<tr>
<td> SpanDetailsOpened </td>
<td> <code>EventHandler&lt;SfAgentTraceSpanEventArgs&gt;</code> </td>
<td> Event </td>
<td> Raised after the details panel opens for a span. The SfAgentTraceSpanEventArgs gives the span <code>Id</code>. </td>
</tr>
<tr>
<td> SpanToggling </td>
<td> <code>EventHandler&lt;SfAgentTraceSpanCancelEventArgs&gt;</code> </td>
<td> Event </td>
<td> Raised before a span expands or collapses. Set <code>Cancel</code> to <code>true</code> to keep the span as it is. </td>
</tr>
<tr>
<td> SpanToggled </td>
<td> <code>EventHandler&lt;SfAgentTraceSpanEventArgs&gt;</code> </td>
<td> Event </td>
<td> Raised after a span expands or collapses. The SfAgentTraceSpanEventArgs gives the span <code>Id</code> and whether it is expanded. </td>
</tr>
<tr>
<td> DetailsClosed </td>
<td> <code>EventHandler</code> </td>
<td> Event </td>
<td> Raised after the details panel closes. </td>
</tr>
<tr>
<td> FilterChanging </td>
<td> <code>EventHandler&lt;AgentTraceFilterChangingEventArgs&gt;</code> </td>
<td> Event </td>
<td> Raised before the span filter changes. The AgentTraceFilterChangingEventArgs gives the span kinds, the failed-only flag, and the open-only flag. Set <code>Cancel</code> to <code>true</code> to keep the current filter. </td>
</tr>
</table>

![Syncfusion .NET MAUI AI AssistView Agents](Images/primitives/maui-assistview-primitives-agenttrace.gif)

## Agent activity

The [AssistAgentActivityContainerView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAgentActivityContainerView.html) shows the activity of one agent message: its tool calls, approval requests, and text. Place it in any layout to show agent activity outside `SfAIAssistView`.

### Render activity message

[RenderActivityMessage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAgentActivityContainerView.html#Syncfusion_Maui_AIAssistView_AssistAgentActivityContainerView_RenderActivityMessage_Syncfusion_Maui_AIAssistView_IAssistItem_System_Action_Syncfusion_Maui_AIAssistView_AssistMessagePartItem_System_String_System_Object__) draws each part of an `IAssistItem` in order. Each part is routed to the view that suits its type. The optional handler receives the part, the name of the action, and a payload when the user interacts with a part.

### Show approval request

[ShowApprovalRequest](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAgentActivityContainerView.html#Syncfusion_Maui_AIAssistView_AssistAgentActivityContainerView_ShowApprovalRequest_Syncfusion_Maui_AIAssistView_AssistToolCallPartItem_System_Collections_Generic_IReadOnlyList_Syncfusion_Maui_AIAssistView_ApprovalScope__System_Nullable_System_Int32__System_Action_Syncfusion_Maui_AIAssistView_ApprovalResult_Syncfusion_Maui_AIAssistView_ApprovalScope_System_String__) adds an approval card for a tool call to the container. The `offeredScopes` argument sets the choices the user can pick. The optional `timeoutSeconds` argument sets how long the request waits for a decision, and it defaults to 20 seconds. The callback runs when the user decides.

### Clear

[Clear](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAgentActivityContainerView.html#Syncfusion_Maui_AIAssistView_AssistAgentActivityContainerView_Clear) removes all activity views from the container. Call it before the container shows a new run.

### Safe template presenter

The [SafeTemplatePresenterView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SafeTemplatePresenterView.html) wraps a custom template or dynamic content. When the content fails to render, the view shows its `FallbackContent` in place of the content.

<table>
<tr>
<th> Member </th>
<th> Type </th>
<th> Default </th>
<th> Description </th>
</tr>
<tr>
<td> FallbackContent </td>
<td> <code>View</code> </td>
<td> <code>null</code> </td>
<td> The content that the view shows when the main content fails to render. </td>
</tr>
<tr>
<td> SuppressErrors </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> When <code>true</code>, the view shows the fallback without reporting the error. </td>
</tr>
<tr>
<td> TemplateException </td>
<td> <code>Exception</code> </td>
<td> <code>null</code> </td>
<td> The error from the last failed render. It is <code>null</code> when the render succeeded. </td>
</tr>
<tr>
<td> Content </td>
<td> <code>View</code> </td>
<td> <code>null</code> </td>
<td> The content to render. Setting it renders the content, and a failure shows <code>FallbackContent</code>. </td>
</tr>
<tr>
<td> HasFailed </td>
<td> <code>bool</code> </td>
<td> Computed </td>
<td> <code>true</code> when the last render failed. </td>
</tr>
<tr>
<td> LastException </td>
<td> <code>Exception</code> </td>
<td> Computed </td>
<td> The error from the last failed render, or <code>null</code>. </td>
</tr>
<tr>
<td> TryRecover() </td>
<td> <code>void</code> </td>
<td> Method </td>
<td> Renders the original content again. </td>
</tr>
</table>

![Syncfusion .NET MAUI AI AssistView Agents](Images/primitives/maui-assistview-primitives-agentactivity.gif)

## Tool call

The [ToolCallCardView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolCallCardView.html) shows one tool call: the tool name, its arguments, its state, and its result. The data comes from an [AssistToolCallPartItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistToolCallPartItem.html), which describes the call.

### Assist tool call part item

Create an [AssistToolCallPartItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistToolCallPartItem.html) with the tool call ID, the tool name, and the display name. The constructor also takes a part ID and an origin. The part ID and the tool call ID are generated when you pass `null`, and the origin defaults to `service`. Pass the item to a card, or add it to the `Parts` of an assist item.

The following table lists the public properties of `AssistToolCallPartItem`.

<table>
<tr>
<th> Property </th>
<th> Type </th>
<th> Default </th>
<th> Description </th>
</tr>
<tr>
<td> ToolCallId </td>
<td> <code>string</code> </td>
<td> Generated </td>
<td> The unique identifier of the tool call. </td>
</tr>
<tr>
<td> ToolName </td>
<td> <code>string</code> </td>
<td> <code>""</code> </td>
<td> The tool function name. </td>
</tr>
<tr>
<td> DisplayName </td>
<td> <code>string</code> </td>
<td> <code>""</code> </td>
<td> The name shown on the card. </td>
</tr>
<tr>
<td> Origin </td>
<td> <code>string</code> </td>
<td> <code>"service"</code> </td>
<td> Where the tool runs, such as <code>client</code>, <code>service</code>, or an MCP server name. A value other than <code>service</code> or <code>client</code> shows a badge on the card. </td>
</tr>
<tr>
<td> State </td>
<td> <code>ToolCallCardState</code> </td>
<td> <code>Pending</code> </td>
<td> The current state of the call, such as <code>Running</code>, <code>Succeeded</code>, <code>Failed</code>, or <code>Denied</code>. </td>
</tr>
<tr>
<td> SideEffect </td>
<td> <code>ToolSideEffect</code> </td>
<td> <code>ReadOnly</code> </td>
<td> Declares whether the tool changes state: <code>ReadOnly</code>, <code>Write</code>, or <code>Destructive</code>. </td>
</tr>
<tr>
<td> IsOpenWorld </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Declares that the tool works with external entities. </td>
</tr>
<tr>
<td> IsIdempotent </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Declares that repeated calls with the same arguments have the same effect. </td>
</tr>
<tr>
<td> RequiresApproval </td>
<td> <code>bool</code> </td>
<td> <code>true</code> </td>
<td> Requires an approval decision before the call shows as running. </td>
</tr>
<tr>
<td> Arguments </td>
<td> <code>JsonElement?</code> </td>
<td> <code>null</code> </td>
<td> The arguments of the call. </td>
</tr>
<tr>
<td> FormattedArguments </td>
<td> <code>string</code> </td>
<td> <code>""</code> </td>
<td> The arguments as display text. </td>
</tr>
<tr>
<td> MaskedFormattedArguments </td>
<td> <code>string</code> </td>
<td> <code>""</code> </td>
<td> The arguments as display text with secret values hidden. The app supplies this text. When it is empty, the control hides values of known secret names, such as <code>password</code> or <code>api_key</code>. </td>
</tr>
<tr>
<td> IsArgumentsExpanded </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows the arguments section of the card. </td>
</tr>
<tr>
<td> IsArgumentsTruncated </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> <code>true</code> when the arguments are longer than the display limit, so the card cuts them short. </td>
</tr>
<tr>
<td> IsArgumentsShowAll </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows the full arguments instead of the cut text. </td>
</tr>
<tr>
<td> ResultText </td>
<td> <code>string</code> </td>
<td> <code>""</code> </td>
<td> The result of the call. </td>
</tr>
<tr>
<td> MaskedResultText </td>
<td> <code>string</code> </td>
<td> <code>""</code> </td>
<td> The result as display text with secret values hidden. The app supplies this text. </td>
</tr>
<tr>
<td> IsResultExpanded </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows the result section of the card. </td>
</tr>
<tr>
<td> IsResultTruncated </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> <code>true</code> when the result is longer than the display limit, so the card cuts it short. </td>
</tr>
<tr>
<td> IsResultShowAll </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows the full result instead of the cut text. </td>
</tr>
<tr>
<td> DurationText </td>
<td> <code>string</code> </td>
<td> <code>""</code> </td>
<td> The duration label shown on the card. </td>
</tr>
<tr>
<td> ErrorMessage </td>
<td> <code>string</code> </td>
<td> <code>""</code> </td>
<td> The error message that the tool returned. </td>
</tr>
<tr>
<td> UserFriendlyErrorMessage </td>
<td> <code>string</code> </td>
<td> <code>""</code> </td>
<td> The error text that the card shows to the user. When it is empty, the card shows a default failure message. </td>
</tr>
<tr>
<td> DeveloperErrorDetails </td>
<td> <code>string</code> </td>
<td> <code>""</code> </td>
<td> Technical details of the error, for developers. </td>
</tr>
<tr>
<td> AllowRetry </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows a Retry action after the call failed or was cancelled. </td>
</tr>
<tr>
<td> AllowCancel </td>
<td> <code>bool</code> </td>
<td> <code>false</code> </td>
<td> Shows a Cancel action while the call is pending or running. </td>
</tr>
<tr>
<td> ApprovalRisk </td>
<td> <code>ApprovalRisk?</code> </td>
<td> <code>null</code> </td>
<td> The risk level shown as a pill on the approval card. <code>null</code> shows no risk pill. </td>
</tr>
<tr>
<td> ApprovalReason </td>
<td> <code>string</code> </td>
<td> <code>""</code> </td>
<td> The reason shown as "Why" on the approval card. </td>
</tr>
<tr>
<td> ApprovalAffectedItems </td>
<td> <code>IList&lt;ApprovalAffectedItem&gt;</code> </td>
<td> <code>null</code> </td>
<td> The items shown in the "Affects" section of the approval card. </td>
</tr>
<tr>
<td> ApprovalPreview </td>
<td> <code>ApprovalPreview</code> </td>
<td> <code>null</code> </td>
<td> The preview shown on the approval card. <code>null</code> keeps the JSON arguments preview. </td>
</tr>
<tr>
<td> ApprovalFields </td>
<td> <code>IList&lt;ApprovalField&gt;</code> </td>
<td> <code>null</code> </td>
<td> The typed fields that the user can edit before approving. <code>null</code> keeps the JSON editor. </td>
</tr>
</table>

The display limits are 2000 characters and 40 lines for arguments and results.

### Bind to tool call part

[BindToToolCallPart](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolCallCardView.html#Syncfusion_Maui_AIAssistView_ToolCallCardView_BindToToolCallPart_Syncfusion_Maui_AIAssistView_AssistToolCallPartItem_) shows the tool call in the card.

## Approval card

The [ToolApprovalCardView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolApprovalCardView.html) asks the user to approve or deny a tool call. It shows the tool name, the risk, and the fields that the tool will change. The user picks one of the scopes the app offers: `Once`, `ThisConversation`, or `Always`.

### Bind to approval request

[BindToApprovalRequest](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolApprovalCardView.html#Syncfusion_Maui_AIAssistView_ToolApprovalCardView_BindToApprovalRequest_Syncfusion_Maui_AIAssistView_AssistToolCallPartItem_System_Collections_Generic_IReadOnlyList_Syncfusion_Maui_AIAssistView_ApprovalScope__System_Nullable_System_Int32__System_Action_Syncfusion_Maui_AIAssistView_ApprovalResult_Syncfusion_Maui_AIAssistView_ApprovalScope_System_String__) connects the card to a tool call. The `offeredScopes` argument sets the choices. The optional `timeoutSeconds` argument sets how long the request waits for a decision, and it defaults to 20 seconds. The callback receives the result, the scope, and the reason when the user decides.

### Group view

The [ToolApprovalGroupView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ToolApprovalGroupView.html) shows several pending tool calls in one card. Its `ItemsSource` takes the tool calls to show, and its `Clear()` method removes them from the card. The card also offers one action to allow all the requests and one action to deny all of them.
