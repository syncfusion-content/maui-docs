---
layout: post
title: Errors and resilience in .NET MAUI AI AssistView | Syncfusion®
description: Learn how to report, classify and recover from errors in Syncfusion® .NET MAUI AI AssistView, including retries, offline queuing and timeouts.
platform: MAUI
control: SfAIAssistView
documentation: ug
---

# Errors and resilience in .NET MAUI AI AssistView

The [SfAIAssistView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.html) classifies failures, shows them inline, and schedules recovery. Your application still calls the model, cancels calls, and decides whether a retry is safe. The control does not run a model or a tool call.

## Report a failure

Set the `Error` property of an `AssistItem` to an `AssistError` that describes the failure. The control shows the error below the partial response, if any, and raises the `ErrorOccurred` event.

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="16" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView assistView = new SfAIAssistView();

        var request = new AssistItem { Text = "Explain this result", IsRequested = true };
        assistView.AssistItems.Add(request);

        var response = new AssistItem { RequestItem = request, Text = "Partial response" };
        assistView.AssistItems.Add(response);

        response.Error = new AssistError(AssistErrorCategory.Timeout)
        {
            RunId = "run-1001",
            Exception = new System.TimeoutException("The response stopped after 30 seconds."),
        };

        this.Content = assistView;
    }
}
{% endhighlight %}
{% endtabs %}

The default error view shows only the localized text for the category. Set `AssistError.Message` only when you supply localized text that is safe for end users.

N> To clear an error, set `Error` to `null`.

## Assist error

An `AssistError` describes one failure. Create it with one defined `AssistErrorCategory` value. Combined flags are not allowed.

- [Category](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistError.html): The `AssistErrorCategory` of the failure. The constructor sets it. The category selects the default `AllowRetry` value, the default message, and whether the error appears inline. See the Error categories section.
- [AllowRetry](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistError.html): A `bool` that states whether the host can retry the failed request. Each category sets a default. Set this property to override the default. The automatic retry reads it.
- [RetryAfter](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistError.html): A `TimeSpan?` that gives the delay before a retry. The delay counts from the moment the control reports the error. Automatic retries wait at least this long. The **Retry** action is unavailable until the delay passes. Set it for `RateLimited` and `ServiceUnavailable` errors. Use `AssistError.ParseRetryAfter` to convert a `Retry-After` header, which holds either a number of seconds or an HTTP date, into a `TimeSpan`.
- [HttpStatus](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistError.html): An `int?` for the HTTP status code of the failed call. The control stores this value and does not read it. Use it for your own logging and diagnostics.
- [RunId](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistError.html): A `string?` that identifies the failed run in your service. Use it to match a failure to your logs. Generate a new run ID for each retry, because a retry is a new run.
- [Attempt](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistError.html): An `int` that counts the failed attempts for the response, starting at `1`. The control sets this value when it reports the error. Read it in the `ErrorOccurred` or `ItemRetrying` handler. Do not rely on a value that you set.
- [Message](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistError.html): A `string?` that replaces the default category text. Use it only for localized text that is safe to show to end users. When this property is `null`, the view shows the localized category text.
- [Exception](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistError.html): The original `Exception` for diagnostics. The view never shows it to end users. Log it in your own code.
- [Actions](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.AssistError.html): An `IList<AssistErrorAction>` of recovery actions. The view shows each action as a button below the error. Each `AssistErrorAction` has a `Text` for the button label, a `Command` to run, and an optional `CommandParameter`. The view disables the button when the command's `CanExecute` returns `false`. If the command throws, the view reports a `Client` error and does not show the exception text.

The following example sets the properties for a rate-limited request:

{% tabs %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="13 15 16 21 24 27" %}

using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        SfAIAssistView assistView = new SfAIAssistView();
        AssistItem response = new AssistItem();
        assistView.AssistItems.Add(response);

        var error = new AssistError(AssistErrorCategory.RateLimited)
        {
            RetryAfter = AssistError.ParseRetryAfter("30"),
            HttpStatus = 429,
            RunId = "run-1002",
            Exception = new System.Exception("The service returned HTTP 429."),
        };

        error.Actions.Add(new AssistErrorAction
        {
            Text = "Change plan",
            Command = new Command(() => System.Diagnostics.Debug.WriteLine("Change plan selected.")),
        });

        response.Error = error;

        this.Content = assistView;
    }
}
{% endhighlight %}
{% endtabs %}

## Error categories

