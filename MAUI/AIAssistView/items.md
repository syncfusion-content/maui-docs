---
layout: post
title: Assist Items in .NET MAUI AI AssistView  | Syncfusion®
description: Learn here all about assist items available in Syncfusion® .NET MAUI AI AssistView control and configuring the request and response items.
platform: MAUI
control: SfAIAssistView
documentation: ug
---

# Assist items in .NET MAUI AI AssistView

The [SfAIAssistView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.html) enables working with various item types such as text, image, card, hyperlink, and attachments to represent and manage chat interactions effectively.

## Configuring common settings for the AssistItem

<table>
<tr>
<td>{{'[Text](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_Text)'| markdownify }}</td>
<td>Displays the content of the assist item in the AI Assist view.</td>
</tr>
<tr>
<td>{{'[Profile](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_Profile)'| markdownify }}</td>
<td>Specify the avatar and name of the user using {{'[Profile.Avatar](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.Profile.html#Syncfusion_Maui_AIAssistView_Profile_Avatar)'| markdownify }} and {{'[Profile.Name](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.Profile.html#Syncfusion_Maui_AIAssistView_Profile_Name)'| markdownify }} properties respectively.</td>
</tr>
<tr>
<td>{{'[Data](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_Data)'| markdownify }}</td>
<td>Stores the original data of the item.</td>
</tr>
<tr>
<td>{{'[DateTime](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_DateTime)'| markdownify }}</td>
<td>Displays the time when the item was sent or received.</td>
</tr>
<tr>
<td>{{'[IsLiked](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_IsLiked)'| markdownify }}</td>
<td>Gets or sets the rating associated with the request item.</td>
</tr>
<tr>
<td>{{'[IsRequested](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_IsRequested)'| markdownify }}</td>
<td>Determines whether the assist item is a request or a response.</td>
</tr>
<tr>
<td>{{'[RequestItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_RequestItem)'| markdownify }}</td>
<td>Gets the data associated with the request sent by the user for which the response is generated.</td>
</tr>
<tr>
<td>{{'[ErrorMessage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_ErrorMessage)'| markdownify }}</td>
<td>Displays the error message for the assist item</td>
</tr>
<tr>
<td>{{'[Suggestion](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_Suggestion)'| markdownify }}</td>
<td>Displays list of {{'[AssistSuggestion](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistSuggestion.html)'| markdownify }} as a response to a request.</td>
</tr>
<tr>
<td>{{'[SuggestionHeaderText](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_SuggestionHeaderText)'| markdownify }}</td>
<td>Displays the header text above the suggestions list.</td>
</tr>
<tr>
<td>{{'[ShowAssistItemFooter](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_ShowAssistItemFooter)'| markdownify }}</td>
<td>Determines whether the footer, which includes Copy, Retry, Like, Dislike, should be displayed for the assist item.</td>
</tr>
<tr>
<td>{{'[Sources](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_Sources)'| markdownify }}</td>
<td>Displays the list of reference sources associated with the assist item response.</td>
</tr>
<tr>
<td>{{'[IsStreamingEnabled](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_IsStreamingEnabled)'| markdownify }}</td>
<td>Gets or sets a value indicating whether the streaming response is enabled for the assist item.</td>
</tr>
</table>

## Text item

The [AssistItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html) is used to display plain text as an item, which is used to represent text-based content.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="6" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           AssistItems="{Binding AssistItems}" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        ViewModel viewModel = new ViewModel();
        sfAIAssistView.AssistItems = viewModel.AssistItems;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10" %}

using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Threading.Tasks;
using Syncfusion.Maui.AIAssistView;

public class ViewModel : INotifyPropertyChanged
{
    private async Task GenerateAssistItems()
    {
        AssistItem requestItem = new AssistItem()
        {
            // Adding a user request as a text item
            Text = "Hey AI, can you tell me what MAUI is? Could you provide a link to learn more about .NET MAUI?",
            IsRequested = true
        };

        this.AssistItems.Add(requestItem);

        // Generating response item
        await GetResult(requestItem);
    }

    private async Task GetResult(AssistItem requestItem)
    {
        await Task.Delay(1000).ConfigureAwait(true);

        AssistItem responseItem = new AssistItem()
        {
            // Adding a text item as a response from the AI service
            Text = "Sure! MAUI stands for .NET Multi-platform App UI. It's a framework that allows you to create cross-platform applications using a single codebase. This powerful framework is an evolution of Xamarin.Forms and is designed to streamline the development process by allowing you to write code once and deploy it across multiple platforms.",
        };

        // Add the response item to the collection
        this.AssistItems.Add(responseItem);
    }
}

