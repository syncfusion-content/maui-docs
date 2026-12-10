---
layout: post
title: AI-Driven Requirement Conflict Detection in .NET MAUI DataGrid | Syncfusion®
description: Learn how to detect contradictory requirements in a .NET MAUI DataGrid with Azure OpenAI, and review conflict pairs, details, and exported reports.
platform: maui
control: SfDataGrid
documentation: ug
appliesto: UI Component Suite, Grid SDK
---

# AI-Driven Requirement Conflict Detection in .NET MAUI DataGrid

This article shows how to build a requirement conflict detector with the Syncfusion® [.NET MAUI DataGrid](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataGrid.SfDataGrid.html) and Azure OpenAI. The app imports a set of requirements from an Excel or CSV file, asks the AI model to find requirements that contradict each other, and shows only the conflicting pairs in the grid. Users can filter and search the pairs, open a pair for full detail, and export the results to Excel or PDF.

The sample is a complete project named `ConflictDetector`. It uses the MVVM pattern with CommunityToolkit.Mvvm, and it keeps all imported requirements and results in memory for the current session. The app does not use a database.

## Integrating Azure OpenAI with the .NET MAUI App

Before you implement the conflict analysis, complete the shared [AI solution prerequisites](/maui/SmartAISolutions/Prerequisites) to configure Azure OpenAI and your .NET MAUI application. Also complete the [DataGrid getting started](https://help.syncfusion.com/maui/datagrid/getting-started) steps.

The sample reads the Azure OpenAI endpoint, API key, and deployment name from environment variables. Set these variables on your development machine before you run the app:

| Environment variable | Value |
| --- | --- |
| `AZURE_OPENAI_ENDPOINT` | The endpoint of your Azure OpenAI resource, for example `https://your-resource.openai.azure.com` |
| `AZURE_OPENAI_API_KEY` | An API key from the same Azure OpenAI resource as the endpoint |
| `AZURE_OPENAI_DEPLOYMENT` | The name of a chat model deployment, for example a GPT-4o deployment |

Environment variables take precedence over the values in `AzureOpenAISettings.Direct`. Do not commit a real API key to source control.

## Implementing the Conflict Detector

The implementation follows the same flow as the sample: install the packages, define the requirement model and the AI service, bind the DataGrid, run the analysis, and review the results.

### Step 1: Install the required packages

The sample uses `Syncfusion.Maui.DataGrid` for the grid, `Syncfusion.XlsIO.Net.Core` and `Syncfusion.Pdf.Net.Core` for the exports, `CsvHelper` for CSV import, and `Azure.AI.OpenAI` for the Azure OpenAI integration. Install the Azure OpenAI SDK version used by the sample:

{% tabs %}
{% highlight powershell %}
Install-Package Azure.AI.OpenAI -Version 2.1.0
{% endhighlight %}
{% highlight bash %}
dotnet add package Azure.AI.OpenAI --version 2.1.0
{% endhighlight %}
{% endtabs %}

### Step 2: Define the requirement and result models

A requirement has an ID and a text. A conflict result links two requirement IDs and carries the explanation and the suggested resolution that the AI model returns.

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

### Step 3: Create the Azure OpenAI analyzer

The analyzer sends the requirements to the chat model with a system prompt that limits the task to finding contradictions. The request sets `Temperature` to `0` and asks for a JSON object response. The analyzer parses the JSON into conflict pairs. A response that is not valid JSON is treated as a failure.

{% tabs %}
{% highlight c# %}

using System.ClientModel;
using Azure;
using Azure.AI.OpenAI;
using OpenAI.Chat;

public sealed class AzureOpenAIConflictAnalyzer
{
    private readonly string _endpoint;
    private readonly string _apiKey;
    private readonly string _deployment;

    public AzureOpenAIConflictAnalyzer(string endpoint, string apiKey, string deployment)
    {
        _endpoint = endpoint;
        _apiKey = apiKey;
        _deployment = deployment;
    }

    private async Task<string> CompleteAsync(string userMessage, CancellationToken cancellationToken)
    {
        var client = new AzureOpenAIClient(new Uri(_endpoint), new AzureKeyCredential(_apiKey));
        var chat = client.GetChatClient(_deployment);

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

The system prompt tells the model to report only contradictions, opposing business rules, and mutually exclusive requirements. It also defines the JSON shape that the parser expects:

{% tabs %}
{% highlight json %}

{
  "conflicts": [
    {
      "requirementA": "R001",
      "requirementB": "R015",
      "status": "Conflict",
      "explanation": "Guest access to reports contradicts the rule that authentication is required.",
      "suggestedResolution": "Decide whether guest users can view reports, and update one of the two requirements."
    }
  ]
}

{% endhighlight %}
{% endtabs %}

If the model returns `{"conflicts":[]}`, the run succeeds with zero conflicts.

### Step 4: Handle large requirement sets

For up to 40 requirements, the analyzer sends the full set in one request. For larger sets, it first asks the model for candidate pairs. It then sends only the requirements in those candidate pairs for a second validation pass. The result has the same conflict-pair shape in both paths.

{% tabs %}
{% highlight c# %}

private const int CandidateThreshold = 40;

public async Task<IReadOnlyList<ConflictResult>> AnalyzeAsync(
    IReadOnlyList<Requirement> requirements,
    CancellationToken cancellationToken = default)
{
    var ids = requirements.Select(r => r.Id).ToArray();
    if (requirements.Count <= CandidateThreshold)
    {
        var json = await CompleteAsync(ConflictPromptBuilder.BuildUserMessage(requirements), cancellationToken);
        return ConflictResultNormalizer.Parse(json, ids);
    }

    var candidateJson = await CompleteAsync(BuildCandidatePrompt(requirements), cancellationToken);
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

{% endhighlight %}
{% endtabs %}

The normalizer drops any pair that refers to an ID outside the imported set. It also stores each pair once, so `R001` against `R015` and `R015` against `R001` count as one conflict.

### Step 5: Bind the DataGrid to the conflict pairs

The page shows one DataGrid for the imported requirements and one DataGrid for the conflict pairs. Before analysis, the app shows the imported requirements so that users can confirm the data. After a successful analysis, the app shows only the conflict pairs. Each row has the columns Req A, Req B, Status, and Explanation. Every row in the conflict grid has the status `Conflict`, and the grid uses a red row background to mark conflicts.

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

The code-behind handler passes the tapped row to the ViewModel, which opens the conflict details:

{% tabs %}
{% highlight c# %}

private void OnConflictCellTapped(object? sender, DataGridCellTappedEventArgs e)
{
    if (BindingContext is ConflictDetectorViewModel viewModel && e.RowData is ConflictPairRow row)
        viewModel.SelectPairCommand.Execute(row);
}

{% endhighlight %}
{% endtabs %}

### Step 6: Run the analysis from the ViewModel

The ViewModel owns the imported requirements, the analysis state, and the commands. The **Detect Conflicts** command is enabled only when at least two requirements are loaded. While the analysis runs, the ViewModel sets a busy state. If the call fails, the imported requirements stay loaded, so the user can retry.

{% tabs %}
{% highlight c# %}

[RelayCommand(CanExecute = nameof(CanDetect))]
private async Task DetectConflictsAsync()
{
    try
    {
        IsBusy = true;
        AnalysisState = AnalysisState.Running;
        StatusMessage = "Detecting conflicts…";
        var results = await _analyzer.AnalyzeAsync(_repository.GetAll());
        _repository.ReplaceConflicts(results);
        AnalysisState = AnalysisState.Succeeded;
        RequirementsReviewed = TotalRequirements;
        PublishPairs(results);
        StatusMessage = results.Count == 0
            ? "Analysis complete. No conflicts found."
            : $"Analysis complete. {results.Count} conflict pair(s).";
    }
    catch (Exception ex)
    {
        AnalysisState = AnalysisState.Failed;
        StatusMessage = ex.Message;
    }
    finally
    {
        IsBusy = false;
    }
}

{% endhighlight %}
{% endtabs %}

### Step 7: Import requirements

The **Import** command accepts `.xlsx` and `.csv` files. The file must have the columns **Requirement ID** and **Requirement Text**. The header match is case-insensitive, and extra columns are ignored. Rows with a blank ID or blank text are skipped. When an ID appears more than once in a file, the first row wins. A successful import replaces the current requirement set and clears the previous results.

The sample also includes a **Load sample** command that loads a built-in set of requirements. Use it to try the app without a file.

### Step 8: Filter, search, and open a conflict

The search box filters the conflict pairs by requirement ID, requirement text, and explanation. Tap a row to open the conflict details. The details panel shows:

- Requirement A: ID and original text
- Requirement B: ID and original text
- AI explanation
- Suggested resolution

### Step 9: Export the report

**Export Report** is enabled after a successful analysis. The user chooses PDF or Excel, and the app saves the report to the Downloads folder. After the save, the app asks whether to open the file. Both formats include each conflict pair with the requirement IDs and texts, the explanation, and the suggested resolution.

## Limitations

- The AI model decides which requirements conflict. Review each result before you act on it.
- Results and imported requirements exist only in memory. Closing the app clears them.
- Analysis depends on the Azure OpenAI deployment and network connection. A failed call shows the error message in the status bar.

## See Also

- [Syncfusion® Essential Studio® for .NET MAUI](https://help.syncfusion.com/maui/introduction/overview)

- [Syncfusion® Licensing in .NET MAUI](https://help.syncfusion.com/maui/licensing/overview)

- [Essential Studio UI Kit for .NET MAUI](https://help.syncfusion.com/maui/uikit/overview)
