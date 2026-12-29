---
layout: post
title: Syncfusion MAUI MCP Server | Syncfusion®
description: Syncfusion MAUI MCP Server enables AI-assisted development by providing access to .NET MAUI controls, APIs, and documentation through MCP.
platform: MAUI
control: Getting started with Syncfusion MAUI MCP Server
documentation: ug
---

# Syncfusion MAUI MCP Server

Syncfusion<sup style="font-size:70%">&reg;</sup> MCP Server accelerate .NET MAUI application development by providing deep knowledge directly in your AI-powered IDE. [Model Context Protocol](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) (MCP) integration enables quick access to  documentation, API references, and code-generation features from within the development environment.

These tools speed up development and reinforce best practices for Syncfusion component integration.

**Connection options**

- **Remote HTTPS:** Connects to the hosted Syncfusion MCP Server through a Streamable HTTP endpoint.
- **STDIO:** Runs the platform-specific Syncfusion MAUI MCP package locally through the MCP client configuration.

The remote HTTPS connection provides documentation search, package upgrade planning, upgrade guides, license management, and the guided upgrade prompt. The STDIO connection provides documentation search.

## Key Benefits

- **Expert Component Knowledge** - Deep understanding of 100+ MAUI components and their implementation patterns.
- **Unlimited Usage** - No request limits, time restrictions, or query caps.
- **Privacy-Focused** - The tools operate based on the user's query and do not store any content, data, or prompts.

## Installation

### Prerequisites

Before beginning, ensure the following prerequisites are met:

- Microsoft [.NET SDK 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) or later
- A **compatible MCP client** (VS Code, Syncfusion<sup style="font-size:70%">&reg;</sup> BoldCreate, Cursor, JetBrains, etc.)
- An active [Syncfusion<sup style="font-size:70%">&reg;</sup> API key](https://syncfusion.com/account/api-key)
- A **.NET MAUI application** (existing or new); see [MAUI application that includes Syncfusion MAUI](https://help.syncfusion.com/maui/introduction/overview)
- An active Syncfusion<sup style="font-size:70%">&reg;</sup> license (any of the following):
  - [Commercial License](https://www.syncfusion.com/sales/unlimitedlicense)  
  - [Free Community License](https://www.syncfusion.com/products/communitylicense)  
  - [Free Trial](https://www.syncfusion.com/account/manage-trials/start-trials)

For the remote HTTPS connection, supported MCP clients provide browser-based OAuth sign-in. A Syncfusion API key is used for CI or headless agent access.

For the STDIO connection, the .NET SDK and an active [Syncfusion<sup style="font-size:70%">&reg;</sup> API key](https://syncfusion.com/account/api-key) are required.

### Setting Up in MCP Clients

#### Remote HTTPS connection

Add the hosted Streamable HTTP endpoint to the MCP client configuration. The tabs below show a working configuration for each supported MCP client.

{% tabs %}
{% highlight bash tabtitle="VS Code" %}

// Create a `.vscode/mcp.json` file in your workspace:

{
  "mcpServers": {
    "sf-maui-mcp": {
      "type": "http",
      "url": "https://mcp.syncfusion.com/mcp"
    }
  }
}

{% endhighlight %}
{% highlight bash tabtitle="BoldCreate" %}

// For BoldCreate desktop application create a `.boldcreate/mcp.json` file in the root of your workspace:

{
  "mcpServers": {
    "sf-maui-mcp": {
      "type": "http",
      "url": "https://mcp.syncfusion.com/mcp"
    }
  }
}

// After creating the file, click Start in the inline action to install the server.

{% endhighlight %}
{% highlight bash tabtitle="Cursor" %}

// Create a `.cursor/mcp.json` file in your workspace:

{
  "mcpServers": {
    "sf-maui-mcp": {
      "url": "https://mcp.syncfusion.com/mcp"
    }
  }
}

{% endhighlight %}
{% highlight bash tabtitle="JetBrains" %}

// Open AI Assistant chat, type /, and select Add Command.
// Click ➕ Add on the MCP settings page.
// Choose HTTP and enter the hosted MCP Server URL:

{
  "mcpServers": {
    "sf-maui-mcp": {
      "url": "https://mcp.syncfusion.com/mcp"
    }
  }
}

// Click OK, then click Apply. The server starts and shows Connected status.

{% endhighlight %}
{% endtabs %}

The remote server uses OAuth sign-in for supported MCP clients. The client opens a browser and connects through Google, Microsoft, or Syncfusion Identity. For CI or headless agents, generate the API key from the [Syncfusion API key](https://www.syncfusion.com/account/api-key) page and configure it with the `X-API-Key` header. API-key connections provide access to remote MCP tools, except `get_license_key` and `start_trial`, which require OAuth sign-in.

### Getting Your API Key for STDIO

Generate the Syncfusion<sup style="font-size:70%">&reg;</sup> API key from the [API Key page](https://www.syncfusion.com/account/api-key) and store it in a `.txt` or `.key` file. The saved file will be referenced in the MCP configuration:

````json
"env": {
  "Syncfusion_API_Key_Path": "D:\\syncfusion-key.txt"
}
````

> Alternatively, the API key can also be set directly using `"Syncfusion_API_Key": "YOUR_API_KEY"` in the env configuration. Using a file path is recommended to keep the key out of source control.

#### STDIO connection

Create a configuration file in your project folder to install the local server for your workspace. **Replace `YOUR_API_KEY_FILE_PATH` with the path to your API key file.** The tabs below show a working configuration for each supported MCP client.

**For .NET 10** :

{% tabs %}
{% highlight bash tabtitle="VS Code" %}

// Create a `.vscode/mcp.json` file in your workspace:

{
  "mcpServers": {
    "sf-maui-mcp": {
      "type": "stdio",
      "command": "dnx",
      "args": ["Syncfusion.Maui.MCP", "--yes"],
      "env": {
        "Syncfusion_API_Key_Path": "YOUR_API_KEY_FILE_PATH"
        // or
        // "Syncfusion_API_Key": "YOUR_API_KEY"
      }
    }
  }
}

{% endhighlight %}
{% highlight bash tabtitle="BoldCreate" %}

// For BoldCreate desktop application create a `.boldcreate/mcp.json` file in the root of your workspace:

{
  "mcpServers": {
    "sf-maui-mcp": {
      "type": "stdio",
      "command": "dnx",
      "args": ["Syncfusion.Maui.MCP", "--yes"],
      "env": {
        "Syncfusion_API_Key_Path": "YOUR_API_KEY_FILE_PATH"
        // or
        // "Syncfusion_API_Key": "YOUR_API_KEY"
      }
    }
  }
}

// After creating the file, click Start in the inline action to install the server.

{% endhighlight %}
{% highlight bash tabtitle="Cursor" %}

// Create a `.cursor/mcp.json` file in your workspace:

{
  "mcpServers": {
    "sf-maui-mcp": {
      "command": "dnx",
      "args": ["Syncfusion.Maui.MCP", "--yes"],
      "env": {
        "Syncfusion_API_Key_Path": "YOUR_API_KEY_FILE_PATH"
        // or
        // "Syncfusion_API_Key": "YOUR_API_KEY"
      }
    }
  }
}

{% endhighlight %}
{% highlight bash tabtitle="JetBrains" %}

// Open AI Assistant chat, type /, and select Add Command.
// Click ➕ Add on the MCP settings page.
// Choose STDIO and select JSON configuration:

{
  "mcpServers": {
    "sf-maui-mcp": {
      "command": "dnx",
      "args": ["Syncfusion.Maui.MCP", "--yes"],
      "env": {
        "Syncfusion_API_Key_Path": "YOUR_API_KEY_FILE_PATH"
        // or
        // "Syncfusion_API_Key": "YOUR_API_KEY"
      }
    }
  }
}

// Click OK, then click Apply. The server starts and shows Connected status.

{% endhighlight %}
{% endtabs %}

**For .NET 8 / .NET 9 (using a local tool):**

You can install the Syncfusion MAUI MCP server as a local tool without a global installation. For guidance on installing and managing local .NET tools, refer to the [documentation](https://learn.microsoft.com/en-us/dotnet/core/tools/local-tools-how-to-use).

1. Install the Syncfusion MAUI MCP tool locally:

    ````bash
    dotnet tool install Syncfusion.MAUI.MCP
    ````
    
    > If the project does not already have a tool manifest, create one first by running `dotnet new tool-manifest` in the project root. This generates a shared `.config/dotnet-tools.json` file that tracks local tools, then re-run the install command above.    
    

2. In your MCP client config (for example, `.vscode/mcp.json`), replace the server entry with:

    ````json
    {
      "mcpServers": {
        "sf-maui-mcp": {
          "type": "stdio",
          "command": "dotnet",
          "args": ["tool", "run", "syncfusion-maui-mcp"],
          "env": {
            "Syncfusion_API_Key_Path": "YOUR_API_KEY_FILE_PATH"
            // or
            // "Syncfusion_API_Key": "YOUR_API_KEY"
          }
        }
      }
    }
    ````

**Verifying Installation** Check your editor's MCP Server list for `sf-maui-mcp` with a **Connected** status to confirm a successful installation.

## Available Tools

The remote HTTPS connection provides the following tools and prompt:

| Name | Type | Description |
|---|---|---|
| `search_docs` | Tool | Searches official documentation, API references, and samples for component guidance and troubleshooting. |
| `get_upgrade_versions` | Tool | Detects the project's Syncfusion package versions and identifies valid upgrade targets and the steps required to reach them. |
| `get_upgrade_guide` | Tool | Reviews features, fixes, and breaking changes between two versions, filtered for the components used in the project. |
| `get_license_key` | Tool | Checks the signed-in user's Syncfusion license for the packages used in the project and provides a secure activation reference. |
| `start_trial` | Tool | Starts a one-month Syncfusion trial after the user reviews and accepts the license agreement. |
| `upgrade_syncfusion` | Prompt | Provides the guided migration and upgrade workflow from version discovery through implementation. |

The STDIO connection provides documentation search:

| Tool | Description |
|---|---|
| `search_docs` | Searches official documentation, API references, samples, and troubleshooting guidance. |

## Guided Version Upgrade

The `upgrade_syncfusion` prompt takes no arguments and guides a project upgrade from version discovery through implementation. It first examines the project dependencies (`.csproj` files or other project dependency manifests) to identify the platform and current Syncfusion package versions, then uses the user's request to determine the target version. If the user has not specified a target, it presents the available options and asks them to choose rather than selecting one silently.

The prompt then prepares a migration plan, including the release steps and the relevant code and package changes. It presents the plan for the user's approval and waits. It proceeds with the upgrade only after the user approves; for upgrades spanning multiple major versions, it requests approval one major-version step at a time. Immediately before the first installation, it records the project's build, type-check, and lint baseline, then stops if later checks reveal failures that were not present in the baseline.

### How to use it

In an MCP client that supports prompts, run `/upgrade_syncfusion` in the AI chat and describe the upgrade goal:

```text
/upgrade_syncfusion Upgrade my project to the latest Syncfusion release.
```

**If your IDE does not support MCP prompts**

Copy the full prompt below into the AI chat and include your upgrade goal:

{% promptcards %}
{% promptcard Full Syncfusion Upgrade Prompt %}
Syncfusion Upgrade

Read the project's dependencies: package.json for npm, or the .csproj files for NuGet. Call get_upgrade_versions with the Syncfusion dependencies and the platform the user named or confirmed. If the platform is unclear, ask the user. Never guess.

If the user named no target version, show the targets list the tool returns and ask which one to use. Never default to the latest release silently. With a chosen target, call get_upgrade_versions again with targetVersion to get the path.

For each step in path.steps, call get_upgrade_guide with that step's from and to and the project's components. Do not fetch the guide for the final target directly.

Always send components: the component classes the project renders, keyed by their package. The guide is filtered by this map. Without it, the guide returns every component's changes.

The map is additive. If the user asks about a component the project does not use, such as Schedule, add its package and class to the map, keep the project's own components, and call get_upgrade_guide again.

- If the project's Syncfusion packages declare different versions, tell the user and ask before aligning. Never align automatically.

- Theme packages move with the components at the same version. After install, check the framework version against the theme's peerDependencies (npm) or the packages' TargetFramework (NuGet).

- If path.crossMajor is true, upgrade one major at a time. Show the whole path, then the CHANGES REPORT for step 1, and ask for approval. After each step is installed, ask whether to continue. If yes, present the next step's CHANGES REPORT and ask for its approval. Never offer to approve the whole path at once.

- A named service pack means the latest service pack in the current major.

- For a feature, deprecation, bug fix or known issue, do not pick the target from the latest release. Call get_upgrade_versions for the latest main release, then call get_upgrade_guide for each path step in order. The guide does not filter by the user's description, so read each item's text and issueId to find a match. Stop at the first step with a match, and use that item's own version as the target, not the step's to.

- For a bug fix, call get_upgrade_guide with the affected component's package and class in components, so the response holds that component's fixes. Weekly releases are always included, and a known bug ID is in each item's issueId.

- If the user names a weekly release, use that exact version. Use the next main release or service pack only when you chose the weekly release yourself.

- If no item matches the user's description, the feature may already be in the current version. Do not guess a version or call search_docs. Tell the user the feature is not in the release notes, and ask for a more specific description.

- If the user only asks for the plan, stop after the CHANGES REPORT and change nothing. Do not ask for approval or whether to continue. Capture the baseline later, just before the first install.

Before asking for approval, present a CHANGES REPORT with these sections:

- Files to change: for each item, search the project for the identifiers in its text and details, and record file:line per item id. List each file with its item ids and versions as a markdown table.

- Code changes per file: for each file and item, a markdown table row with the identifier to replace and its replacement.

- Breaking API changes: every item with category breaking-changes, from structuredContent.components, as a markdown table: id, component, version and a one-sentence summary.

- Affected components and packages: the unique components as a markdown table: component and its Syncfusion package. Each group in structuredContent.components carries its packages.

- Step summary: one line per step: from -> to (release type), update or upgrade.

Ask the user to approve the plan, even when they ask to skip approval. Capture a baseline of the build, type-check and lint results just before the first install, and stop on any failure not in the baseline. Use search_docs for wiring detail beyond the guide text.
{% endpromptcard %}
{% endpromptcards %}

## Common use cases

The examples below show how to use the MCP tools for common MAUI development tasks. You can invoke a tool directly in your AI chat or describe what you need and let the assistant select the appropriate tool.

**Get Started**

Use `search_docs` to get contextual guidance, code snippets, and configuration examples for any component.

{% promptcards %}
{% promptcard Grid with Paging & Sorting %}
#search_docs Create a Syncfusion MAUI Grid with paging, sorting, and filtering enabled.
{% endpromptcard %}
{% endpromptcards %}

{% promptcards %}
{% promptcard Scheduler Setup %}
#search_docs How do I set up the Syncfusion MAUI Scheduler with custom event configuration and data binding?
{% endpromptcard %}
{% endpromptcards %}

**Implement Features**

Get step-by-step help for adding specific features to components that are already in the project.

{% promptcards %}
{% promptcard Grid Export %}
#search_docs How can I add PDF and Excel export options to my existing Grid's toolbar?
{% endpromptcard %}
{% endpromptcards %}

{% promptcards %}
{% promptcard Kanban Features %}
#search_docs How do I enable drag-and-drop and custom scheduling in the Schedule control?
{% endpromptcard %}
{% endpromptcards %}

**Troubleshooting**

Describe the problem in plain language, and let `search_docs` help resolve it.
{% promptcards %}
{% promptcard Grid Issues %}
#search_docs Why isn't my Grid loading or rendering data correctly?
{% endpromptcard %}
{% endpromptcards %}

{% promptcards %}
{% promptcard Schedule Issues %}
#search_docs Why aren't my Schedule events displaying or saving correctly?
{% endpromptcard %}
{% endpromptcards %}

**Remote HTTPS Upgrade Planning**

Use the remote HTTPS connection to plan package upgrades or guide the upgrade process.

{% promptcards %}
{% promptcard Plan an Upgrade %}
#get_upgrade_versions What are the next available versions to upgrade my project?
{% endpromptcard %}
{% endpromptcards %}

{% promptcards %}
{% promptcard Review Changes Between Versions %}
#get_upgrade_guide What changed in the Grid between 30.1.37 and 31.1.17?
{% endpromptcard %}
{% endpromptcards %}

{% promptcards %}
{% promptcard Run Guided Upgrade %}
/upgrade_syncfusion Upgrade my project to the latest Syncfusion release.
{% endpromptcard %}
{% endpromptcards %}

**Remote HTTPS License Management**

Use the remote HTTPS connection to check license availability or start a trial for the Syncfusion packages used in the project.

> **Activation note:** The `get_license_key` and `start_trial` tools return a one-time reference token. Activate the new license or trial by running `sfdotnet license activate --token <reference>` in the project terminal. The reference token expires after 10 minutes and is valid for a single activation only.

{% promptcards %}
{% promptcard Check License %}
#get_license_key Activate the Syncfusion license for the packages used in my project.
{% endpromptcard %}
{% endpromptcards %}

{% promptcards %}
{% promptcard Start a Trial %}
#start_trial Start a Syncfusion trial for the packages used in my project after I accept the license agreement.
{% endpromptcard %}
{% endpromptcards %}

## Best Practices

To get the most out of the Syncfusion<sup style="font-size:70%">&reg;</sup> MAUI MCP Servers:

- **Be Specific** - Include the platform and component in your queries (for example, *"Create a Syncfusion MAUI Grid with sorting and filtering"*).
- **Provide Context** - Include applicable versions, expected outcomes, and any requirements or limitations that may affect the request.
- **Use Descriptive Queries** - Avoid overly brief or ambiguous requests. Providing sufficient detail helps improve the accuracy and relevance of the response.
- **Stay Consistent** - Keep file organization, naming conventions, and coding standards consistent throughout your MAUI project.
- **Start Fresh for New Topics** - Begin a new chat when switching to a different component or task to maintain clean context.
- **Use Advanced AI Models** - For the best results, use advanced AI models such as the latest-generation **Claude**, **GPT**, or **Gemini** models.
- **For Troubleshooting** - Use AI suggestions for common issues; consult the [official documentation](https://help.syncfusion.com/maui/introduction/overview) or [support](https://support.syncfusion.com/support/tickets/create) for complex problems.
- **Minimize Active Tools** - Limit the number of active MCP tools in your IDE to prevent tool-selection ambiguity and improve response accuracy.

> Always review AI-generated code before using it in production.

## Troubleshooting

The table below lists frequently encountered issues and suggested resolutions to help diagnose and address common setup or usage challenges.

| Issue | Solution |
|-------|----------|
| **Server failed to start** | Update to .NET 8 SDK or higher, verify JSON syntax in the config file, and restart your IDE. |
| **Invalid API key** | Verify your key is active at the [Syncfusion Account Page](https://syncfusion.com/account/api-key). |
| **Incorrect API key config** | For the file path: verify file location and content. For inline key: check the key is correctly updated. |
| **Wrong config file location** | VS Code: `.vscode/mcp.json` • BoldCreate: `.boldcreate/mcp.json` • Cursor: `.cursor/mcp.json` in the workspace root. |
| **Check IDE logs** | VS Code / BoldCreate: Output panel → "MCP" • Cursor: Developer Console for MCP errors. |

## Privacy & Security

The Syncfusion<sup style="font-size:70%">&reg;</sup> MCP Servers are designed with privacy considerations:

* The tools process requests according to the user's query without storing any content or prompts.
* User prompts are not stored or used for other purposes.
* Prompts are not used to train Syncfusion models.
* The assistant provides context; the final output is produced by the selected AI model.

The MCP Server acts purely as a knowledge bridge, connecting your AI model with Syncfusion-specific expertise while respecting your privacy and maintaining security.

## See also

- [Model Context Protocol](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)