Each `AssistError` has one category. The `AssistErrorCategory` enum has flags, but an error accepts a single value.

The **AllowRetry default** column shows the value that each category sets in the constructor.

| Category | Meaning | AllowRetry default |
| --- | --- | --- |
| `Network` | The connection to the service failed. | Yes |
| `Offline` | A request could not be sent while the view was offline. | Yes |
| `HostConnection` | The connection to the host runtime was interrupted. | Yes |
| `Timeout` | The response showed no activity within the allowed time. | Yes |
| `RateLimited` | The service limited the request rate. | Yes |
| `QuotaExceeded` | A usage quota or billing limit was reached. | No |
| `Unauthenticated` | Sign-in is required or has expired. | Yes |
| `Forbidden` | The current identity cannot perform the operation. | No |
| `BadRequest` | The service rejected the request parameters. | No |
| `ContextLengthExceeded` | The input exceeds the model context window. | No |
| `ContentFiltered` | A safety policy prevented the response. | No |
| `Server` | The service failed while it handled the request. | Yes |
| `ServiceUnavailable` | The service is temporarily unavailable. | Yes |
| `MalformedStream` | The response stream is invalid or incomplete. | Yes |
| `Client` | A host handler or hook failed. | No |
| `Render` | A message part could not be rendered. | No |
| `Template` | A host-supplied template failed. | No |
| `Resource` | A resource could not be loaded. | Yes |
| `Clipboard` | A clipboard operation failed. | Yes |
| `Suggestions` | A suggestion source failed. | Yes |
| `Speech` | Speech recognition or synthesis failed. | No |
| `Storage` | A persistence operation failed. | Yes |
| `Unknown` | The failure has no more specific category. | No |

## Retry a response

Assign a command to the `ItemRetryCommand` property. The view runs this command when the user asks for a retry or when an automatic retry starts. The command receives a `RetryContext` when alternative responses are enabled and the retried response is eligible for grouping. Otherwise, it receives the retried response. A retry does not add a new user message.

{% tabs %}
{% highlight xaml hl_lines="2 3" %}

<syncfusion:SfAIAssistView x:Name="assistView"
                           EnableAlternativeResponses="True"
                           ItemRetryCommand="{Binding RetryCommand}" />

{% endhighlight %}
{% highlight c# hl_lines="11 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage(IChatService chatService)
    {
        InitializeComponent();
        SfAIAssistView assistView = new SfAIAssistView();
        ViewModel viewModel = new ViewModel(assistView, chatService);
        assistView.BindingContext = viewModel;
        assistView.EnableAlternativeResponses = true;
        assistView.SetBinding(SfAIAssistView.ItemRetryCommandProperty, "RetryCommand");
        this.Content = assistView;
    }
}

{% endhighlight %}
{% endtabs %}

The command calls `IChatService`, a service in your app that wraps your model and returns the response text for a prompt. The view model keeps a reference to the view because only `SfAIAssistView.AddAlternativeResponse` adds the new response to the response group.

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" %}

using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    private readonly SfAIAssistView assistView;
    private readonly IChatService chatService;

    public ViewModel(SfAIAssistView assistView, IChatService chatService)
    {
        this.assistView = assistView;
        this.chatService = chatService;

        RetryCommand = new Command<RetryContext>(async context =>
        {
            string text = await this.chatService.GetResponseTextAsync(context.Request.Text);
            var response = new AssistItem { Text = text, RequestItem = context.Request };
            this.assistView.AddAlternativeResponse(context.ResponseGroup, response);
        });
    }

    public ICommand RetryCommand { get; }
}

{% endhighlight %}
{% endtabs %}

When `EnableAlternativeResponses` is `True`, the `RetryContext` provides these values:

- `Trigger`: `User`, `Automatic`, or `Reconnect`.
- `ReplacesCurrent`: Whether the new response replaces the current response. The control replaces only an empty failed response. Otherwise it adds the new response as another version.
- `ResponseGroup`: The group that holds the response versions. Pass it to `AddAlternativeResponse` so later retries use the same group.

### Automatic retries

The view retries some errors on its own. The retry policy is fixed in this release, so you cannot change its values. The defaults are:

- `MaxRetries`: `2` retries after the first attempt.
- `BaseDelay`: `1` second. The maximum delay doubles on each attempt.
- `MaxDelay`: `30` seconds. This value caps the maximum delay.
- Categories: `Network`, `Server`, `ServiceUnavailable`, `HostConnection`, and `MalformedStream`.

