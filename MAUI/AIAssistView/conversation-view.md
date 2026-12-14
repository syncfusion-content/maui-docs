---
layout: post
title: Conversation view in .NET MAUI AI AssistView | Syncfusion®
description: Learn how to show conversations and agents with the SfConversationView control in the Syncfusion® .NET MAUI AI AssistView, with its APIs, templates, events and commands.
platform: MAUI
control: SfAIAssistView
documentation: ug
---

# Conversation view in .NET MAUI AI AssistView

The [SfConversationView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html) lists the conversations of the user and the agents that the user can switch to. It shows the list in a drawer that is aligned to the start edge of the screen. `SfAIAssistView` creates this view for its conversation list, and you can also place it in your own layout.

N> On Android and iOS, the control starts hidden in an overlay. Set `IsVisible` to `true` to show it when you host the control directly.

## Public APIs

### Conversation items source

[ConversationItemsSource](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationItemsSource) sets the conversations that the list shows. Each item is an [AssistConversationItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistConversationItem.html) with a `Title`, a pinned state, an archived state and the agent that the conversation used. The property supports two-way binding.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemsSource="{Binding ConversationItems}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="14" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        ViewModel viewModel = new ViewModel();
        conversationView.BindingContext = viewModel;
        conversationView.SetBinding(SfConversationView.ConversationItemsSourceProperty, new Binding("ConversationItems", BindingMode.TwoWay));
        this.Content = conversationView;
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
        ConversationItems = new ObservableCollection<AssistConversationItem>
        {
            new AssistConversationItem { Title = "Quarterly report", IsPinned = true },
            new AssistConversationItem { Title = "Release notes" },
        };
    }

    public ObservableCollection<AssistConversationItem> ConversationItems { get; }
}

{% endhighlight %}
{% endtabs %}

### Agents

[Agents](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_Agents) sets the agents that the view shows. Each agent is an [AssistAgent](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAgent.html). The user selects an agent to start a conversation with it.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               Agents="{Binding Agents}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        ViewModel viewModel = new ViewModel();
        conversationView.BindingContext = viewModel;
        conversationView.SetBinding(SfConversationView.AgentsProperty, "Agents");
        this.Content = conversationView;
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
        Agents = new ObservableCollection<AssistAgent>
        {
            new AssistAgent { Id = "writer", Role = "Writes drafts" },
            new AssistAgent { Id = "reviewer", Role = "Checks facts" },
        };
    }

    public ObservableCollection<AssistAgent> Agents { get; }
}

{% endhighlight %}
{% endtabs %}

### Enable liquid glass effect

[EnableLiquidGlassEffect](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_EnableLiquidGlassEffect) applies the liquid glass effect to the view. The default value is `false`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               EnableLiquidGlassEffect="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.EnableLiquidGlassEffect = true;
        this.Content = conversationView;
    }
}

{% endhighlight %}
{% endtabs %}

### Drawer width

[DrawerWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_DrawerWidth) sets the width of the drawer when it is expanded, in device-independent units. The default value is `320`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               DrawerWidth="280" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.DrawerWidth = 280;
        this.Content = conversationView;
    }
}

{% endhighlight %}
{% endtabs %}

### Default conversation drawer view width request

[DefaultConversationDrawerViewWidthRequest](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_DefaultConversationDrawerViewWidthRequest) sets the width of the collapsed drawer on desktop, in device-independent units. The default value is `72`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               DefaultConversationDrawerViewWidthRequest="64" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.DefaultConversationDrawerViewWidthRequest = 64;
        this.Content = conversationView;
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation empty view

[ConversationEmptyView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationEmptyView) sets the content that the view shows when there are no conversation items. Set it to any view, such as a `Label`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5" %}

<syncfusion:SfConversationView x:Name="conversationView">
    <syncfusion:SfConversationView.ConversationEmptyView>
        <Label Text="No conversations yet"
               HorizontalOptions="Center" />
    </syncfusion:SfConversationView.ConversationEmptyView>
</syncfusion:SfConversationView>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12 13 14 15 16" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.ConversationEmptyView = new Label
        {
            Text = "No conversations yet",
            HorizontalOptions = LayoutOptions.Center
        };
        this.Content = conversationView;
    }
}

{% endhighlight %}
{% endtabs %}

### Show tooltip

[ShowTooltip](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ShowTooltip) shows or hides the tooltips of the built-in interactive elements in the view. The default value is `true`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ShowTooltip="False" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.ShowTooltip = false;
        this.Content = conversationView;
    }
}