{% endhighlight %}
{% endtabs %}

## Hyperlink item

The [AssistHyperlinkItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistHyperlinkItem.html) is used to send a [URL](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistHyperlinkItem.html#Syncfusion_Maui_AIAssistView_AssistHyperlinkItem_Url) as an item. Along with the link, the thumbnail, title, and description of the URL are displayed if they are provided through the corresponding properties of the `AssistHyperlinkItem`.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="26" %}

using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Threading.Tasks;
using Syncfusion.Maui.AIAssistView;

public class ViewModel : INotifyPropertyChanged
{
    private async Task GenerateAssistItems()
    {
        AssistItem requestItem = new AssistItem()
        {
            Text = "Hey AI, can you tell me what MAUI is? Could you provide a link to learn more about .NET MAUI?",
            IsRequested = true
        };

        this.AssistItems.Add(requestItem);

        // Generating response item
        await GetResult(requestItem);
    }

    private async Task GetResult(AssistItem requestItem)
    {
        await Task.Delay(1000).ConfigureAwait(true);

        AssistItem responseItem = new AssistHyperlinkItem()
        {
            // Adding a hyperlink item as a response from the AI service.
            Text = "MAUI stands for .NET Multi-platform App UI. It's a .NET framework for building cross-platform apps with a single C# codebase for iOS, Android, macOS, and Windows. Sure! Here's a link to learn more about .NET MAUI",
            Url = "https://dotnet.microsoft.com/en-us/apps/maui",
        };

        // Add the response item to the collection
        this.AssistItems.Add(responseItem);
    }
}

{% endhighlight %}
{% endtabs %}

## Image item

The [AssistImageItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistImageItem.html) is used to display an image as an item. Using the [Source](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistImageItem.html#Syncfusion_Maui_AIAssistView_AssistImageItem_Source), [Size](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistImageItem.html#Syncfusion_Maui_AIAssistView_AssistImageItem_Size), and [Aspect](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistImageItem.html#Syncfusion_Maui_AIAssistView_AssistImageItem_Aspect) properties, you can display the desired image in the desired height and width as an item in the AI AssistView control.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="26" %}

using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Threading.Tasks;
using Syncfusion.Maui.AIAssistView;

public class ViewModel : INotifyPropertyChanged
{
    private async Task GenerateAssistItems()
    {
        AssistItem requestItem = new AssistItem()
        {
            Text = "Hey AI, Please share an image of bird.",
            IsRequested = true
        };

        this.AssistItems.Add(requestItem);
        // Generating response item
        await GetResult(requestItem);
    }

    private async Task GetResult(AssistItem requestItem)
    {
        await Task.Delay(1000).ConfigureAwait(true);

        // Adding image item as a response from the AI service.
        AssistItem responseItem = new AssistImageItem()
        {
            Aspect = Aspect.AspectFit,
            Text = "Here's an image of a bird.",
            Source = "bird01.png"
        };

        // Add the response item to the collection
        this.AssistItems.Add(responseItem);
    }
}

{% endhighlight %}
{% endtabs %}

## Card item

In AI AssistView, to display a list of interactive cards, each card can contain an image, a list of buttons, and text (title, subtitle, and description) that align with the design used in popular bot frameworks. The [Card.Image](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.Card.html#Syncfusion_Maui_AIAssistView_Card_Image), [Card.Title](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.Card.html#Syncfusion_Maui_AIAssistView_Card_Title), [Card.Subtitle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.Card.html#Syncfusion_Maui_AIAssistView_Card_Subtitle), and [Card.Description](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.Card.html#Syncfusion_Maui_AIAssistView_Card_Description) properties are used to define and display the image, title, subtitle, and description within each card.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="77" %}

using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Threading.Tasks;
using Syncfusion.Maui.AIAssistView;

public class ViewModel : INotifyPropertyChanged
{
    private ObservableCollection<IAssistItem> assistItems;
    private ObservableCollection<Card> cardsCollection;

    public ObservableCollection<IAssistItem> AssistItems
    {
        get { return assistItems; }
        set { assistItems = value; OnPropertyChanged(nameof(AssistItems)); }
    }

    public ObservableCollection<Card> CardsCollection
    {
        get { return cardsCollection; }
        set { cardsCollection = value; OnPropertyChanged(nameof(CardsCollection)); }
    }

    public ViewModel()
    {
        this.AssistItems = new ObservableCollection<IAssistItem>();

        //Generate card items
        this.GenerateCards();

        //Generate assist items with card responses
        this.GenerateAssistItems();
    }

    private void GenerateCards()
    {
        CardsCollection = new ObservableCollection<Card>();
        Card card1 = new Card()
        {
            Title = "Miami",
            Description = "Miami, officially the City of Miami, is the seat of Miami-Dade County and the cultural, economic and financial center of South Florida in the United States. The city covers an area of about 56 square miles between the Everglades to the west and Biscayne Bay to the east.",
            Image = "miami.png",
        };
        card1.Buttons.Add(new CardButton() { Title = "Choose", Value = "Miami" });

        Card card2 = new Card()
        {
            Title = "San Francisco",
            Description = "A popular tourist destination, San Francisco is known for its cool summers, fog, steep rolling hills, eclectic mix of architecture, and landmarks, including the Golden Gate Bridge, cable cars, the former Alcatraz Federal Penitentiary, Fisherman's Wharf, and its Chinatown district.",
            Image = "sanfrancisco.png",
        };
        card2.Buttons.Add(new CardButton() { Title = "Choose", Value = "San Francisco" });

        Card card3 = new Card()
        {
            Title = "Las Vegas",
            Description = "Las Vegas is an internationally renowned major resort city, known primarily for its gambling, shopping, fine dining, entertainment, and nightlife. The Las Vegas Valley as a whole serves as the leading financial, commercial, and cultural center for Nevada.",
            Image = "lasvegas.png",
        };
        card3.Buttons.Add(new CardButton() { Title = "Choose", Value = "Las Vegas" });

        Card card4 = new Card()
        {
            Title = "Dallas",
            Description = "Dallas, a modern metropolis in north Texas, is a commercial and cultural hub of the region. The Downtown Sixth Floor Museum at Dealey Plaza commemorates the site of President John F. Kennedy's assassination in 1963. In the Arts District, the Dallas Museum of Art and the Crow Collection of Asian Art cover thousands of years of art. The sleek Nasher Sculpture Center showcases contemporary sculpture.",
            Image = "dallas.png",
        };
        card4.Buttons.Add(new CardButton() { Title = "Choose", Value = "Dallas" });

        this.CardsCollection.Add(card1);
        this.CardsCollection.Add(card2);
        this.CardsCollection.Add(card3);
        this.CardsCollection.Add(card4);
    }

    private void GenerateAssistItems()
    {
        AssistItems.Add(new AssistCardItem()
        {
            Cards = CardsCollection,
        });
    }
}

{% endhighlight %}
{% endtabs %}

## Attachment item

The [AssistAttachmentItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAttachmentItem.html) is used to display the preview for a file or an image as an item. Using the [Attachments](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_Attachments) property, you can display the desired attachments as an item in the AI AssistView control.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="12" %}

using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Threading.Tasks;
using Syncfusion.Maui.AIAssistView;

public class ViewModel : INotifyPropertyChanged
{
    private async Task GenerateAssistItems()
    {
        // Adding a user request as attachments
        var requestItem = new AssistAttachmentItem()
        {
            Text = "Read the following documents",
            IsRequested = true,
            Attachments = new List<IAttachment> { staticAttachment1, staticAttachment2, staticAttachment3 }
        };

        this.AssistItems.Add(requestItem);

        // Generating response item
        await GetResult(requestItem);
    }

    private async Task GetResult(AssistItem requestItem)
    {
        await Task.Delay(1000).ConfigureAwait(true);

        AssistItem responseItem = new AssistItem()
        {
            // Adding a text item as a response from the AI service
            Text = "Thank you for sharing the documents. I will review the text file, the Excel sheet, and the PDF to provide you with a summary or any insights you need. Please let me know if you have any specific questions about these files.",
            IsRequested = false,
        };

        // Add the response item to the collection
        this.AssistItems.Add(responseItem);
    }
}

{% endhighlight %}
{% endtabs %}

## Request and response item

The [IsRequested](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_IsRequested) property is used to determine whether an item is a Request or a Response. If `IsRequested` property is set to `true`, the item is a Request item.

### Request item

These are the items sent by the user. They typically appear aligned to the right side of the window to visually differentiate them as user inputs.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public void CreateRequestItem()
    {
        AssistItem requestItem = new AssistItem()
        {
            Text = "listening",
            IsRequested = true
        };
    }
}

{% endhighlight %}
{% endtabs %}

### Response item

These are messages generated by the AI in reply to a request. They are usually aligned to the left side of the window to indicate that they are responses.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public void CreateResponseItem()
    {
        AssistItem responseItem = new AssistItem()
        {
            Text = "Types of Listening: For good communication, it is not only enough to convey the information efficiently, but it also needs to include good listening skills. Common types of Listening are Active listening and Passive listening.",
            IsRequested = false,
        };
    }
}