The view waits a random time between zero and the maximum delay. It waits at least the `RetryAfter` value of the error. The view makes at most one automatic retry for a `HostConnection` error. A `Timeout` error is not retried automatically.

To stop automatic retries, cancel the `ItemRetrying` event for the `Automatic` trigger. See the Using the ItemRetrying event section.

## Reauthenticate

Set the [ReAuthenticationHandler](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ReAuthenticationHandler) property to a function that refreshes the user's sign-in. The function receives the `AssistError` and a `CancellationToken`, and returns a `Task<bool>`. Return `true` to retry the request once. Return `false`, or let the call exceed `ReAuthenticationTimeout` (default `30` seconds), to keep the error on screen.

The handler is a delegate, so set it in code-behind. The following example sets the handler in the page constructor. The view model calls the app's own `IAuthService`, which returns `true` when the user signs in again.

{% tabs %}
{% highlight xaml %}

<syncfusion:SfAIAssistView x:Name="assistView" />

{% endhighlight %}
{% highlight c# hl_lines="9" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage(IAuthService authService)
    {
        InitializeComponent();
        ViewModel viewModel = new ViewModel(authService);
        assistView.ReAuthenticationHandler = viewModel.RefreshSignInAsync;
    }
}

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="14" %}

using System.Threading;
using System.Threading.Tasks;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    private readonly IAuthService authService;

    public ViewModel(IAuthService authService)
    {
        this.authService = authService;
    }

    public Task<bool> RefreshSignInAsync(AssistError error, CancellationToken cancellationToken)
    {
        System.Diagnostics.Debug.WriteLine($"Sign in again after the {error.Category} error.");
        return this.authService.SignInAsync(cancellationToken);
    }
}

{% endhighlight %}
{% endtabs %}

## Offline queue

The view tracks connectivity from the `IsOffline` property. It combines platform connectivity signals, the outcome of recent requests, and an optional `ConnectivityProbe`. The view calls `IsServiceReachableAsync` on the probe while it is offline. After a failed check, it waits 2 seconds, then doubles the wait each time, up to 30 seconds.

While the view is offline, requests that the user sends are queued:

- `EnableOfflineQueue` is `True` by default.
- `OfflineQueueLimit` is `3` by default. It sets the maximum number of queued requests.
- `OfflineQueueExpiry` is `24` hours by default. It sets how long a queued request stays valid.

The view sends queued requests when the connection returns.

### Using a connectivity probe

Implement the `IAssistConnectivityProbe` interface to check that your service is reachable. The probe supplements the platform connectivity signal. It does not replace it. Keep the check lightweight and honor the cancellation token, because the view calls the probe repeatedly while it is offline.

{% tabs %}
{% highlight c# tabtitle="ServiceProbe.cs" hl_lines="15 19" %}

using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;
using Syncfusion.Maui.AIAssistView;

public class ServiceProbe : IAssistConnectivityProbe
{
    private readonly HttpClient httpClient;

    public ServiceProbe(HttpClient httpClient)
    {
        this.httpClient = httpClient;
    }

    public async Task<bool> IsServiceReachableAsync(CancellationToken cancellationToken)
    {
        try
        {
            using HttpResponseMessage response = await this.httpClient.GetAsync("https://api.example.com/health", cancellationToken);
            return response.IsSuccessStatusCode;
        }
        catch (HttpRequestException)
        {
            return false;
        }
    }
}

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10" %}

using System.Net.Http;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage(HttpClient httpClient)
    {
        InitializeComponent();
        SfAIAssistView assistView = new SfAIAssistView();
        assistView.ConnectivityProbe = new ServiceProbe(httpClient);

        this.Content = assistView;
    }
}

{% endhighlight %}
{% endtabs %}

## Timeouts and stopping

The view watches each response for activity. It reports a `Timeout` error when a deadline passes:

- [FirstActivityTimeout](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html): `120` seconds from the submitted request to the first response activity.
- [InactivityTimeout](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html): `60` seconds between response activity signals.

Set either property to `TimeSpan.Zero` to turn off that deadline.

When a timeout occurs, cancel the model call in your `ErrorOccurred` handler. When the user selects **Stop**, the view keeps the content that arrived. Discard any late result from the cancelled call in your code.

## Continue an interrupted response

Set `CanContinue` on an `AssistItem` only when your service can continue a truncated response. The view shows a continue action under the error. When the response has no error, the view shows the action in the response status area instead.