{% endhighlight %}
{% endtabs %}

### Add item

[AddItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_AddItem_System_Collections_Generic_IList_Syncfusion_Maui_AIAssistView_IAssistItem__) adds a new conversation item to `ConversationItemsSource`. Pass the assist items that the conversation starts with.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="18 19" %}

using Syncfusion.Maui.AIAssistView;
using System;
using System.Collections.Generic;

public partial class MainPage : ContentPage
{
    SfConversationView conversationView = new SfConversationView();

    public MainPage()
    {
        InitializeComponent();
        this.Content = conversationView;
    }

    private void OnNewConversationClicked(object sender, EventArgs e)
    {
        var items = new List<IAssistItem> { new AssistItem { Text = "Draft a project summary" } };
        conversationView.AddItem(items);
    }
}

{% endhighlight %}
{% endtabs %}

### Remove selection

[RemoveSelection](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_RemoveSelection) removes the current selection from the view.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}

using Syncfusion.Maui.AIAssistView;
using System;

public partial class MainPage : ContentPage
{
    SfConversationView conversationView = new SfConversationView();

    public MainPage()
    {
        InitializeComponent();
        this.Content = conversationView;
    }

    private void OnClearClicked(object sender, EventArgs e)
    {
        conversationView.RemoveSelection();
    }
}

{% endhighlight %}
{% endtabs %}

### Clear selection

[ClearSelection](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ClearSelection) removes the selection from the conversation list.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}

using Syncfusion.Maui.AIAssistView;
using System;

public partial class MainPage : ContentPage
{
    SfConversationView conversationView = new SfConversationView();

    public MainPage()
    {
        InitializeComponent();
        this.Content = conversationView;
    }

    private void OnClearClicked(object sender, EventArgs e)
    {
        conversationView.ClearSelection();
    }
}

{% endhighlight %}
{% endtabs %}

### Clear agent selection

[ClearAgentSelection](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ClearAgentSelection) removes the selection from the agent list.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}

using Syncfusion.Maui.AIAssistView;
using System;

public partial class MainPage : ContentPage
{
    SfConversationView conversationView = new SfConversationView();

    public MainPage()
    {
        InitializeComponent();
        this.Content = conversationView;
    }

    private void OnClearAgentClicked(object sender, EventArgs e)
    {
        conversationView.ClearAgentSelection();
    }
}

{% endhighlight %}
{% endtabs %}

### Clear conversation item selection

[ClearConversationItemSelection](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ClearConversationItemSelection) clears the selected conversation item. The method takes effect when the conversation drawer is available.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="17" %}

using Syncfusion.Maui.AIAssistView;
using System;

public partial class MainPage : ContentPage
{
    SfConversationView conversationView = new SfConversationView();

    public MainPage()
    {
        InitializeComponent();
        this.Content = conversationView;
    }

    private void OnClearItemClicked(object sender, EventArgs e)
    {
        conversationView.ClearConversationItemSelection();
    }
}

{% endhighlight %}
{% endtabs %}

## Templates

### Tooltip template

[TooltipTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_TooltipTemplate) replaces the default tooltip of each interactive element in the view. The tooltips appear when `ShowTooltip` is `true`.

{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4 5 6 7 8" %}

<syncfusion:SfConversationView x:Name="conversationView">
    <syncfusion:SfConversationView.TooltipTemplate>
        <DataTemplate>
            <Border Padding="8,4" StrokeShape="RoundRectangle 6">
                <Label Text="Help" TextColor="White" />
            </Border>
        </DataTemplate>
    </syncfusion:SfConversationView.TooltipTemplate>
</syncfusion:SfConversationView>

{% endhighlight %}

## Events

### Conversation item selected

[ConversationItemSelected](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationItemSelected) is raised when the user taps a conversation item. The event arguments give the `Item` that was tapped.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemSelected="OnConversationItemSelected" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.ConversationItemSelected += OnConversationItemSelected;
        this.Content = conversationView;
    }

    private void OnConversationItemSelected(object sender, ConversationItemSelectedEventArgs e)
    {
        string title = e.Item.Title;
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation history item selected

[ConversationHistoryItemSelected](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationHistoryItemSelected) is raised when the user taps an item in the conversation history. The event arguments give the `Item` that was tapped.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationHistoryItemSelected="OnHistoryItemSelected" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.ConversationHistoryItemSelected += OnHistoryItemSelected;
        this.Content = conversationView;
    }

    private void OnHistoryItemSelected(object sender, ConversationItemSelectedEventArgs e)
    {
        string title = e.Item.Title;
    }
}

