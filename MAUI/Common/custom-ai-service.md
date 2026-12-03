---
layout: post
title: Custom AI for AI-powered components | Syncfusion®
description: Learn how to use IChatInferenceService to integrate custom AI services with Syncfusion® .NET MAUI AI-powered components.
platform: maui
control: SmartComponents
documentation: ug
---

# Custom AI service integration with .NET MAUI Smart Components

Syncfusion .NET MAUI Smart Components can use AI to provide intelligent assistance during user interaction. By default, they work with providers such as `OpenAI`, `Azure OpenAI`, and `Ollama`. You can also integrate an AI service using the `IChatInferenceService` interface.

## IChatInferenceService interface

The `IChatInferenceService` interface defines how Smart Components interact with an AI service. It sends user input and context messages and expects an AI-generated response.

{% tabs %}
{% highlight c# tabtitle="C#" %}

using Syncfusion.Maui.SmartComponents;

public interface IChatInferenceService
{
    Task<string> GenerateResponseAsync(List<ChatMessage> chatMessages);
}

{% endhighlight %}
{% endtabs %}

- **Purpose:** Provides a standard way to connect any AI service.
- **Parameter:** `chatMessages` contains the user's text and previous context.
- **Benefit:** Lets you switch AI providers without changing the editor code.

## Custom AI service implementation

Here’s a simple example of a mock AI service that implements `IChatInferenceService`. You can replace the logic with your own AI integration:

{% tabs %}
{% highlight c# tabtitle="C#" %}

using Microsoft.Extensions.AI;
using Syncfusion.Maui.SmartComponents;

public class MockAIService : IChatInferenceService
{
    public Task<string> GenerateResponseAsync(List<ChatMessage> chatMessages)
    {
        throw new NotImplementedException();
    }
}

{% endhighlight %}
{% endtabs %}

## Register the custom AI service

Register the custom AI service in **MauiProgram.cs**:

{% tabs %}
{% highlight c# tabtitle="C#" %}

using Syncfusion.Maui.Core.Hosting;
using Syncfusion.Maui.SmartComponents;

var builder = MauiApp.CreateBuilder()
....

builder.Services.AddSingleton<IChatInferenceService, MockAIService>();

{% endhighlight %}
{% endtabs %}

## Test the custom AI integration

1. Implement and register your custom AI service.
2. Add SfSmartTextEditor to your page.
3. Run the app and start typing.
4. Check if suggestions appear based on your AI logic.
5. Use SuggestionDisplayMode to choose Inline or Popup display.

## Implemented AI services

Here are examples of AI services integrated using the `IChatInferenceService` interface. These are only examples; you can use `IChatInferenceService` to create your own service.

| Service | Documentation |
|---------|---------------|
| Claude | [Claude Integration](https://help.syncfusion.com/maui/common/claude-service) |
| DeepSeek | [DeepSeek Integration](https://help.syncfusion.com/maui/common/deepseek-service) |
| Groq | [Groq Integration](https://help.syncfusion.com/maui/common/groq-service) |
| Gemini | [Gemini Integration](https://help.syncfusion.com/maui/common/gemini-service) |

## Troubleshooting

If the custom AI service does not work as expected, try the following:
- **No suggestions displayed:** Ensure the `IChatInferenceService` implementation is registered in **MauiProgram.cs** and returns valid responses. Check for errors in the `GenerateResponseAsync` method.