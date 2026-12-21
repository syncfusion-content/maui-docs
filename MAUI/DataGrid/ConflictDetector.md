---
layout: post
title: AI-Powered Requirement Conflict Detection in .NET MAUI DataGrid | Syncfusion®
description: Learn how to find contradictory requirements with Azure OpenAI and review the conflicting pairs in the Syncfusion® .NET MAUI DataGrid.
platform: maui
control: SfDataGrid
documentation: ug
---

# AI-Powered Requirement Conflict Detection in .NET MAUI DataGrid

This article demonstrates how to combine Azure OpenAI with the Syncfusion® [.NET MAUI DataGrid](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataGrid.SfDataGrid.html) to find contradictory requirements in a requirement set. The user loads requirements from an Excel or CSV file, or from built-in sample data. The app sends the whole set to a chat model in one analysis, and then shows only the conflicting pairs in the grid. Each pair includes an AI explanation and a suggested resolution. For example, the app flags a conflict between "Guest users can access reports" (R001) and "Authentication is required for all reports" (R015), because both rules cannot be enforced at the same time.

The sample uses the Azure OpenAI .NET SDK, dependency injection (DI), and a ViewModel that owns the import, analysis, search, and export state. The page hosts the requirement and conflict grids, the details popup, and the export popup, and delegates each action to the ViewModel.

## Integrating Azure OpenAI with the .NET MAUI App

