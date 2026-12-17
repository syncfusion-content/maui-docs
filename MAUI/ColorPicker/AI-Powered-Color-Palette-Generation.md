---
layout: post
title: AI-Powered Color Palette Generation in .NET MAUI Color Picker | Syncfusion®
description: Learn how to generate contextual color palettes using Azure OpenAI and display them in the Syncfusion® .NET MAUI Color Picker control.
platform: maui
control: SfColorPicker
documentation: ug
keywords: .net maui color picker, ai color palette, azure openai, color palette generation, natural language
---

# AI-Powered Color Palette Generation in .NET MAUI Color Picker

This article demonstrates how to generate contextual color palettes using Azure OpenAI and the Syncfusion® [.NET MAUI Color Picker](https://help.syncfusion.com/maui/colorpicker/overview) control.

Users can enter a natural language description or select a predefined suggestion to generate three palette recommendations based on an application's purpose, industry, and visual style.

Each AI-generated recommendation contains a theme name, an estimated match percentage, five colors, and a rationale. The palettes are displayed in individual inline Color Picker controls, allowing users to explore and select suitable color combinations.

## Integrating Azure OpenAI for color palette generation

Before proceeding, complete the [AI solution prerequisites](https://help.syncfusion.com/maui/smartaisolutions/prerequisites) to configure Azure OpenAI and integrate the AI service into your .NET MAUI application.

To configure the Color Picker control, refer to the [Getting started with .NET MAUI Color Picker](https://help.syncfusion.com/maui/colorpicker/getting-started) documentation.

N> Do not include API keys directly in the application source code. For production applications, access the AI service through a secure backend rather than embedding service credentials in the client application.

## Defining the color palette models

Create models to represent the structured AI response and the processed palette recommendations used by the application.

The `ColorPaletteResponse` model represents the JSON response returned by Azure OpenAI, while the `SmartColorPalette` model represents the validated palette information.

{% tabs %}
{% highlight c# %}

public class ColorPaletteResponse
{
    [JsonPropertyName("themeName")]
    public string ThemeName { get; set; } = string.Empty;

    [JsonPropertyName("matchPercentage")]
    public int MatchPercentage { get; set; }

    [JsonPropertyName("colors")]
    public List<string> Colors { get; set; } = new();

    [JsonPropertyName("rationale")]
    public string Rationale { get; set; } = string.Empty;
}

public class SmartColorPalette
{
    public string ThemeName { get; set; } = string.Empty;

    public int? MatchPercentage { get; set; }

    public IReadOnlyList<string> Colors { get; set; }
        = new List<string>();

    public string Rationale { get; set; } = string.Empty;

    public bool IsFallback { get; set; }

    public string MatchDisplay => IsFallback
        ? "Predefined palette"
        : $"{MatchPercentage}% Match";
}

{% endhighlight %}
{% endtabs %}

The `IsFallback` property distinguishes predefined palettes from AI-generated recommendations, while `MatchDisplay` prevents an estimated match percentage from being displayed for fallback results.

## Generating AI-powered color palettes

Create a `SmartColorPaletteService` to generate palette recommendations using the configured Azure OpenAI service.

To ensure structured output, instruct the AI model to return a JSON array containing three distinct palette recommendations. Each recommendation includes a theme name, a match percentage, five hexadecimal colors, and a rationale.

{% tabs %}
{% highlight c# %}

private string BuildPrompt(string styleDescription)
{
    return $"""
        You are a professional UI/UX color designer.

        Generate color palettes based on the following
        application description:

        {styleDescription}

        Return a valid JSON array containing exactly
        three distinct palette recommendations.

        Each recommendation must contain:
        - themeName: A unique palette name.
        - matchPercentage: An integer between 0 and 100.
        - colors: Five hexadecimal colors in #RRGGBB format.
        - rationale: A brief explanation of the palette.

        Consider the application purpose, visual style,
        color harmony, and readability.

        Sort the recommendations by match percentage
        in descending order.

        Return only valid JSON without Markdown.
        """;
}

{% endhighlight %}
{% endtabs %}

For example, entering *A calm healthcare application with soothing colors* generates palette recommendations based on the application's purpose and preferred visual style.

### Processing and validating the AI response

The `GeneratePalettesAsync` method sends the prompt to Azure OpenAI, deserializes the response, and validates the generated color values before displaying them in the Color Picker.

{% tabs %}
{% highlight c# %}

public async Task<IReadOnlyList<SmartColorPalette>>
    GeneratePalettesAsync(string styleDescription)
{
    if (string.IsNullOrWhiteSpace(styleDescription))
    {
        throw new ArgumentException(
            "An application description is required.",
            nameof(styleDescription));
    }

    try
    {
        string prompt = BuildPrompt(styleDescription);
        string response = await aiService.GetResultsFromAI(prompt);

        if (string.IsNullOrWhiteSpace(response))
            return GetFallbackPalettes();

        var recommendations =
            JsonSerializer.Deserialize<List<ColorPaletteResponse>>(
                response);

        if (recommendations == null)
            return GetFallbackPalettes();

        var palettes = recommendations
            .Where(item =>
                item != null &&
                !string.IsNullOrWhiteSpace(item.ThemeName) &&
                item.Colors != null &&
                item.Colors.Count == 5 &&
                item.Colors.All(IsValidHexColor))
            .Select(item => new SmartColorPalette
            {
                ThemeName = item.ThemeName.Trim(),
                MatchPercentage = Math.Clamp(
                    item.MatchPercentage, 0, 100),
                Colors = item.Colors.ToList(),
                Rationale = item.Rationale,
                IsFallback = false
            })
            .OrderByDescending(item => item.MatchPercentage)
            .DistinctBy(item => item.ThemeName,
                StringComparer.OrdinalIgnoreCase)
            .DistinctBy(item => string.Join(",",
                item.Colors
                    .Select(color => color.ToUpperInvariant())
                    .OrderBy(color => color)))
            .Take(3)
            .ToList();

        return palettes.Count == 3
            ? palettes
            : GetFallbackPalettes();
    }
    catch (JsonException)
    {
        return GetFallbackPalettes();
    }
    catch (HttpRequestException)
    {
        return GetFallbackPalettes();
    }
}

private static bool IsValidHexColor(string value)
{
    return !string.IsNullOrWhiteSpace(value) &&
           Regex.IsMatch(value, "^#[0-9A-Fa-f]{6}$") &&
           Color.TryParse(value, out _);
}

{% endhighlight %}
{% endtabs %}

This implementation:

- Validates the number and format of the generated colors.
- Restricts match percentages to the range of 0 to 100.
- Removes duplicate palette names and color combinations.
- Sorts recommendations by match percentage.
- Returns predefined palettes when three valid AI-generated recommendations are unavailable.

### Handling unavailable AI recommendations

Provide predefined fallback palettes when the AI service returns an empty or invalid response or encounters a handled network failure.

The following example demonstrates how to create a fallback palette.

{% tabs %}
{% highlight c# %}

new SmartColorPalette
{
    ThemeName = "Professional Blue",
    MatchPercentage = null,
    IsFallback = true,
    Colors = new List<string>
    {
        "#1E3A8A",
        "#2563EB",
        "#60A5FA",
        "#DBEAFE",
        "#F8FAFC"
    },
    Rationale = "A predefined professional palette."
};

{% endhighlight %}
{% endtabs %}

The `GetFallbackPalettes` method returns three predefined palettes using the same model structure.

N> Match percentages are AI-estimated relevance scores, not independently validated measurements of palette suitability. Predefined fallback palettes do not have AI-generated match percentages.

## Managing palette recommendations

Create a ViewModel to manage the user description, palette recommendations, and generation state.

The ViewModel contains:

- `StyleInput` to store the application description.
- `IsBusy` to indicate whether palette generation is in progress.
- `FirstPalette`, `SecondPalette`, and `ThirdPalette` to expose the generated recommendations.

Implement property change notifications for these properties to update the user interface when their values change.

{% tabs %}
{% highlight c# %}

public async Task GeneratePaletteAsync()
{
    if (IsBusy || string.IsNullOrWhiteSpace(StyleInput))
        return;

    try
    {
        IsBusy = true;

        var palettes =
            await paletteService.GeneratePalettesAsync(StyleInput);

        FirstPalette = palettes[0];
        SecondPalette = palettes[1];
        ThirdPalette = palettes[2];
    }
    finally
    {
        IsBusy = false;
    }
}

{% endhighlight %}
{% endtabs %}

The `IsBusy` property helps prevent overlapping generation requests. Register the palette service and ViewModel using dependency injection, and assign the ViewModel as the page's binding context.

## Configuring user input and suggested prompts

Add an `Entry` control to accept the application description and a `Button` to initiate palette generation.

{% tabs %}
{% highlight xaml %}

<Grid ColumnDefinitions="*,Auto"
      ColumnSpacing="8">

    <Entry
        x:Name="PromptEntry"
        Text="{Binding StyleInput, Mode=TwoWay}"
        Placeholder="Describe your application..." />

    <Button
        x:Name="GenerateButton"
        Grid.Column="1"
        Text="Generate Palettes"
        Clicked="Button_Clicked" />

</Grid>

{% endhighlight %}
{% endtabs %}

Provide predefined suggestions for healthcare, finance, travel, and e-commerce applications to help users generate palettes without entering a description manually.

The following example demonstrates a suggested prompt.

{% tabs %}
{% highlight xaml %}

<Button
    Text="Healthcare"
    CommandParameter="A calm healthcare application with soothing colors."
    Clicked="PromptChip_Clicked" />

{% endhighlight %}
{% endtabs %}

Update the user description when a suggestion is selected.

{% tabs %}
{% highlight c# %}

private void PromptChip_Clicked(object sender, EventArgs e)
{
    if (sender is Button button &&
        button.CommandParameter is string prompt)
    {
        viewModel.StyleInput = prompt;
    }
}

{% endhighlight %}
{% endtabs %}

Users can modify the selected description before generating the palettes.

## Configuring the .NET MAUI Color Picker

Configure an inline Color Picker for each palette recommendation.

Set the `ColorMode` property to `Palette`, enable inline rendering using the `IsInline` property, and configure the palette layout to display five colors in a single row.

{% tabs %}
{% highlight xaml %}

<VerticalStackLayout Spacing="10">

    <Grid ColumnDefinitions="*,Auto">

        <Label
            Text="{Binding FirstPalette.ThemeName}"
            FontAttributes="Bold" />

        <Label
            Grid.Column="1"
            Text="{Binding FirstPalette.MatchDisplay}" />

    </Grid>

    <inputs:SfColorPicker
        x:Name="FirstColorPicker"
        ColorMode="Palette"
        IsInline="True"
        IsOpen="True"
        PaletteColumnCount="5"
        PaletteRowCount="1"
        PaletteCellSize="40"
        HeightRequest="56"
        ShowRecentColors="False"
        IsActionButtonsVisible="False"
        IsColorModeSwitcherVisible="False"
        HorizontalOptions="Center" />

    <Button
        Text="Select"
        CommandParameter="0"
        Clicked="ApplyPalette_Clicked" />

</VerticalStackLayout>

{% endhighlight %}
{% endtabs %}

Repeat the configuration for the second and third recommendations using their corresponding ViewModel properties and Color Picker instances. Set their Select button command parameters to `1` and `2`, respectively.

For more information, refer to [Color Picker mode](https://help.syncfusion.com/maui/colorpicker/mode) and [Inline rendering](https://help.syncfusion.com/maui/colorpicker/inline-rendering).

## Displaying AI-generated color palettes

Convert the hexadecimal color values returned by the AI service into .NET MAUI `Color` objects and assign them to the [PaletteColors](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Inputs.SfColorPicker.html#Syncfusion_Maui_Inputs_SfColorPicker_PaletteColors) property of the Color Picker.

Use the `SelectedColor` property to select the first color in each palette by default.

{% tabs %}
{% highlight c# %}

private static void SetPaletteColors(
    SfColorPicker picker,
    IEnumerable<string> colors)
{
    var paletteColors = new ObservableCollection<Color>();

    foreach (var color in colors.Take(5))
    {
        if (Color.TryParse(color, out var parsedColor))
        {
            paletteColors.Add(parsedColor);
        }
    }

    picker.PaletteColors = paletteColors;

    if (paletteColors.Count > 0)
    {
        picker.SelectedColor = paletteColors[0];
    }
}

{% endhighlight %}
{% endtabs %}

When the user initiates palette generation, retrieve the recommendations through the ViewModel and update the corresponding Color Picker controls.

{% tabs %}
{% highlight c# %}

private async void Button_Clicked(object sender, EventArgs e)
{
    if (viewModel.IsBusy)
        return;

    if (string.IsNullOrWhiteSpace(viewModel.StyleInput))
    {
        await DisplayAlert(
            "Enter a description",
            "Describe your application or select a suggestion.",
            "OK");

        return;
    }

    try
    {
        GenerateButton.IsEnabled = false;

        await viewModel.GeneratePaletteAsync();

        SelectedPaletteColors = Array.Empty<Color>();

        SetPaletteColors(
            FirstColorPicker, viewModel.FirstPalette!.Colors);

        SetPaletteColors(
            SecondColorPicker, viewModel.SecondPalette!.Colors);

        SetPaletteColors(
            ThirdColorPicker, viewModel.ThirdPalette!.Colors);
    }
    catch (Exception)
    {
        await DisplayAlert(
            "Generation failed",
            "Unable to generate color palettes. Please try again.",
            "OK");
    }
    finally
    {
        GenerateButton.IsEnabled = true;
    }
}

{% endhighlight %}
{% endtabs %}

The theme names and match percentages are updated through ViewModel bindings, while the generated colors are displayed through the `PaletteColors` property.

An `ActivityIndicator` can be bound to `IsBusy` to indicate that palette generation is in progress.

## Selecting a generated color palette

Allow users to select a recommended palette using the Select button associated with each Color Picker.

Retrieve the colors from the corresponding `PaletteColors` collection and store them for subsequent use.

{% tabs %}
{% highlight c# %}

public IReadOnlyList<Color> SelectedPaletteColors
{
    get;
    private set;
} = Array.Empty<Color>();

private void ApplyPalette_Clicked(object sender, EventArgs e)
{
    if (viewModel.IsBusy ||
        sender is not Button button ||
        !int.TryParse(button.CommandParameter?.ToString(),
            out int index))
    {
        return;
    }

    SfColorPicker? picker = index switch
    {
        0 => FirstColorPicker,
        1 => SecondColorPicker,
        2 => ThirdColorPicker,
        _ => null
    };

    if (picker?.PaletteColors is { Count: > 0 })
    {
        SelectedPaletteColors = picker.PaletteColors.ToList();
    }
}

{% endhighlight %}
{% endtabs %}

The selected colors can be used for subsequent application styling or theme customization.

N> Selecting a palette stores its color values. Applying the selected colors to the application theme requires additional implementation.

## Output

The following image demonstrates AI-powered color palette generation, with contextual palette recommendations displayed using inline .NET MAUI Color Picker controls.

![AI-Powered Color Palette Generation in .NET MAUI Color Picker](Images/AIPalette/colorPalette.gif)

**Users can**:

- Generate color palettes from natural language descriptions.
- Select predefined prompts for different application categories.
- Explore three palette recommendations, each containing five colors.
- View theme names and AI-estimated match percentages for generated palettes.
- Select a suitable palette for subsequent application styling.

N> AI-generated palettes should be reviewed for visual consistency, readability, and accessibility before being applied to production applications. Color contrast and accessibility compliance require separate validation.

## See also

- [Getting started with .NET MAUI Color Picker](https://help.syncfusion.com/maui/colorpicker/getting-started)
- [Color Picker mode](https://help.syncfusion.com/maui/colorpicker/mode)
- [Inline rendering in .NET MAUI Color Picker](https://help.syncfusion.com/maui/colorpicker/inline-rendering)
- [Color Picker customization](https://help.syncfusion.com/maui/colorpicker/customization)
- [AI solution prerequisites](https://help.syncfusion.com/maui/smartaisolutions/prerequisites)