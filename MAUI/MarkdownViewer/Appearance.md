---
layout: post
title: Customize Appearance in .NET MAUI Markdown Viewer | Syncfusion®
description: Learn how to style and customize the appearance of markdown content in the Syncfusion® .NET MAUI Markdown Viewer control.
platform: MAUI
control: SfMarkdownViewer
documentation: ug
keywords: .net maui markdownviewer appearance, syncfusion markdownviewer styling maui, markdown viewer theme maui, sfmarkdownviewer style settings maui, .net maui markdown styling, markdownviewer css maui
---

# Customize Appearance in .NET MAUI Markdown Viewer

The [.NET MAUI Markdown Viewer](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html) control in .NET MAUI provides a powerful styling system through the [MarkdownStyleSettings](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html) class. This allows developers to customize the visual presentation of markdown content with precision and flexibility.

## Prerequisites

Before using the [SfMarkdownViewer](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html), ensure the following NuGet package is installed in your .NET MAUI project:

- `Syncfusion.Maui.MarkdownViewer`

For a step-by-step setup, refer to the [Getting Started](https://help.syncfusion.com/maui/markdownviewer/gettingstarted) documentation.

## Key Features

- **Granular styling**: Customize font sizes and colors for headings, body text, and tables.
- **Custom CSS support**: Apply advanced styling using raw CSS rules.
- **Two-layer styling system**: Merge base styles with custom CSS for full control.
- **Reset functionality**: Revert all styles to default with a single method call.

## Use Cases

- Matching markdown content appearance with your app's theme.
- Improving readability with tailored font sizes and spacing.
- Highlighting specific markdown elements like tables or code blocks.
- Applying branding styles using custom CSS.

## Customization with MarkdownStyleSettings

The appearance of headings, body content, and tables in SfMarkdownViewer can be customized using the properties of the [MarkdownStyleSettings](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html) class, which are listed below.

- [H1FontSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_H1FontSize), [H2FontSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_H2FontSize), [H3FontSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_H3FontSize) – Gets or sets the font size for H1, H2, and H3 heading elements respectively.  
- [H1Color](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_H1Color), [H2Color](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_H2Color), [H3Color](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_H3Color) – Gets or sets the text color for H1, H2, and H3 heading elements respectively.  
- [BodyFontSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_BodyFontSize) – Gets or sets the font size for regular paragraph text. 
- [BodyTextColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_BodyTextColor) – Gets or sets the text color for body content.
- [BodyLineHeight](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_BodyLineHeight) - Gets or sets the line height for body content.
- [BodyCharacterSpacing](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_BodyCharacterSpacing) - Gets or sets the character spacing for body content.
- [BodyTextAlignment](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_BodyTextAlignment) - Gets or sets the text alignment for body content.
- [BodyFontAttributes](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_BodyFontAttributes) - Gets or sets the font attributes for body content.
- [BodyFontFamily](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_BodyFontFamily) - Gets or sets the font family for body content.
- [TableHeaderFontSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_TableHeaderFontSize), [TableDataFontSize](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_TableDataFontSize) – Gets or sets the font size for table headers and table content respectively.  
- [TableHeaderTextColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_TableHeaderTextColor), [TableDataTextColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_TableDataTextColor) – Gets or sets the text color for table headers and table content respectively.  
- [TableBackground](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_TableBackground) – Gets or sets the background color for the entire table area.
- [CssStyleRules](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_CssStyleRules) – Gets or sets raw CSS styles to override or extend default markdown rendering behavior.

- [FootnotesReferenceColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_FootnotesReferenceColor) - Gets or sets the color of footnote reference markers.

- [AbbreviationsUnderlineColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_AbbreviationsUnderlineColor) - Gets or sets the underline color of abbreviated text.

- [AbbreviationsUnderlineStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_AbbreviationsUnderlineStyle) - Gets or sets the underline style of abbreviated text.

- [TextHighlightBackgroundColor](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html#Syncfusion_Maui_MarkdownViewer_MarkdownStyleSettings_TextHighlightBackgroundColor) - Gets or sets the background color of highlighted text.

### Apply style settings

The following example shows how to apply style settings to the [Settings](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_Maui_MarkdownViewer_SfMarkdownViewer_Settings) property of `Markdown Viewer`.

The Source property of SfMarkdownViewer can be bound to a string property in the ViewModel using Source="{Binding MarkdownContent}", where MarkdownContent contains the markdown text to render.

{% tabs %} 
{% highlight xaml %}

<markdown:SfMarkdownViewer Source="{Binding MarkdownContent}">
    <markdown:SfMarkdownViewer.Settings>
        <markdown:MarkdownStyleSettings H1FontSize="32px"
                                        H1Color="#8352FB"
                                        H2Color="#9971FB"
                                        H3Color="#A98AF7"
                                        BodyFontSize="16px"
                                        BodyTextColor="#2C3E50"
                                        BodyLineHeight="24px"
                                        BodyCharacterSpacing="0.5px"
                                        BodyTextAlignment="Center"
                                        BodyFontAttributes="Bold"
                                        BodyFontFamily="OpenSansRegular"
                                        TableBackground="#FFE2ED"
                                        TableHeaderTextColor="HotPink" />
    </markdown:SfMarkdownViewer.Settings>
</markdown:SfMarkdownViewer>

{% endhighlight %}
{% highlight C# %}

var markDownViewModel = new MarkDownViewModel();
BindingContext = markDownViewModel;
SfMarkdownViewer markdownViewer = new SfMarkdownViewer();
markdownViewer.Source = markDownViewModel.MarkdownContent;
markdownViewer.Settings = new MarkdownStyleSettings()
{
    H1FontSize = "32px",
    H1Color = "#8352FB",
    H2Color = "#9971FB",
    H3Color = "#A98AF7",
    BodyFontSize = "16px",
    BodyTextColor = "#2C3E50",
    BodyLineHeight = "24px",
    BodyCharacterSpacing = "0.5px",
    BodyTextAlignment = TextAlignment.Center,
    BodyFontAttributes = FontAttributes.Bold,
    BodyFontFamily = "OpenSansRegular",
    TableBackground = "#FFE2ED",
    TableHeaderTextColor = "HotPink"
};
Content = markdownViewer;

{% endhighlight %}
{% highlight c# tabtitle="ViewModel" %}

public class MarkDownViewModel : INotifyPropertyChanged
{
    public string MarkdownContent{ get; set; }

    public MarkDownViewModel()
    {

        MarkdownContent = """
        # What is the Markdown Viewer?

        The Markdown Viewer is a UI control in .NET MAUI that allows developers to render Markdown content with full formatting support.

        # Header 1

        Used for the main title or top-level heading in a Markdown document.

        ## Header 2

        Used to define major sections within your Markdown content.

        ### Table

        |              | Column 1 | Column 2 | Column 3 |
        |--------------|----------|----------|----------|
        | Row 1        | Content  | Content  | Content  |
        | Row 2        | Content  | Content  | Content  |
        | Row 3        | Content  | Content  | Content  |
        """;

    }
}
{% endhighlight %}
{% endtabs %} 

The following output shows how these style settings enhance the appearance of rendered markdown content:

![SfMarkdownViewer rendered with custom H1, H2, H3 colors, body text color, and a styled table](images/maui-markdown-viewer-appearance.png)

With [MarkdownStyleSettings](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.MarkdownStyleSettings.html), you gain full control over how Markdown content looks in your .NET MAUI app, whether you're building a documentation viewer, a note-taking app, or a styled content portal.

N> Always specify the font size with the "px" unit (e.g., H1FontSize="32px") to ensure consistent rendering across all platforms.

## Show mermaid toolbar

The [.NET MAUI Markdown Viewer](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.MarkdownViewer.SfMarkdownViewer.html) provides an interactive navigation toolbar for Mermaid diagrams through the `ShowMermaidToolbar` property. This property is of type `bool` and the default value is `false`.

When ShowMermaidToolbar is enabled, a floating toolbar is displayed for Mermaid diagrams, allowing users to zoom, pan, and reset the diagram view. The toolbar is displayed only when the markdown content contains one or more Mermaid diagrams.

The toolbar supports the following actions:

- Zoom In
- Zoom Out
- Pan Left
- Pan Right
- Pan Up
- Pan Down
- Reset View

Users can also interact with Mermaid diagrams using mouse and touch gestures.

{% tabs %} 
{% highlight xaml %}
<StackLayout Spacing="8" Padding="12">
    <Label Text="Test 1: Simple Flowchart Diagram" FontSize="14" FontAttributes="Bold"/>
    <sync:SfMarkdownViewer ShowMermaidToolbar="True"
        HeightRequest="400"
        Source="{Binding SimpleFlowchartMarkdown}">
        <sync:SfMarkdownViewer.Settings>
            <sync:MarkdownStyleSettings />
        </sync:SfMarkdownViewer.Settings>
    </sync:SfMarkdownViewer>
</StackLayout>
{% endhighlight %}
{% highlight C# %}

private string _simpleFlowchartMarkdown;

public string SimpleFlowchartMarkdown
{
    get => _simpleFlowchartMarkdown;
    set
    {
        if (_simpleFlowchartMarkdown != value)
        {
            _simpleFlowchartMarkdown = value;
            OnPropertyChanged();
        }
    }
}

public MainPage()
{
    InitializeComponent();
    BindingContext = this;
    InitializeMarkdownContent();
}

string mermaidDiagram = """
                ```mermaid
                flowchart LR
                    A[User Action] --> B[Scheduler]
                    B --> C{View Type}
                    C --> D[Day]
                    C --> E[Week]
                    C --> F[Month]
                    D --> G[Display Appointments]
                    E --> G
                    F --> G
                """;

private void InitializeMarkdownContent()
{
    SimpleFlowchartMarkdown = mermaidDiagram;
}

{% endhighlight %}
{% endtabs %} 

## See Also

- [Content Retrieval](https://help.syncfusion.com/maui/markdownviewer/contentretrieval)
- [Data Binding](https://help.syncfusion.com/maui/markdownviewer/databinding)
