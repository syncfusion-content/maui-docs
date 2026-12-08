---
layout: post
title: AI-Powered Process Diagram Drafting in .NET MAUI Diagram | Syncfusion®
description: Learn how to generate a process diagram from a natural-language workflow description in Syncfusion® .NET MAUI Diagram.
platform: maui
control: SfDiagram
documentation: ug
---

# AI-Powered Process Diagram Drafting in .NET MAUI Diagram

Demonstrates how to combine Azure OpenAI with the Syncfusion® [.NET MAUI Diagram](https://help.syncfusion.com/maui/diagram/getting-started) control to generate a workflow diagram from a natural-language process description.

The sample converts that description into a structured workflow, validates the response, and renders it as a diagram. The AI service returns workflow structure only; the sample creates the final diagram layout locally by building nodes and connectors for the Syncfusion diagram control.

## Integrating Azure AI for Diagram Drafting

Before proceeding, ensure that Azure OpenAI is configured and integrated with your .NET MAUI application. Refer to the [Azure OpenAI integration prerequisites](https://help.syncfusion.com/maui/smartaisolutions/prerequisites) and complete the required setup steps. Also complete the [Diagram getting started](https://help.syncfusion.com/maui/diagram/getting-started) steps.

The `GetResultsFromAI` method sends the process description to the Azure OpenAI chat completions endpoint through `HttpClient`, with the `api-key` header, a zero temperature, and a JSON response format. It returns the workflow nodes and connectors that the model produces. The sample then builds the Syncfusion diagram locally.

The method throws an `InvalidOperationException` when the request fails, when the HTTP response is not successful, when the response contains invalid workflow JSON, or when the deserialized workflow is empty.

{% tabs %}
{% highlight c# %}

public async Task<WorkflowResponse> GetResultsFromAI(string processDescription, CancellationToken cancellationToken = default)
{
    ArgumentException.ThrowIfNullOrWhiteSpace(processDescription);

    var request = new HttpRequestMessage(HttpMethod.Post, GetChatCompletionsUri());
    request.Headers.TryAddWithoutValidation("api-key", ApiKey);

    var payload = new
    {
        model = DeploymentName,
        messages = new object[]
        {
            new { role = "system", content = SystemPrompt },
            new { role = "user", content = processDescription }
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
            return JsonSerializer.Deserialize<WorkflowResponse>(json, JsonOptions)
                ?? throw new InvalidOperationException("Azure OpenAI returned an empty workflow response.");
        }
        catch (JsonException ex)
        {
            throw new InvalidOperationException("Azure OpenAI returned an invalid workflow response.", ex);
        }
    }
}

{% endhighlight %}
{% endtabs %}

## Define the AI service contract

The ViewModel depends on an interface so the workflow extraction service can be replaced with a fake implementation for testing or with an Azure OpenAI implementation in production.

{% tabs %}
{% highlight c# %}
namespace AIProcessDiagramDrafting.Services;

public interface IWorkflowExtractionService
{
    Task<WorkflowResponse> GetResultsFromAI(
        string processDescription,
        CancellationToken cancellationToken = default);
}
{% endhighlight %}
{% endtabs %}

## Create the workflow response model

The AI service returns a structured workflow response that contains a title, workflow nodes, connectors, and optional warnings.

{% tabs %}
{% highlight c# %}
namespace AIProcessDiagramDrafting.Models;

public sealed class WorkflowResponse
{
    public string Title { get; set; } = string.Empty;
    public IList<WorkflowNode> Nodes { get; set; } = new List<WorkflowNode>();
    public IList<WorkflowConnector> Connectors { get; set; } = new List<WorkflowConnector>();
    public IList<WorkflowWarning> Warnings { get; set; } = new List<WorkflowWarning>();
}
{% endhighlight %}
{% endtabs %}

The workflow node type supports the following values:

- `Start`
- `Process`
- `Decision`
- `End`

The sample also enforces workflow limits to keep the output readable and valid.

{% tabs %}
{% highlight c# %}
namespace AIProcessDiagramDrafting.Models;

public static class WorkflowLimits
{
    public const int ProcessDescription = 1500;
    public const int Nodes = 20;
    public const int DecisionNodes = 6;
    public const int Connectors = 30;
    public const int NodeLabel = 60;
    public const int ConnectorLabel = 30;
}
{% endhighlight %}
{% endtabs %}

## Create the Azure OpenAI service

The Azure OpenAI service sends the process description to the model and asks it to return JSON only. The response must contain workflow nodes and connectors, but it must not contain coordinates.

{% tabs %}
{% highlight c# %}
using System.Net.Http;
using System.Text;
using System.Text.Json;
using AIProcessDiagramDrafting.Models;

namespace AIProcessDiagramDrafting.Services;

public sealed class AzureOpenAIWorkflowExtractionService : AzureBaseService, IWorkflowExtractionService
{
    private static readonly HttpClient HttpClient = new();

    private static readonly JsonSerializerOptions JsonOptions = new()
    {
        PropertyNameCaseInsensitive = true
    };

    private const string SystemPrompt = """
        You extract a process workflow from a short business description.
        Return JSON only.
        Do not include markdown, code fences, or explanations.
        The response must match this shape:
        {
          "title": "string",
          "nodes": [{ "id": "string", "type": "start|process|decision|end", "label": "string" }],
          "connectors": [{ "id": "string", "sourceId": "string", "targetId": "string", "label": "string" }],
          "warnings": ["string"]
        }
        Do not generate coordinates.
        Do not add unsupported workflow steps.
        """;

    // GetResultsFromAI is shown in the Integrating Azure AI for Diagram Drafting section.
}
{% endhighlight %}
{% endtabs %}

## Build the diagram draft

The AI service returns the workflow structure only. The sample then builds the actual Syncfusion diagram elements locally.

The `DiagramDraftBuilder`:
- maps workflow nodes to Syncfusion diagram nodes
- maps workflow connectors to Syncfusion diagram connectors
- assigns shapes based on node type
- uses orthogonal connectors
- arranges nodes into rows based on workflow depth

{% tabs %}
{% highlight c# %}
using System.Collections.ObjectModel;
using AIProcessDiagramDrafting.Models;
using Syncfusion.Maui.Diagram;

namespace AIProcessDiagramDrafting.Services;

public sealed class DiagramDraftBuilder
{
    public DiagramDraft Build(WorkflowResponse response)
    {
        var orderedNodes = response.Nodes.ToList();
        var startNode = orderedNodes.First(node => node.Type == WorkflowNodeType.Start);
        var levels = BuildLevels(orderedNodes, response.Connectors, startNode.Id);

        var diagramNodes = new List<Node>(orderedNodes.Count);

        // Nodes are positioned locally by the app; the AI does not generate coordinates.
        // ...
        var diagramConnectors = new List<Connector>(response.Connectors.Count);

        foreach (var workflowConnector in response.Connectors)
        {
            var connector = new Connector
            {
                Id = workflowConnector.Id,
                SourceID = workflowConnector.SourceId,
                TargetID = workflowConnector.TargetId,
                Type = ConnectorSegmentType.Orthogonal
            };

            if (!string.IsNullOrWhiteSpace(workflowConnector.Label))
            {
                connector.Annotations = new ObservableCollection<PathAnnotation>
                {
                    new PathAnnotation(workflowConnector.Label)
                };
            }

            diagramConnectors.Add(connector);
        }

        return new DiagramDraft(diagramNodes, diagramConnectors);
    }
}
{% endhighlight %}
{% endtabs %}

## Implement the ViewModel

The `ProcessDiagramViewModel` owns the user-entered description, the generated diagram, the status text, and the busy state.

### GenerateDraftAsync

{% tabs %}
{% highlight c# %}
public async Task GenerateDraftAsync()
{
    var description = ProcessDescription.Trim();
    if (string.IsNullOrWhiteSpace(description))
    {
        StatusMessage = "Enter a process description before generating a draft.";
        return;
    }

    if (description.Length > WorkflowLimits.ProcessDescription)
    {
        StatusMessage = $"The process description must be {WorkflowLimits.ProcessDescription} characters or fewer.";
        return;
    }

    IsBusy = true;
    CurrentDiagram = null;
    StatusMessage = "Generating draft...";

    try
    {
        var workflow = await workflowExtractionService.GetResultsFromAI(description);
        if (!validator.Validate(workflow, out var errorMessage))
        {
            StatusMessage = errorMessage;
            return;
        }

        CurrentDiagram = draftBuilder.Build(workflow);
        StatusMessage = "Draft generated.";
    }
    catch
    {
        StatusMessage = "Unable to generate the draft right now. Please try again.";
    }
    finally
    {
        IsBusy = false;
    }
}
{% endhighlight %}
{% endtabs %}

### RegenerateAsync and AcceptDraft

`RegenerateAsync()` simply calls `GenerateDraftAsync()` again. `AcceptDraft()` updates the status message to indicate that the draft was accepted.

{% tabs %}
{% highlight c# %}
public async Task RegenerateAsync()
    => await GenerateDraftAsync();

public void AcceptDraft()
{
    StatusMessage = "Draft accepted.";
}
{% endhighlight %}
{% endtabs %}

## Register the services in MauiProgram.cs

The app uses dependency injection to register the workflow extraction service, validator, draft builder, ViewModel, and page.

The sample chooses the workflow service like this:

- If `AI_PROCESS_DIAGRAM_FAKE_MODE` is set, it uses the fake workflow service.
- Otherwise, if `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_DEPLOYMENT`, and `AZURE_OPENAI_API_KEY` are available, it uses Azure OpenAI.
- If neither is available, it falls back to the fake service.

{% tabs %}
{% highlight c# %}
builder.Services.AddSingleton<IWorkflowExtractionService>(_ => CreateWorkflowExtractionService());
builder.Services.AddSingleton<WorkflowResponseValidator>();
builder.Services.AddSingleton<DiagramDraftBuilder>();
builder.Services.AddSingleton<ProcessDiagramViewModel>();
builder.Services.AddSingleton<ProcessDiagramPage>();
{% endhighlight %}
{% endtabs %}

## Build the page

The page uses a split layout:
- the left side contains the description editor and actions
- the right side contains the diagram host

{% tabs %}
{% highlight xaml %}
<VerticalStackLayout x:Name="DetailsSection" Spacing="16">
    <Border Stroke="#E5E7EB"
            StrokeThickness="1"
            BackgroundColor="White"
            Padding="16"
            StrokeShape="RoundRectangle 16">
        <VerticalStackLayout Spacing="12">
            <Label Text="Process description"
                   FontAttributes="Bold"
                   FontSize="16" />

            <Editor x:Name="ProcessDescriptionEditor"
                    Text="{Binding ProcessDescription, Mode=TwoWay}"
                    HeightRequest="220"
                    TextChanged="OnProcessDescriptionTextChanged"
                    Placeholder="Describe the workflow in a few sentences..." />

            <Button Text="Generate Draft"
                    BackgroundColor="#4F46E5"
                    TextColor="White"
                    Clicked="OnGenerateDraftClicked" />

            <Label Text="{Binding StatusMessage}"
                   IsVisible="{Binding HasStatusMessage}"
                   TextColor="#B91C1C" />
        </VerticalStackLayout>
    </Border>

    <Border Stroke="#E5E7EB"
            StrokeThickness="1"
            BackgroundColor="White"
            Padding="16"
            StrokeShape="RoundRectangle 16">
        <VerticalStackLayout Spacing="12">
            <Label Text="Review actions"
                   FontAttributes="Bold"
                   FontSize="16" />
            <Grid ColumnDefinitions="*,*"
                  ColumnSpacing="10">
                <Button Grid.Column="0"
                        Text="Accept Draft"
                        BackgroundColor="#4F46E5"
                        TextColor="White"
                        Clicked="OnAcceptDraftClicked" />
                <Button Grid.Column="1"
                        Text="Regenerate"
                        BackgroundColor="#4F46E5"
                        TextColor="White"
                        Clicked="OnRegenerateClicked" />
            </Grid>
        </VerticalStackLayout>
    </Border>
</VerticalStackLayout>

<Border x:Name="DiagramSection"
        Stroke="#E5E7EB"
        StrokeThickness="1"
        BackgroundColor="White"
        Padding="12"
        StrokeShape="RoundRectangle 16">
    <Grid x:Name="DiagramHost" />
</Border>
{% endhighlight %}
{% endtabs %}

The code-behind listens for `CurrentDiagram` changes, clears the old surface, adds the new nodes and connectors, and then fits the diagram to the available space.

## Output

The generated workflow appears in the Syncfusion® .NET MAUI Diagram control.

![AI-powered process diagram drafting](Images/diagram-drafting.gif).

## See Also

- [AI solution prerequisites](https://help.syncfusion.com/maui/smartaisolutions/prerequisites)
- [.NET MAUI Diagram getting started](https://help.syncfusion.com/maui/diagram/getting-started)