Before implementing conflict detection, complete the shared [AI solution prerequisites](/maui/SmartAISolutions/Prerequisites) to configure Azure OpenAI and your .NET MAUI application. Also complete the [DataGrid getting started](https://help.syncfusion.com/maui/datagrid/getting-started) steps. Register a Syncfusion license key in your app before you run it. For the registration steps, see [how to register a license in an application](/maui/Licensing/how-to-register-in-an-application).

## Implementing AI-Powered Conflict Detection

**Step 1: Install the required packages**

The sample uses `Syncfusion.Maui.DataGrid` for the requirement and conflict grids, `Syncfusion.Maui.Popup` for the details and export popups, and `Syncfusion.Maui.Buttons` for the action buttons. It uses `Azure.AI.OpenAI` to connect to Azure OpenAI, `CsvHelper` to read CSV files, `Syncfusion.XlsIO.Net.Core` and `Syncfusion.Pdf.Net.Core` to write Excel and PDF reports, and `CommunityToolkit.Mvvm` for the ViewModel commands. Install the Azure OpenAI SDK version used by the sample:

{% tabs %}
{% highlight powershell %}
Install-Package Azure.AI.OpenAI -Version 2.1.0
Install-Package CsvHelper -Version 33.0.1
Install-Package CommunityToolkit.Mvvm -Version 8.4.2
{% endhighlight %}
{% highlight bash %}
dotnet add package Azure.AI.OpenAI --version 2.1.0
dotnet add package CsvHelper --version 33.0.1
dotnet add package CommunityToolkit.Mvvm --version 8.4.2
{% endhighlight %}
{% endtabs %}

**Step 2: Define the analyzer contract**

The ViewModel depends on an interface, so the Azure OpenAI call can be replaced with a test implementation.

{% tabs %}
{% highlight c# %}
using ConflictDetector.Models;

namespace ConflictDetector.Services;

public interface IConflictAnalyzer
{
    Task<IReadOnlyList<ConflictResult>> AnalyzeAsync(
        IReadOnlyList<Requirement> requirements,
        CancellationToken cancellationToken = default);
}
{% endhighlight %}
{% endtabs %}

**Step 3: Create the Azure OpenAI analyzer**

`AzureOpenAIConflictAnalyzer` reads the endpoint, API key, and deployment name from environment variables each time it runs. It sets `Temperature` to `0` for repeatable results and requests a JSON object response. The analyzer uses the two-pass flow described in Step 4 when the set has more than 40 requirements.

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
    private const int CandidateThreshold = 40;

    private string Endpoint => Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT") ?? string.Empty;
    private string ApiKey => Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY") ?? string.Empty;
    private string DeploymentName => Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT_NAME") ?? string.Empty;

    private async Task<string> CompleteAsync(string userMessage, CancellationToken cancellationToken)
    {
        var client = new AzureOpenAIClient(new Uri(Endpoint), new AzureKeyCredential(ApiKey));
        var chat = client.GetChatClient(DeploymentName);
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

        ChatCompletion completion;
        try
        {
            completion = await chat.CompleteChatAsync(messages, options, cancellationToken);
        }
        catch (ClientResultException ex) when (ex.Status == 401)
        {
            throw new InvalidOperationException(
                "Azure OpenAI returned 401. The API key must belong to the same resource as the endpoint.", ex);
        }
        catch (ClientResultException ex) when (ex.Status == 404)
        {
            throw new InvalidOperationException(
                $"Azure OpenAI returned 404. Deployment '{DeploymentName}' was not found on this resource.", ex);
        }

        var json = string.Concat(completion.Content.Select(p => p.Text ?? ""));
        if (string.IsNullOrWhiteSpace(json))
            throw new InvalidOperationException("Azure OpenAI returned an empty response.");
        return json;
    }
}
{% endhighlight %}
{% endtabs %}

N> Do not store a production API key in source code. The sample reads its values from environment variables. Because the app calls Azure OpenAI directly, any key stored in the app can be extracted. For production apps, call the model through a secured back-end service and keep the key on the server.

**Step 4: Define the prompt, the response format, and the two-pass flow**

`ConflictPromptBuilder` provides the system prompt. The prompt asks the model to report only contradictions, opposing business rules, and mutually exclusive requirements. It asks for JSON with a `conflicts` array, uses only IDs from the input set, and reports each pair once:

{% tabs %}
{% highlight json %}
{
  "conflicts": [
    {
      "requirementA": "<ID>",
      "requirementB": "<ID>",
      "status": "Conflict",
      "explanation": "<business language, no implementation design>",
      "suggestedResolution": "<stakeholder action, not code>"
    }
  ]
}
{% endhighlight %}
{% endtabs %}

When the set has more than 40 requirements, the analyzer runs two passes. The first pass asks for candidate pairs. The second pass sends only the requirements that appear in those pairs and asks the model to validate them. This keeps each request small and removes pairs that do not truly conflict.

{% tabs %}
{% highlight c# %}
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
{% endhighlight %}
{% endtabs %}

The prompt guides the model, but it cannot guarantee complete or correct results. Review every reported conflict before you act on it.

**Step 5: Create the models**

`Requirement` holds one imported requirement. `ConflictResult` is the parsed model response, and `ConflictPairRow` is the row that the conflict grid displays. `ConflictPairRow` also carries the requirement texts, so the details popup can show both requirements without another lookup.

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

public sealed class ConflictPairRow
{
    public string ReqA { get; init; } = string.Empty;
    public string ReqB { get; init; } = string.Empty;
    public string Status { get; init; } = "Conflict";
    public string Explanation { get; init; } = string.Empty;
    public string SuggestedResolution { get; init; } = string.Empty;
    public string ReqAText { get; init; } = string.Empty;
    public string ReqBText { get; init; } = string.Empty;
}
{% endhighlight %}
{% endtabs %}

**Step 6: Validate the model response**

`ConflictResultNormalizer.Parse` converts the JSON into `ConflictResult` items. It rejects a response that is not valid JSON or that lacks a `conflicts` array. It then keeps only pairs that meet these rules:

- Both IDs exist in the imported set.
- The two IDs are different.
- The same pair does not appear twice. The check ignores the order of the two IDs.

The normalizer drops any other entry, so the grid never shows a requirement that the user did not import.

**Step 7: Implement the ViewModel**

`ConflictDetectorViewModel` receives the repository, the analyzer, and the exporter through DI. The `DetectConflictsAsync` command sets the busy state, calls the analyzer, and publishes the pairs. It also updates the summary counts and the status message.

{% tabs %}
{% highlight c# %}
[RelayCommand(CanExecute = nameof(CanDetect))]
private async Task DetectConflictsAsync()
{
    if (TotalRequirements < 2)
    {
        StatusMessage = "Import at least two requirements before detecting conflicts.";
        return;
    }

    try
    {
        IsBusy = true;
        IsDetecting = true;
        AnalysisState = AnalysisState.Running;
        LastError = string.Empty;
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
        LastError = ex.Message;
        StatusMessage = ex.Message;
    }
    finally
    {
        IsDetecting = false;
        IsBusy = false;
    }
}
{% endhighlight %}
{% endtabs %}

`CanDetect` returns `true` when the set has at least two requirements and no operation is running. The search box filters the conflict pairs by requirement ID, requirement text, or explanation. Search does not change the stored results.

**Step 8: Build the conflict grid**

Before detection, the page shows the imported requirements in a DataGrid. After detection, the page replaces that grid with the conflict grid. The conflict grid shows four columns: **Requirement A**, **Requirement B**, **Status**, and **Explanation**. The explanation wraps inside each row.

{% tabs %}
{% highlight xaml %}
<syncfusion:SfDataGrid x:Name="ConflictGrid"
                       ItemsSource="{Binding VisiblePairs}"
                       IsVisible="{Binding ShowConflicts}"
                       AutoGenerateColumnsMode="None"
                       SelectionMode="Single"
                       ColumnWidthMode="Fill">
    <syncfusion:SfDataGrid.DefaultStyle>
        <syncfusion:DataGridStyle HeaderRowBackground="#F8FAFC" />
    </syncfusion:SfDataGrid.DefaultStyle>
    <syncfusion:SfDataGrid.Columns>
        <syncfusion:DataGridTextColumn MappingName="ReqA" HeaderText="Requirement A" Width="130" />
        <syncfusion:DataGridTextColumn MappingName="ReqB" HeaderText="Requirement B" Width="130" />
        <syncfusion:DataGridTextColumn MappingName="Status" HeaderText="Status" Width="110" />
        <syncfusion:DataGridTextColumn MappingName="Explanation" HeaderText="Explanation" />
    </syncfusion:SfDataGrid.Columns>
</syncfusion:SfDataGrid>
{% endhighlight %}
{% endtabs %}

**Step 9: Show the conflict details**

Selecting a row forwards the pair to the ViewModel. The details popup then shows both requirement texts, the AI explanation, and the suggested resolution. The **Close** control clears the selection.

{% tabs %}
{% highlight c# %}
ConflictGrid.SelectionChanged += (_, e) =>
{
    ConflictGrid.SelectedIndex = -1;

    if (BindingContext is ConflictDetectorViewModel viewModel && e.AddedRows.FirstOrDefault() is ConflictPairRow row)
        viewModel.SelectPairCommand.Execute(row);
};
{% endhighlight %}
{% endtabs %}

**Step 10: Export the report**

The **Export report** command opens a popup where the user chooses **Export PDF** or **Export Excel**. The app writes the conflict pairs to a file named `conflict-report-<date-time>` in the Downloads folder. When the export finishes, the app asks whether to open the file.

**Step 11: Register the services**

Register the services in `MauiProgram.cs` so that DI supplies them to the ViewModel and the page:

{% tabs %}
{% highlight c# %}
builder.Services.AddSingleton<IRequirementRepository, InMemoryRequirementRepository>();
builder.Services.AddSingleton<IConflictAnalyzer, AzureOpenAIConflictAnalyzer>();
builder.Services.AddSingleton<IConflictReportExporter, ConflictReportExporter>();
builder.Services.AddSingleton<ConflictDetectorViewModel>();
builder.Services.AddSingleton<MainPage>();
{% endhighlight %}
{% endtabs %}

## How It Works

1. The user selects **Try sample data**, or selects **Import requirements** to load an `.xlsx` or `.csv` file. The app keeps the requirements in memory for the current session.
2. The summary cards show the total number of requirements, the number of conflicts found, and the number of requirements reviewed. The requirement grid lists the loaded requirements.
3. **Detect conflicts** is enabled when the set has at least two requirements. The app shows a busy overlay while the analysis runs.
4. The analyzer sends the requirements to Azure OpenAI and requests JSON. For sets over 40 requirements, it runs the two-pass flow.
5. The normalizer keeps only valid pairs. The conflict grid shows them, and the status message reports the number of pairs or states that no conflicts were found.
6. The user searches the conflicts, selects a row to read its details, and closes the details with **✕**.
7. **Export report** is enabled after a successful analysis. The user chooses PDF or Excel, and the app saves the file to the Downloads folder.

If the analysis fails, the status message shows the error. The requirements remain loaded, so the user can correct the settings and select **Detect conflicts** again.

Import files must include these two column headers. The header names are not case-sensitive.

| Column | Description |
|--------|-------------|
| `Requirement ID` | A unique identifier, such as `R001`. |
| `Requirement Text` | The requirement statement. |

Other columns are ignored. The app skips rows with an empty ID or text, and rows that repeat an earlier ID. The status message reports how many rows were loaded and how many were skipped.

## Output

The loaded requirements and the detected conflict pairs appear in the Syncfusion® .NET MAUI DataGrid. The summary cards show the counts, and the details popup shows the full explanation for the selected pair.

![.NET MAUI DataGrid with AI-powered requirement conflict detection](Images/smart-ai-solutions/conflict-detector-datagrid.gif)

You can find the complete sample in the [MAUI AI use-case demos repository](https://github.com/syncfusion/maui-ai-usecase-demos/tree/master/AI%20Solutions/DataGrid/ConflictDetector).

## Troubleshooting

**The status message reports that Azure OpenAI is not configured.** Check that all three environment variables are set. Restart the app after you change them.

**Azure OpenAI returns 401.** The API key must belong to the same Azure OpenAI resource as the endpoint. Copy the key again from the resource in the Azure portal.

**Azure OpenAI returns 404.** The deployment name does not match a deployment in the resource. Use the deployment name shown in the Azure portal, not the model name.

## See Also

- [AI solution prerequisites](/maui/SmartAISolutions/Prerequisites)
- [DataGrid getting started](https://help.syncfusion.com/maui/datagrid/getting-started)
- [Licensing](/maui/Licensing/how-to-register-in-an-application)
- [Azure OpenAI overview](https://azure.microsoft.com/en-us/products/ai-foundry/models/openai#ProductOverview)
