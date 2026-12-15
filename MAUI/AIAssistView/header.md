---
layout: post
title: Customizing header appearance in .NET MAUI AI AssistView | Syncfusion®
description: Learn here all about customizing the header appearance in Syncfusion® .NET MAUI AI AssistView control.
platform: MAUI
control: SfAIAssistView
documentation: ug
---

# Customizing header appearance in .NET MAUI AI AssistView

The [SfAIAssistView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.html) control allows you to customize the header to enhance layout, branding, and overall user experience in chat interfaces.

## Controlling header display in SfAIAssistView

The [SfAIAssistView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.html) control allows you to display a header using the [ShowHeader](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ShowHeader) property. By default, the value of ShowHeader is `true`, so the header is displayed at the top of the assist view. If the ShowHeader property is set to `false`, the header will not be displayed.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ShowHeader="False" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ShowHeader = false;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

## Customizing header text in SfAIAssistView

The `SfAIAssistView` control allows you to customize the header text using the [HeaderText](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_HeaderText) property.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           HeaderText="Ask AI"
                           ShowHeader="True" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.HeaderText = "Ask AI";
        sfAIAssistView.ShowHeader = true;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

## Header text streaming

The [EnableHeaderTextStreaming](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_EnableHeaderTextStreaming) property displays the `HeaderText` with a streaming animation. The animation runs when a new chat starts and the first time the default welcome banner appears. It is off by default.

The text appears after a pause of about 600 milliseconds, and then it is revealed one character at a time, about every 30 milliseconds. The animation does not run in temporary chat. When the animation ends, the full text is shown. If `HeaderText` is empty, the localized default header text is streamed.

{% tabs %}
{% highlight xaml hl_lines="2" %}

<syncfusion:SfAIAssistView HeaderText="Ask AI"
                           EnableHeaderTextStreaming="True" />

{% endhighlight %}
{% highlight c# hl_lines="10" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.HeaderText = "Ask AI";
        sfAIAssistView.EnableHeaderTextStreaming = true;
        this.Content = sfAIAssistView;
    }
}

{% endhighlight %}
{% endtabs %}

## Header customization

The [SfAIAssistView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.html) control allows you to fully customize the header's appearance by using the [HeaderTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_HeaderTemplate) property. This property lets you define a custom layout and style for the header. The template binds to `HeaderInfoCollection`, so the example sets the page `BindingContext` to a ViewModel that provides that collection.

