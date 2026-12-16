---
layout: post
title: Input view customization in .NET MAUI AI AssistView | Syncfusion®
description: Learn how to customize the input view in the Syncfusion® .NET MAUI AI AssistView control to enhance message input UI and improve user interaction.
platform: MAUI
control: SfAIAssistView
documentation: ug
---

# Customizing input view in .NET MAUI AI AssistView

The [SfAIAssistView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.html) allows you to customize the InputView to enhance the message input interface and improve user interaction in chat experiences.

## Editor

The Editor in `SfAIAssistView` is the input area where users compose and send their requests. It can be customized using templates or by modifying its properties programmatically.

### Editor view customization

The `SfAIAssistView` control allows you to fully customize the editor's appearance by using the [EditorViewTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_EditorViewTemplate) property. This property lets you define a custom layout and style for the editor.

{% tabs %}
{% highlight xaml hl_lines="12" %}

<ContentPage.Resources>
    <ResourceDictionary>
        <DataTemplate x:Key="editorViewTemplate">
            <Grid>
                <Editor x:Name="editor" Placeholder="Type Message..." />
            </Grid>
        </DataTemplate>
    </ResourceDictionary>
</ContentPage.Resources>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           EditorViewTemplate="{StaticResource editorViewTemplate}" />

{% endhighlight %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.EditorViewTemplate = CreateEditorViewTemplate();
        this.Content = sfAIAssistView;
    }

    private DataTemplate CreateEditorViewTemplate()
    {
        return new DataTemplate(() =>
        {
            var grid = new Grid { };

            var editor = new Editor
            {
                Placeholder = "Type Message...",
            };

            grid.Children.Add(editor);

            return grid;
        });
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI SfAIAssistView editor view template customization](Images/inputview/maui-aiassistview-editorviewtemplate.png)

### Editor expansion button in view

The `SfAIAssistView` control allows for expanding the editor view based on its `MaximumHeightRequest` property. To enable editor expansion, set the [AllowEditorExpansion](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_AllowEditorExpansion) property to `true`.