{% endhighlight %}
{% endtabs %}

### Agent item selected

[AgentItemSelected](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_AgentItemSelected) is raised when the user taps an agent. The event arguments give the selected `Agent`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               AgentItemSelected="OnAgentItemSelected" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.AgentItemSelected += OnAgentItemSelected;
        this.Content = conversationView;
    }

    private void OnAgentItemSelected(object sender, AgentItemSelectedEventArgs e)
    {
        string agentId = e.Agent.Id;
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation item deleted

[ConversationItemDeleted](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationItemDeleted) is raised when the user deletes a conversation item. The event arguments give the deleted `Item`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemDeleted="OnItemDeleted" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.ConversationItemDeleted += OnItemDeleted;
        this.Content = conversationView;
    }

    private void OnItemDeleted(object sender, ConversationItemDeletedEventArgs e)
    {
        string title = e.Item.Title;
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation item pinned

[ConversationItemPinned](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationItemPinned) is raised when the user pins or unpins a conversation item. The event arguments give the `Item` and the new `IsPinned` value.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemPinned="OnItemPinned" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17 18" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.ConversationItemPinned += OnItemPinned;
        this.Content = conversationView;
    }

    private void OnItemPinned(object sender, ConversationItemPinChangedEventArgs e)
    {
        string title = e.Item.Title;
        bool isPinned = e.IsPinned;
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation item renamed

[ConversationItemRenamed](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationItemRenamed) is raised when the user renames a conversation item. The event arguments give the `Item`, the `OldTitle` and the `NewTitle`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemRenamed="OnItemRenamed" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17 18" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.ConversationItemRenamed += OnItemRenamed;
        this.Content = conversationView;
    }

    private void OnItemRenamed(object sender, ConversationItemRenamedEventArgs e)
    {
        string oldTitle = e.OldTitle;
        string newTitle = e.NewTitle;
    }
}

{% endhighlight %}
{% endtabs %}

### New chat mode selected

[NewChatModeSelected](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_NewChatModeSelected) is raised when the user taps the new chat button. The event has no custom arguments.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               NewChatModeSelected="OnNewChat" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12 16" %}

using Syncfusion.Maui.AIAssistView;
using System;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.NewChatModeSelected += OnNewChat;
        this.Content = conversationView;
    }

    private void OnNewChat(object sender, EventArgs e)
    {
        // Start a new conversation here.
    }
}

{% endhighlight %}
{% endtabs %}

### Search history selected

[SearchHistorySelected](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_SearchHistorySelected) is raised when the user taps the search button. The event has no custom arguments.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               SearchHistorySelected="OnSearch" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12 16" %}

using Syncfusion.Maui.AIAssistView;
using System;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.SearchHistorySelected += OnSearch;
        this.Content = conversationView;
    }

    private void OnSearch(object sender, EventArgs e)
    {
        // Open your search page here.
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation item archive changed

[ConversationItemArchiveChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationItemArchiveChanged) is raised after the archived state of a conversation item changes. The event arguments give the `Item` and the new `IsArchived` value.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemArchiveChanged="OnArchiveChanged" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 17 18" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfConversationView conversationView = new SfConversationView();
        conversationView.ConversationItemArchiveChanged += OnArchiveChanged;
        this.Content = conversationView;
    }

    private void OnArchiveChanged(object sender, ConversationArchiveChangedEventArgs e)
    {
        string title = e.Item.Title;
        bool isArchived = e.IsArchived;
    }
}

{% endhighlight %}
{% endtabs %}

## Commands

### Conversation item selected command

[ConversationItemSelectedCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationItemSelectedCommand) runs when the user taps a conversation item. The command parameter is the `ConversationItemSelectedEventArgs` object.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemSelectedCommand="{Binding ItemSelectedCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10 17" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;
using System.Windows.Input;

public class ViewModel
{
    public ViewModel()
    {
        ItemSelectedCommand = new Command<ConversationItemSelectedEventArgs>(OnItemSelected);
    }

    public ICommand ItemSelectedCommand { get; }