{% endhighlight %}
{% endtabs %}

## Streaming the response

By default, response content is rendered immediately. To stream and display response content in real time while it is being generated, set the `IsStreamingEnabled` property to `true`.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="11" %}

using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public void CreateResponseItem()
    {
        AssistItem responseItem = new AssistItem()
        {
            Text = "Types of Listening: For good communication, it is not only enough to convey the information efficiently, but it also needs to include good listening skills. Common types of Listening are Active listening and Passive listening.",
            IsRequested = false,
            IsStreamingEnabled = true,
        };
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI SfAIAssistView markdown viewer](Images/maui-aiassistview-markdown.gif)

## Show the reasoning summary

Some AI models share a summary of how they reason before they write the answer. Set the `ShowReasoning` property to `true` to show this summary in the response item. The summary header shows the reasoning state and the time spent. The summary collapses when the answer starts. The default is `false`.

Set the `ReasoningEffort` property to ask the provider for more or less reasoning. The values are `Low`, `Medium`, and `High`. The default is `Medium`. The [Request](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_Request) event argument reports the effort used for each request.

{% tabs %}
{% highlight xaml hl_lines="2 3" %}

<syncfusion:SfAIAssistView x:Name="assistView"
                           ShowReasoning="True"
                           ReasoningEffort="High" />

