---
layout: post
title: AI-Powered Requirement Conflict Detection in .NET MAUI DataGrid | Syncfusion®
description: Learn how to find contradictory requirements with Azure OpenAI and show only the conflicting pairs in the Syncfusion® .NET MAUI DataGrid.
platform: MAUI
control: SfDataGrid
documentation: ug
appliesto: UI Component Suite, Grid SDK
---

# AI-Powered Requirement Conflict Detection in .NET MAUI DataGrid

This article demonstrates how to combine Azure OpenAI with the Syncfusion® [.NET MAUI DataGrid](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataGrid.SfDataGrid.html) to find contradictory requirements in a requirement set. The app imports requirements from an Excel or CSV file, shows them in a DataGrid, and runs one AI analysis across the whole set. The grid then lists only the conflicting pairs, each with an explanation and a suggested resolution.

For example, these two requirements cannot both be enforced:

- R001: Guest users can access reports.
- R015: Authentication is required for all reports.

The model compares requirements across the set and returns each conflict as structured JSON. The app parses that JSON and displays the pairs in the DataGrid. A response that is not valid JSON is treated as a failed analysis.

The sample uses the Azure OpenAI .NET SDK, CommunityToolkit.Mvvm for commands and state, and a ViewModel that owns the import, analysis, and export flows. The page hosts the requirement grid, the conflict grid, and the details panel, and delegates each action to the ViewModel.

## Integrating Azure OpenAI with the .NET MAUI App

