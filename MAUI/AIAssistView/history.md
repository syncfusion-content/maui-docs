---
layout: post
title: Conversation history in .NET MAUI AI AssistView | Syncfusion®
description: Learn here all about conversation history support in Syncfusion® .NET MAUI AI AssistView control, its elements and more.
platform: MAUI
control: SfAIAssistView
documentation: ug
---

# Conversation history in .NET MAUI AI AssistView

The [SfAIAssistView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.html) enables managing conversation history by using AssistItems to store, display, and track chat interactions effectively.

## Conversation history

The [SfAIAssistView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html) control provides a `History` feature that allows you to display the conversation history from interactions with real-time AI. To disable this feature, set the [EnableConversationHistory](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_EnableConversationHistory) property to `false`.

### Binding data into conversation history

The `SfAIAssistView` control provides the [ConversationItemsSource](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ConversationItemsSource) API to manually set the conversation history items source. This source also updates at runtime when new requests are made in the conversation.

#### Define the view model

Create a simple view model as shown in the following code example, and save it as a `GettingStartedViewModel.cs` file.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" %}

using System.Collections.ObjectModel;
using System.ComponentModel;
using Syncfusion.Maui.AIAssistView;

public class GettingStartedViewModel : INotifyPropertyChanged
{
    private ObservableCollection<AssistConversationItem> conversationItems;

    public GettingStartedViewModel()
    {
        this.conversationItems = new ObservableCollection<AssistConversationItem>();
        this.InitializeConversationHistory();
    }