{% endhighlight %}
{% highlight c# hl_lines="9 10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView assistView = new SfAIAssistView();
        assistView.ShowReasoning = true;
        assistView.ReasoningEffort = ReasoningEffort.High;
        this.Content = assistView;
    }
}

{% endhighlight %}
{% endtabs %}

### Stream the reasoning summary

Call the `StreamResponseAsync` method with a stream of `AIResponseChunk` values. A chunk with the `Reasoning` kind adds to the summary. A chunk with the `Text` kind adds to the answer, and the summary completes before the first answer chunk is shown. Call the method on the UI thread after you add the response item.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="15" %}

using Syncfusion.Maui.AIAssistView;
using System.Collections.Generic;
using System.Threading.Tasks;

public class ViewModel
{
    public async Task ShowStreamedResponseAsync(SfAIAssistView assistView, IAsyncEnumerable<AIResponseChunk> chunks)
    {
        AssistItem responseItem = new AssistItem()
        {
            IsRequested = false,
        };

        assistView.AssistItems.Add(responseItem);
        await assistView.StreamResponseAsync(responseItem, chunks);
    }
}

{% endhighlight %}
{% endtabs %}

### Control the reasoning summary manually

Use the `StartReasoning`, `AppendReasoning`, and `CompleteReasoningAsync` methods to build the summary yourself. The `StartReasoning` and `AppendReasoning` methods do nothing unless `ShowReasoning` is `true`, and they skip request items. Call `StartReasoning` first, because `AppendReasoning` ignores text until the summary starts.

The methods depend on these items:

- `ShowReasoning`: Turns the summary on. Set it to `true` before you call the methods. The default is `false`.
- `Reasoning.State`: Shows the current phase of the summary. The `Reasoning` property belongs to each `AssistItem`.

`CompleteReasoningAsync` returns a task that completes after the queued text is shown. `CompleteReasoning` starts the same completion without waiting for it.

The summary moves through these states:

- `Idle`: No summary exists, and the summary section is hidden. This is the state before `StartReasoning` runs.
- `Thinking`: The summary has started and no text is shown yet. The header reads "Thinking...", and the summary is expanded.
- `Streaming`: `AppendReasoning` text is being revealed. The text appears in small pieces as the summary grows.
- `Completed`: The summary has finished. The header reads "Thought for 5s", with the time rounded to whole seconds, and the summary collapses.