Before you implement the analysis flow, complete the shared [AI solution prerequisites](/maui/SmartAISolutions/Prerequisites) to configure Azure OpenAI and your .NET MAUI application. Also complete the [DataGrid getting started](https://help.syncfusion.com/maui/datagrid/getting-started) steps.

Register your Syncfusion license key before you run the app. For the registration steps, see [how to register a license in an application](/maui/Licensing/how-to-register-in-an-application).

```csharp
var builder = MauiApp.CreateBuilder();
Syncfusion.Licensing.SyncfusionLicenseProvider.RegisterLicense("<your-license-key>");
```

## Implementing AI-Powered Conflict Detection

**Step 1: Install the required packages**

The sample uses `Syncfusion.Maui.DataGrid` for the grids, `Azure.AI.OpenAI` for Azure OpenAI integration, and `CsvHelper` for CSV import. It also uses `Syncfusion.XlsIO.Net.Core` and `Syncfusion.Pdf.Net.Core` to export Excel and PDF reports, and `CommunityToolkit.Mvvm` for the ViewModel commands. Install the Azure OpenAI SDK version used by the sample:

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

**Step 2: Configure the Azure OpenAI settings**

The app reads the endpoint, API key, and deployment name from environment variables. If a variable is not set, the app uses the value in `AzureOpenAISettings.Direct`. Environment variables take precedence.

| Environment variable      | Value                                                                    |
|---------------------------|--------------------------------------------------------------------------|
| `AZURE_OPENAI_ENDPOINT`   | The base URL of your Azure OpenAI resource, such as `https://<resource>.openai.azure.com/`. |
| `AZURE_OPENAI_API_KEY`    | An API key from the same Azure OpenAI resource as the endpoint.          |
| `AZURE_OPENAI_DEPLOYMENT` | The name of a chat model deployment in that resource.                    |

To set the values in code instead, assign them in `Services/AzureOpenAISettings.cs`:

{% tabs %}
{% highlight c# %}

public static AzureOpenAISettings Direct { get; } =
    new("https://<resource>.openai.azure.com/", "<your-api-key>", "<your-deployment-name>");

{% endhighlight %}
{% endtabs %}

The app treats placeholder values as not configured and shows a message when you start an analysis. Do not commit a real API key to a public repository. Because this sample calls Azure OpenAI from the client app, a key stored in the app can be extracted. In a production app, call the model through a secured back-end service and keep the key on the server.

**Step 3: Define the prompt and the expected response**

The system prompt tells the model to report only contradictions, opposing business rules, and mutually exclusive requirements. It also requires the model to return a JSON object with a `conflicts` array:

{% tabs %}
{% highlight c# %}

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

The prompt also tells the model to use only requirement IDs from the input set and to report each pair once. The prompt guides the model, but it cannot guarantee complete or correct results. Review every reported conflict before you act on it.

**Step 4: Call the chat completions endpoint**

`AzureOpenAIConflictAnalyzer` sends the requirements to the chat client. It sets `Temperature` to `0` for repeatable results and requests a JSON object response:

{% tabs %}
{% highlight c# %}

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
var json = string.Concat(completion.Content.Select(p => p.Text ?? ""));

{% endhighlight %}
{% endtabs %}

The method maps a `401` response to an error about the API key and a `404` response to an error about the deployment name. The message tells the user which setting to check.

**Step 5: Parse and validate the response**

`ConflictResultNormalizer` parses the JSON and keeps only the pairs whose IDs exist in the imported set. A pair that refers to an unknown ID is dropped, so the grid never shows a requirement that the user did not import.

**Step 6: Use the two-pass flow for large sets**

When a set has more than 40 requirements, the analyzer runs two passes. The first pass asks the model for candidate pairs. The second pass sends only the requirements that appear in those candidate pairs and asks the model to validate them. This keeps the prompt small and removes pairs that do not truly conflict.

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

**Step 7: Show the conflict pairs in the DataGrid**

The page shows two DataGrids. The first grid lists the imported requirements. After the analysis, the second grid replaces it and shows only the conflict pairs. Each pair has one row, and selecting a row shows the full requirements and the suggested resolution in the details panel.

{% tabs %}
{% highlight xaml %}

<syncfusion:SfDataGrid ItemsSource="{Binding VisiblePairs}"
                       IsVisible="{Binding ShowConflicts}"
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

**Step 8: Export the report**

**Export Report** asks the user to choose PDF or Excel. The app writes the conflict pairs to the chosen format in the Downloads folder, and then asks whether to open the saved file.

## How It Works

1. The user loads the sample requirements or imports an `.xlsx` or `.csv` file. The app keeps the requirements in memory for the current session.
2. **Detect Conflicts** becomes available when the set has at least two requirements.
3. The ViewModel shows a busy overlay and calls the analyzer.
4. The analyzer sends the requirements to Azure OpenAI and requests a JSON object. For sets over 40 requirements, it runs the two-pass flow.
5. The normalizer parses the JSON and keeps only pairs whose IDs exist in the imported set.
6. The ViewModel shows the pairs in the conflict grid and updates the summary counts.
7. The user selects a row to read the explanation and suggested resolution, and can export the report.

## Import File Format

Import files must include these two column headers. The header names are not case-sensitive.

| Column             | Description                          |
|--------------------|--------------------------------------|
| `Requirement ID`   | A unique identifier, such as `R001`. |
| `Requirement Text` | The requirement statement.           |

Other columns are ignored. The app skips rows with an empty ID or text, and rows that repeat an earlier ID. The import status reports how many rows were skipped.

## Output

The conflict pairs are displayed in the Syncfusion® .NET MAUI DataGrid, with a summary of the findings and a details panel for the selected pair.

![.NET MAUI DataGrid with AI-powered requirement conflict detection](Images/smart-ai-solutions/conflict-detector-datagrid.gif)

You can find the complete sample in the [MAUI AI use-case demos repository](https://github.com/syncfusion/maui-ai-usecase-demos/tree/master/AI%20Solutions/DataGrid/ConflictDetector).

## Troubleshooting

**The app reports that Azure OpenAI is not configured.** Check that the three settings are set and that none of them is still a placeholder. Restart the app after you change an environment variable.

**Azure OpenAI returns 401.** The API key must belong to the same Azure OpenAI resource as the endpoint. Copy the key again from the resource in the Azure portal.

**Azure OpenAI returns 404.** The deployment name does not match a deployment in the resource. Use the deployment name shown in the Azure portal, not the model name.

## See Also

- [AI solution prerequisites](/maui/SmartAISolutions/Prerequisites)
- [DataGrid getting started](https://help.syncfusion.com/maui/datagrid/getting-started)
- [Licensing](/maui/Licensing/how-to-register-in-an-application)
- [Azure OpenAI overview](https://azure.microsoft.com/en-us/products/ai-foundry/models/openai#ProductOverview)
