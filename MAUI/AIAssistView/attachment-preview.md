---
layout: post
title: Attachment Preview in .NET MAUI AI AssistView | Syncfusion®
description: Learn how to work with attachments in Syncfusion® .NET MAUI AI AssistView. It supports data operations, UI customization, and enterprise features.
platform: MAUI
control: SfAIAssistView
documentation: ug
---

# Working with Attachment Preview in .NET MAUI AI AssistView

Previewing attachments in the [SfAIAssistView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.html) editor allows users to view files and images before sending them. This improves usability by providing a clear representation of the attached content within the chat interface.

## Working with Attachment Preview in AI AssistView

The `SfAIAssistView` allows you to add files and images as attachments in the editor using [Attachments](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_Attachments) property. This feature lets you show the preview for attachments added in the editor. `Attachments` are added as [AssistAttachment](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAttachment.html) which has the following members:

* [FileName](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAttachment.html#Syncfusion_Maui_AIAssistView_AssistAttachment_FileName) : Displays the name of the file.
* [FileSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAttachment.html#Syncfusion_Maui_AIAssistView_AssistAttachment_FileSize) : Contains the size of the file in bytes (requires a value converter to format for display).
* [FilePath](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAttachment.html#Syncfusion_Maui_AIAssistView_AssistAttachment_FilePath) : Displays the local path of the file.
* [FileExtension](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAttachment.html#Syncfusion_Maui_AIAssistView_AssistAttachment_FileExtension) : Displays the type of the file using the extension.
* [FileContent](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAttachment.html#Syncfusion_Maui_AIAssistView_AssistAttachment_FileContent) : Displays the content of the file.
* [FilePreviewIcon](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistAttachment.html#Syncfusion_Maui_AIAssistView_AssistAttachment_FilePreviewIcon) : Displays the preview icon for the file.

{% tabs %}
{% highlight xaml hl_lines="6" %}

<ContentPage.BindingContext>
    <local:ViewModel/>
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           Attachments="{Binding Attachments}"/>
{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" %}

using System.Collections.ObjectModel;
using System.ComponentModel;
using System.IO;
using System.Windows.Input;
using Syncfusion.Maui.AIAssistView;

public class ViewModel : INotifyPropertyChanged
{
    private ObservableCollection<IAttachment>? attachments;

    public event PropertyChangedEventHandler? PropertyChanged;

    public ViewModel()
    {
        Attachments = new ObservableCollection<IAttachment>();
        UploadCommand = new Command(async () => await UploadFilesAsync());
    }

    public ObservableCollection<IAttachment>? Attachments
    {
        get => attachments;
        set
        {
            if (attachments != value)
            {
                attachments = value;
                OnPropertyChanged(nameof(Attachments));
            }
        }
    }

    public ICommand UploadCommand { get; }

    private void OnPropertyChanged(string propertyName)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }

    private async Task UploadFilesAsync()
    {
        try
        {
            var results = await FilePicker.Default.PickMultipleAsync();
            if (results == null) return;

            foreach (var file in results)
            {
                Stream stream = await file.OpenReadAsync();

                long size;
                if (stream.CanSeek)
                {
                    size = stream.Length;
                }
                else
                {
                    using var ms = new MemoryStream();
                    await stream.CopyToAsync(ms);
                    size = ms.Length;
                    stream.Dispose();
                    stream = new MemoryStream(ms.ToArray());
                }

                Attachments?.Add(new AssistAttachment
                {
                    FileName = file.FileName,
                    FileSize = size,
                    FilePath = file.FullPath ?? string.Empty,
                    FileExtension = Path.GetExtension(file.FileName) ?? string.Empty,
                    FileContent = stream,
                });
            }
        }
        catch (Exception ex)
        {
            // Handle exceptions such as file picker cancellation or read errors.
        }
    }
}
{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI SfAIAssistView attachment preview in editor](Images/attachment-preview/maui-aiassistview-preview.gif)

### Setting the maximum number of attachments in SfAIAssistView

The `SfAIAssistView` control allows you to control the number of attachments using the [MaxAttachmentCount](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_MaxAttachmentCount) property. This feature allows us to restrict the number of attachments that can be added to the `Attachments`. The default value is 10.

{% tabs %}
{% highlight xaml hl_lines="7" %}
<ContentPage.BindingContext>
    <local:ViewModel/>
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name = "sfAIAssistView"
                           Attachments = "{Binding Attachments}"
                           MaxAttachmentCount = 8/>
{% endhighlight %}
{% highlight c# hl_lines="12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        var viewModel = new ViewModel();
        this.BindingContext = viewModel;
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.Attachments = viewModel.Attachments;
        sfAIAssistView.MaxAttachmentCount = 8;
        Content = sfAIAssistView;
    }
}
{% endhighlight %}
{% endtabs %}

### Attachment preview customization

The `SfAIAssistView` control allows you to customize the preview for the attachments by using the [AttachmentItemTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_AttachmentItemTemplate) property. This property lets you define a custom layout for the attachment preview UI.

{% tabs %}
{% highlight xaml hl_lines="44" %}
<ContentPage.BindingContext>
    <local:ViewModel/>
</ContentPage.BindingContext>

<ContentPage.Resources>
    <ResourceDictionary>
        <DataTemplate x:Key = "attachmentItemTemplate">
            <Grid Padding="8" ColumnSpacing="10">
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="Auto"/>
                    <ColumnDefinition Width="*"/>
                    <ColumnDefinition Width="Auto"/>
                </Grid.ColumnDefinitions>

                <!-- File Icon -->
                <Image WidthRequest="32" HeightRequest="32">
                    <Image.Source>
                         <FontImageSource Glyph="&#xe76c;"
                           FontFamily="MauiMaterialAssets"
                           Color="Black" />
                    </Image.Source>
                </Image>

                <!-- File Details -->
                <StackLayout Grid.Column="1" Spacing="2">
                     <!-- File Name -->
                     <Label Text="{Binding FileName}"
                            FontAttributes="Bold"
                            FontSize="14"
                            LineBreakMode="TailTruncation"/>

                    <!-- File Size -->
                    <Label Text="{Binding FileSize}"
                           FontSize="12"
                           TextColor="Gray"/>
                </StackLayout>
            </Grid>
        </DataTemplate>
    </ResourceDictionary>
</ContentPage.Resources>

<syncfusion:SfAIAssistView x:Name = "sfAIAssistView"
                           Attachments = "{Binding Attachments}"
                           AttachmentItemTemplate = "{StaticResource attachmentItemTemplate}"/>
{% endhighlight %}
{% highlight c# hl_lines="12" %}
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        var viewModel = new ViewModel();
        this.BindingContext = viewModel;
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.Attachments = viewModel.Attachments;
        sfAIAssistView.AttachmentItemTemplate = CreateAttachmentItemTemplate();
        Content = sfAIAssistView;
    }

    private DataTemplate CreateAttachmentItemTemplate()
    {
        return new DataTemplate(() =>
        {
            var grid = new Grid
            {
                Padding = new Thickness(8),
                ColumnSpacing = 10,
                ColumnDefinitions =
                {
                    new ColumnDefinition { Width = GridLength.Auto },
                    new ColumnDefinition { Width = GridLength.Star },
                    new ColumnDefinition { Width = GridLength.Auto }
                }
            };

            var image = new Image
            {
                WidthRequest = 32,
                HeightRequest = 32,
                Source = new FontImageSource
                {
                    Glyph = "\ue76c",
                    FontFamily = "MauiMaterialAssets",
                    Color = Colors.Black
                }
            };

            var fileNameLabel = new Label
            {
                FontAttributes = FontAttributes.Bold,
                FontSize = 14,
                LineBreakMode = LineBreakMode.TailTruncation
            };

            fileNameLabel.SetBinding(Label.TextProperty, "FileName");

            var fileSizeLabel = new Label
            {
                FontSize = 12,
                TextColor = Colors.Gray
            };

            fileSizeLabel.SetBinding(Label.TextProperty, "FileSize");

            var detailsLayout = new StackLayout
            {
                Spacing = 2,
                Children =
                {
                   fileNameLabel,
                   fileSizeLabel
                }
            };

            grid.Add(image, 0, 0);
            grid.Add(detailsLayout, 1, 0);

            return grid;
        });
    }
}
{% endhighlight %}
{% endtabs %}

## Clipboard paste and drag-and-drop files

Users can add images and files to the attachment area without opening the file picker. They paste items from the clipboard, or they drag files from the file manager onto the assist view. Both routes add the items to the [Attachments](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_Attachments) collection, so the attachment preview and your bindings treat them like any other attachment. Both routes also respect the [MaxAttachmentCount](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_MaxAttachmentCount) limit and the [PreventDuplicateAttachments](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_PreventDuplicateAttachments) setting.

### Clipboard paste

Clipboard paste adds the images and files that the user copied from another app or from the file system. Pasted text stays in the message as normal text.

To paste, place the caret in the message input and press `Ctrl+V`. On `MacCatalyst` with a hardware keyboard, `Cmd+V` works too. The paste action in the context menu also adds attachments on `Android`, `iOS`, `Mac Catalyst`, and `Windows`.

### Drag-and-drop files

Drag-and-drop lets users drag files from the file manager onto the assist view. While a drag is over the banner or the chat, the assist view shows a drop overlay with the file limits. Releasing the files adds the accepted files to the attachment area. The feature works on `Windows` and `MacCatalyst`. `Android` and iOS does not accept dropped files.

## Event and Command

The `SfAIAssistView` control provides built-in support for handling attachment interactions through the [AttachmentTapped](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_AttachmentTapped) event and the [AttachmentTappedCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_AttachmentTappedCommand). These are triggered whenever a user taps on an attachment in the preview.
The tapped attachment item is accessible through the [AttachmentTappedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AttachmentTappedEventArgs.html), which includes the following member:
 * [Attachment](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AttachmentTappedEventArgs.html#Syncfusion_Maui_AIAssistView_AttachmentTappedEventArgs_Attachment) : Refers to the tapped attachment item.

### Attachment tapped event

The [AttachmentTapped](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_AttachmentTapped) event is triggered when a preview attachment item is tapped.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           AttachmentTapped="sfAIAssistView_AttachmentTapped" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void SfAIAssistView_AttachmentTapped(object sender, AttachmentTappedEventArgs e)
    {
        DisplayAlert("Attachment", "Tapped on attachment: " + e.Attachment.FileName, "Ok");
    }
}

{% endhighlight %}
{% endtabs %}

### Attachment tapped command

The [AttachmentTappedCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_AttachmentTappedCommand) is triggered when a preview attachment item is tapped.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"  
                           AttachmentTappedCommand="{Binding TappedCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="20" %}

using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel : INotifyPropertyChanged
{
    private ICommand attachmentTappedCommand;

    public ViewModel()
    {
        attachmentTappedCommand = new Command<object>(OnAttachmentTapped);
    }

    public ICommand AttachmentTappedCommand
    {
        get { return attachmentTappedCommand; }
        set { attachmentTappedCommand = value; }
    }

    private void OnAttachmentTapped(object obj)
    {
        var attachmentTappedArgs = obj as AttachmentTappedEventArgs;
        if (attachmentTappedArgs != null)
        {
            Application.Current.MainPage.DisplayAlert("Attachment", "Tapped on attachment item: " + attachmentTappedArgs.Attachment.FileName, "Ok");
        }
    }
}

{% endhighlight %}
{% endtabs %}