The `IsBusy` property is `true` only in `Thinking` and `Streaming`. The `IsSectionVisible` property is `false` only in `Idle`. A summary can move from `Thinking` to `Completed` when no text arrives. Calling `StartReasoning` again clears the earlier text and starts a new summary in `Thinking`.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="8 9 10 11" %}

using Syncfusion.Maui.AIAssistView;
using System.Threading.Tasks;

public class ViewModel
{
    public async Task ShowManualReasoningAsync(SfAIAssistView assistView, AssistItem responseItem)
    {
        assistView.StartReasoning(responseItem);
        assistView.AppendReasoning(responseItem, "Compare the two options. ");
        assistView.AppendReasoning(responseItem, "Choose the option with the lower cost.");
        await assistView.CompleteReasoningAsync(responseItem);
    }
}

{% endhighlight %}
{% endtabs %}

## Alternative responses

By default, a retried response appears as a separate item. Set the [EnableAlternativeResponses](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_EnableAlternativeResponses) property to `True` to keep every retried response to one request in a single group. The group shows one response at a time, and the user moves between them with a navigator. The default is `False`.

{% tabs %}
{% highlight xaml hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="assistView"
                           EnableAlternativeResponses="True" />

{% endhighlight %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView assistView = new SfAIAssistView();
        assistView.EnableAlternativeResponses = true;
        this.Content = assistView;
    }
}

{% endhighlight %}
{% endtabs %}

A response joins a group when its `RequestItem` points to a request in the conversation. A response without a `RequestItem` keeps the default retry behavior.

The [ItemRetryCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ItemRetryCommand) receives a [RetryContext](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.RetryContext.html) for a grouped response. It provides these members:

- [Request](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.RetryContext.html#Syncfusion_Maui_AIAssistView_RetryContext_Request): The originating request, as the control maintains it. Use its text to create the new response.
- [ResponseGroup](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.RetryContext.html#Syncfusion_Maui_AIAssistView_RetryContext_ResponseGroup): The group that the new response is added to. The group has no public members. Keep this reference and pass it back to `AddAlternativeResponse`, because the control does not provide another way to get it.
- [Trigger](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.RetryContext.html#Syncfusion_Maui_AIAssistView_RetryContext_Trigger): The reason for the retry. The value is `User`, `Automatic`, or `Reconnect`.
- [ReplacesCurrent](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.RetryContext.html#Syncfusion_Maui_AIAssistView_RetryContext_ReplacesCurrent): `True` when the failed response has an error and no content. The new response then replaces it instead of adding a version.

The following example binds the command in XAML and handles it in the view model. The view model needs the view to call `AddAlternativeResponse`, so the XAML passes the view to it with `x:Reference`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2 7" %}

<ContentPage.BindingContext>
    <local:ViewModel AssistView="{x:Reference sfAIAssistView}" />
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           EnableAlternativeResponses="True"
                           ItemRetryCommand="{Binding ItemRetryCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="9 12 14 25" %}

using System.Threading.Tasks;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public ViewModel()
    {
        this.ItemRetryCommand = new Command<object>(OnItemRetry);
    }

    public SfAIAssistView? AssistView { get; set; }

    public System.Windows.Input.ICommand ItemRetryCommand { get; private set; }

    private async void OnItemRetry(object parameter)
    {
        if (parameter is not RetryContext context)
        {
            return;
        }

        string text = await this.GetAlternativeTextAsync(context.Request.Text);
        AssistItem alternative = new AssistItem { Text = text, RequestItem = context.Request };
        this.AssistView?.AddAlternativeResponse(context.ResponseGroup, alternative);
    }

    private async Task<string> GetAlternativeTextAsync(string requestText)
    {
        await Task.Delay(500);
        return "Alternative answer to: " + requestText;
    }
}

{% endhighlight %}
{% endtabs %}

Call [AddAlternativeResponse](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html) with the group and the new response. The control appends the response to the group and displays it. The navigator shows the position, for example `2 / 3`, and the user moves between responses with its previous and next buttons.

![Syncfusion .NET MAUI SfAIAssistView markdown viewer](Images/maui-aiassistview-alternate-response.gif)

## Response log

The response log shows measurements for a finished response, such as its duration, token usage and model name. The control does not measure anything. The host app measures each response attempt, creates an [AssistResponseLog](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html) snapshot, and assigns it to the response item. The feature does not send network requests, estimate token usage, store data or export data.

Set the [ShowResponseLog](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ShowResponseLog) property to `True` to display the response log. It defaults to `False`.

{% tabs %}
{% highlight xaml hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="assistView"
                           ShowResponseLog="True" />

{% endhighlight %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView assistView = new SfAIAssistView();
        assistView.ShowResponseLog = true;
        this.Content = assistView;
    }
}

{% endhighlight %}
{% endtabs %}

### Attach a response log

Create an `AssistResponseLog` with the terminal outcome of the response attempt, set the values the host measured, and assign it to the [ResponseLog](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_ResponseLog) property of the response item. Replace the snapshot on the UI dispatcher instead of changing its values. Each retry is a new attempt, so give it a new `RunId`.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="12 14" %}

using System;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public void CreateResponseItem()
    {
        AssistItem responseItem = new AssistItem()
        {
            Text = "Active listening and passive listening are the two main types of listening.",
            IsRequested = false,
            ResponseLog = new AssistResponseLog(AssistResponseLogOutcome.Completed)
            {
                RunId = "run-42",
                Model = "gpt-4o",
                Duration = TimeSpan.FromSeconds(2.4),
                TimeToFirstToken = TimeSpan.FromMilliseconds(610),
                InputTokens = 1200,
                OutputTokens = 350,
                OutputTokensPerSecond = 145.8,
                CompletedAt = DateTimeOffset.Now,
            }
        };
    }
}

{% endhighlight %}
{% endtabs %}

The [AssistResponseLog](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html) class provides these values:

- [Outcome](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_Outcome): The terminal outcome. Set it in the constructor. The value is `Completed`, `Stopped`, `Failed` or `Filtered`. A failed attempt shows its outcome label and any values the host supplied, but never the raw error.
- [Duration](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_Duration): The time from the accepted submission to the terminal outcome.
- [TimeToFirstToken](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_TimeToFirstToken): The time until the first visible content arrived. This value does not include the time to paint it.
- [TimeToFirstContentPainted](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_TimeToFirstContentPainted): The time until the content was painted. The host must measure this value separately.
- [OutputTokensPerSecond](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_OutputTokensPerSecond): The output tokens divided by the time spent generating content. It does not use the total duration.
- [InputTokens](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_InputTokens) and [OutputTokens](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_OutputTokens): The token counts that the provider reported.
- [CachedInputTokens](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_CachedInputTokens): The part of the input tokens that came from the cache. The control ignores this value when it is larger than `InputTokens`.
- [ToolCallCount](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_ToolCallCount): The number of tool calls that ran during the attempt.
- [IsTokenUsageEstimated](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_IsTokenUsageEstimated): Set to `True` when the token counts are estimates. The panel then labels them as estimated.
- [Model](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_Model), [Provider](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_Provider), [RunId](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_RunId) and [ConversationId](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_ConversationId): Text that identifies the response. The `Provider` value is a display name, not an endpoint. The `ConversationId` value is not a user identity.
- [CompletedAt](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLog.html#Syncfusion_Maui_AIAssistView_AssistResponseLog_CompletedAt): The completion time, with a time zone offset.

The following example sets the remaining values:

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" %}

using System;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public AssistResponseLog CreateLog()
    {
        return new AssistResponseLog(AssistResponseLogOutcome.Completed)
        {
            Provider = "Azure OpenAI",
            ConversationId = "conv-7f3a",
            TimeToFirstContentPainted = TimeSpan.FromMilliseconds(740),
            CachedInputTokens = 800,
            ToolCallCount = 2,
            IsTokenUsageEstimated = true,
        };
    }
}

{% endhighlight %}
{% endtabs %}

A `null` value means the host did not supply the value. A value of zero is a measured value. The control stores a negative time or count as `null`.

If the response item is a custom bindable object instead of an `AssistItem`, attach the snapshot with the [AssistResponseLogProperties](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistResponseLogProperties.html) class. Call its static `SetResponseLog` method and pass the item as the first argument.

The following example attaches a log to a custom bindable item:

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" %}

using System;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public void AttachLog(BindableObject customItem)
    {
        AssistResponseLogProperties.SetResponseLog(customItem, new AssistResponseLog(AssistResponseLogOutcome.Stopped)
        {
            Duration = TimeSpan.FromSeconds(5.1),
        });
    }
}