    public ObservableCollection<AssistConversationItem> ConversationItems
    {
        get { return this.conversationItems; }
        set
        {
            this.conversationItems = value;
            this.RaisePropertyChanged(nameof(ConversationItems));
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    public void RaisePropertyChanged(string propertyName)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }

    public void InitializeConversationHistory()
    {
        DateTime baseTime = DateTime.Now;

        string[] topics = new string[]
        {
            "listening",
            "Hey AI, can you tell me what Maui is?",
        };

        string[] responses = new string[]
        {
            "Types of Listening: For effective communication, it is not only enough to convey the information efficiently, but it also needs to include good listening skills. Common types of Listening are Active listening and Passive listening.",
            "MAUI stands for .NET Multi-platform App UI. It is a framework that allows you to create cross-platform applications using a single codebase.",
        };

        for (int i = 0; i < 2; i++)
        {
            var dateTime = baseTime.AddDays(-i);
            var request = new AssistItem
            {
                Text = topics[i],
                IsRequested = true,
                DateTime = dateTime,
            };

            var response = new AssistItem
            {
                Text = responses[i],
                IsRequested = false,
                DateTime = dateTime,
                RequestItem = request,
            };

            var title = topics[i];
            var conversationItem = new AssistConversationItem
            {
                Title = title,
                DateTime = baseTime.AddDays(-i),
                AssistItems = new ObservableCollection<IAssistItem>
                {
                    request,
                    response,
                }
            };

            this.ConversationItems.Add(conversationItem);
        }
    }
}

{% endhighlight %}
{% endtabs %}

#### Binding conversation items to SfAIAssistView
To populate the conversation items, bind the item collection from its BindingContext to `SfAIAssistView.ConversationItemsSource` property.

{% tabs %}
{% highlight xaml hl_lines="6" %}

<ContentPage.BindingContext>
    <local:GettingStartedViewModel />
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ConversationItemsSource="{Binding ConversationItems}" />

{% endhighlight %}
{% highlight c# hl_lines="11" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        GettingStartedViewModel viewModel = new GettingStartedViewModel();
        sfAIAssistView.BindingContext = viewModel;
        sfAIAssistView.ConversationItemsSource = viewModel.ConversationItems;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI AI AssistView History](Images/history/maui-aiassistview-conversation-history.gif)

### Customizing conversation header text in SfAIAssistView

The `SfAIAssistView` control provides the [ConversationHeaderText](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ConversationHeaderText) API to set the header text for the conversation view. By default, this property is set to `string.Empty`.

{% tabs %}
{% highlight xaml hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="aiAssistView"
                           ConversationHeaderText="Chat History" />

{% endhighlight %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ConversationHeaderText = "Chat History";
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI AI AssistView Conversation Header Text](Images/history/maui-aiassistview-conversation-header-text.png)

### Customizing the empty conversation view

The [ConversationEmptyView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ConversationEmptyView) property can be set to a string or a custom view, which will be displayed when no conversation items are available in the control.

{% tabs %}
{% highlight xaml hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ConversationEmptyView="No conversations available" />

{% endhighlight %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ConversationEmptyView = "No conversations available";
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI AI AssistView Conversation Empty View](Images/history/maui-aiassistview-conversation-custom-empty-view.png)

### Conversation Actions Menu

Each conversation item shows a More option that opens a small menu with four actions:

- **Pin**: Pins the selected conversation so it appears at the top of the conversation list.
- **Rename**: Opens a rename popup containing an editor where you can change the conversation title. The popup has two actions: **Rename** (save) and **Cancel** (exit without saving). When **Rename** is clicked, the conversation item's title is updated with the entered text.
- **Archive**: Moves the conversation to the **Archived** group without deleting it. For an archived conversation, this option changes to **Unarchived**.
- **Delete**: Opens a delete confirmation popup with two actions: **Delete** and **Cancel**. When **Delete** is clicked the selected conversation item is removed from the conversation history.

#### Archive a conversation

Archiving moves a conversation out of the active list without deleting it. Select **Archive** from the More option to move the conversation to the **Archived** group at the end of the list. The control shows a toast to confirm the change. The group header shows the number of archived conversations, for example **Archived · 2**. Tap the header to expand or collapse the group.

Select **Unarchived** from the More option to restore a conversation. Tapping an archived conversation also restores it and loads its messages. Archived conversations are excluded from search and date-filter results.

To archive or restore a conversation in code, set the `IsArchived` property of an `AssistConversationItem`. Set it to `true` to move the conversation to the **Archived** group, and to `false` to restore it. The list updates when the value changes.

In the following view model, `ArchiveFirstConversation` archives the first item in the collection.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" %}

using System.Collections.ObjectModel;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public ViewModel()
    {
        this.ConversationItems = new ObservableCollection<AssistConversationItem>
        {
            new AssistConversationItem { Title = "Getting started" },
            new AssistConversationItem { Title = "Release notes" },
        };

        this.ArchiveFirstConversation();
    }

    public ObservableCollection<AssistConversationItem> ConversationItems { get; }

    public void ArchiveFirstConversation()
    {
        AssistConversationItem conversation = this.ConversationItems[0];
        conversation.IsArchived = true;
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI AI AssistView History](Images/history/maui-assistview-conversation-archive.gif)

## Conversation branching

The [SfAIAssistView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.html) control lets users branch a conversation from an earlier AI response. Choosing **Branch in new chat** on a response and sending the next message creates a new conversation with the messages up to that response. Both conversations stay in the history.

Branching is off by default. To enable it, set the [EnableConversationBranching](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_EnableConversationBranching) property to `true`.

### Enable conversation branching

Set `EnableConversationBranching` to `true`. The control adds branched conversations to this collection, and it creates an empty collection by default. Bind the property to keep the branched conversations in your own view model.

{% tabs %}
{% highlight xaml hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ConversationItemsSource="{Binding ConversationItems}"
                           EnableConversationBranching="True" />

{% endhighlight %}
{% highlight c# hl_lines="12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        ViewModel viewModel = new ViewModel();
        sfAIAssistView.BindingContext = viewModel;
        sfAIAssistView.ConversationItemsSource = viewModel.ConversationItems;
        sfAIAssistView.EnableConversationBranching = true;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

### Show or hide the branch in new chat option

The **Branch in new chat** option appears in the response menu when both `EnableConversationBranching` and [AllowBranchToNewChat](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_AllowBranchToNewChat) are `true`. The default value of `AllowBranchToNewChat` is `true`. To hide the option, set `AllowBranchToNewChat` to `false`. Edited requests and retried responses still record versions while the option is hidden.

{% tabs %}
{% highlight xaml hl_lines="3" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           EnableConversationBranching="True"
                           AllowBranchToNewChat="False" />

{% endhighlight %}
{% highlight c# hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.EnableConversationBranching = true;
        sfAIAssistView.AllowBranchToNewChat = false;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

### Branch a conversation from a response

Send a prompt, and wait until the AI response finishes. Tap the More option on the response, select **Branch in new chat**, type a new message, and send it. **Branch in new chat** appears only on response messages.

N> You cannot branch while a response is being generated. Wait for the response to finish, or stop it, and then branch.

When the message is sent, the control does the following:

- Marks the response with a branch divider that shows the conversation title.
- Creates a conversation that contains the messages up to and including the response. This conversation keeps the original title. Messages after the response are not copied.
- Renames the conversation that you continue to `Branch · <title>`, adds your new message to it, and shows a **Continued from** label with the original title.

### Return to the source conversation

Tap the **Continued from** label, or the branch divider on a response, to open the source conversation. The control switches to the source conversation and scrolls to the response where the branch started. If the source conversation is no longer in the conversation history, the control shows a warning toast instead.

### Setting the maximum number of versions per message

When conversation branching is enabled, the control records a version each time the user edits a request and sends it, or retries a response. The new text is stored as another version of the original message. [MaxVersionsPerMessage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_MaxVersionsPerMessage) sets the number of versions kept for each message. The default value is `10`. When a new version exceeds the limit, the control removes the oldest version that is not active.

The following example limits each message to five versions.

{% tabs %}
{% highlight xaml hl_lines="3" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           EnableConversationBranching="True"
                           MaxVersionsPerMessage="5" />

{% endhighlight %}
{% highlight c# hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.EnableConversationBranching = true;
        sfAIAssistView.MaxVersionsPerMessage = 5;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI AI AssistView History](Images/history/maui-assistview-conversation-branching.gif)

## Export options

The toolbar can export the current conversation as `Markdown` or `JSON`. Set [EnableExport](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_EnableExport) to `true` to show the **Export this chat** button on the right side of the toolbar. The default value is `false`.

{% tabs %}
{% highlight xaml hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           EnableExport="True" />

{% endhighlight %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.EnableExport = true;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

N> The export button is part of the toolbar, so it is hidden when [ShowToolbar](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ShowToolbar) is `false`.

### Export formats

Select **Export this chat**, and then choose one of the following options:

- **Copy as Markdown**: Copies the conversation to the clipboard as Markdown. It includes prompts, responses and sources.
- **Copy as JSON**: Copies the full message tree to the clipboard as JSON. It includes retained branches.
- **Download Markdown**: Saves the conversation as a Markdown file.
- **Download JSON**: Saves the conversation as a JSON file. It includes retained branches.

Each export includes the conversation title, the disclosure text from [DisclaimerText](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_DisclaimerText), and the messages. Attachments appear as names, types and sizes, without their contents. Feedback is not included. If preparing the export takes more than one second, a progress popup appears with a **Cancel** button.

**Download** options save to a location that depends on the platform. On Windows and on Android 10 and later, the file is saved to the Downloads folder. On iOS and on Android 9 and earlier, the system file picker opens so that the user chooses the location. On Mac Catalyst, the file is saved to the Downloads folder, and the file picker opens when that folder is not available.

## Events and commands

### Conversation item tapped event

The [ConversationItemTapped](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ConversationItemTapped) event runs when the user selects a conversation in the conversation history. Its `ConversationItemTappedEventArgs` object provides `ConversationItem`, the selected conversation, and `Handled`. Set `Handled` to `true` to skip the default restore: the chat view is not shown, the active conversation does not change, and the selected agent is not updated. The event runs after the `ConversationItemTappedCommand` and cannot be canceled.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ConversationItemTapped="OnConversationItemTapped" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnConversationItemTapped(object sender, ConversationItemTappedEventArgs e)
    {
        System.Diagnostics.Debug.WriteLine($"{e.ConversationItem.Title} tapped.");
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation pin changed event

The [ConversationPinChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ConversationPinChanged) event runs after a conversation is pinned or unpinned in the conversation view. Its `ConversationPinChangedEventArgs` object provides `Conversation`, the conversation. Read `Conversation.IsPinned` for the updated state. The event cannot be canceled.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ConversationPinChanged="OnConversationPinChanged" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnConversationPinChanged(object sender, ConversationPinChangedEventArgs e)
    {
        System.Diagnostics.Debug.WriteLine($"{e.Conversation.Title} pinned: {e.Conversation.IsPinned}");
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation deleted event

The [ConversationDeleted](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ConversationDeleted) event runs after a conversation is deleted from the conversation view. Its `ConversationDeletedEventArgs` object provides `Conversation`, the deleted conversation. Deleting the displayed conversation also clears its messages. The event cannot be canceled.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ConversationDeleted="OnConversationDeleted" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnConversationDeleted(object sender, ConversationDeletedEventArgs e)
    {
        System.Diagnostics.Debug.WriteLine($"{e.Conversation.Title} deleted.");
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation renamed event

The [ConversationRenamed](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ConversationRenamed) event runs after a conversation title is changed in the conversation view. Its `ConversationRenamedEventArgs` object provides `Conversation`, `OldTitle`, and `NewTitle`. The event cannot be canceled.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ConversationRenamed="OnConversationRenamed" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnConversationRenamed(object sender, ConversationRenamedEventArgs e)
    {
        System.Diagnostics.Debug.WriteLine($"Renamed from {e.OldTitle} to {e.NewTitle}.");
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation archive changed event

The [ConversationArchiveChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ConversationArchiveChanged) event runs when a conversation is archived or unarchived from the More option or by a tap. Its `ConversationArchiveChangedEventArgs` provides the conversation in `Item` and the new state in `IsArchived`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ConversationItemsSource="{Binding ConversationItems}"
                           ConversationArchiveChanged="OnConversationArchiveChanged" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnConversationArchiveChanged(object sender, ConversationArchiveChangedEventArgs e)
    {
        System.Diagnostics.Debug.WriteLine($"{e.Item.Title} archived: {e.IsArchived}");
    }
}

{% endhighlight %}
{% endtabs %}

N> The `ConversationArchiveChanged` event is triggered only through UI interactions.

### Conversation branching events

`SfAIAssistView` raises three events for branching:

- **[ConversationBranching](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ConversationBranching)**: Runs before a branch is created. Set `ProposedTitle` to change the title of the conversation that you continue, or `InheritedAgent` to set the agent for the new conversation. Set `Cancel` to `true` to stop the branch.
- **[ConversationBranched](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ConversationBranched)**: Runs after a branch is created. It is not raised when `ConversationBranching` is canceled.
- **[ConversationProvenanceTapped](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ConversationProvenanceTapped)**: Runs when the user taps the **Continued from** label or a branch divider. Set `Handled` to `true` to stop the default navigation to the source conversation.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           EnableConversationBranching="True"
                           ConversationBranching="OnConversationBranching"
                           ConversationBranched="OnConversationBranched"
                           ConversationProvenanceTapped="OnProvenanceTapped" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12 13 17 19 22 24" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnConversationBranching(object sender, ConversationBranchingEventArgs e)
    {
        e.ProposedTitle = "Alternative · " + e.SourceConversation?.Title;
        e.InheritedAgent = null;
        System.Diagnostics.Debug.WriteLine($"Branching from: {e.ProposedTitle}");
    }

    private void OnConversationBranched(object sender, ConversationBranchedEventArgs e)
    {
        System.Diagnostics.Debug.WriteLine($"Branched to: {e.BranchedConversation.Title}");
    }

    private void OnProvenanceTapped(object sender, ConversationProvenanceTappedEventArgs e)
    {
        e.Handled = true;
        System.Diagnostics.Debug.WriteLine("Provenance tapped.");
    }
}

{% endhighlight %}
{% endtabs %}

### Export events

The control raises two events around each export. The built-in format identifiers are `markdown` and `json`.

- **[Exporting](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_Exporting)**: Runs before the conversation is captured. Read `FormatId` to find the format and `IsTemporaryChat` to check for a temporary chat. Set `Cancel` to `true` to stop the export. The handler cannot change the format, the scope or the destination.
- **[Exported](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_Exported)**: Runs when the export ends, including when it is cancelled or fails. Read `FileName` and `SizeInBytes` for the output. `FileName` is empty and `SizeInBytes` is `0` when the export is cancelled or fails.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           EnableExport="True"
                           Exporting="OnExporting"
                           Exported="OnExported" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12 15 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnExporting(object sender, ExportingEventArgs e)
    {
        e.Cancel = e.IsTemporaryChat;
    }

    private void OnExported(object sender, ExportedEventArgs e)
    {
        System.Diagnostics.Debug.WriteLine($"{e.FormatId}: {e.FileName}, {e.SizeInBytes} bytes");
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation item tapped command

The `ConversationItemTappedCommand` runs when the user selects a conversation. Its parameter is a `ConversationItemTappedEventArgs` object, and the view runs it only when its `CanExecute` method returns `true`. It runs before the `ConversationItemTapped` event.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="6" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ConversationItemTappedCommand="{Binding ConversationItemTappedCommand}" />

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="9 12" %}

using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public ViewModel()
    {
        ConversationItemTappedCommand = new Command<ConversationItemTappedEventArgs>(OnConversationItemTapped);
    }

    public ICommand ConversationItemTappedCommand { get; }

    private void OnConversationItemTapped(ConversationItemTappedEventArgs args)
    {
        System.Diagnostics.Debug.WriteLine($"{args.ConversationItem.Title} tapped.");
    }
}

{% endhighlight %}
{% endtabs %}
