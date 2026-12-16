---
layout: post
title: AI-Powered Requirement Conflict Detection in .NET MAUI DataGrid | Syncfusion®
description: Learn how to find contradictory requirements with Azure OpenAI and review the conflicting pairs in the Syncfusion® .NET MAUI DataGrid.
platform: MAUI
control: SfDataGrid
documentation: ug
appliesto: UI Component Suite, Grid SDK
---

# AI-Powered Requirement Conflict Detection in .NET MAUI DataGrid

This article demonstrates how to combine Azure OpenAI with the Syncfusion® [.NET MAUI DataGrid](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.DataGrid.SfDataGrid.html) to find contradictory requirements in a requirement set. The app loads requirements from an Excel or CSV file, or from built-in sample data. It sends the set to a chat model in one analysis. The app then shows only the conflicting pairs in a DataGrid, each with an AI explanation and a suggested resolution.

For example, the app flags this pair, because both requirements cannot be enforced at the same time:

- R001: Guest users can access reports.
- R015: Authentication is required for all reports.

The model returns each conflict as structured JSON. The app checks that every requirement ID exists in the imported set, and then displays the pairs. A response that is not valid JSON is reported as a failed analysis.

The sample uses the Azure OpenAI .NET SDK, CommunityToolkit.Mvvm for commands and state, and the Syncfusion® .NET MAUI DataGrid, Popup, and Buttons controls.

## Integrating Azure OpenAI with the .NET MAUI App