{% tabs %}
{% highlight xaml hl_lines="66" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<ContentPage.Resources>
    <ResourceDictionary>
        <DataTemplate x:Key="headerTemplate">
            <Grid RowDefinitions="Auto,30,Auto"
                  RowSpacing="2"
                  Padding="0,2,0,0">

                <Image Source="aiassistview.png"
                       HeightRequest="40"
                       WidthRequest="40"
                       HorizontalOptions="Center" />

                <Label Grid.Row="1"
                       Text="Ask AI Anything!"
                       FontSize="16"
                       FontAttributes="Bold"
                       HorizontalOptions="Center"
                       Padding="0,5,0,0" />

                <FlexLayout Grid.Row="2"
                            Wrap="Wrap"
                            JustifyContent="Center"
                            AlignItems="Start"
                            Margin="2"
                            BindableLayout.ItemsSource="{Binding HeaderInfoCollection}">

                    <BindableLayout.ItemTemplate>
                        <DataTemplate>
                            <Border WidthRequest="130"
                                    HeightRequest="88"
                                    StrokeShape="RoundRectangle 10"
                                    BackgroundColor="#E6E8F5"
                                    Margin="2">

                                <Grid>
                                    <Image Source="{Binding Image}"
                                           Aspect="AspectFill" />

                                    <Border VerticalOptions="End"
                                            BackgroundColor="#CCFFFFFF"
                                            StrokeShape="RoundRectangle 10"
                                            Margin="2"
                                            Padding="2">

                                        <Label Text="{Binding Title}"
                                               FontSize="14"
                                               HorizontalOptions="Center"
                                               HorizontalTextAlignment="Center" />
                                    </Border>
                                </Grid>
                            </Border>
                        </DataTemplate>
                    </BindableLayout.ItemTemplate>
                </FlexLayout>
            </Grid>
        </DataTemplate>
    </ResourceDictionary>
</ContentPage.Resources>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ShowHeader="True"
                           HeaderTemplate="{StaticResource headerTemplate}" />

{% endhighlight %}
{% highlight c# hl_lines="16" %}

using Microsoft.Maui;
using Microsoft.Maui.Controls;
using Microsoft.Maui.Controls.Shapes;
using Microsoft.Maui.Graphics;
using Microsoft.Maui.Layouts;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        this.BindingContext = new ViewModel();
        SfAIAssistView sfAIAssistView = new SfAIAssistView();
        sfAIAssistView.ShowHeader = true;
        sfAIAssistView.HeaderTemplate = this.CreateHeaderTemplate();
        this.Content = sfAIAssistView;
    }

    private DataTemplate CreateHeaderTemplate()
    {
        return new DataTemplate(() =>
        {
            Grid grid = new Grid
            {
                RowDefinitions =
                {
                    new RowDefinition { Height = GridLength.Auto },
                    new RowDefinition { Height = new GridLength(30) },
                    new RowDefinition { Height = GridLength.Auto }
                },
                RowSpacing = 2,
                Padding = new Thickness(0, 2, 0, 0)
            };

            Image logo = new Image
            {
                Source = "aiassistview.png",
                HeightRequest = 40,
                WidthRequest = 40,
                HorizontalOptions = LayoutOptions.Center
            };

            Label title = new Label
            {
                Text = "Ask AI Anything!",
                FontSize = 16,
                FontAttributes = FontAttributes.Bold,
                HorizontalOptions = LayoutOptions.Center,
                Padding = new Thickness(0, 5, 0, 0)
            };

            FlexLayout itemsLayout = new FlexLayout
            {
                Wrap = FlexWrap.Wrap,
                JustifyContent = FlexJustify.Center,
                AlignItems = FlexAlignItems.Start,
                Margin = new Thickness(2)
            };
            itemsLayout.SetBinding(BindableLayout.ItemsSourceProperty, "HeaderInfoCollection");
            BindableLayout.SetItemTemplate(itemsLayout, new DataTemplate(() => this.CreateHeaderItemView()));

            grid.Children.Add(logo);
            grid.Children.Add(title);
            grid.Children.Add(itemsLayout);
            Grid.SetRow(title, 1);
            Grid.SetRow(itemsLayout, 2);

            return grid;
        });
    }

    private View CreateHeaderItemView()
    {
        Image itemImage = new Image { Aspect = Aspect.AspectFill };
        itemImage.SetBinding(Image.SourceProperty, "Image");

        Label caption = new Label
        {
            FontSize = 14,
            HorizontalOptions = LayoutOptions.Center,
            HorizontalTextAlignment = TextAlignment.Center
        };
        caption.SetBinding(Label.TextProperty, "Title");

        Border captionBorder = new Border
        {
            VerticalOptions = LayoutOptions.End,
            BackgroundColor = Color.FromArgb("#CCFFFFFF"),
            StrokeShape = new RoundRectangle { CornerRadius = 10 },
            Margin = new Thickness(2),
            Padding = new Thickness(2),
            Content = caption
        };

        Grid itemGrid = new Grid();
        itemGrid.Children.Add(itemImage);
        itemGrid.Children.Add(captionBorder);

        return new Border
        {
            WidthRequest = 130,
            HeightRequest = 88,
            StrokeShape = new RoundRectangle { CornerRadius = 10 },
            BackgroundColor = Color.FromArgb("#E6E8F5"),
            Margin = new Thickness(2),
            Content = itemGrid
        };
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" %}

using System.Collections.ObjectModel;

public class HeaderInfo
{
    public string Image { get; set; }

    public string Title { get; set; }
}

public class ViewModel
{
    public ViewModel()
    {
        this.HeaderInfoCollection = new ObservableCollection<HeaderInfo>
        {
            new HeaderInfo { Image = "summarize.png", Title = "Summarize" },
            new HeaderInfo { Image = "translate.png", Title = "Translate" },
        };
    }

    public ObservableCollection<HeaderInfo> HeaderInfoCollection { get; }
}

{% endhighlight %}
{% endtabs %}

![Syncfusion .NET MAUI AI AssistView Header View customization](Images/maui-aiassistview-header-customization.png)