{% endhighlight %}
{% endtabs %}

### Open and close the details

When a response has a log, a pill appears in its footer. The pill shows the duration in seconds. When the duration is not set, the pill shows the word "Details". The pill appears only when the response is not a request and its footer is visible. A response with a `Completed` outcome also needs at least one value to show. A streamed response shows the pill after the stream ends or is cancelled, or when its outcome is not `Completed`.

On Windows and Mac Catalyst, pointing at the pill opens a preview after a short delay. The preview closes when the pointer leaves the pill. Tapping the pill opens the details panel and keeps it open. Tap the pill again to close the panel.

The details panel shows these rows, when the data exists:

- The outcome, when it is not `Completed`.
- Timing: the duration, the time to first token and the output speed.
- Usage: the input tokens, the cached input tokens, the output tokens and the tool calls. Estimated values carry an "Estimated" label.
- A footer with the model name and the completion time.

### Customize the response log

Set [ResponseLogTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ResponseLogTemplate) to replace the content of the pill. The control keeps the tap and hover handling and the hit area. Set [ResponseLogDetailsTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ResponseLogDetailsTemplate) to replace the body of the panel. In both templates, the binding context is the `AssistResponseLog` for the response. The app keeps control of dismissal and focus.

#### Response log template

The [ResponseLogTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ResponseLogTemplate) replaces the pill content. The following example shows the model name in the pill:

{% tabs %}
{% highlight xaml hl_lines="3" %}

<syncfusion:SfAIAssistView x:Name="assistView"
                           ShowResponseLog="True">
    <syncfusion:SfAIAssistView.ResponseLogTemplate>
        <DataTemplate>
            <Label Text="{Binding Model}" FontSize="12" />
        </DataTemplate>
    </syncfusion:SfAIAssistView.ResponseLogTemplate>
</syncfusion:SfAIAssistView>

{% endhighlight %}
{% highlight c# hl_lines="10" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView assistView = new SfAIAssistView { ShowResponseLog = true };
        assistView.ResponseLogTemplate = new DataTemplate(() =>
        {
            Label model = new Label { FontSize = 12 };
            model.SetBinding(Label.TextProperty, "Model");
            return model;
        });
        this.Content = assistView;
    }
}

{% endhighlight %}
{% endtabs %}

#### Response log details template

The [ResponseLogDetailsTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ResponseLogDetailsTemplate) replaces the body of the details panel. The following example shows the provider and the model name in the panel:

{% tabs %}
{% highlight xaml hl_lines="3" %}

<syncfusion:SfAIAssistView x:Name="assistView"
                           ShowResponseLog="True">
    <syncfusion:SfAIAssistView.ResponseLogDetailsTemplate>
        <DataTemplate>
            <VerticalStackLayout Spacing="6">
                <Label Text="{Binding Provider}" />
                <Label Text="{Binding Model}" />
            </VerticalStackLayout>
        </DataTemplate>
    </syncfusion:SfAIAssistView.ResponseLogDetailsTemplate>
</syncfusion:SfAIAssistView>

{% endhighlight %}
{% highlight c# hl_lines="10" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView assistView = new SfAIAssistView { ShowResponseLog = true };
        assistView.ResponseLogDetailsTemplate = new DataTemplate(() =>
        {
            Label provider = new Label();
            provider.SetBinding(Label.TextProperty, "Provider");

            Label model = new Label();
            model.SetBinding(Label.TextProperty, "Model");

            VerticalStackLayout layout = new VerticalStackLayout { Spacing = 6 };
            layout.Children.Add(provider);
            layout.Children.Add(model);
            return layout;
        });
        this.Content = assistView;
    }
}

{% endhighlight %}
{% endtabs %}

### Events

The view raises three events around the details panel. Each event has its own example.

#### Response log opening event

The [ResponseLogOpening](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ResponseLogOpening) event is raised before the panel opens. The [ResponseLogOpeningEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ResponseLogOpeningEventArgs.html) provide the `AssistItem` and the `ResponseLog` for the response. Set `Cancel` to `true` to keep the panel closed. The handler runs synchronously, so it cannot wait for asynchronous work. The following example keeps the panel closed for responses without a model name.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="assistView"
                           ResponseLogOpening="OnResponseLogOpening" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnResponseLogOpening(object sender, ResponseLogOpeningEventArgs args)
    {
        if (string.IsNullOrEmpty(args.ResponseLog.Model))
        {
            args.Cancel = true;
        }
    }
}