Before you implement the analysis flow, complete the shared [AI solution prerequisites](/maui/SmartAISolutions/Prerequisites) to configure Azure OpenAI and your .NET MAUI application. Also complete the [DataGrid getting started](https://help.syncfusion.com/maui/datagrid/getting-started) steps.

Register a Syncfusion license key in your app before you run it. For the registration steps, see [how to register a license in an application](/maui/Licensing/how-to-register-in-an-application).

## Implementing AI-Powered Conflict Detection

**Step 1: Install the required packages**

The sample uses `Syncfusion.Maui.DataGrid` for the requirement and conflict grids, `Syncfusion.Maui.Popup` for the details and export dialogs, and `Syncfusion.Maui.Buttons` for the action buttons. It uses `Azure.AI.OpenAI` for Azure OpenAI integration, `CsvHelper` for CSV import, `Syncfusion.XlsIO.Net.Core` and `Syncfusion.Pdf.Net.Core` for Excel and PDF export, and `CommunityToolkit.Mvvm` for the ViewModel commands. Install the Azure OpenAI SDK version used by the sample:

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

**Step 2: Set the Azure OpenAI environment variables**

The app reads three environment variables each time you run an analysis. It does not read values from a source file.

| Environment variable | Value |
|----------------------|-------|
| `AZURE_OPENAI_ENDPOINT` | The base URL of your Azure OpenAI resource, such as `https://<resource>.openai.azure.com/`. |
| `AZURE_OPENAI_API_KEY` | An API key from the same Azure OpenAI resource as the endpoint. |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | The name of a chat model deployment in that resource. |

If a variable is missing, the app shows a message when you select **Detect conflicts**. Do not commit real values to source control. Because this sample calls Azure OpenAI from the client app, a key stored in the app can be extracted. For production apps, call the model through a secured back-end service and keep the key on the server.

**Step 3: Define the prompt and the expected response**

The system prompt asks the model to report only contradictions, opposing business rules, and mutually exclusive requirements. It tells the model to use only IDs from the input set, to report each pair once, and to return JSON with a `conflicts` array:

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

The prompt guides the model, but it cannot guarantee complete or correct results. Review every reported conflict before you act on it.

**Step 4: Call the chat completions endpoint**

`AzureOpenAIConflictAnalyzer` reads the environment variables and sends the requirements to the chat client. It sets `Temperature` to `0` for repeatable results and requests a JSON object response:

{% tabs %}
{% highlight c# %}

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

ChatCompletion completion = await chat.CompleteChatAsync(messages, options, cancellationToken);
var json = string.Concat(completion.Content.Select(p => p.Text ?? ""));

{% endhighlight %}
{% endtabs %}

The analyzer reports a `401` response as an API key problem and a `404` response as a deployment name problem. The error message names the setting to check. An empty response is also reported as an error.

**Step 5: Parse and validate the response**

`ConflictResultNormalizer` parses the JSON and keeps only the pairs whose IDs exist in the imported set. A pair that refers to an unknown ID is dropped, so the grid never shows a requirement that the user did not import.

**Step 6: Use the two-pass flow for large sets**

When a set has more than 40 requirements, the analyzer runs two passes. The first pass asks the model for candidate pairs. The second pass sends only the requirements in those candidate pairs and asks the model to validate them. This keeps each request small and removes pairs that do not truly conflict.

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

The page has two DataGrids. Before detection, the requirements grid lists the imported requirements. After detection, the conflict grid replaces it and lists only the conflicting pairs. The conflict grid shows four columns: **Requirement A**, **Requirement B**, **Status**, and **Explanation**. The explanation wraps inside the row, and the row height adjusts to fit the text.

{% tabs %}
{% highlight xaml %}

<syncfusion:SfDataGrid x:Name="ConflictGrid"
                       ItemsSource="{Binding VisiblePairs}"
                       IsVisible="{Binding ShowConflicts}"
                       AutoGenerateColumnsMode="None"
                       SelectionMode="Single"
                       ColumnWidthMode="Fill">
    <syncfusion:SfDataGrid.Columns>
        <syncfusion:DataGridTextColumn MappingName="ReqA" HeaderText="Requirement A" Width="130" />
        <syncfusion:DataGridTextColumn MappingName="ReqB" HeaderText="Requirement B" Width="130" />
        <syncfusion:DataGridTextColumn MappingName="Status" HeaderText="Status" Width="110" />
        <syncfusion:DataGridTextColumn MappingName="Explanation" HeaderText="Explanation" />
    </syncfusion:SfDataGrid.Columns>
</syncfusion:SfDataGrid>

{% endhighlight %}
{% endtabs %}

Selecting a row opens the conflict details in a popup. The code-behind forwards the selected row to the ViewModel, which shows the requirement texts, the AI explanation, and the suggested resolution.

**Step 8: Export the report**

**Export report** opens a popup where the user chooses **Export PDF** or **Export Excel**. The app writes the conflict pairs to a file named `conflict-report-<date-time>` in the Downloads folder. When the export finishes, the app asks whether to open the file now.

## How It Works

1. The user selects **Try sample data**, or selects **Import** to load an `.xlsx` or `.csv` file. The app keeps the requirements in memory for the current session.
2. The summary cards show the total number of requirements, the number of conflicts, and the number of requirements reviewed. The requirements grid lists the loaded requirements.
3. **Detect conflicts** is enabled when the set has at least two requirements. The app shows a busy overlay while the analysis runs.
4. The analyzer sends the requirements to Azure OpenAI and requests JSON. For sets over 40 requirements, it runs the two-pass flow.
5. The app parses the response and keeps only pairs whose IDs exist in the set. The conflict grid shows the valid pairs, and the status bar reports the number of conflict pairs or that no conflicts were found.
6. The user searches the conflicts, selects a row to read its details, and closes the details with **✕**.
7. **Export report** is enabled after a successful analysis. The user picks PDF or Excel, and the app saves the file to Downloads.

If the analysis fails, the status bar shows the error message. Requirements stay loaded, so the user can correct the settings and select **Detect conflicts** again.

## Import File Format

Import files must include these two column headers. The header names are not case-sensitive.

| Column | Description |
|--------|-------------|
| `Requirement ID` | A unique identifier, such as `R001`. |
| `Requirement Text` | The requirement statement. |

Other columns are ignored. The app skips rows with an empty ID or text, and rows that repeat an earlier ID. The status bar reports how many rows were loaded and how many were skipped.

## Output

The loaded requirements and the detected conflict pairs are displayed in the Syncfusion® .NET MAUI DataGrid. The summary cards show the counts, and the details popup shows the full explanation for the selected pair.

![.NET MAUI DataGrid with AI-powered requirement conflict detection](Images/smart-ai-solutions/conflict-detector-datagrid.gif)

You can find the complete sample in the [MAUI AI use-case demos repository](https://github.com/syncfusion/maui-ai-usecase-demos/tree/master/AI%20Solutions/DataGrid/ConflictDetector).

## Troubleshooting

**The status bar reports that Azure OpenAI is not configured.** Check that all three environment variables are set. Restart the app after you change them.

**Azure OpenAI returns 401.** The API key must belong to the same Azure OpenAI resource as the endpoint. Copy the key again from the resource in the Azure portal.

**Azure OpenAI returns 404.** The deployment name does not match a deployment in the resource. Use the deployment name shown in the Azure portal, not the model name.

## See Also

- [AI solution prerequisites](/maui/SmartAISolutions/Prerequisites)
- [DataGrid getting started](https://help.syncfusion.com/maui/datagrid/getting-started)
- [Licensing](/maui/Licensing/how-to-register-in-an-application)
- [Azure OpenAI overview](https://azure.microsoft.com/en-us/products/ai-foundry/models/openai#ProductOverview)