{% tabs %}
{% highlight xaml hl_lines="2 4" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           AllowEditorExpansion="True">
    <syncfusion:SfAIAssistView.RequestEditor>
        <syncfusion:RequestEditorView MaximumHeightRequest="300"/>
    </syncfusion:SfAIAssistView.RequestEditor>
</syncfusion:SfAIAssistView>

{% endhighlight %}
{% highlight c# hl_lines="9 10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.RequestEditor.MaximumHeightRequest = 300;
        sfAIAssistView.AllowEditorExpansion = true;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI AI AssistView Editor Expansion](Images/inputview/maui-aiassistview-editor-expansion.png)

N> The editor expansion button is only visible when the content reaches the third line of the editor.

### Customizing the editor appearance using RequestEditor

The `SfAIAssistView` allows users to customize the editor’s visual surface by accessing the [RequestEditor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_RequestEditor) property, which is only available in code-behind C#.

{% tabs %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.RequestEditor.PlaceholderColor = Colors.Red;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

<img src="Images/inputview/maui-aiassitview-Editor-customization.png" alt="Syncfusion .NET MAUI SfAIAssistView editor customization" width="444"/>

### Accessing the editor in AssistView

The `SfAIAssistView` allows you to access the editor by using the [RequestEditor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_RequestEditor) property, which helps you customize the editor’s visual elements and overall appearance wherever it is used.

## StopResponding Button

The [SfAIAssistView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.html) control includes a built-in StopResponding button that allows users to cancel an ongoing AI response. This gives users better control by letting them stop a response that is no longer needed.
By default, the StopResponding button is visible. To hide this button, set the [EnableStopResponding](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_EnableStopResponding) property to `false`.

{% tabs %}
{% highlight xaml hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           EnableStopResponding="False"/>  

{% endhighlight %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.EnableStopResponding = false;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

### Customizing the StopResponding icon

The `SfAIAssistView` control allows you to set a custom icon for the StopResponding button using the [StopRespondingIcon](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_StopRespondingIcon) property.

{% tabs %}
{% highlight xaml hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView">
    <syncfusion:SfAIAssistView.StopRespondingIcon>
        <FontImageSource Glyph="&#xe70b;"
                         FontFamily="MauiMaterialAssets" />
    </syncfusion:SfAIAssistView.StopRespondingIcon>
</syncfusion:SfAIAssistView>

{% endhighlight %}

{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.StopRespondingIcon = new FontImageSource()
        {
           FontFamily = "MauiMaterialAssets",
           Glyph = "\ue70b",
        };
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

### StopResponding UI customization

The `SfAIAssistView` control allows you to fully customize the StopResponding view appearance by using the [StopRespondingTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_StopRespondingTemplate) property. This property lets you define a custom layout and style for the StopResponding UI.

{% tabs %}
{% highlight xaml hl_lines="12" %}

<ContentPage.Resources>
    <ResourceDictionary>
        <DataTemplate x:Key="stopRespondingTemplate">
            <Grid>
                 ...
            </Grid>
        </DataTemplate>
    </ResourceDictionary>
</ContentPage.Resources>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           StopRespondingTemplate="{StaticResource stopRespondingTemplate}"/>

{% endhighlight %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.StopRespondingTemplate = CreateStopRespondingViewTemplate();
        this.Content = sfAIAssistView;
    }

    private DataTemplate CreateStopRespondingViewTemplate()
    {
        return new DataTemplate(() =>
        {
            var grid = new Grid();
            var label = new Label
            {
                Text = "Stop",
                TextColor = Colors.Red,
                HorizontalOptions = LayoutOptions.Center,
                VerticalOptions = LayoutOptions.Center
            };
            grid.Children.Add(label);
            return grid;
        });
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI SfAIAssistView stop responding template customization](Images/inputview/maui-aiassitview-stoprespondingtemplate.gif)

## Action buttons in the editor

The `SfAIAssistView` can display a quick action icon inside the editor. To enable the action button, set the [ShowActionButtons](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ShowActionButtons) property to `true`.

{% tabs %}
{% highlight xaml hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView" 
                           ShowActionButtons="True" />

{% endhighlight %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ShowActionButtons = true;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

### Displaying action buttons

Bind the [ActionButtons](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ActionButtons) collection with one or more [ActionButton](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ActionButton.html) items to populate the popup. When the `ActionButton` icon is tapped, an action popup appears that lists the configured `ActionButton` items.

- [Text](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ActionButton.html#Syncfusion_Maui_AIAssistView_ActionButton_Text): Displays the text for the action button.
- [Icon](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ActionButton.html#Syncfusion_Maui_AIAssistView_ActionButton_Icon): Displays an icon for the action button.
- [Command](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ActionButton.html#Syncfusion_Maui_AIAssistView_ActionButton_Command): Executes a command when the action button is tapped.
- [CommandParameter](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ActionButton.html#Syncfusion_Maui_AIAssistView_ActionButton_CommandParameter): Passes a parameter to the command when executed.

{% tabs %}
{% highlight xaml hl_lines="7 8 9 10" %}

<ContentPage.BindingContext>
    <local:ViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ShowActionButtons="True">
    <syncfusion:SfAIAssistView.ActionButtons>
        <syncfusion:ActionButton BindingContext="{x:Reference viewModel}" Text="Upload images" Icon="image.png" Command="{Binding UploadCommand}" />
        <syncfusion:ActionButton BindingContext="{x:Reference viewModel}" Text="Search in web" Icon="web.png" Command="{Binding SearchCommand}" />
    </syncfusion:SfAIAssistView.ActionButtons>
</syncfusion:SfAIAssistView>

{% endhighlight %}

{% highlight c# hl_lines="16 24" %}

using System.Collections.ObjectModel;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    private readonly ViewModel viewModel;

    public MainPage()
    {
        InitializeComponent();
        viewModel = new ViewModel();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ShowActionButtons = true;
        sfAIAssistView.ActionButtons = new ObservableCollection<ActionButton>
        {
            new ActionButton
            {
                BindingContext = this.viewModel,
                Text = "Upload images",
                Icon = ImageSource.FromFile("image.png"),
                Command = this.viewModel.UploadCommand
            },

            new ActionButton
            {
                BindingContext = this.viewModel,
                Text = "Search in web",
                Icon = ImageSource.FromFile("web.png"),
                Command = this.viewModel.SearchCommand
            },
         };
         this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI SfAIAssistView action buttons in input view](Images/inputview/maui-aiassistview-actionbuttons.gif)

### Action button customization

The editor action button and its popup are customizable beyond the `ActionButtons` collection:

- **[ActionButtonIcon](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ActionButtonIcon)**: Set a custom `ImageSource` for the quick action icon shown inside the editor (the icon that opens the action popup).
- **[ActionButtonPosition](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ActionButtonPosition)**: Controls where the action icon appears in the input view. Use [ActionButtonPosition.Start](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ActionButtonPosition.html#Syncfusion_Maui_AIAssistView_ActionButtonPosition_Start) or [ActionButtonPosition.End](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ActionButtonPosition.html#Syncfusion_Maui_AIAssistView_ActionButtonPosition_End) to place the icon at the leading or trailing edge.

{% tabs %}
{% highlight xaml hl_lines="6 7" %}

<ContentPage.BindingContext>
    <local:ViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView ShowActionButtons="True"
                           ActionButtonIcon="dotmenu.png"
                           ActionButtonPosition="Start">
    <syncfusion:SfAIAssistView.ActionButtons>
        <syncfusion:ActionButton BindingContext="{x:Reference viewModel}" Text="Attach" Icon="attach.png" Command="{Binding AttachCommand}" />
        <syncfusion:ActionButton BindingContext="{x:Reference viewModel}" Text="Format" Icon="format.png" Command="{Binding FormatCommand}" />
    </syncfusion:SfAIAssistView.ActionButtons>
</syncfusion:SfAIAssistView>

{% endhighlight %}

{% highlight c# hl_lines="14 15" %}

using System.Collections.ObjectModel;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    private readonly ViewModel viewModel;

    public MainPage()
    {
        InitializeComponent();
        viewModel = new ViewModel();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ShowActionButtons = true;
        sfAIAssistView.ActionButtonIcon = ImageSource.FromFile("dotmenu.png");
        sfAIAssistView.ActionButtonPosition = ActionButtonPosition.Start; // or ActionButtonPosition.End;
        sfAIAssistView.ActionButtons = new ObservableCollection<ActionButton>
        {
            new ActionButton
            {
                BindingContext = this.viewModel,
                Text = "Attach",
                Icon = ImageSource.FromFile("attach.png"),
                Command = viewModel.AttachCommand
            },

            new ActionButton
            {
                BindingContext = this.viewModel,
                Text = "Search in web",
                Icon = ImageSource.FromFile("format.png"),
                Command = this.viewModel.FormatCommand
            },
        };
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI SfAIAssistView action button customization in input view](Images/inputview/maui-aiassitview-actionbutton-customization.png)

## Request button customization

### Request button icon

The `SfAIAssistView` control allows you to customize the request button icon by setting an `ImageSource` to the [RequestButtonIcon](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_RequestButtonIcon) property.

{% tabs %}
{% highlight xaml hl_lines="6" %}

<ContentPage.BindingContext>
    <local:ViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView">
    <syncfusion:SfAIAssistView.RequestButtonIcon>
        <FontImageSource Glyph="&#xe809;"
                         FontFamily="MauiMaterialAssets"
                         Color="Green" />
    </syncfusion:SfAIAssistView.RequestButtonIcon>
</syncfusion:SfAIAssistView>

{% endhighlight %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.RequestButtonIcon = new FontImageSource
        {
                Glyph = "\ue809",
                FontFamily = "MauiMaterialAssets",
                Color = Colors.Green
        };
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI SfAIAssistView request button icon](Images/inputview/maui-aiassistview-requestbutton.png)

### Request button template

The `SfAIAssistView` control allows you to fully customize the request button's appearance using the [RequestButtonTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_RequestButtonTemplate) property. This property lets you define a custom layout and style for the request button.

{% tabs %}
{% highlight xaml hl_lines="22" %}

<ContentPage.BindingContext>
    <local:ViewModel x:Name="viewModel"/>
</ContentPage.BindingContext>

<ContentPage.Resources>
    <ResourceDictionary>
        <!-- Define the RequestButtonTemplate as a static resource -->
        <DataTemplate x:Key="RequestButtonTemplate">
            <Grid>
                <Label x:Name="label"
                       Text="&#xe791;"
                       FontFamily="MauiMaterialAssets"
                       FontSize="24"
                       HorizontalOptions="Center"
                       VerticalOptions="Center" />
            </Grid>
        </DataTemplate>
    </ResourceDictionary>
</ContentPage.Resources>

<syncfusion:SfAIAssistView x:Name="assist"
                           RequestButtonTemplate="{StaticResource RequestButtonTemplate}" />

{% endhighlight %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.RequestButtonTemplate = RequestButtonTemplate();
        this.Content = sfAIAssistView;
    }

    private DataTemplate RequestButtonTemplate()
    {
        return new DataTemplate(() =>
        {
            var grid = new Grid();

            var label = new Label
            {
                Text = "\ue791", // Unicode for the icon
                FontFamily = "MauiMaterialAssets",
                FontSize = 24,
                HorizontalOptions = LayoutOptions.Center,
                VerticalOptions = LayoutOptions.Center
            };

            grid.Children.Add(label);
            return grid;
        });
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI SfAIAssistView request button template customization](Images/inputview/maui-aiassistview-SendButtonCustomization.png)

N> The [InputText](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_InputText) property is used to get or set the text of the editor in the `SfAIAssistView`.

## Contextual prompt input

Slash commands and topic mentions enable users to build meaningful prompts with minimal typing. Users can select commands to define tasks and mention topics to provide context. These selections become part of the request, which the view model interprets to generate the appropriate assistant instructions.

### Slash commands

A slash command is a named instruction that users pick from a list. Use slash commands for tasks that users repeat, such as summarizing a conversation. The list saves users from typing the same instruction each time, and it keeps the wording consistent across requests.

Type `/` at the start of the editor, or after a space or a new line, to open the command list.

Set the [PromptCommandItemsSource](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_PromptCommandItemsSource) property to a collection of [PromptCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.PromptCommand.html) objects. Each command has these properties:

- [Name](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.PromptCommand.html#Syncfusion_Maui_AIAssistView_PromptCommand_Name): The name shown in the list and inserted after the `/`. The default value is an empty string.
- [Description](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.PromptCommand.html#Syncfusion_Maui_AIAssistView_PromptCommand_Description): The editor placeholder shown while the command is active. The default value is an empty string.
- [Context](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.PromptCommand.html#Syncfusion_Maui_AIAssistView_PromptCommand_Context): The instruction that your code uses when it builds the prompt. The list does not show it. The default value is an empty string.

The following example binds the command collection in XAML to the commands in the ViewModel:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="8" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="assistView"
                           AssistItems="{Binding AssistItems}"
                           RequestCommand="{Binding RequestCommand}"
                           PromptCommandItemsSource="{Binding PromptCommands}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="13 17 18 19 23 24 25" %}

using System;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Linq;
using System.Threading.Tasks;
using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel : INotifyPropertyChanged
{
    private ObservableCollection<IAssistItem> assistItems;
    public ObservableCollection<PromptCommand> PromptCommands { get; } = new ObservableCollection<PromptCommand>
    {
        new PromptCommand
        {
            Name = "summarize",
            Description = "Summarize the conversation in three bullet points",
            Context = "Summarize the conversation in three short bullet points.",
        },
        new PromptCommand
        {
            Name = "translate",
            Description = "Translate the text to the requested language.",
            Context = "Translate the following text to the language specified by the user. Preserve formatting.",
        },
    };

    public ViewModel()
    {
        this.assistItems = new ObservableCollection<IAssistItem>();
        this.RequestCommand = new Command<object>(OnRequest);
    }

    public event PropertyChangedEventHandler? PropertyChanged;

    public ICommand RequestCommand { get; private set; }

    private void RaisePropertyChanged(string propertyName)
    {
        this.PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }

    public ObservableCollection<IAssistItem> AssistItems
    {
        get { return this.assistItems; }
        set
        {
            if (assistItems != value)
            {
                assistItems = value;
                RaisePropertyChanged(nameof(AssistItems));
            }
        }
    }

    private async void OnRequest(object parameter)
    {
        var request = (parameter as RequestEventArgs)?.RequestItem;
        string prompt = this.BuildPrompt(request?.Text ?? string.Empty);
        string response = await this.GenerateResponseAsync(prompt);

        this.AssistItems.Add(new AssistItem()
        {
            Text = response,
            IsRequested = false,
        });
    }

    public string BuildPrompt(string userText)
    {
        string commandName = userText.TrimStart().Split(' ')[0].TrimStart('/');
        PromptCommand? command = this.PromptCommands.FirstOrDefault(
            promptCommand => string.Equals(promptCommand.Name, commandName, StringComparison.OrdinalIgnoreCase));

        string instruction = command?.Context ?? string.Empty;
        return string.IsNullOrEmpty(instruction) ? userText : instruction + "\n" + userText;
    }

    private async Task<string> GenerateResponseAsync(string prompt)
    {
        await Task.Delay(1000);
        return "Response to: " + prompt;
    }
}

{% endhighlight %}
{% endtabs %}

#### Selected prompt command

The [SelectedPromptCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_SelectedPromptCommand) property returns the active command, or `null` when no command is active. The control sets it when the user selects a command, and it stays set until the user edits or deletes that text.

The following example shows the selected command name in a `Label`. The control sets `SelectedPromptCommand`, so the binding reads the value from the control into the label. The label updates each time the user selects or clears a command.

{% tabs %}
{% highlight xaml hl_lines="3" %}

<VerticalStackLayout>
    <syncfusion:SfAIAssistView x:Name="assistView" />
    <Label Text="{Binding SelectedPromptCommand.Name, Source={x:Reference assistView}, TargetNullValue='No command selected'}" />
</VerticalStackLayout>

{% endhighlight %}
{% highlight c# hl_lines="10" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        this.assistView.PromptCommandItemsSource = new List<PromptCommand>
        {
            new PromptCommand { Name = "summarize", Description = "Summarize the conversation in three bullet points", Context = "Summarize the conversation in three short bullet points." },
        };
    }
}

{% endhighlight %}
{% endtabs %}

The editor placeholder shows the description of the active command. When no command is active, it uses the description of the selected agent, and then the description of the topic.

N> Pressing `Enter` while the command list is open, with no command highlighted, does not send the request. The control blocks the send, so a request never contains only `/`.

### Topic mentions

A topic mention is a named subject that users add to a request. Use topics for content the response should draw on, such as a report or a product catalog. Without topics, users must describe that content in every request. A mention tells the assistant which subject the request refers to, and the view model supplies the matching context.

Type `#` at the start of the editor, or after a space or a new line, to open the topic list.

Set the [TopicItemsSource](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_TopicItemsSource) property to a collection of [TopicItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.TopicItem.html) objects. Each topic has these properties:

- [Text](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.TopicItem.html#Syncfusion_Maui_AIAssistView_TopicItem_Text): The name shown in the list and inserted after the `#`.
- [Description](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.TopicItem.html#Syncfusion_Maui_AIAssistView_TopicItem_Description): Secondary text in the list. The editor placeholder uses it when no command or agent description applies.
- [Context](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.TopicItem.html#Syncfusion_Maui_AIAssistView_TopicItem_Context): The instruction that your code uses when it builds the prompt. The list does not show it.

The following example binds the topic collection in XAML:

{% tabs %}
{% highlight xaml hl_lines="6" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="assistView"
                           TopicItemsSource="{Binding Topics}"
                           AssistItems="{Binding AssistItems}"
                           RequestCommand="{Binding RequestCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="16 20 21 22 26 27 28" %}

using System;
using System.Collections.ObjectModel;
using System.Linq;
using System.Threading.Tasks;
using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public ViewModel()
    {
        this.RequestCommand = new Command<object>(OnRequest);
    }

    public ObservableCollection<TopicItem> Topics { get; } = new ObservableCollection<TopicItem>
    {
        new TopicItem
        {
            Text = "Quarterly report",
            Description = "Figures and trends from the latest quarterly report",
            Context = "Use the quarterly report figures to answer the question.",
        },
        new TopicItem
        {
            Text = "Payments",
            Description = "Payment related topics.",
            Context = "Payments include gateways, transactions and settlements.",
        },
    };

    public ObservableCollection<IAssistItem> AssistItems { get; } = new ObservableCollection<IAssistItem>();

    public ICommand RequestCommand { get; }

    public string BuildPrompt(string userText)
    {
        var topic = this.Topics.FirstOrDefault(
            item => userText.Contains("#" + item.Text, StringComparison.OrdinalIgnoreCase));

        string instruction = topic?.Context ?? string.Empty;
        return string.IsNullOrEmpty(instruction) ? userText : instruction + "\n" + userText;
    }

    private async void OnRequest(object parameter)
    {
        var request = (parameter as RequestEventArgs)?.RequestItem;
        string prompt = this.BuildPrompt(request?.Text ?? string.Empty);
        string response = await this.GenerateResponseAsync(prompt);

        this.AssistItems.Add(new AssistItem()
        {
            Text = response,
            IsRequested = false,
        });
    }

    private async Task<string> GenerateResponseAsync(string prompt)
    {
        await Task.Delay(1000);
        return "Response to: " + prompt;
    }
}
{% endhighlight %}
{% endtabs %}

## Thinking mode

The thinking mode picker lets the user choose how much reasoning the model should apply, such as a quick answer or a detailed one. Your view model supplies the options. The control shows them in a list, and it passes the chosen option to your request handler with each request.

Set the [ThinkingModes](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ThinkingModes) property to a list of [AssistThinkingMode](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistThinkingMode.html) objects. Each option has these properties:

- [Text](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistThinkingMode.html#Syncfusion_Maui_AIAssistView_AssistThinkingMode_Text): The label shown in the picker and in the option list.
- [Description](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistThinkingMode.html#Syncfusion_Maui_AIAssistView_AssistThinkingMode_Description): Optional text shown beneath the label in the option list.

An empty or null list hides the picker.

Set [ThinkingModePlacement](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ThinkingModePlacement) to choose where the picker appears. The value is one of two `AssistThinkingModePlacement` options:

- `Composer`: The picker appears next to the editor in the composer area. This is the default.
- `Toolbar`: The picker moves into the toolbar.

The following example binds the options in XAML and defines them in the view model:

{% tabs %}
{% highlight xaml hl_lines="6 7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="assistView"
                           ThinkingModes="{Binding ThinkingModes}"
                           ThinkingModePlacement="Toolbar" />

{% endhighlight %}
{% highlight c# hl_lines="13" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        ViewModel viewModel = new ViewModel();
        sfAIAssistView.BindingContext = viewModel;
        sfAIAssistView.SetBinding(SfAIAssistView.ThinkingModesProperty, "ThinkingModes");
        sfAIAssistView.ThinkingModePlacement = AssistThinkingModePlacement.Toolbar;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# hl_lines="6" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public IList<AssistThinkingMode> ThinkingModes { get; } = new List<AssistThinkingMode>
    {
        new AssistThinkingMode { Text = "Auto", Description = "Fast, concise answer" },
        new AssistThinkingMode { Text = "Deep", Description = "Detailed reasoning" },
    };
}

{% endhighlight %}
{% endtabs %}

### Selected thinking mode

The [SelectedThinkingMode](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_SelectedThinkingMode) property holds the option that the user picked. The control sets it when the user selects an option, and your view model can read it or set a default.

The following example binds the selected option in XAML and sets the first option as the default in the view model:

{% tabs %}
{% highlight xaml hl_lines="7" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="assistView"
                           ThinkingModes="{Binding ThinkingModes}"
                           SelectedThinkingMode="{Binding SelectedThinkingMode}" />

{% endhighlight %}
{% highlight c# hl_lines="13" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        ViewModel viewModel = new ViewModel();
        sfAIAssistView.BindingContext = viewModel;
        sfAIAssistView.SetBinding(SfAIAssistView.ThinkingModesProperty, "ThinkingModes");
        sfAIAssistView.SetBinding(SfAIAssistView.SelectedThinkingModeProperty, new Binding("SelectedThinkingMode", BindingMode.TwoWay));
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# hl_lines="8 17" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public ViewModel()
    {
        this.SelectedThinkingMode = this.ThinkingModes[0];
    }

    public IList<AssistThinkingMode> ThinkingModes { get; } = new List<AssistThinkingMode>
    {
        new AssistThinkingMode { Text = "Auto", Description = "Fast, concise answer" },
        new AssistThinkingMode { Text = "Deep", Description = "Detailed reasoning" },
    };

    public AssistThinkingMode? SelectedThinkingMode { get; set; }
}

{% endhighlight %}
{% endtabs %}

### Thinking mode customization

#### Thinking mode picker template

The [ThinkingModePickerTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ThinkingModePickerTemplate) replaces the content of the button that opens the option list. Its binding context is the `SfAIAssistView`, so a binding reaches `SelectedThinkingMode`. The default content is the selected option label followed by a chevron.

{% tabs %}
{% highlight xaml hl_lines="1 3" %}

<syncfusion:SfAIAssistView.ThinkingModePickerTemplate>
    <DataTemplate>
        <Label Text="{Binding SelectedThinkingMode.Text}"
               VerticalOptions="Center" />
    </DataTemplate>
</syncfusion:SfAIAssistView.ThinkingModePickerTemplate>

{% endhighlight %}
{% highlight c# hl_lines="10 13" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView assistView = new SfAIAssistView();
        assistView.ThinkingModePickerTemplate = new DataTemplate(() =>
        {
            Label label = new Label { VerticalOptions = LayoutOptions.Center };
            label.SetBinding(Label.TextProperty, "SelectedThinkingMode.Text");
            return label;
        });
        this.Content = assistView;
    }
}

{% endhighlight %}
{% endtabs %}

#### Thinking mode item template

The [ThinkingModeItemTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ThinkingModeItemTemplate) replaces the content of each row in the option list. Its binding context is that row's `AssistThinkingMode`, so a binding reaches `Text` and `Description`. The default content is the label with its description beneath it.

{% tabs %}
{% highlight xaml hl_lines="1 4 6" %}

<syncfusion:SfAIAssistView.ThinkingModeItemTemplate>
    <DataTemplate>
        <VerticalStackLayout Padding="16,8">
            <Label Text="{Binding Text}"
                   FontAttributes="Bold" />
            <Label Text="{Binding Description}"
                   FontSize="12" />
        </VerticalStackLayout>
    </DataTemplate>
</syncfusion:SfAIAssistView.ThinkingModeItemTemplate>

{% endhighlight %}
{% highlight c# hl_lines="11 14 17" %}

using Microsoft.Maui;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView assistView = new SfAIAssistView();
        assistView.ThinkingModeItemTemplate = new DataTemplate(() =>
        {
            Label title = new Label { FontAttributes = FontAttributes.Bold };
            title.SetBinding(Label.TextProperty, "Text");

            Label description = new Label { FontSize = 12 };
            description.SetBinding(Label.TextProperty, "Description");

            VerticalStackLayout layout = new VerticalStackLayout { Padding = new Thickness(16, 8) };
            layout.Children.Add(title);
            layout.Children.Add(description);
            return layout;
        });
        this.Content = assistView;
    }
}

{% endhighlight %}
{% endtabs %}

## Model picker

The model picker shows the models your app supports and lets the user choose one. The [SfModelPicker](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html) control is also used on its own, and `SfAIAssistView` hosts an instance in the default editor. Read that instance through the [ModelPicker](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ModelPicker) property and fill its data.

A `ModelInfo` describes one AI model that your app offers. The picker shows the model's name and consumption to the user, and it uses the other properties to identify and group the model.

Set [Models](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_Models) to a list of [ModelInfo](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html) objects. Each model has these properties:

- [Id](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Id): The unique identifier of the model. Your code uses it to tell models apart. The default value is an empty string.
- [DisplayName](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_DisplayName): The name that the user sees in the picker. The default value is an empty string.
- [Description](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Description): Optional text that describes what the model is suited for. The default value is an empty string.
- [Provider](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Provider): The vendor of the model, such as `OpenAI`. The list groups models by this value when [GroupByProvider](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_GroupByProvider) is `true`. The default value is an empty string.
- [Consumption](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Consumption): A label for the relative token cost of the model, such as `1x` or `2x`. The default row shows this label. The default value is an empty string.
- [Icon](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelInfo.html#Syncfusion_Maui_AIAssistView_ModelInfo_Icon): An optional `ImageSource` for the model. The default row does not show it, so a template must display it. The default value is `null`.

[SelectedModel](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_SelectedModel) holds the chosen model. The picker appears only when at least one model is configured; with [GroupByProvider](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_GroupByProvider) set to `true`, the list is grouped by provider and the picker needs at least two models.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="14 15" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        ViewModel viewModel = new ViewModel();
        SfModelPicker? modelPicker = sfAIAssistView.ModelPicker;
        if (modelPicker is not null)
        {
            modelPicker.Models = viewModel.Models;
            modelPicker.SelectedModel = viewModel.Models[0];
        }

        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="6" %}

using System.Collections.Generic;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    public IList<ModelInfo> Models { get; } = new List<ModelInfo>
    {
        new ModelInfo { Id = "gpt-4o", DisplayName = "GPT-4o", Provider = "OpenAI", Consumption = "1x" },
        new ModelInfo { Id = "gpt-4o-mini", DisplayName = "GPT-4o Mini", Provider = "OpenAI", Consumption = "2x" },
        new ModelInfo { Id = "claude-3.5-sonnet", DisplayName = "Claude 3.5 Sonnet", Provider = "Anthropic", Consumption = "3x" },
        new ModelInfo { Id = "gemini-2.0-flash", DisplayName = "Gemini 2.0 Flash", Provider = "Google", Consumption = "2x" },
    };
}

{% endhighlight %}
{% endtabs %}

### Model picker customization

#### Selected model template

The [SelectedModelTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_SelectedModelTemplate) replaces the content that shows the current model. Its binding context is the selected `ModelInfo`, and it is `null` while no model is selected. The default content is the display name followed by a chevron.

{% tabs %}
{% highlight xaml hl_lines="3 15" %}

<ContentPage.Resources>
    <ResourceDictionary>
        <DataTemplate x:Key="selectedModelTemplate">
            <HorizontalStackLayout Spacing="6">
                <Image Source="{Binding Icon}"
                       HeightRequest="16" />
                <Label Text="{Binding DisplayName}"
                       VerticalOptions="Center" />
            </HorizontalStackLayout>
        </DataTemplate>
    </ResourceDictionary>
</ContentPage.Resources>

<syncfusion:SfModelPicker x:Name="picker"
                          SelectedModelTemplate="{StaticResource selectedModelTemplate}" />

{% endhighlight %}
{% highlight c# hl_lines="10 13" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfModelPicker picker = new SfModelPicker();
        picker.SelectedModelTemplate = new DataTemplate(() =>
        {
            Image icon = new Image { HeightRequest = 16 };
            icon.SetBinding(Image.SourceProperty, "Icon");

            Label name = new Label { VerticalOptions = LayoutOptions.Center };
            name.SetBinding(Label.TextProperty, "DisplayName");

            HorizontalStackLayout layout = new HorizontalStackLayout { Spacing = 6 };
            layout.Children.Add(icon);
            layout.Children.Add(name);
            return layout;
        });
        this.Content = picker;
    }
}

{% endhighlight %}
{% endtabs %}

#### Model item template

The [ModelItemTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_ModelItemTemplate) replaces the content of each row in the model list. Its binding context is that row's `ModelInfo`, so a binding reaches `DisplayName`, `Description`, `Icon`, and `Consumption`.

{% tabs %}
{% highlight xaml hl_lines="3 16" %}

<ContentPage.Resources>
    <ResourceDictionary>
        <DataTemplate x:Key="modelItemTemplate">
            <Grid Padding="16,8"
                  ColumnDefinitions="*,Auto">
                <Label Text="{Binding DisplayName}"
                       VerticalOptions="Center" />
                <Label Grid.Column="1"
                       Text="{Binding Consumption}" />
            </Grid>
        </DataTemplate>
    </ResourceDictionary>
</ContentPage.Resources>

<syncfusion:SfModelPicker x:Name="picker"
                          ModelItemTemplate="{StaticResource modelItemTemplate}" />

{% endhighlight %}
{% highlight c# hl_lines="11 18" %}

using Microsoft.Maui;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfModelPicker picker = new SfModelPicker();
        picker.ModelItemTemplate = new DataTemplate(() =>
        {
            Label name = new Label { VerticalOptions = LayoutOptions.Center };
            name.SetBinding(Label.TextProperty, "DisplayName");

            Label consumption = new Label();
            consumption.SetBinding(Label.TextProperty, "Consumption");
            Grid.SetColumn(consumption, 1);

            Grid grid = new Grid { Padding = new Thickness(16, 8) };
            grid.ColumnDefinitions.Add(new ColumnDefinition { Width = GridLength.Star });
            grid.ColumnDefinitions.Add(new ColumnDefinition { Width = GridLength.Auto });
            grid.Children.Add(name);
            grid.Children.Add(consumption);
            return grid;
        });
        this.Content = picker;
    }
}

{% endhighlight %}
{% endtabs %}

## Context usage indicator

The context usage indicator shows how much of the model's context window the conversation uses. `SfAIAssistView` places it in the footer of the input area. It shows a compact meter and a count. Tap the indicator to open a details panel with the input, cached, output, and reasoning token counts. Tap it again to close the panel. On desktop, hovering over the indicator also opens the panel.

The control does not count tokens. Your app supplies the numbers as an [AssistContextUsage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistContextUsage.html) value, and the indicator shows it.

#### Context usage indicator

The [ContextUsageIndicator](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ContextUsageIndicator) property returns the indicator that `SfAIAssistView` hosts in its footer.

#### Usage

[Usage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_Usage) holds the current value. Assign a new value each time the conversation's usage changes. A value with a context window above zero shows the indicator. Assign `null`, or a value without a context window, to hide it.

N> If the indicator is missing, check the `contextWindow` value. The indicator stays hidden while that value is `null` or zero.

#### Assist context usage

[AssistContextUsage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistContextUsage.html) is the value that you pass to `Usage`. Its constructor takes the parameters below. Only `conversationId` is required. Pass `null` for a count that your app does not know, and the indicator omits that value.

The parameters of [AssistContextUsage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistContextUsage.html) are:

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

The following example passes every parameter by name:

{% tabs %}
{% highlight c# hl_lines="16 17" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ContextUsageIndicator.Usage = new AssistContextUsage(
            conversationId: "conversation-1",
            runId: "run-42",
            messageId: "message-7",
            providerId: "openai",
            modelId: "gpt-4o",
            modelDisplayName: "GPT-4o",
            contextTokens: 2500,
            contextWindow: 128000,
            inputTokens: 1,
            outputTokens: 2528,
            cachedInputTokens: 0,
            reasoningTokens: 0,
            isEstimated: false);

        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI SfAIAssistView editor view template customization](Images/inputview/maui-aiassistview-context-usage-indicator.gif)

### Estimating usage from requests

This example estimates tokens from the text, because the control does not count them. Each request adds its estimated tokens to the input count, and the simulated reply adds its tokens to the output count. The context count sums the estimated tokens of every item in the conversation, capped at the context window. The example uses the default indicator and popup templates.

The XAML binding reads the page's `RequestCommand`, so the `ContentPage` needs `x:Name="PageRoot"`:

{% tabs %}
{% highlight xaml hl_lines="1 7" %}

<ContentPage x:Name="PageRoot"
             xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:syncfusion="clr-namespace:Syncfusion.Maui.AIAssistView;assembly=Syncfusion.Maui.AIAssistView">

    <syncfusion:SfAIAssistView x:Name="AssistView"
                               RequestCommand="{Binding RequestCommand, Source={x:Reference PageRoot}}" />

</ContentPage>

{% endhighlight %}
{% highlight c# hl_lines="71 72 73 74 75 76 77 78 79" %}

using System;
using System.Threading.Tasks;
using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    private const string ConversationId = "clipboard-paste";
    private const string ModelId = "gpt-4o-mini";
    private const string ModelDisplayName = "GPT-4o mini";
    private const long ContextWindow = 128000;
    private const string ResponseText = "This simulated reply stands in for a provider response, and shows the counts grow as the conversation continues.";

    // Assigned in the initializer so the value exists while InitializeComponent resolves the XAML binding.
    private readonly ICommand requestCommand;

    private readonly SfAIAssistView sfAIAssistView;
    private readonly SfContextUsageIndicator indicator;
    private long inputTokens;
    private long outputTokens;

    public MainPage()
    {
        this.requestCommand = new Command<object?>(this.OnRequestExecuted);
        InitializeComponent();

        // The assist view owns the indicator; the default indicator and popup templates are used.
        this.sfAIAssistView = this.AssistView;
        this.indicator = this.sfAIAssistView.ContextUsageIndicator;
        this.UpdateContextUsage();
    }

    public ICommand RequestCommand => this.requestCommand;

    private async void OnRequestExecuted(object? parameter)
    {
        if (parameter is not RequestEventArgs args || args.RequestItem is null)
        {
            return;
        }

        // Leave Handled false so the assist view adds the request item, clears the editor and
        // shows its shimmer loader while this simulated reply is prepared.
        args.Handled = false;

        this.inputTokens = EstimateTokens(args.RequestItem.Text);
        await Task.Delay(800).ConfigureAwait(true);

        this.outputTokens = EstimateTokens(ResponseText);
        this.sfAIAssistView.AssistItems.Add(new AssistItem { Text = ResponseText, IsRequested = false });
        this.UpdateContextUsage();
    }

    /// <summary>
    /// Estimates tokens as roughly four characters per token, matching the sample's simulated usage.
    /// </summary>
    private static long EstimateTokens(string? text)
    {
        return string.IsNullOrEmpty(text) ? 0 : (text.Length + 3) / 4;
    }

    private void UpdateContextUsage()
    {
        long contextTokens = 0;
        foreach (var item in this.sfAIAssistView.AssistItems)
        {
            contextTokens += EstimateTokens(item.Text);
        }

        this.indicator.Usage = new AssistContextUsage(
            conversationId: ConversationId,
            modelId: ModelId,
            modelDisplayName: ModelDisplayName,
            contextTokens: Math.Min(contextTokens, ContextWindow),
            contextWindow: ContextWindow,
            inputTokens: this.inputTokens,
            outputTokens: this.outputTokens,
            isEstimated: true);
    }
}

{% endhighlight %}
{% endtabs %}

#### Warning threshold

[WarningThreshold](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_WarningThreshold) sets the occupancy percentage at which the indicator shows a warning. The default value is 80. The value must be above zero and below `CriticalThreshold`. A value outside that range is replaced by the default, and the control writes the rejected value to the debug trace.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ContextUsageIndicator.WarningThreshold = 70;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

#### Critical threshold

[CriticalThreshold](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_CriticalThreshold) sets the occupancy percentage at which the indicator shows a critical state. The default is 95. The value must be above `WarningThreshold` and at most 100. A value outside that range is replaced by the default, and the control writes the rejected value to the debug trace.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ContextUsageIndicator.CriticalThreshold = 90;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

#### Usage percentage

[UsagePercentage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_UsagePercentage) returns the occupied share of the context window as a percentage. For example, 2500 tokens in a 128000-token window give about 1.95. The value can exceed 100 when the conversation is larger than the window. It is `null` when the occupied tokens or the window are unknown.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="9 10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ContextUsageIndicator.Usage = new AssistContextUsage("conversation-1", contextTokens: 2500, contextWindow: 128000);
        double? percentage = sfAIAssistView.ContextUsageIndicator.UsagePercentage;
        System.Diagnostics.Debug.WriteLine($"Context used: {percentage:F2}%");
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

#### Restore usage

[RestoreUsage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_RestoreUsage) sets a saved value as the current usage. It closes the details panel. The change is reported as usual, through the `UsageUpdated` event or the `UsageUpdatedCommand`. The control does not save the value, so keep it in your own storage and pass it back when the page loads.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        // Load the value that your app saved for this conversation.
        AssistContextUsage? savedUsage = new AssistContextUsage("conversation-1", contextTokens: 2500, contextWindow: 128000);
        sfAIAssistView.ContextUsageIndicator.RestoreUsage(savedUsage);
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

### Context usage indicator customization

#### Indicator template

The [IndicatorTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_IndicatorTemplate) replaces the compact content in the footer. Its binding context is the indicator, so bindings start at `Usage` or `UsagePercentage`. The default content is a compact meter with the occupancy count.

The following example defines the template as a resource in XAML, then assigns it in code-behind. The [ContextUsageIndicator](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ContextUsageIndicator) property cannot be set in XAML, so the assignment is made in code-behind:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 4" %}

<ContentPage.Resources>
    <ResourceDictionary>
        <DataTemplate x:Key="indicatorTemplate">
            <Label Text="{Binding Usage.ContextTokens}"
                   FontSize="13"
                   VerticalOptions="Center" />
        </DataTemplate>
    </ResourceDictionary>
</ContentPage.Resources>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ContextUsageIndicator.IndicatorTemplate = (DataTemplate)Resources["indicatorTemplate"];
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

#### Popup template

The [PopupTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_PopupTemplate) replaces the content of the details panel. Its binding context is the indicator. The default content shows the occupancy with a progress bar, the input, cached, output, and reasoning counts, and the model with its window.

The following example defines a panel that shows the model name and the token counts. Like `IndicatorTemplate`, it is assigned in code-behind:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="3 6 8 9" %}

<ContentPage.Resources>
    <ResourceDictionary>
        <DataTemplate x:Key="popupTemplate">
            <VerticalStackLayout Padding="16"
                                 Spacing="4">
                <Label Text="{Binding Usage.ModelDisplayName}"
                       FontAttributes="Bold" />
                <Label Text="{Binding Usage.ContextTokens, StringFormat='{0} tokens in use'}" />
                <Label Text="{Binding Usage.ContextWindow, StringFormat='Window: {0} tokens'}" />
            </VerticalStackLayout>
        </DataTemplate>
    </ResourceDictionary>
</ContentPage.Resources>

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ContextUsageIndicator.PopupTemplate = (DataTemplate)Resources["popupTemplate"];
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

## Events and commands

The input view raises the following events and runs the following commands. Events are listed first, followed by commands.

### Request event

The [Request](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_Request) event is raised when a request item is sent. Handle it to fetch a response from an AI service. The [RequestEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.RequestEventArgs.html) argument provides the following details:

- [RequestItem](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.RequestEventArgs.html#Syncfusion_Maui_AIAssistView_RequestEventArgs_RequestItem): Represents the item requested.
- [Handled](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.RequestEventArgs.html#Syncfusion_Maui_AIAssistView_RequestEventArgs_Handled): Indicates whether the request has been handled.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="aiAssistView"
                           Request="OnAssistViewRequest" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="11 13" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnAssistViewRequest(object sender, RequestEventArgs e)
    {
        // Add your code for getting response from the AI.
    }
}

{% endhighlight %}
{% endtabs %}

### Stop responding event

The [StopResponding](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_StopResponding) event is raised when the Stop Responding button is clicked. To stop the ongoing response, add your cancellation logic to the handler. The following example writes a message to the debug output:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           StopResponding="OnStopResponding" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12 14" %}

using System;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnStopResponding(object sender, EventArgs e)
    {
        System.Diagnostics.Debug.WriteLine("Response stopped.");
    }
}

{% endhighlight %}
{% endtabs %}

### Prompt command selected event

The [PromptCommandSelected](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_PromptCommandSelected) event is raised each time the selected command changes. It fires when the user selects a command, and when the active command is cleared. The command is cleared when the user edits or deletes its text, or clears the prompt. The [PromptCommandSelectedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.PromptCommandSelectedEventArgs.html) provides the `Command`, which is `null` when the command was cleared. The following example reads the command context when the selection changes:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           PromptCommandSelected="OnPromptCommandSelected" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnPromptCommandSelected(object sender, PromptCommandSelectedEventArgs args)
    {
        string instruction = args.Command?.Context ?? string.Empty;
        System.Diagnostics.Debug.WriteLine($"Command context: {instruction}");
    }
}

{% endhighlight %}
{% endtabs %}

### Topic selected event

The [TopicSelected](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_TopicSelected) event is raised after the user selects a topic from the list. The [TopicSelectedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.TopicSelectedEventArgs.html) provides the `Topic`, which is the selected `TopicItem`. The event has no cancel option. The following example writes the topic name to the debug output:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           TopicSelected="OnTopicSelected" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnTopicSelected(object sender, TopicSelectedEventArgs args)
    {
        System.Diagnostics.Debug.WriteLine($"Selected topic: {args.Topic.Text}");
    }
}

{% endhighlight %}
{% endtabs %}

### Thinking mode selection changed event

The [ThinkingModeSelectionChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ThinkingModeSelectionChanged) event is raised after the selected option changes, and it is not raised when the same option is assigned again. The [ThinkingModeSelectionChangedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ThinkingModeSelectionChangedEventArgs.html) provides `OldValue` and `NewValue`, which are detached copies of the previous and the current option. The following example logs the new selection:

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ThinkingModeSelectionChanged="OnThinkingModeSelectionChanged" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12 13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnThinkingModeSelectionChanged(object sender, ThinkingModeSelectionChangedEventArgs args)
    {
        string mode = args.NewValue?.Text ?? "None";
        System.Diagnostics.Debug.WriteLine($"Thinking mode: {mode}");
    }
}

{% endhighlight %}
{% endtabs %}

### Model changing event

The [ModelChanging](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_ModelChanging) event is raised before the selected model changes, providing an option to cancel the change. The [ModelChangingEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelChangingEventArgs.html) provides `PreviousModel` and `ProposedModel`. Set `Cancel` to `true` to keep the current model. The event is not raised when the user picks the model that is already selected. The picker is exposed as the `ModelPicker` property, which cannot be set in XAML, so subscribe in code-behind.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="14 16" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        SfModelPicker? modelPicker = sfAIAssistView.ModelPicker;
        if (modelPicker is not null)
        {
            modelPicker.ModelChanging += (s, args) =>
            {
                if (args.ProposedModel.Consumption == "3x")
                {
                    args.Cancel = true;
                }
            };
        }

        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

### Model changed event

The [ModelChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfModelPicker.html#Syncfusion_Maui_AIAssistView_SfModelPicker_ModelChanged) event is raised after the new model is committed to `SelectedModel`. The [ModelChangedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ModelChangedEventArgs.html) provides `PreviousModel` and `NewModel`. The event has no cancel option. Use it when the app must react to the new model, for example by starting a new conversation. Subscribe in code-behind, as with `ModelChanging`. The following example writes the new model name to the debug output:

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="12 14" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        SfModelPicker? modelPicker = sfAIAssistView.ModelPicker;
        if (modelPicker is not null)
        {
            modelPicker.ModelChanged += (s, args) =>
            {
                System.Diagnostics.Debug.WriteLine($"Model: {args.NewModel?.DisplayName}");
            };
        }

        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

### Usage updated event

The [UsageUpdated](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_UsageUpdated) event is raised after the value is replaced with a different one. It is not raised when the new value equals the current one. It is also skipped when `UsageUpdatedCommand` is set and can execute. The [UsageUpdatedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.UsageUpdatedEventArgs.html) provides `OldUsage` and `NewUsage`. The event has no cancel option. Subscribe in code-behind, because `ContextUsageIndicator` is a property of the assist view and cannot be set in XAML.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="9 11 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ContextUsageIndicator.UsageUpdated += (s, args) =>
        {
            long? occupied = args.NewUsage?.ContextTokens;
            System.Diagnostics.Debug.WriteLine($"Context tokens: {occupied}");
        };
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

### Request command

To handle the request action using commands (MVVM), bind the [RequestCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_RequestCommand). The command receives the same `RequestEventArgs` as the Request event.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="aiAssistView"
                           RequestCommand="{Binding AssistViewRequestCommand}"/>

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="9" %}

using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel : INotifyPropertyChanged
{
    public ViewModel()
    {
        this.AssistViewRequestCommand = new Command<object>(ExecuteRequestCommand);
    }

    public ICommand AssistViewRequestCommand { get; private set; }

    private async void ExecuteRequestCommand(object obj)
    {
        var request = (obj as RequestEventArgs)?.RequestItem;
        //logic for getting response from the AI
    }
}

{% endhighlight %}
{% endtabs %}

### Stop responding command

To handle the stop action using commands (MVVM), bind the [StopRespondingCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_StopRespondingCommand). The command runs without a parameter. The view model records the cancellation, and your request logic can check `CancelResponse` before it adds a response.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           StopRespondingCommand="{Binding StopRespondingCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="17" %}

using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Runtime.CompilerServices;
using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel : INotifyPropertyChanged
{
    private bool cancelResponse;
    private ObservableCollection<object> assistItems;

    public ViewModel()
    {
        this.assistItems = new ObservableCollection<object>();
        AssistViewRequestCommand = new Command(ExecuteRequestCommand);
        StopRespondingCommand = new Command(ExecuteStopResponding);
    }

    public ICommand AssistViewRequestCommand { get; private set; }
    public ICommand StopRespondingCommand { get; private set; }

    public ObservableCollection<object> AssistItems
    {
        get { return assistItems; }
        set
        {
            assistItems = value;
            OnPropertyChanged();
        }
    }

    public bool CancelResponse
    {
        get { return cancelResponse; }
        set
        {
            cancelResponse = value;
            OnPropertyChanged();
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    private void ExecuteStopResponding()
    {
        // logic to handle the Stop Responding action
        this.CancelResponse = true;
        AssistItem responseItem = new AssistItem() { Text = "You canceled the response" };
        responseItem.ShowAssistItemFooter = false;
        this.AssistItems.Add(responseItem);
    }

    private void ExecuteRequestCommand(object obj)
    {
        this.GetResult();
    }

    private void GetResult()
    {
        if (!CancelResponse)
        {
            // generating the response if it has not been canceled.
        }
    }

    protected void OnPropertyChanged([CallerMemberName] string name = null)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
    }
}

{% endhighlight %}
{% endtabs %}

![Stop Responding in .NET MAUI AI AssistView](Images/inputview/maui-aiassistview-stopresponding.gif)

N> [View sample in GitHub](https://github.com/SyncfusionExamples/getting-started-with-.net-maui-aiassistview)

### Usage updated command

The [UsageUpdatedCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfContextUsageIndicator.html#Syncfusion_Maui_AIAssistView_SfContextUsageIndicator_UsageUpdatedCommand) runs when the value is replaced, and it receives the same `UsageUpdatedEventArgs`. When the command is set and its `CanExecute` returns `true`, the command runs and the `UsageUpdated` event does not fire. Use one or the other for the same reaction. The following example sets the command in code-behind:

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        ViewModel viewModel = new ViewModel();
        sfAIAssistView.ContextUsageIndicator.UsageUpdatedCommand = viewModel.UsageUpdatedCommand;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="9" %}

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

    private void OnUsageUpdated(UsageUpdatedEventArgs args)
    {
        System.Diagnostics.Debug.WriteLine($"Context tokens: {args.NewUsage?.ContextTokens}");
    }
}

{% endhighlight %}
{% endtabs %}