{% endhighlight %}
{% endtabs %}

#### Response log opened event

The [ResponseLogOpened](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ResponseLogOpened) event is raised after the panel opens. The [ResponseLogEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ResponseLogEventArgs.html) provide the `AssistItem` and the `ResponseLog` for the response. The following example writes the run identifier to the debug output when a panel opens.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="assistView"
                           ResponseLogOpened="OnResponseLogOpened" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnResponseLogOpened(object sender, ResponseLogEventArgs args)
    {
        System.Diagnostics.Debug.WriteLine($"Opened the log for run {args.ResponseLog.RunId}");
    }
}

{% endhighlight %}
{% endtabs %}

#### Response log closed event

The [ResponseLogClosed](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ResponseLogClosed) event is raised once each time an opened panel closes. The [ResponseLogClosedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ResponseLogClosedEventArgs.html) provide the `AssistItem` and the last `ResponseLog` that the panel displayed. The following example writes the run identifier to the debug output when a panel closes.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="assistView"
                           ResponseLogClosed="OnResponseLogClosed" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnResponseLogClosed(object sender, ResponseLogClosedEventArgs args)
    {
        System.Diagnostics.Debug.WriteLine($"Closed the log for run {args.ResponseLog.RunId}");
    }
}

{% endhighlight %}
{% endtabs %}

## Show error response

The `SfAIAssistView` allows to display error responses by setting the error text to the [AssistItem.ErrorMessage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_ErrorMessage) property, ensuring clear notification when an error occurs during AI interactions.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="38" %}

using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Threading.Tasks;
using Syncfusion.Maui.AIAssistView;

public class ViewModel : INotifyPropertyChanged
{
    private async Task GenerateAssistItems()
    {
        AssistItem requestItem = new AssistItem()
        {
            Text = "Types of listening",
            IsRequested = true
        };

        this.AssistItems.Add(requestItem);

        await GetResultAsync(requestItem);
    }

    private async Task GetResultAsync(AssistItem requestItem)
    {
        try
        {
            await Task.Delay(1000);
            // If successful, add the normal response
            AssistItem responseItem = new AssistItem()
            {
                Text = "Active Listening – Fully focusing and responding to the speaker with attention and empathy. Passive Listening – Hearing without reacting or engaging with the speaker. Empathetic Listening – Understanding the speaker's emotions and feelings deeply.",
                IsRequested = false,
            };
            this.AssistItems.Add(responseItem);
        }
        catch (Exception ex)
        {
            AssistItem errorItem = new AssistItem()
            {
                ErrorMessage = "An error occurred. Either the engine you requested does not exist or there was another issue processing your request.",
                IsRequested = false,
            };
            this.AssistItems.Add(errorItem);
        }
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI AI AssistView Error message](images/maui-aiassistview-error-message.png)

## Show source chip in response

The `SfAIAssistView` allows displaying source references in a response using the [AssistItem.Sources](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistItem.html#Syncfusion_Maui_AIAssistView_AssistItem_Sources) collection. These sources will be shown as source chip below the response message.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="32,33,34" %}

using Syncfusion.Maui.AIAssistView;
using System.Collections.ObjectModel;
using System.ComponentModel;

public class ViewModel : INotifyPropertyChanged
{
    private async void GenerateAssistItems()
    {
        AssistItem requestItem = new AssistItem()
        {
            Text = "What is .NET MAUI?",
            IsRequested = true
        };

        AssistItems.Add(requestItem);

        await GetResultAsync();
    }

    private async Task GetResultAsync()
    {
        AssistItem responseItem = new AssistItem()
        {
            Text = ".NET MAUI is a cross-platform framework for building native mobile and desktop applications using C# and XAML.",
            IsRequested = false,
        };

        responseItem.Sources.Add(new Uri("https://learn.microsoft.com/dotnet/maui/"));
        responseItem.Sources.Add(new Uri("https://www.syncfusion.com/maui-controls"));
        responseItem.Sources.Add(new Uri("https://help.syncfusion.com/maui/aiassistview/getting-started"));

        AssistItems.Add(responseItem);
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI AI AssistView Source chip](images/maui-aiassistview-source-chip.png)
