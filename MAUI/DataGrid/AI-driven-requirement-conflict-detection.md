---
layout: post
title: AI-Powered Requirement Conflict Detection in .NET MAUI DataGrid | Syncfusion®
description: Learn how to detect contradictory requirements with Azure OpenAI and review the conflict pairs in the Syncfusion® .NET MAUI DataGrid.
platform: maui
control: SfDataGrid
documentation: ug
---

# AI-Powered Requirement Conflict Detection in .NET MAUI DataGrid

This article demonstrates how to combine Azure OpenAI with the Syncfusion® [.NET MAUI DataGrid](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataGrid.SfDataGrid.html) to find contradictory requirements. The app imports requirements from an Excel or CSV file, asks the model to find pairs that contradict each other, and shows only the conflicting pairs in the grid.

The sample uses the Azure OpenAI .NET SDK, dependency injection (DI), and a ViewModel that owns the imported requirements, the analysis state, and the errors. The page binds the DataGrid to the conflict pairs and opens a pair when the user taps a row.

## Integrating Azure OpenAI with the .NET MAUI App

Before implementing conflict detection, complete the shared [AI solution prerequisites](/maui/SmartAISolutions/Prerequisites) to configure Azure OpenAI and your .NET MAUI application. Also complete the [DataGrid getting started](https://help.syncfusion.com/maui/datagrid/getting-started) steps.

## Implementing AI-Powered Requirement Conflict Detection

**Step 1: Install the required packages**

The sample uses `Syncfusion.Maui.DataGrid` for the grid and `Azure.AI.OpenAI` to connect to Azure OpenAI. Install the Azure OpenAI SDK version used by the sample:

{% tabs %}
{% highlight powershell %}
Install-Package Azure.AI.OpenAI -Version 2.1.0
{% endhighlight %}
{% highlight bash %}
dotnet add package Azure.AI.OpenAI --version 2.1.0
{% endhighlight %}
{% endtabs %}

**Step 2: Define the requirement and conflict models**

A requirement has an ID and a text. A conflict result links two requirement IDs and carries the explanation and suggested resolution from the model.

{% tabs %}
{% highlight c# %}
namespace ConflictDetector.Models;

public sealed class Requirement
{
    public string Id { get; set; } = string.Empty;
    public string RequirementText { get; set; } = string.Empty;
}

public sealed class ConflictResult
{
    public string RequirementId { get; set; } = string.Empty;
    public string ConflictingRequirementId { get; set; } = string.Empty;
    public string Status { get; set; } = "Conflict";
    public string Explanation { get; set; } = string.Empty;
    public string SuggestedResolution { get; set; } = string.Empty;
}
{% endhighlight %}
{% endtabs %}

**Step 3: Define the AI service contract**

The ViewModel depends on an interface so that the analyzer can be replaced with a test implementation.

{% tabs %}
{% highlight c# %}
namespace ConflictDetector.Services;

public interface IConflictAnalyzer
{
    Task<IReadOnlyList<ConflictResult>> AnalyzeAsync(
        IReadOnlyList<Requirement> requirements,
        CancellationToken cancellationToken = default);
}
{% endhighlight %}
{% endtabs %}

**Step 4: Create the Azure OpenAI analyzer**

The analyzer uses `AzureOpenAIClient` and `ChatClient` from `Azure.AI.OpenAI`. Set the endpoint, API key, and deployment name through the environment variables `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_KEY`, and `AZURE_OPENAI_DEPLOYMENT`. Do not hard-code the API key in source code.

The system prompt limits the model to finding contradictions and asks for a JSON object. `Temperature` is set to `0` so that the results are repeatable.

{% tabs %}
{% highlight c# %}
using System.ClientModel;
using Azure;
using Azure.AI.OpenAI;
using ConflictDetector.Models;
using OpenAI.Chat;

namespace ConflictDetector.Services;

public sealed class AzureOpenAIConflictAnalyzer : IConflictAnalyzer
{
    private readonly AzureOpenAISettings _settings;

    public AzureOpenAIConflictAnalyzer() : this(AzureOpenAISettings.Load()) { }

    public AzureOpenAIConflictAnalyzer(AzureOpenAISettings settings) => _settings = settings;

    private const int CandidateThreshold = 40;

    public async Task<IReadOnlyList<ConflictResult>> AnalyzeAsync(
        IReadOnlyList<Requirement> requirements,
        CancellationToken cancellationToken = default)
    {
        if (!_settings.IsConfigured)
            throw new InvalidOperationException(
                $"Azure OpenAI is not configured. Set {AzureOpenAISettings.EndpointVariable}, {AzureOpenAISettings.ApiKeyVariable} and {AzureOpenAISettings.DeploymentVariable}, or edit AzureOpenAISettings.Direct.");

        var ids = requirements.Select(r => r.Id).ToArray();
        if (requirements.Count <= CandidateThreshold)
        {
            var json = await CompleteAsync(ConflictPromptBuilder.BuildUserMessage(requirements), cancellationToken);
            return ConflictResultNormalizer.Parse(json, ids);
        }

        var candidateJson = await CompleteAsync(
            "This is a large set. Identify potentially conflicting requirement pairs only. "
            + "Return the same JSON conflicts array. A later step will validate the pairs.\n"
            + ConflictPromptBuilder.BuildUserMessage(requirements),
            cancellationToken);
        var candidates = ConflictResultNormalizer.Parse(candidateJson, ids);
        if (candidates.Count == 0)
            return candidates;

        var subsetIds = candidates
            .SelectMany(c => new[] { c.RequirementId, c.ConflictingRequirementId })
            .ToHashSet(StringComparer.OrdinalIgnoreCase);
        var subset = requirements.Where(r => subsetIds.Contains(r.Id)).ToList();
        var validated = await CompleteAsync(
            "Validate only genuine contradictions in this candidate set. Drop pairs that do not conflict.\n"
            + ConflictPromptBuilder.BuildUserMessage(subset),
            cancellationToken);
        return ConflictResultNormalizer.Parse(validated, ids);
    }

    private async Task<string> CompleteAsync(string userMessage, CancellationToken cancellationToken)
    {
        var client = new AzureOpenAIClient(new Uri(_settings.Endpoint), new AzureKeyCredential(_settings.ApiKey));
        var chat = client.GetChatClient(_settings.Deployment);
        var messages = new List<ChatMessage>
        {
            new SystemChatMessage(ConflictPromptBuilder.SystemPrompt),
            new UserChatMessage(userMessage)
        };

        var options = new ChatCompletionOptions
        {
            Temperature = 0f,
            ResponseFormat = ChatResponseFormat.CreateJsonObjectFormat()
        };

        ChatCompletion completion = await chat.CompleteChatAsync(messages, options, cancellationToken);
        return string.Concat(completion.Content.Select(p => p.Text ?? ""));
    }
}
{% endhighlight %}
{% endtabs %}

The sample also includes `AzureOpenAISettings`, which reads the three environment variables, and `ConflictPromptBuilder`, which holds the system prompt. The complete files are in the sample repository linked at the end of this article.

**Step 5: Parse the model response**

The model must return JSON in the shape `{"conflicts":[{"requirementA":"R001","requirementB":"R015",...}]}`. The normalizer treats a response that is not valid JSON as a failure. It also drops any pair that refers to an ID outside the imported set, and it stores each pair once, so `R001`/`R015` and `R015`/`R001` count as one conflict. A response of `{"conflicts":[]}` means the analysis succeeded and found no conflicts.

**Step 6: Create the conflict ViewModel**

The ViewModel receives the analyzer through its constructor. The **Detect Conflicts** command runs the analysis on the imported requirements and publishes the conflict pairs to the grid. The command is enabled only when at least two requirements are loaded.

{% tabs %}
{% highlight c# %}
public bool CanDetect => !IsBusy && TotalRequirements >= 2;

[RelayCommand(CanExecute = nameof(CanDetect))]
private async Task DetectConflictsAsync()
{
    try
    {
        IsBusy = true;
        StatusMessage = "Detecting conflicts…";
        var results = await _analyzer.AnalyzeAsync(_repository.GetAll());
        _repository.ReplaceConflicts(results);
        PublishPairs(results);
        StatusMessage = results.Count == 0
            ? "Analysis complete. No conflicts found."
            : $"Analysis complete. {results.Count} conflict pair(s).";
    }
    catch (Exception ex)
    {
        StatusMessage = ex.Message;
    }
    finally
    {
        IsBusy = false;
    }
}
{% endhighlight %}
{% endtabs %}

If the model call fails, the imported requirements stay loaded, so the user can run the analysis again.

**Step 7: Register the services, ViewModel, and page**

Register the analyzer, repository, ViewModel, and page in `MauiProgram.cs`. The app resolves the page through DI, and the page assigns the injected ViewModel as its `BindingContext`.

{% tabs %}
{% highlight c# %}
builder.Services.AddSingleton<IRequirementRepository, InMemoryRequirementRepository>();
builder.Services.AddSingleton<IConflictAnalyzer, AzureOpenAIConflictAnalyzer>();
builder.Services.AddSingleton<ConflictDetectorViewModel>();
builder.Services.AddSingleton<MainPage>();
{% endhighlight %}
{% endtabs %}

**Step 8: Build the conflict DataGrid**

Bind an `SfDataGrid` to the conflict pairs. Each row shows Req A, Req B, Status, and Explanation. The row background is red to mark conflicts.

{% tabs %}
{% highlight xaml %}
<syncfusion:SfDataGrid ItemsSource="{Binding VisiblePairs}"
                       AutoGenerateColumnsMode="None"
                       SelectionMode="Single"
                       ColumnWidthMode="Fill"
                       CellTapped="OnConflictCellTapped">
    <syncfusion:SfDataGrid.DefaultStyle>
        <syncfusion:DataGridStyle RowBackground="#FEE2E2" />
    </syncfusion:SfDataGrid.DefaultStyle>
    <syncfusion:SfDataGrid.Columns>
        <syncfusion:DataGridTextColumn MappingName="ReqA" HeaderText="Req A" Width="110" />
        <syncfusion:DataGridTextColumn MappingName="ReqB" HeaderText="Req B" Width="110" />
        <syncfusion:DataGridTextColumn MappingName="Status" HeaderText="Status" Width="120" />
        <syncfusion:DataGridTextColumn MappingName="Explanation" HeaderText="Explanation" />
    </syncfusion:SfDataGrid.Columns>
</syncfusion:SfDataGrid>
{% endhighlight %}
{% endtabs %}

The code-behind handler opens the conflict details for the tapped row:

{% tabs %}
{% highlight c# %}
private void OnConflictCellTapped(object? sender, DataGridCellTappedEventArgs e)
{
    if (BindingContext is ConflictDetectorViewModel viewModel && e.RowData is ConflictPairRow row)
        viewModel.SelectPairCommand.Execute(row);
}
{% endhighlight %}
{% endtabs %}

## How It Works

For up to 40 requirements, the app sends the full set to the model in one request. For a larger set, the model first lists candidate pairs, and a second request validates only the requirements in those pairs. The model reports only contradictions, opposing business rules, and mutually exclusive requirements. The app stores the pairs in memory for the current session and shows only those pairs in the grid. Requirements with no conflict do not appear in the output.

Each row shows the two requirement IDs, the status, and the explanation. Tap a row to see the original text of both requirements, the explanation, and the suggested resolution. The sample also includes search, import from `.xlsx` and `.csv` files, and export to Excel or PDF.

## Output

After a successful analysis, the grid lists each conflict pair. A requirement that conflicts with two other requirements appears in two rows.

You can find the complete sample in the [MAUI AI use-case demos repository](https://github.com/syncfusion/maui-ai-usecase-demos/tree/conflict/AI%20Solutions/DataGrid/ConflictDetector/ConflictDetector).

## See Also

- [AI solution prerequisites](/maui/SmartAISolutions/Prerequisites)
- [DataGrid getting started](https://help.syncfusion.com/maui/datagrid/getting-started)
- [Sorting](https://help.syncfusion.com/maui/datagrid/sorting)
- [Filtering](https://help.syncfusion.com/maui/datagrid/filtering)
- [Azure OpenAI overview](https://azure.microsoft.com/en-us/products/ai-foundry/models/openai#ProductOverview)