### Using the item continue command

The [ItemContinueCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ItemContinueCommand) runs when the user selects the continue action. It receives a [ContinueContext](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ContinueContext.html). Its `Response` is the response to extend. Its `Request` is the request that produced the response, or `null` when the view cannot find it.

Before the command runs, the view clears the `Error` of the response and starts the timeout watch. The action is disabled while the view is offline or a response is being generated. The view does not create a new user message for the continuation.

The view model calls `ChatService`, a class in your app that sends the request and the partial response to your model and returns the text that follows.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="6" %}

<ContentPage.BindingContext>
    <local:ViewModel />
</ContentPage.BindingContext>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ItemContinueCommand="{Binding ContinueCommand}" />

{% endhighlight %}
{% highlight c# tabtitle="ViewModel.cs" hl_lines="11 18" %}

using System.Windows.Input;
using Microsoft.Maui.Controls;
using Syncfusion.Maui.AIAssistView;

public class ViewModel
{
    private readonly ChatService chatService = new ChatService();

    public ViewModel()
    {
        ContinueCommand = new Command<ContinueContext>(async context =>
        {
            string remainingText = await this.chatService.GetContinuationTextAsync(context.Request?.Text, context.Response.Text);
            context.Response.Text += remainingText;

            if (context.Response is AssistItem response)
            {
                response.CanContinue = false;
            }
        });
    }

    public ICommand ContinueCommand { get; }
}

{% endhighlight %}
{% endtabs %}

Set `CanContinue` to `false` when the response is complete, or the action stays visible.

For a resumable stream, set `IsReconnecting` to `true` while you reattach. While it is `true`, the response status shows **Reconnecting**.

## Migrate from error message

The `ErrorMessage` property on `AssistItem` and `IAssistItem` is obsolete. Existing code still compiles and still hides the response content, but set `Error` in new code. Replace each string with a category:

| Existing usage | Replacement |
| --- | --- |
| `item.ErrorMessage = "Request failed"` | `item.Error = new AssistError(AssistErrorCategory.Server)` |
| A string with no category | A category, plus `RetryAfter`, `HttpStatus`, `RunId`, and `Exception` where they apply |
| A custom message for the user | `AssistError.Message`, with text that is safe to show |

When both properties are set, the view uses `Error` and ignores `ErrorMessage`. An `ErrorMessage` string with no `Error` maps to the `Unknown` category, which allows retries.

## Accessibility

The view announces each new error, each retry, and the moment a retry becomes available to screen readers.

N> Test the announcements with the screen reader on each target platform. The results depend on the platform and the assistive technology.

## Error handling customization

Set the [ErrorTemplate](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ErrorTemplate) property to replace the default error view. The template receives the `AssistError` as its binding context, so you can bind to its `Message` and other properties.

{% tabs %}
{% highlight xaml hl_lines="13 22" %}

<ContentPage.Resources>
    <ResourceDictionary>
        <DataTemplate x:Key="errorTemplate">
            <Border Padding="12"
                    Stroke="#C2410C"
                    StrokeShape="RoundRectangle 8">

                <VerticalStackLayout Spacing="8">
                    <Label Text="{Binding Message}"
                           FontAttributes="Bold" />

                    <Button Text="Contact support"
                            Command="{Binding Source={x:Reference sfAIAssistView}, Path=BindingContext.ContactSupportCommand}"
                            CommandParameter="{Binding}" />
                </VerticalStackLayout>
            </Border>
        </DataTemplate>
    </ResourceDictionary>
</ContentPage.Resources>

<syncfusion:SfAIAssistView x:Name="sfAIAssistView"
                           ErrorTemplate="{StaticResource errorTemplate}" />

{% endhighlight %}

{% highlight c# hl_lines="14 20" %}

using Microsoft.Maui;
using Microsoft.Maui.Controls;
using Microsoft.Maui.Controls.Shapes;
using Microsoft.Maui.Graphics;
using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();

        SfAIAssistView assistView = new SfAIAssistView();
        assistView.ErrorTemplate = new DataTemplate(() =>
        {
            Label message = new Label { FontAttributes = FontAttributes.Bold };
            message.SetBinding(Label.TextProperty, "Message");

            Button contactSupport = new Button { Text = "Contact support" };
            contactSupport.SetBinding(Button.CommandProperty, new Binding("BindingContext.ContactSupportCommand", source: assistView));
            contactSupport.SetBinding(Button.CommandParameterProperty, new Binding("."));

            VerticalStackLayout content = new VerticalStackLayout { Spacing = 8 };
            content.Children.Add(message);
            content.Children.Add(contactSupport);

            return new Border
            {
                Padding = new Thickness(12),
                Stroke = Color.FromArgb("#C2410C"),
                StrokeShape = new RoundRectangle { CornerRadius = new CornerRadius(8) },
                Content = content
            };
        });
        this.Content = assistView;
    }
}
{% endhighlight %}
{% endtabs %}

