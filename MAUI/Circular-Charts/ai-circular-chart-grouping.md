---
layout: post
title: AI-Powered Chart Grouping in .NET MAUI Circular Chart | Syncfusion®
description: Learn how to group small slices into an Others slice using natural-language prompts and suggested prompts in Syncfusion® .NET MAUI Circular Chart using Azure OpenAI.
platform: maui
control: SfCircularChart
documentation: ug
keywords: .net maui circular chart AI grouping, maui doughnut chart natural language, maui chart GroupTo GroupMode AI, azure openai maui chart, syncfusion maui circular chart AI
---

# AI-Powered Chart Grouping in .NET MAUI Circular Chart

Demonstrates how to combine Azure OpenAI with the Syncfusion® [.NET MAUI Circular Chart](https://help.syncfusion.com/maui/circular-charts/getting-started) control to regroup small slices from a natural-language prompt, such as "Group by value under 25" or "Keep the top 5 products".

The sample sends the prompt and the chart data to the AI service. The service returns a grouping mode, a threshold, and a short explanation. The sample validates the response and assigns it to the [GroupMode](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PieSeries.html#Syncfusion_Maui_Charts_PieSeries_GroupMode) and [GroupTo](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PieSeries.html#Syncfusion_Maui_Charts_PieSeries_GroupTo) properties of the [DoughnutSeries](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.DoughnutSeries.html). The series then merges the matching slices into one `Others` slice. The AI service never changes the chart data.

The updated interface includes four suggested prompts for common value thresholds and removing grouping, along with a status message that reports the result. Users can also enter custom grouping instructions.

## Prerequisites

Before implementing the grouping flow, complete the shared [AI solution prerequisites](https://help.syncfusion.com/maui/smartaisolutions/prerequisites) to configure Azure OpenAI and your .NET MAUI application. Also complete the [Circular Chart getting started](https://help.syncfusion.com/maui/circular-charts/getting-started) steps.

## AI grouping workflow

1. Enter a custom prompt or select a suggested prompt.
2. Submit the grouping request to Azure OpenAI with the chart data.
3. Deserialize and validate the grouping response.
4. Update `GroupMode` and `GroupTo` through the ViewModel.
5. Display the regrouped chart and status message.

## Create the data and response models

The chart data model holds one category and its value.

{% tabs %}
{% highlight c# %}
namespace AIChartGrouping.Models;

public sealed class CircularChartData
{
    public string Category { get; set; } = string.Empty;
    public double Value { get; set; }
}
{% endhighlight %}
{% endtabs %}

The AI service returns a `GroupingResponse` that contains the grouping mode, the threshold, and a short explanation. A `null` threshold means that the user wants to remove the grouping.

The `GroupMode` property uses [PieGroupMode](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.PieGroupMode.html), the same enum that the series uses. The `JsonStringEnumConverter` attribute lets the serializer read the mode names `Value`, `Percentage`, and `Angle` from the JSON text.

{% tabs %}
{% highlight c# %}
using System.Text.Json.Serialization;
using Syncfusion.Maui.Charts;

namespace AIChartGrouping.Models;

public sealed class GroupingResponse
{
    [JsonConverter(typeof(JsonStringEnumConverter))]
    public PieGroupMode GroupMode { get; set; } = PieGroupMode.Value;

    public double? GroupTo { get; set; }

    public string Explanation { get; set; } = string.Empty;
}
{% endhighlight %}
{% endtabs %}

The grouping mode controls how the series compares each slice with `GroupTo`:

- `Value` compares the slice value.
- `Percentage` compares the share of the total, from 0 to 100.
- `Angle` compares the slice angle, from 0 to 360 degrees.

The series groups every slice whose measure is less than or equal to `GroupTo`. For more information, refer to [Grouping Data Points](https://help.syncfusion.com/maui/circular-charts/GroupTo).

## Define the AI service contract

The ViewModel depends on an interface so the grouping extraction service can be replaced with a fake implementation for testing or with an Azure OpenAI implementation in production.

{% tabs %}
{% highlight c# %}
using AIChartGrouping.Models;

namespace AIChartGrouping.Services;

public interface IGroupingExtractionService
{
    Task<GroupingResponse> ExtractAsync(
        string prompt,
        IEnumerable<CircularChartData> chartData,
        CancellationToken cancellationToken = default);
}
{% endhighlight %}
{% endtabs %}

## Configure the Azure OpenAI connection

The base service reads the endpoint, deployment name, and API key, and builds the chat completions URI. Replace the placeholder values with your own settings, and keep real keys out of source control.

{% tabs %}
{% highlight c# %}
namespace AIChartGrouping.Services;

public abstract class AzureBaseService
{
    // Replace the placeholders with values from your Azure OpenAI resource.
    protected static readonly string Endpoint = "AZURE_OPENAI_ENDPOINT";
    protected static readonly string DeploymentName = "AZURE_OPENAI_DEPLOYMENT";
    protected static readonly string ApiKey = "AZURE_OPENAI_KEY";

    protected static bool IsConfigured =>
        !string.IsNullOrWhiteSpace(Endpoint) &&
        !string.IsNullOrWhiteSpace(DeploymentName) &&
        !string.IsNullOrWhiteSpace(ApiKey);

    protected static Uri GetChatCompletionsUri()
    {
        if (!IsConfigured)
        {
            throw new InvalidOperationException("Azure OpenAI credentials are not configured.");
        }

        if (!Uri.TryCreate(Endpoint, UriKind.Absolute, out var endpointUri))
        {
            throw new InvalidOperationException("Azure OpenAI endpoint is not a valid absolute URL.");
        }

        return new Uri($"{endpointUri.AbsoluteUri.TrimEnd('/')}/openai/deployments/{DeploymentName}/chat/completions?api-version=2024-08-01-preview");
    }
}
{% endhighlight %}
{% endtabs %}

## Create the Azure OpenAI service

The Azure OpenAI service sends the prompt and a table of the chart data to the model and asks for JSON only. The table lists each category with its value, percentage, and angle, so the model can pick the grouping mode that matches the user's wording and calculate the threshold.

The system prompt tells the model how to convert common requests:

- For "keep the top N", `GroupTo` is the value of the (N+1)th largest slice.
- For "merge the smallest N", `GroupTo` is the value of the Nth smallest slice.
- For "no grouping" or a reset, `GroupTo` is `null`.

{% tabs %}
{% highlight c# %}
using System.Globalization;
using System.Text;
using System.Text.Json;
using AIChartGrouping.Models;

namespace AIChartGrouping.Services;

public sealed class AzureOpenAIGroupingExtractionService : AzureBaseService, IGroupingExtractionService
{
    private static readonly HttpClient HttpClient = new();

    private static readonly JsonSerializerOptions JsonOptions = new()
    {
        PropertyNameCaseInsensitive = true,
        NumberHandling = System.Text.Json.Serialization.JsonNumberHandling.AllowReadingFromString
    };

    private const string SystemPrompt = """
        You configure how a doughnut chart merges small slices into one "Others" slice.
        The chart merges every slice whose measure is less than or equal to GroupTo.
        Return JSON only.
        Do not include markdown, code fences, or explanations outside the JSON.
        The response must match this shape:
        {
          "groupMode": "Value|Percentage|Angle",
          "groupTo": number or null,
          "explanation": "string"
        }
        groupMode "Value" compares the slice value, "Percentage" compares its share of the total (0-100), and "Angle" compares its angle in degrees (0-360).
        Choose the mode that matches the user's wording.
        For a ranking request, use "Value". For "keep the top N" set groupTo to the (N+1)th largest value. For "merge the smallest N" set groupTo to the Nth smallest value.
        If the user wants no grouping or a reset, set groupTo to null.
        """;

    public async Task<GroupingResponse> ExtractAsync(
        string prompt,
        IEnumerable<CircularChartData> chartData,
        CancellationToken cancellationToken = default)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(prompt);

        var request = new HttpRequestMessage(HttpMethod.Post, GetChatCompletionsUri());
        request.Headers.TryAddWithoutValidation("api-key", ApiKey);

        var payload = new
        {
            model = DeploymentName,
            messages = new object[]
            {
                new { role = "system", content = SystemPrompt },
                new { role = "user", content = BuildUserMessage(prompt, chartData) }
            },
            temperature = 0f,
            max_completion_tokens = 2048,
            response_format = new { type = "json_object" }
        };

        request.Content = new StringContent(JsonSerializer.Serialize(payload), Encoding.UTF8, "application/json");

        HttpResponseMessage response;
        try
        {
            response = await HttpClient.SendAsync(request, cancellationToken);
        }
        catch (HttpRequestException ex)
        {
            throw new InvalidOperationException($"Azure OpenAI request failed: {ex.Message}", ex);
        }

        using (response)
        {
            var responseBody = await response.Content.ReadAsStringAsync(cancellationToken);

            if (!response.IsSuccessStatusCode)
            {
                throw new InvalidOperationException($"Azure OpenAI request failed: HTTP {(int)response.StatusCode} ({response.ReasonPhrase}): {responseBody}");
            }

            using var responseDocument = JsonDocument.Parse(responseBody);
            var content = responseDocument.RootElement
                .GetProperty("choices")[0]
                .GetProperty("message")
                .GetProperty("content")
                .GetString() ?? string.Empty;

            var json = ExtractJsonPayload(content);

            try
            {
                return JsonSerializer.Deserialize<GroupingResponse>(json, JsonOptions)
                    ?? throw new InvalidOperationException("Azure OpenAI returned an empty grouping response.");
            }
            catch (JsonException ex)
            {
                throw new InvalidOperationException("Azure OpenAI returned an invalid grouping response.", ex);
            }
        }
    }

    private static string BuildUserMessage(string prompt, IEnumerable<CircularChartData> chartData)
    {
        var items = chartData.ToList();
        var total = items.Sum(item => item.Value);
        var table = new StringBuilder();
        table.AppendLine(string.Create(CultureInfo.InvariantCulture, $"Chart data, largest first (total value {total}):"));
        foreach (var item in items.OrderByDescending(item => item.Value))
        {
            var percentage = total > 0 ? Math.Round(item.Value / total * 100, 2) : 0;
            var angle = total > 0 ? Math.Round(item.Value / total * 360, 2) : 0;
            table.AppendLine(string.Create(CultureInfo.InvariantCulture, $"- {item.Category}: value {item.Value}, percentage {percentage}, angle {angle}"));
        }

        table.AppendLine();
        table.Append("User request: ").Append(prompt);
        return table.ToString();
    }

    private static string ExtractJsonPayload(string content)
    {
        var cleaned = CleanJson(content);
        var startIndex = cleaned.IndexOf('{');
        var endIndex = cleaned.LastIndexOf('}');

        if (startIndex >= 0 && endIndex > startIndex)
        {
            return cleaned[startIndex..(endIndex + 1)];
        }

        return cleaned;
    }

    private static string CleanJson(string content)
    {
        content = content.Trim();

        if (content.StartsWith("```json", StringComparison.OrdinalIgnoreCase))
        {
            content = content[7..];
        }

        if (content.StartsWith("```", StringComparison.Ordinal))
        {
            content = content[3..];
        }

        if (content.EndsWith("```", StringComparison.Ordinal))
        {
            content = content[..^3];
        }

        return content.Trim();
    }
}
{% endhighlight %}
{% endtabs %}

## Validate the response

Model output is untrusted input, so the sample validates the response before it reaches the chart. The validator rejects an undefined mode, a negative or non-finite `GroupTo`, a percentage above 100, and an angle above 360 degrees. A `null` `GroupTo` is valid because it removes the grouping.

{% tabs %}
{% highlight c# %}
using AIChartGrouping.Models;
using Syncfusion.Maui.Charts;

namespace AIChartGrouping.Services;

public sealed class GroupingResponseValidator
{
    public bool Validate(GroupingResponse response, out string errorMessage)
    {
        if (!Enum.IsDefined(response.GroupMode))
        {
            errorMessage = "The grouping response uses an unsupported GroupMode.";
            return false;
        }

        if (response.GroupTo is not { } groupTo)
        {
            errorMessage = string.Empty;
            return true;
        }

        if (double.IsNaN(groupTo) || double.IsInfinity(groupTo) || groupTo < 0)
        {
            errorMessage = "The grouping response must have a GroupTo of zero or more.";
            return false;
        }

        if (response.GroupMode == PieGroupMode.Percentage && groupTo > 100)
        {
            errorMessage = "A percentage GroupTo cannot be more than 100.";
            return false;
        }

        if (response.GroupMode == PieGroupMode.Angle && groupTo > 360)
        {
            errorMessage = "An angle GroupTo cannot be more than 360 degrees.";
            return false;
        }

        errorMessage = string.Empty;
        return true;
    }
}
{% endhighlight %}
{% endtabs %}

## Implement the ViewModel

The `CircularChartViewModel` owns the chart data, the user prompt, the status text, the busy state, and the `GroupMode` and `GroupTo` values that the series binds to.

`GroupTo` starts as `double.NaN`, which is the series default and means that no grouping is applied. When the AI service returns a `null` threshold, the ViewModel sets `GroupTo` back to `double.NaN` to remove the grouping.

{% tabs %}
{% highlight c# %}
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Globalization;
using AIChartGrouping.Models;
using AIChartGrouping.Services;
using Syncfusion.Maui.Charts;

namespace AIChartGrouping.ViewModels;

public class CircularChartViewModel : INotifyPropertyChanged
{
    public List<Brush> CustomBrushes { get; }

    private static readonly (string Category, double Value)[] DefaultProducts =
    [
        ("Laptop", 240),
        ("Smartphone", 260),
        ("Tablet", 210),
        ("Smartwatch", 85),
        ("Headphones", 75),
        ("Camera", 45),
        ("Speaker", 30),
        ("Monitor", 198),
        ("Keyboard", 15),
        ("Mouse", 11),
        ("Printer", 22),
        ("Router", 9)
    ];

    private readonly IGroupingExtractionService extractionService;
    private readonly GroupingResponseValidator validator;
    private CancellationTokenSource? generationCts;
    private ObservableCollection<CircularChartData> chartData = new();
    private string userPrompt = string.Empty;
    private bool isBusy;
    private string statusMessage = "Enter a prompt to regroup the chart.";
    private PieGroupMode groupMode = PieGroupMode.Value;
    private double groupTo = double.NaN;

    public CircularChartViewModel(IGroupingExtractionService extractionService, GroupingResponseValidator validator)
    {
        this.extractionService = extractionService;
        this.validator = validator;
        CustomBrushes =
        [
            new SolidColorBrush(Color.FromArgb("#EF3E23")),
            new SolidColorBrush(Color.FromArgb("#F47C20")),
            new SolidColorBrush(Color.FromArgb("#F5B126")),
            new SolidColorBrush(Color.FromArgb("#F9DE2A")),
            new SolidColorBrush(Color.FromArgb("#D9ED2B")),
            new SolidColorBrush(Color.FromArgb("#7ED321")),
            new SolidColorBrush(Color.FromArgb("#53A93F")),
            new SolidColorBrush(Color.FromArgb("#5EC97E")),
            new SolidColorBrush(Color.FromArgb("#67D0B1")),
            new SolidColorBrush(Color.FromArgb("#8DDDE6")),
            new SolidColorBrush(Color.FromArgb("#9FD1F8")),
            new SolidColorBrush(Color.FromArgb("#5C8AE6")),
            new SolidColorBrush(Color.FromArgb("#7D71E8")),
            new SolidColorBrush(Color.FromArgb("#9362DA")),
            new SolidColorBrush(Color.FromArgb("#B05AD6")),
            new SolidColorBrush(Color.FromArgb("#D54E9A"))
        ];
        LoadDefaultData();
    }

    public event PropertyChangedEventHandler? PropertyChanged;

    public ObservableCollection<CircularChartData> ChartData
    {
        get => chartData;
        set
        {
            if (chartData != value)
            {
                chartData = value;
                OnPropertyChanged();
            }
        }
    }

    public string UserPrompt
    {
        get => userPrompt;
        set
        {
            if (userPrompt != value)
            {
                userPrompt = value;
                OnPropertyChanged();
            }
        }
    }

    public bool IsBusy
    {
        get => isBusy;
        set
        {
            if (isBusy != value)
            {
                isBusy = value;
                OnPropertyChanged();
            }
        }
    }

    public string StatusMessage
    {
        get => statusMessage;
        set
        {
            if (statusMessage != value)
            {
                statusMessage = value;
                OnPropertyChanged();
            }
        }
    }

    public PieGroupMode GroupMode
    {
        get => groupMode;
        set
        {
            if (groupMode != value)
            {
                groupMode = value;
                OnPropertyChanged();
            }
        }
    }

    public double GroupTo
    {
        get => groupTo;
        set
        {
            if (!groupTo.Equals(value))
            {
                groupTo = value;
                OnPropertyChanged();
            }
        }
    }

    // GroupDataAsync is shown in the next section.

    private void LoadDefaultData()
    {
        ChartData = new ObservableCollection<CircularChartData>(
            DefaultProducts.Select(item => new CircularChartData
            {
                Category = item.Category,
                Value = item.Value
            }));
    }

    private void OnPropertyChanged([System.Runtime.CompilerServices.CallerMemberName] string? propertyName = null)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
{% endhighlight %}
{% endtabs %}

### GroupDataAsync

`GroupDataAsync()` trims the prompt, cancels any request that is still running, and calls the extraction service with the current chart data. If the validator accepts the response, the method assigns `GroupMode` and `GroupTo`, and the bound series regroups the slices. The method then reports the result in `StatusMessage`.

Each failure type maps to a short message, so the user sees a clear reason instead of a raw exception.

{% tabs %}
{% highlight c# %}
public async Task GroupDataAsync()
{
    var prompt = UserPrompt.Trim();
    if (string.IsNullOrWhiteSpace(prompt))
    {
        StatusMessage = "Please enter a prompt to update the chart.";
        return;
    }

    generationCts?.Cancel();
    generationCts?.Dispose();
    var cts = generationCts = new CancellationTokenSource();

    IsBusy = true;
    StatusMessage = "Processing prompt...";

    try
    {
        var grouping = await extractionService.ExtractAsync(prompt, ChartData, cts.Token);
        cts.Token.ThrowIfCancellationRequested();

        if (!validator.Validate(grouping, out var errorMessage))
        {
            StatusMessage = errorMessage;
            return;
        }

        // The series merges the small slices into "Others" based on these two values.
        GroupMode = grouping.GroupMode;
        GroupTo = grouping.GroupTo ?? double.NaN;

        StatusMessage = grouping.GroupTo is null
            ? "Grouping removed. All categories are displayed."
            : $"Chart updated: {grouping.GroupMode} grouping, GroupTo = {grouping.GroupTo.Value.ToString("0.##", CultureInfo.InvariantCulture)}.";
    }
    catch (OperationCanceledException)
    {
        StatusMessage = "Update canceled.";
    }
    catch (InvalidOperationException ex) when (ex.Message.Contains("Azure OpenAI credentials are not configured.", StringComparison.OrdinalIgnoreCase))
    {
        StatusMessage = "Azure OpenAI credentials are required to update the chart.";
    }
    catch (InvalidOperationException ex) when (ex.Message.StartsWith("Azure OpenAI request failed:", StringComparison.OrdinalIgnoreCase))
    {
        StatusMessage = "The AI request failed. Please try again.";
    }
    catch (InvalidOperationException ex) when (ex.Message.StartsWith("Azure OpenAI returned", StringComparison.OrdinalIgnoreCase))
    {
        StatusMessage = "Azure OpenAI returned a response that the app could not parse.";
    }
    catch (Exception)
    {
        StatusMessage = "Unable to update the chart right now. Please try again.";
    }
    finally
    {
        if (ReferenceEquals(generationCts, cts))
        {
            IsBusy = false;
            generationCts = null;
        }

        cts.Dispose();
    }
}
{% endhighlight %}
{% endtabs %}

## Register the services in MauiProgram.cs

The app uses dependency injection to register the grouping extraction service, the validator, the ViewModel, and the page.

{% tabs %}
{% highlight c# %}
builder.Services.AddSingleton<IGroupingExtractionService, AzureOpenAIGroupingExtractionService>();
builder.Services.AddSingleton<GroupingResponseValidator>();
builder.Services.AddSingleton<CircularChartViewModel>();
builder.Services.AddSingleton<MainPage>();
{% endhighlight %}
{% endtabs %}

## Build the page

The page has two sections:

- The top card contains the prompt entry, the **Update Chart** button, the status text, and four suggested prompts.
- The bottom card contains the doughnut chart, legend, and a busy overlay.

The following XAML and event handlers illustrate how to extend the existing implementation with suggestions and a flexible layout. They are proposed updates based on the original sample, not a transcription of the latest application source.

The series binds `GroupMode` and `GroupTo` to the ViewModel. When the ViewModel changes these values, the series regroups the slices without reloading the data.

{% tabs %}
{% highlight xaml %}
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:chart="clr-namespace:Syncfusion.Maui.Charts;assembly=Syncfusion.Maui.Charts"
             xmlns:buttons="clr-namespace:Syncfusion.Maui.Buttons;assembly=Syncfusion.Maui.Buttons"
             xmlns:busy="clr-namespace:Syncfusion.Maui.Core;assembly=Syncfusion.Maui.Core"
             x:Class="AIChartGrouping.MainPage">

    <Grid RowDefinitions="Auto,*" Padding="20" RowSpacing="16">
        <Border StrokeShape="RoundRectangle 20" MaximumWidthRequest="800" HorizontalOptions="Fill" BackgroundColor="White" Stroke="Transparent" Padding="18">
            <VerticalStackLayout Spacing="10">
                <Label Text="AI-Powered Circular Chart" FontSize="26" FontAttributes="Bold" TextColor="#111827" />
                <Grid ColumnDefinitions="*,Auto" ColumnSpacing="12">
                    <Entry x:Name="PromptEntry"
                           Grid.Column="0"
                           Placeholder="Enter a prompt to regroup the chart"
                           ClearButtonVisibility="WhileEditing"
                           Text="{Binding UserPrompt, Mode=TwoWay}" />
                    <buttons:SfButton Grid.Column="1"
                                      Text="Update Chart"
                                      Clicked="OnGroupChartClicked"
                                      BackgroundColor="#6042A6"
                                      TextColor="White" />
                </Grid>
                <Label Text="{Binding StatusMessage}" FontSize="13" TextColor="#4B5563" LineBreakMode="WordWrap" />
                <Label Text="Try a suggestion" FontSize="13" />
                <FlexLayout Wrap="Wrap" Direction="Row" AlignItems="Center">
                    <Button Text="Group values below 25" CommandParameter="Group values below 25" Clicked="OnSuggestionClicked" Margin="0,0,8,8" />
                    <Button Text="Group values below 50" CommandParameter="Group values below 50" Clicked="OnSuggestionClicked" Margin="0,0,8,8" />
                    <Button Text="Group values below 100" CommandParameter="Group values below 100" Clicked="OnSuggestionClicked" Margin="0,0,8,8" />
                    <Button Text="Remove grouping" CommandParameter="Remove grouping" Clicked="OnSuggestionClicked" Margin="0,0,8,8" />
                </FlexLayout>
            </VerticalStackLayout>
        </Border>

        <Border Grid.Row="1" HorizontalOptions="Fill" MaximumWidthRequest="800" StrokeShape="RoundRectangle 20" BackgroundColor="White" Stroke="Transparent" Padding="22">
            <Grid>
                <chart:SfCircularChart x:Name="CircularChart" HorizontalOptions="Fill" BackgroundColor="Transparent">
                    <chart:SfCircularChart.Title>
                        <Label Text="Product Availability Overview by Category"
                               HorizontalOptions="Center"
                               FontSize="18"
                               FontAttributes="Bold"
                               TextColor="#111827" />
                    </chart:SfCircularChart.Title>
                    <chart:SfCircularChart.Legend>
                        <chart:ChartLegend ToggleSeriesVisibility="True"
                                           Placement="{OnPlatform Default=Right, Android=Bottom, iOS=Bottom}" />
                    </chart:SfCircularChart.Legend>
                    <chart:SfCircularChart.Series>
                        <chart:DoughnutSeries ItemsSource="{Binding ChartData}"
                                              XBindingPath="Category"
                                              YBindingPath="Value"
                                              ExplodeAll="True"
                                              PaletteBrushes="{Binding CustomBrushes}"
                                              Radius="0.82"
                                              InnerRadius="0.3"
                                              EnableTooltip="True"
                                              GroupMode="{Binding GroupMode}"
                                              GroupTo="{Binding GroupTo}">
                            <chart:DoughnutSeries.DataLabelSettings>
                                <chart:CircularDataLabelSettings LabelPosition="Outside" UseSeriesPalette="False" />
                            </chart:DoughnutSeries.DataLabelSettings>
                        </chart:DoughnutSeries>
                    </chart:SfCircularChart.Series>
                </chart:SfCircularChart>

                <Grid x:Name="BusyOverlay" BackgroundColor="#66FFFFFF" IsVisible="{Binding IsBusy}">
                    <busy:SfBusyIndicator IsRunning="True"
                                          AnimationType="DoubleCircle"
                                          HorizontalOptions="Center"
                                          VerticalOptions="Center" />
                </Grid>
            </Grid>
        </Border>
    </Grid>
</ContentPage>
{% endhighlight %}
{% endtabs %}

The prompt is bound to `UserPrompt`. The Update Chart handler starts the grouping request. In this illustrative implementation, selecting a suggestion fills the prompt and submits it immediately. The legend is placed on the right by default and below the chart on Android and iOS. The wrapping suggestion layout and flexible card widths avoid the original fixed chart width.

{% tabs %}
{% highlight c# %}
public partial class MainPage : ContentPage
{
    private readonly CircularChartViewModel viewModel;

    public MainPage(CircularChartViewModel viewModel)
    {
        InitializeComponent();
        this.viewModel = viewModel;
        BindingContext = viewModel;
    }

    private async void OnGroupChartClicked(object? sender, EventArgs e)
    {
        await viewModel.GroupDataAsync();
    }

    private async void OnSuggestionClicked(object? sender, EventArgs e)
    {
        if (sender is Button button && button.CommandParameter is string prompt)
        {
            viewModel.UserPrompt = prompt;
            await viewModel.GroupDataAsync();
        }
    }
}
{% endhighlight %}
{% endtabs %}

## Try sample prompts

The following prompts show how the model picks a mode and a threshold for the default data.

| Prompt | Mode | GroupTo | Result |
|--------|------|---------|--------|
| Group values below 25 | `Value` | 25 | Slices with a value of 25 or less merge into `Others`. |
| Group values below 50 | `Value` | 50 | Slices with a value of 50 or less merge into `Others`. |
| Group values below 100 | `Value` | 100 | Slices with a value of 100 or less merge into `Others`. |
| Merge slices below 5 percent | `Percentage` | 5 | Slices with a share of 5 percent or less merge into `Others`. |
| Keep the top 5 products | `Value` | The 6th largest value | Only the five largest slices stay separate. |
| Remove the grouping | Not applicable | `null` | All slices show individually. |

The series uses an inclusive threshold. Ranking requests may retain fewer than the requested number of separate slices when values are tied at the threshold.

## Output

The demonstration shows the updated prompt area, four suggested prompts, status feedback, and the product availability doughnut chart. Users can group smaller slices into `Others` and remove grouping to restore all individual categories.

![AI-powered circular chart grouping demonstration](Ai-Solutions/ai-circular-chart-grouping.gif)

## See Also

- [AI solution prerequisites](https://help.syncfusion.com/maui/smartaisolutions/prerequisites)
- [.NET MAUI Circular Chart getting started](https://help.syncfusion.com/maui/circular-charts/getting-started)
- [Grouping Data Points in .NET MAUI Circular Chart](https://help.syncfusion.com/maui/circular-charts/GroupTo)