    private void OnItemSelected(ConversationItemSelectedEventArgs args)
    {
        string title = args.Item.Title;
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation history item selected command

[ConversationHistoryItemSelectedCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationHistoryItemSelectedCommand) runs when the user taps an item in the conversation history. The command parameter is the `ConversationItemSelectedEventArgs` object.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationHistoryItemSelectedCommand="{Binding HistoryItemSelectedCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10 17" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;
using System.Windows.Input;

public class ViewModel
{
    public ViewModel()
    {
        HistoryItemSelectedCommand = new Command<ConversationItemSelectedEventArgs>(OnHistoryItemSelected);
    }

    public ICommand HistoryItemSelectedCommand { get; }

    private void OnHistoryItemSelected(ConversationItemSelectedEventArgs args)
    {
        string title = args.Item.Title;
    }
}

{% endhighlight %}
{% endtabs %}

### Agent item selected command

[AgentItemSelectedCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_AgentItemSelectedCommand) runs when the user taps an agent. The command parameter is the `AgentItemSelectedEventArgs` object.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               AgentItemSelectedCommand="{Binding AgentItemSelectedCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10 17" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;
using System.Windows.Input;

public class ViewModel
{
    public ViewModel()
    {
        AgentItemSelectedCommand = new Command<AgentItemSelectedEventArgs>(OnAgentItemSelected);
    }

    public ICommand AgentItemSelectedCommand { get; }

    private void OnAgentItemSelected(AgentItemSelectedEventArgs args)
    {
        string agentId = args.Agent.Id;
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation item deleted command

[ConversationItemDeletedCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationItemDeletedCommand) runs when the user deletes a conversation item. The command parameter is the `ConversationItemDeletedEventArgs` object.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemDeletedCommand="{Binding ItemDeletedCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10 17" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;
using System.Windows.Input;

public class ViewModel
{
    public ViewModel()
    {
        ItemDeletedCommand = new Command<ConversationItemDeletedEventArgs>(OnItemDeleted);
    }

    public ICommand ItemDeletedCommand { get; }

    private void OnItemDeleted(ConversationItemDeletedEventArgs args)
    {
        string title = args.Item.Title;
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation item pinned command

[ConversationItemPinnedCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationItemPinnedCommand) runs when the user pins or unpins a conversation item. The command parameter is the `ConversationItemPinChangedEventArgs` object.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemPinnedCommand="{Binding ItemPinnedCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10 17" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;
using System.Windows.Input;

public class ViewModel
{
    public ViewModel()
    {
        ItemPinnedCommand = new Command<ConversationItemPinChangedEventArgs>(OnItemPinned);
    }

    public ICommand ItemPinnedCommand { get; }

    private void OnItemPinned(ConversationItemPinChangedEventArgs args)
    {
        bool isPinned = args.IsPinned;
    }
}

{% endhighlight %}
{% endtabs %}

### Conversation item renamed command

[ConversationItemRenamedCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_ConversationItemRenamedCommand) runs when the user renames a conversation item. The command parameter is the `ConversationItemRenamedEventArgs` object.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               ConversationItemRenamedCommand="{Binding ItemRenamedCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10 17" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;
using System.Windows.Input;

public class ViewModel
{
    public ViewModel()
    {
        ItemRenamedCommand = new Command<ConversationItemRenamedEventArgs>(OnItemRenamed);
    }

    public ICommand ItemRenamedCommand { get; }

    private void OnItemRenamed(ConversationItemRenamedEventArgs args)
    {
        string newTitle = args.NewTitle;
    }
}

{% endhighlight %}
{% endtabs %}

### New chat mode selected command

[NewChatModeSelectedCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_NewChatModeSelectedCommand) runs when the user taps the new chat button.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               NewChatModeSelectedCommand="{Binding NewChatCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="9 14" %}

using Microsoft.Maui.Controls;
using System.Windows.Input;

public class ViewModel
{
    public ViewModel()
    {
        NewChatCommand = new Command(OnNewChat);
    }

    public ICommand NewChatCommand { get; }

    private void OnNewChat()
    {
        // Start a new conversation here.
    }
}

{% endhighlight %}
{% endtabs %}

### Search history selected command

[SearchHistorySelectedCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfConversationView.html#Syncfusion_Maui_AIAssistView_SfConversationView_SearchHistorySelectedCommand) runs when the user taps the search button.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3" %}

<syncfusion:SfConversationView x:Name="conversationView"
                               SearchHistorySelectedCommand="{Binding SearchCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="9 14" %}

using Microsoft.Maui.Controls;
using System.Windows.Input;

public class ViewModel
{
    public ViewModel()
    {
        SearchCommand = new Command(OnSearch);
    }

    public ICommand SearchCommand { get; }

    private void OnSearch()
    {
        // Open your search page here.
    }
}

{% endhighlight %}
{% endtabs %}