Set `Message` to localized, user-safe text when you use this template.

N> A custom template replaces the whole error part. The view does not show its default banner, the **Retry** and **Continue** buttons, or the `Actions` buttons. Add the buttons that the error needs to your template. The template cannot start the view's own retry, so bind its buttons to your own commands.

## Events and commands

### Error occurred event

The [ErrorOccurred](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html) event is raised when the view reports an error. The [ErrorOccurredEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ErrorOccurredEventArgs.html) provide the `Error`, the `Item` that failed, and the `Stage` where the failure occurred. The `Stage` is one of `Submit`, `Generation`, `Render`, `Handler`, `Template`, `Storage`, `Speech`, or `Clipboard`. If a handler throws an exception, the view reports a `Client` error to the other handlers.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="assistView"
                           ErrorOccurred="OnErrorOccurred" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12 13" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnErrorOccurred(object sender, ErrorOccurredEventArgs args)
    {
        System.Diagnostics.Debug.WriteLine($"Error {args.Error.Category} at stage {args.Stage}.");
        if (args.Error.Category == AssistErrorCategory.Timeout)
        {
            System.Diagnostics.Debug.WriteLine("Timeout reached. Cancel the model call for this response.");
        }
    }
}

{% endhighlight %}
{% endtabs %}

#### Item retrying event

The [ItemRetrying](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html) event is raised before the view starts a retry. It is raised only when `ItemRetryCommand` is set and the command's `CanExecute` returns `true`. The [ItemRetryingEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ItemRetryingEventArgs.html) provide the `Item`, the `Trigger` (`User`, `Automatic`, or `Reconnect`), the `Attempt` number, and the `Delay` before the retry. The first retry has the attempt number `2`. Set `Cancel` to `true` to stop the retry.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="assistView"
                           ItemRetrying="OnItemRetrying" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 13 15" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnItemRetrying(object sender, ItemRetryingEventArgs args)
    {
        // Stop automatic retries before attempt 4.
        if (args.Trigger == AssistRetryTrigger.Automatic && args.Attempt > 3)
        {
            args.Cancel = true;
        }
    }
}

{% endhighlight %}
{% endtabs %}

#### Connectivity changed event

The [ConnectivityChanged](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html) event is raised when the view goes offline or comes back online. The [ConnectivityChangedEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.ConnectivityChangedEventArgs.html) provide `IsOffline` and the `Source` of the change. The `Source` is one of `Platform`, `RequestFailure`, `RequestSuccess`, or `Host`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}

<syncfusion:SfAIAssistView x:Name="assistView"
                           ConnectivityChanged="OnConnectivityChanged" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="10 12" %}

using Syncfusion.Maui.AIAssistView;

public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
    }

    private void OnConnectivityChanged(object sender, ConnectivityChangedEventArgs args)
    {
        System.Diagnostics.Debug.WriteLine($"Offline={args.IsOffline}, source={args.Source}");
    }
}

{% endhighlight %}
{% endtabs %}

The view runs two commands for recovery actions. Bind each command to a command in your view model. The view runs the command when the user selects the matching action, and it checks `CanExecute` first. Each command has its snippet in the section that explains its feature, so the setup code stays next to the rules that apply to it.

#### Item retry command

The [ItemRetryCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ItemRetryCommand) runs when the user selects **Retry** or when an automatic retry starts. It receives a `RetryContext` when alternative responses are enabled and the response is eligible for grouping. See the Retry a response section for the XAML and C# setup and the `RetryContext` values.

Keep request cancellation, duplicate request prevention, and retry safety in your own code. The control cannot tell whether a provider already ran a side effect.

#### Item continue command

The [ItemContinueCommand](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html#Syncfusion_Maui_AIAssistView_SfAIAssistView_ItemContinueCommand) runs when the user selects **Continue**. It receives a `ContinueContext`. The view offers the action only when the response has `CanContinue` set to `true`. See the Continue an interrupted response section for the XAML and C# setup.
