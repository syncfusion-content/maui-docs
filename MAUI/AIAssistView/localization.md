---
layout: post
title: Localization in .NET MAUI AI AssistView control | Syncfusion®
description: Learn here all about the localization feature of Syncfusion® .NET MAUI AI AssistView control and its elements, and more
platform: MAUI
control: SfAIAssistView
documentation: ug
---

# Localization in .NET MAUI AI AssistView

`Localization` is the process of translating application resources into different languages for specific cultures. The [SfAIAssistView](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.AIAssistView.SfAIAssistView.html) can be localized by adding `resx` resource files. The `SfAIAssistView` allows you to localize the following built-in strings to suit your application’s language and culture:

<table>
<tr>
<th> Name </th>
<th> Value </th>
</tr>
<tr>
<td> HeaderText </td>
<td> How can I help you? </td>
</tr>
<tr>
<td> EditorPlaceholder </td>
<td> Type here... </td>
</tr>
<tr>
<td> Processing </td>
<td> Processing </td>
</tr>
<tr>
<td> AttachFiles </td>
<td> Attach Files </td>
</tr>
<tr>
<td> Chat </td>
<td> Chat </td>
</tr>
<tr>
<td> NewChat </td>
<td> New chat </td>
</tr>
<tr>
<td> TemporaryChat </td>
<td> Temporary chat </td>
</tr>
<tr>
<td> TemporaryChatBannerText </td>
<td> Temporary chat </td>
</tr>
<tr>
<td> RequestCopied </td>
<td> Request copied! </td>
</tr>
<tr>
<td> ResponseCopied </td>
<td> Response copied! </td>
</tr>
<tr>
<td> ConversationDeleteSuccess </td>
<td> Chat deleted successfully </td>
</tr>
<tr>
<td> MaximumUploadItemsExceeded </td>
<td> Maximum {0} items can be uploaded at a time. </td>
</tr>
<tr>
<td> NetworkError </td>
<td> Network error. Please check your connection. </td>
</tr>
<tr>
<td> MicrophonePermissionDenied </td>
<td> Microphone permission denied </td>
</tr>
<tr>
<td> NoSpeechDetected </td>
<td> No speech detected. Please try again. </td>
</tr>
<tr>
<td> VoiceRecognitionError </td>
<td> Voice recognition failed </td>
</tr>
<tr>
<td> VoiceRecognitionTimeout </td>
<td> Recognition timeout. Please try again. </td>
</tr>
<tr>
<td> MyChatsTitle </td>
<td> My Chats </td>
</tr>
<tr>
<td> ConversationHistoryNewChat </td>
<td> New chat </td>
</tr>
<tr>
<td> AgentsTitle </td>
<td> Agents </td>
</tr>
<tr>
<td> SearchChat </td>
<td> Search Chat </td>
</tr>
<tr>
<td> ConversationSearchPlaceholder </td>
<td> Search conversations </td>
</tr>
<tr>
<td> SearchNoResults </td>
<td> No results found </td>
</tr>
<tr>
<td> SearchHistoryToday </td>
<td> Today </td>
</tr>
<tr>
<td> SearchHistoryYesterday </td>
<td> Yesterday </td>
</tr>
<tr>
<td> SearchHistoryLastWeek </td>
<td> Last Week </td>
</tr>
<tr>
<td> SearchHistoryLastMonth </td>
<td> Last Month </td>
</tr>
<tr>
<td> SearchHistoryOlder </td>
<td> Older </td>
</tr>
<tr>
<td> Filter </td>
<td> Filter </td>
</tr>
<tr>
<td> FilterAll </td>
<td> All </td>
</tr>
<tr>
<td> FilterToday </td>
<td> Today </td>
</tr>
<tr>
<td> FilterYesterday </td>
<td> Yesterday </td>
</tr>
<tr>
<td> FilterLast7Days </td>
<td> Last 7 Days </td>
</tr>
<tr>
<td> FilterLast30Days </td>
<td> Last 30 Days </td>
</tr>
<tr>
<td> RenameConversation </td>
<td> Rename </td>
</tr>
<tr>
<td> PinConversation </td>
<td> Pin </td>
</tr>
<tr>
<td> UnpinConversation </td>
<td> Unpin </td>
</tr>
<tr>
<td> DeleteConversation </td>
<td> Delete </td>
</tr>
<tr>
<td> RenameChatTitle </td>
<td> Rename this chat </td>
</tr>
<tr>
<td> RenameChatPlaceholder </td>
<td> Conversation name </td>
</tr>
<tr>
<td> RenameChatButton </td>
<td> Rename </td>
</tr>
<tr>
<td> RenameChatCancelButton </td>
<td> Cancel </td>
</tr>
<tr>
<td> DeleteChatTitle </td>
<td> Delete chat? </td>
</tr>
<tr>
<td> DeleteChatConfirmation </td>
<td> Do you want to delete this chat permanently? </td>
</tr>
<tr>
<td> DeleteChatButton </td>
<td> Delete </td>
</tr>
<tr>
<td> DeleteChatCancelButton </td>
<td> Cancel </td>
</tr>
<tr>
<td> PromptGallery </td>
<td> Prompt Gallery </td>
</tr>
<tr>
<td> PromptLibrarySearchPlaceholder </td>
<td> Search prompts </td>
</tr>
<tr>
<td> PromptLibraryEmptyView </td>
<td> No prompts available </td>
</tr>
<tr>
<td> Sources </td>
<td> Sources </td>
</tr>
<tr>
<td> SourcesTitle </td>
<td> Sources </td>
</tr>
<tr>
<td> CitationsTitle </td>
<td> Citations </td>
</tr>
<tr>
<td> ConversationArchiveSuccess </td>
<td> Chat archived successfully </td>
</tr>
<tr>
<td> ConversationUnarchiveSuccess </td>
<td> Chat unarchived successfully </td>
</tr>
<tr>
<td> MaximumFileSizeExceeded </td>
<td> Each file must be {0} MB or smaller. </td>
</tr>
<tr>
<td> UnsupportedFileType </td>
<td> This file type is not supported. </td>
</tr>
<tr>
<td> AttachmentPermissionDenied </td>
<td> Permission denied while reading the dropped file. </td>
</tr>
<tr>
<td> AttachmentReadFailed </td>
<td> The dropped file could not be read. </td>
</tr>
<tr>
<td> DropFilesTitle </td>
<td> Drop files to add them to the chat </td>
</tr>
<tr>
<td> DropFilesDetail </td>
<td> Up to {0} files, {1} MB each </td>
</tr>
<tr>
<td> AIGenerated </td>
<td> AI-generated </td>
</tr>
<tr>
<td> GeneratedContent </td>
<td> Generated content </td>
</tr>
<tr>
<td> GeneratingContent </td>
<td> Generating content... </td>
</tr>
<tr>
<td> ReadOnly </td>
<td> Read-only </td>
</tr>
<tr>
<td> Submitted </td>
<td> Submitted </td>
</tr>
<tr>
<td> SelectedPrefix </td>
<td> Selected: </td>
</tr>
<tr>
<td> ArchiveConversation </td>
<td> Archive </td>
</tr>
<tr>
<td> UnarchiveConversation </td>
<td> Unarchive </td>
</tr>
<tr>
<td> ArchivedConversations </td>
<td> Archived </td>
</tr>
<tr>
<td> ConversationHistoryTitle </td>
<td> Assistant </td>
</tr>
<tr>
<td> SearchHistoryPinned </td>
<td> Pinned </td>
</tr>
<tr>
<td> ConversationPrevious7Days </td>
<td> Previous 7 Days </td>
</tr>
<tr>
<td> AlternativePosition </td>
<td> {0} / {1} </td>
</tr>
<tr>
<td> AlternativeVersionDescription </td>
<td> Version {0} of {1} </td>
</tr>
<tr>
<td> PreviousVersion </td>
<td> Previous version </td>
</tr>
<tr>
<td> NextVersion </td>
<td> Next version </td>
</tr>
<tr>
<td> AlternativeNavigationWait </td>
<td> Wait for the response to finish or stop it </td>
</tr>
<tr>
<td> LoadingMessageDefault </td>
<td> Generating response </td>
</tr>
<tr>
<td> LoadingAccessibilityDescription </td>
<td> AI is generating a response. </td>
</tr>
<tr>
<td> LoadingMessageUnderstanding </td>
<td> Understanding request </td>
</tr>
<tr>
<td> LoadingMessageDrafting </td>
<td> Drafting response </td>
</tr>
<tr>
<td> LoadingMessageAlmostReady </td>
<td> Almost ready </td>
</tr>
<tr>
<td> EditorActionButtonTooltip </td>
<td> Attach file </td>
</tr>
<tr>
<td> EditorMicrophoneButtonTooltip </td>
<td> Start dictation </td>
</tr>
<tr>
<td> EditorStopMicrophoneButtonTooltip </td>
<td> Stop dictation </td>
</tr>
<tr>
<td> EditorSendButtonTooltip </td>
<td> Send prompt </td>
</tr>
<tr>
<td> EditorExpandTooltip </td>
<td> Expand editor </td>
</tr>
<tr>
<td> EditorCollapseTooltip </td>
<td> Collapse editor </td>
</tr>
<tr>
<td> PromptLabMoreItemViewTooltip </td>
<td> More prompts </td>
</tr>
<tr>
<td> PromptLibExpandPromptsTooltip </td>
<td> Expand prompts </td>
</tr>
<tr>
<td> PromptLibCollapsePromptsTooltip </td>
<td> Collapse prompts </td>
</tr>
<tr>
<td> ToolbarMoreOptionTooltip </td>
<td> More settings </td>
</tr>
<tr>
<td> ToolbarNewChatTooltip </td>
<td> New chat </td>
</tr>
<tr>
<td> ToolbarTemporaryChatTooltip </td>
<td> Temporary chat </td>
</tr>
<tr>
<td> ConversationPanelIconTooltip </td>
<td> Open conversation panel </td>
</tr>
<tr>
<td> ConversationNewChatTooltip </td>
<td> Start new chat </td>
</tr>
<tr>
<td> ConversationSearchBarTooltip </td>
<td> Search conversations </td>
</tr>
<tr>
<td> ConversationIncognitoIconTooltip </td>
<td> Incognito chat </td>
</tr>
<tr>
<td> ConversationAgentExpandCollapseTooltip </td>
<td> Expand or collapse agents </td>
</tr>
<tr>
<td> ConversationHistoryExpandCollapseTooltip </td>
<td> Expand or collapse conversation history </td>
</tr>
<tr>
<td> ConversationItemMoreOptionTooltip </td>
<td> More options </td>
</tr>
<tr>
<td> RequestActionViewTooltip </td>
<td> More options </td>
</tr>
<tr>
<td> ResponseActionViewTooltip </td>
<td> More options </td>
</tr>
<tr>
<td> StopRespondingViewTooltip </td>
<td> Stop responding </td>
</tr>
<tr>
<td> ResponseActionStopReadAloudTooltip </td>
<td> Stop read aloud </td>
</tr>
<tr>
<td> ResponseActionPlayReadAloudTooltip </td>
<td> Play read aloud </td>
</tr>
<tr>
<td> ResponseActionPauseReadAloudTooltip </td>
<td> Pause read aloud </td>
</tr>
<tr>
<td> ScrollToBottomTooltip </td>
<td> Scroll to bottom </td>
</tr>
<tr>
<td> ImagePreviewBackButtonTooltip </td>
<td> Back </td>
</tr>
<tr>
<td> FooterSuggestionPreviousTooltip </td>
<td> Previous suggestions </td>
</tr>
<tr>
<td> FooterSuggestionNextTooltip </td>
<td> Next suggestions </td>
</tr>
<tr>
<td> SourcesPanelCloseButtonTooltip </td>
<td> Close </td>
</tr>
<tr>
<td> PromptLibCloseButtonTooltip </td>
<td> Close </td>
</tr>
<tr>
<td> PromptLibFlyoutCloseButtonTooltip </td>
<td> Close </td>
</tr>
<tr>
<td> PromptLibMenuButtonTooltip </td>
<td> Menu </td>
</tr>
<tr>
<td> ConversationPanelIconExpandTooltip </td>
<td> Expand sidebar </td>
</tr>
<tr>
<td> ConversationPanelIconCollapseTooltip </td>
<td> Collapse sidebar </td>
</tr>
<tr>
<td> ConversationAgentExpandTooltip </td>
<td> Expand agents </td>
</tr>
<tr>
<td> ConversationAgentCollapseTooltip </td>
<td> Collapse agents </td>
</tr>
<tr>
<td> ConversationHistoryExpandTooltip </td>
<td> Expand history </td>
</tr>
<tr>
<td> ConversationHistoryCollapseTooltip </td>
<td> Collapse history </td>
</tr>
<tr>
<td> ConversationArchivedExpandCollapseTooltip </td>
<td> Expand or collapse archived conversations </td>
</tr>
<tr>
<td> ConversationArchivedExpandTooltip </td>
<td> Expand archived </td>
</tr>
<tr>
<td> ConversationArchivedCollapseTooltip </td>
<td> Collapse archived </td>
</tr>
<tr>
<td> RequestActionEditTooltip </td>
<td> Edit </td>
</tr>
<tr>
<td> RequestActionCopyTooltip </td>
<td> Copy </td>
</tr>
<tr>
<td> ResponseActionCopyTooltip </td>
<td> Copy </td>
</tr>
<tr>
<td> ResponseActionRetryTooltip </td>
<td> Retry </td>
</tr>
<tr>
<td> ResponseActionLikeTooltip </td>
<td> Like </td>
</tr>
<tr>
<td> ResponseActionDislikeTooltip </td>
<td> Dislike </td>
</tr>
<tr>
<td> ResponseActionReadAloudTooltip </td>
<td> Read aloud </td>
</tr>
<tr>
<td> ResponseContextMenuToday </td>
<td> Today </td>
</tr>
<tr>
<td> ResponseContextMenuYesterday </td>
<td> Yesterday </td>
</tr>
<tr>
<td> ResponseLogTitle </td>
<td> Response details </td>
</tr>
<tr>
<td> ResponseLogDetails </td>
<td> Details </td>
</tr>
<tr>
<td> ResponseLogDuration </td>
<td> Duration </td>
</tr>
<tr>
<td> ResponseLogFirstToken </td>
<td> First token </td>
</tr>
<tr>
<td> ResponseLogFirstTokenHint </td>
<td> Time from accepted submission until first visible content was received, not painted </td>
</tr>
<tr>
<td> ResponseLogSpeed </td>
<td> Speed </td>
</tr>
<tr>
<td> ResponseLogInputTokens </td>
<td> Input tokens </td>
</tr>
<tr>
<td> ResponseLogCachedInput </td>
<td> Cached input </td>
</tr>
<tr>
<td> ResponseLogOutputTokens </td>
<td> Output tokens </td>
</tr>
<tr>
<td> ResponseLogToolCalls </td>
<td> Tool calls </td>
</tr>
<tr>
<td> ResponseLogEstimated </td>
<td> Estimated </td>
</tr>
<tr>
<td> ResponseLogStopped </td>
<td> Stopped </td>
</tr>
<tr>
<td> ResponseLogFailed </td>
<td> Failed </td>
</tr>
<tr>
<td> ResponseLogFiltered </td>
<td> Filtered </td>
</tr>
<tr>
<td> ResponseLogClose </td>
<td> Close </td>
</tr>
<tr>
<td> ResponseLogSeconds </td>
<td> s </td>
</tr>
<tr>
<td> ResponseLogTokensPerSecond </td>
<td> tok/s </td>
</tr>
<tr>
<td> ResponseLogHint </td>
<td> Activate to show response details </td>
</tr>
<tr>
<td> ResponseLogExpanded </td>
<td> Expanded response details </td>
</tr>
<tr>
<td> ResponseLogCollapsed </td>
<td> Collapsed response details </td>
</tr>
<tr>
<td> ConversationNoItems </td>
<td> No chats yet. </td>
</tr>
<tr>
<td> ExportThisChat </td>
<td> Export this chat </td>
</tr>
<tr>
<td> ExportCopy </td>
<td> Copy </td>
</tr>
<tr>
<td> ExportDownload </td>
<td> Download </td>
</tr>
<tr>
<td> CopyAsMarkdown </td>
<td> Copy as Markdown </td>
</tr>
<tr>
<td> CopyAsMarkdownHint </td>
<td> Prompts, responses and sources </td>
</tr>
<tr>
<td> CopyAsJson </td>
<td> Copy as JSON </td>
</tr>
<tr>
<td> CopyAsJsonHint </td>
<td> Full message tree, including branches </td>
</tr>
<tr>
<td> DownloadMarkdown </td>
<td> Download .md </td>
</tr>
<tr>
<td> DownloadJson </td>
<td> Download .json </td>
</tr>
<tr>
<td> NothingToExport </td>
<td> Nothing to export yet </td>
</tr>
<tr>
<td> ExportCopied </td>
<td> Copied </td>
</tr>
<tr>
<td> ExportFailed </td>
<td> Export failed. Try Download for large conversations. </td>
</tr>
<tr>
<td> ExportDisclosureDefault </td>
<td> AI-generated content may be inaccurate. </td>
</tr>
<tr>
<td> ExportAuthorYou </td>
<td> You </td>
</tr>
<tr>
<td> ExportAuthorAssistant </td>
<td> Assistant </td>
</tr>
<tr>
<td> ExportIncomplete </td>
<td> incomplete </td>
</tr>
<tr>
<td> ExportUnsupported </td>
<td> Unsupported content </td>
</tr>
<tr>
<td> ExportConversationDefaultTitle </td>
<td> Conversation </td>
</tr>
<tr>
<td> ExportImage </td>
<td> Image </td>
</tr>
<tr>
<td> ExportPreparing </td>
<td> Preparing export… </td>
</tr>
<tr>
<td> ExportCancel </td>
<td> Cancel </td>
</tr>
<tr>
<td> ExportCancelled </td>
<td> Export cancelled </td>
</tr>
<tr>
<td> ExportCompleted </td>
<td> Export completed </td>
</tr>
<tr>
<td> ContextUsageName </td>
<td> Context usage </td>
</tr>
<tr>
<td> ContextUsageFull </td>
<td> {0}% full </td>
</tr>
<tr>
<td> ContextUsageUnavailable </td>
<td> Context usage unavailable </td>
</tr>
<tr>
<td> ContextUsageInput </td>
<td> Input </td>
</tr>
<tr>
<td> ContextUsageCached </td>
<td> Of which cached </td>
</tr>
<tr>
<td> ContextUsageOutput </td>
<td> Output </td>
</tr>
<tr>
<td> ContextUsageReasoning </td>
<td> Reasoning </td>
</tr>
<tr>
<td> ContextUsageWindow </td>
<td> {0} context </td>
</tr>
<tr>
<td> ContextUsageWarning </td>
<td> Context nearing capacity </td>
</tr>
<tr>
<td> ContextUsageCritical </td>
<td> Context almost full </td>
</tr>
<tr>
<td> ContextUsageLimitExceeded </td>
<td> Context limit exceeded </td>
</tr>
<tr>
<td> ContextUsageShowDetails </td>
<td> Show usage details </td>
</tr>
<tr>
<td> ContextUsageCounts </td>
<td> {0} / {1} </td>
</tr>
<tr>
<td> ContextUsageModel </td>
<td> Usage for {0}. </td>
</tr>
<tr>
<td> ContextUsageNextModel </td>
<td> Next response: {0}. </td>
</tr>
<tr>
<td> ContextUsageUnknown </td>
<td> 0 </td>
</tr>
<tr>
<td> ContextUsageThousands </td>
<td> {0}k </td>
</tr>
<tr>
<td> ContextUsageMillions </td>
<td> {0}M </td>
</tr>
<tr>
<td> OtherModels </td>
<td> Other models </td>
</tr>
<tr>
<td> SelectAnAgent </td>
<td> Select an agent </td>
</tr>
<tr>
<td> AgentAvailable </td>
<td> Available </td>
</tr>
<tr>
<td> AgentBusy </td>
<td> Busy </td>
</tr>
<tr>
<td> AgentOffline </td>
<td> Offline </td>
</tr>
<tr>
<td> AgentRestricted </td>
<td> Restricted by policy </td>
</tr>
<tr>
<td> AgentTriggerDescription </td>
<td> Agent: {0} </td>
</tr>
<tr>
<td> AgentUnavailable </td>
<td> {0} is unavailable: {1} </td>
</tr>
<tr>
<td> AgentCount </td>
<td> {0} agents </td>
</tr>
<tr>
<td> ErrorNetwork </td>
<td> The connection was interrupted. Try again. </td>
</tr>
<tr>
<td> ErrorOffline </td>
<td> You are offline. Reconnect to send this request. </td>
</tr>
<tr>
<td> ErrorHostConnection </td>
<td> The connection to the application was interrupted. </td>
</tr>
<tr>
<td> ErrorTimeout </td>
<td> The response took too long. Try again. </td>
</tr>
<tr>
<td> ErrorRateLimited </td>
<td> Too many requests. Please wait before trying again. </td>
</tr>
<tr>
<td> ErrorQuotaExceeded </td>
<td> The usage limit has been reached. </td>
</tr>
<tr>
<td> ErrorUnauthenticated </td>
<td> Sign in to continue. </td>
</tr>
<tr>
<td> ErrorForbidden </td>
<td> You do not have permission to use this service. </td>
</tr>
<tr>
<td> ErrorBadRequest </td>
<td> The request could not be processed. Edit your prompt. </td>
</tr>
<tr>
<td> ErrorContextLengthExceeded </td>
<td> This conversation is too long. Start a new conversation. </td>
</tr>
<tr>
<td> ErrorContentFiltered </td>
<td> This response is unavailable. </td>
</tr>
<tr>
<td> ErrorServer </td>
<td> The service encountered a problem. Try again. </td>
</tr>
<tr>
<td> ErrorServiceUnavailable </td>
<td> The service is temporarily unavailable. Try again later. </td>
</tr>
<tr>
<td> ErrorMalformedStream </td>
<td> The response was interrupted. Try again. </td>
</tr>
<tr>
<td> ErrorClient </td>
<td> An application action could not be completed. </td>
</tr>
<tr>
<td> ErrorRender </td>
<td> Part of this response could not be displayed. </td>
</tr>
<tr>
<td> ErrorTemplate </td>
<td> Custom content could not be displayed. </td>
</tr>
<tr>
<td> ErrorResource </td>
<td> A required resource could not be loaded. </td>
</tr>
<tr>
<td> ErrorClipboard </td>
<td> The clipboard action could not be completed. </td>
</tr>
<tr>
<td> ErrorSuggestions </td>
<td> Suggestions could not be loaded. </td>
</tr>
<tr>
<td> ErrorSpeech </td>
<td> The speech action could not be completed. </td>
</tr>
<tr>
<td> ErrorStorage </td>
<td> The conversation could not be saved. </td>
</tr>
<tr>
<td> ErrorUnknown </td>
<td> Something went wrong. Try again. </td>
</tr>
<tr>
<td> ErrorRetry </td>
<td> Retry </td>
</tr>
<tr>
<td> ErrorContinue </td>
<td> Continue generating </td>
</tr>
<tr>
<td> ErrorSignIn </td>
<td> Sign in </td>
</tr>
<tr>
<td> ErrorEditPrompt </td>
<td> Edit prompt </td>
</tr>
<tr>
<td> ErrorNewConversation </td>
<td> Start new conversation </td>
</tr>
<tr>
<td> ErrorRetryIn </td>
<td> Retry in {0} s </td>
</tr>
<tr>
<td> ErrorRetryAt </td>
<td> Retry after {0} </td>
</tr>
<tr>
<td> StateIncomplete </td>
<td> Incomplete </td>
</tr>
<tr>
<td> StateStopped </td>
<td> Stopped </td>
</tr>
<tr>
<td> StateQueued </td>
<td> Queued </td>
</tr>
<tr>
<td> StateNotSent </td>
<td> Not sent </td>
</tr>
<tr>
<td> OfflineBanner </td>
<td> Offline prompts are queued and sent in order when the service is reachable. </td>
</tr>
<tr>
<td> OfflineBannerQueued </td>
<td> Offline prompts are queued and sent in order when the service is reachable. </td>
</tr>
<tr>
<td> BackOnline </td>
<td> Back online </td>
</tr>
<tr>
<td> Reconnecting </td>
<td> Reconnecting </td>
</tr>
<tr>
<td> RetryingAttempt </td>
<td> Retrying (attempt {0} of {1}) </td>
</tr>
<tr>
<td> QueueFull </td>
<td> The offline queue is full. Your prompt has not been sent. </td>
</tr>
<tr>
<td> QueueCancel </td>
<td> Remove queued prompt </td>
</tr>
<tr>
<td> QueueSend </td>
<td> Send prompt </td>
</tr>
<tr>
<td> QueueDelete </td>
<td> Delete unsent prompt </td>
</tr>
<tr>
<td> RetryAvailable </td>
<td> Retry available </td>
</tr>
<tr>
<td> Retrying </td>
<td> Retrying </td>
</tr>
<tr>
<td> ErrorNotice </td>
<td> Response notice </td>
</tr>
<tr>
<td> AgentTrace_Action </td>
<td> Trace </td>
</tr>
<tr>
<td> AgentTrace_Title </td>
<td> Trace </td>
</tr>
<tr>
<td> AgentTrace_Close </td>
<td> Close trace </td>
</tr>
<tr>
<td> AgentTrace_Back </td>
<td> Back to steps </td>
</tr>
<tr>
<td> AgentTrace_Empty </td>
<td> No steps recorded </td>
</tr>
<tr>
<td> AgentTrace_Kind_Agent </td>
<td> Agent </td>
</tr>
<tr>
<td> AgentTrace_ToggleTrace </td>
<td> Expand or collapse the trace </td>
</tr>
<tr>
<td> AgentTrace_ApprovedBy </td>
<td> Approved by {0} </td>
</tr>
<tr>
<td> AgentTrace_TokensValue </td>
<td> {0} tokens </td>
</tr>
<tr>
<td> AgentTrace_Short_Model </td>
<td> Model </td>
</tr>
<tr>
<td> AgentTrace_Short_Tool </td>
<td> Tool </td>
</tr>
<tr>
<td> AgentTrace_Short_Retrieval </td>
<td> Retrieval </td>
</tr>
<tr>
<td> AgentTrace_Short_Transfer </td>
<td> Transfer </td>
</tr>
<tr>
<td> AgentTrace_Short_Approval </td>
<td> Approval </td>
</tr>
<tr>
<td> AgentTrace_Short_Agent </td>
<td> Agent </td>
</tr>
<tr>
<td> AgentTrace_Metric_Spans </td>
<td> Spans </td>
</tr>
<tr>
<td> AgentTrace_Metric_Errors </td>
<td> Errors </td>
</tr>
<tr>
<td> AgentTrace_NextError </td>
<td> Next error </td>
</tr>
<tr>
<td> AgentTrace_Filter_Failed </td>
<td> Failed </td>
</tr>
<tr>
<td> AgentTrace_Filter_Open </td>
<td> Open </td>
</tr>
<tr>
<td> AgentTrace_Kind_Retrieval </td>
<td> Retrieval </td>
</tr>
<tr>
<td> AgentTrace_Kind_Transfer </td>
<td> Transfer </td>
</tr>
<tr>
<td> AgentTrace_Kind_Model </td>
<td> Model call </td>
</tr>
<tr>
<td> AgentTrace_Kind_Tool </td>
<td> Tool call </td>
</tr>
<tr>
<td> AgentTrace_Kind_Approval </td>
<td> Approval </td>
</tr>
<tr>
<td> AgentTrace_Kind_Custom </td>
<td> Step </td>
</tr>
<tr>
<td> AgentTrace_Status_Queued </td>
<td> Queued </td>
</tr>
<tr>
<td> AgentTrace_Status_Running </td>
<td> Running </td>
</tr>
<tr>
<td> AgentTrace_Status_Waiting </td>
<td> Waiting </td>
</tr>
<tr>
<td> AgentTrace_Status_Paused </td>
<td> Paused </td>
</tr>
<tr>
<td> AgentTrace_Status_Completed </td>
<td> Completed </td>
</tr>
<tr>
<td> AgentTrace_Status_Failed </td>
<td> Failed </td>
</tr>
<tr>
<td> AgentTrace_Status_Cancelled </td>
<td> Cancelled </td>
</tr>
<tr>
<td> AgentTrace_Estimated </td>
<td> Estimated </td>
</tr>
<tr>
<td> AgentTrace_Slowest </td>
<td> Slowest </td>
</tr>
<tr>
<td> AgentTrace_Ordering </td>
<td> In order, timing not available </td>
</tr>
<tr>
<td> AgentTrace_RunCompleted </td>
<td> Run completed </td>
</tr>
<tr>
<td> AgentTrace_RunFailed </td>
<td> Run failed </td>
</tr>
<tr>
<td> AgentTrace_RunCancelled </td>
<td> Run cancelled </td>
</tr>
<tr>
<td> AgentTrace_Expanded </td>
<td> Expanded </td>
</tr>
<tr>
<td> AgentTrace_Collapsed </td>
<td> Collapsed </td>
</tr>
<tr>
<td> AgentTrace_RowHint </td>
<td> Double tap to show details </td>
</tr>
<tr>
<td> ToolUsing </td>
<td> Using tool: </td>
</tr>
<tr>
<td> ToolUsed </td>
<td> Used tool: </td>
</tr>
<tr>
<td> ToolFailed </td>
<td> Tool failed: </td>
</tr>
<tr>
<td> ToolDenied </td>
<td> Denied: </td>
</tr>
<tr>
<td> ToolCancelled </td>
<td> Cancelled: </td>
</tr>
<tr>
<td> ToolApprovalTitle </td>
<td> Approval needed </td>
</tr>
<tr>
<td> ToolApprovalWhy </td>
<td> Why </td>
</tr>
<tr>
<td> ToolApprovalAffects </td>
<td> Affects {0} </td>
</tr>
<tr>
<td> ToolApprovalPreview </td>
<td> Preview </td>
</tr>
<tr>
<td> ToolApprovalEdit </td>
<td> Edit </td>
</tr>
<tr>
<td> ToolApprovalSend </td>
<td> Send </td>
</tr>
<tr>
<td> ToolApprovalReject </td>
<td> Reject </td>
</tr>
<tr>
<td> ToolApprovalRejectReason </td>
<td> Rejected by user </td>
</tr>
<tr>
<td> ToolApprovalRiskLow </td>
<td> Low risk </td>
</tr>
<tr>
<td> ToolApprovalRiskMedium </td>
<td> Medium risk </td>
</tr>
<tr>
<td> ToolApprovalRiskHigh </td>
<td> High risk </td>
</tr>
<tr>
<td> ToolApprovalFieldRequired </td>
<td> {0} is required. </td>
</tr>
<tr>
<td> AgentRunDefaultName </td>
<td> Agent </td>
</tr>
<tr>
<td> AgentRunStatusIdle </td>
<td> Idle </td>
</tr>
<tr>
<td> AgentRunStatusRunning </td>
<td> Running </td>
</tr>
<tr>
<td> AgentRunStatusPaused </td>
<td> Paused </td>
</tr>
<tr>
<td> AgentRunStatusWaiting </td>
<td> Waiting for approval </td>
</tr>
<tr>
<td> AgentRunStatusCompleted </td>
<td> Completed </td>
</tr>
<tr>
<td> AgentRunStatusFailed </td>
<td> Failed </td>
</tr>
<tr>
<td> AgentRunStatusStopped </td>
<td> Stopped </td>
</tr>
<tr>
<td> AgentRunStop </td>
<td> Stop </td>
</tr>
<tr>
<td> AgentRunPause </td>
<td> Pause </td>
</tr>
<tr>
<td> AgentRunResume </td>
<td> Resume </td>
</tr>
<tr>
<td> AgentRunRetry </td>
<td> Retry </td>
</tr>
<tr>
<td> AgentRunReview </td>
<td> Review </td>
</tr>
<tr>
<td> AgentRunShowSteps </td>
<td> Show steps </td>
</tr>
<tr>
<td> AgentRunHideSteps </td>
<td> Hide steps </td>
</tr>
<tr>
<td> AgentRunCounter </td>
<td> {0}/{1} </td>
</tr>
<tr>
<td> AgentRunNeedsApproval </td>
<td> {0} needs your approval </td>
</tr>
<tr>
<td> ToolErrorHeader </td>
<td> Error </td>
</tr>
<tr>
<td> ToolApprovalNeeded </td>
<td> Approval needed: </td>
</tr>
<tr>
<td> ToolInterrupted </td>
<td> Interrupted: </td>
</tr>
<tr>
<td> ToolApprovalRequest </td>
<td> Assistant wants to use {0} on {1}. This tool is set to ask first. </td>
</tr>
<tr>
<td> ToolApprovalArguments </td>
<td> Arguments </td>
</tr>
<tr>
<td> ToolApprovalShowAllArguments </td>
<td> Show all arguments </td>
</tr>
<tr>
<td> ToolApprovalAllowOnce </td>
<td> Allow once </td>
</tr>
<tr>
<td> ToolApprovalAlwaysAllow </td>
<td> Always allow </td>
</tr>
<tr>
<td> ToolApprovalAllowConversation </td>
<td> Allow for conversation </td>
</tr>
<tr>
<td> ToolApprovalDeny </td>
<td> Deny </td>
</tr>
<tr>
<td> ToolApprovalAllowedAlways </td>
<td> Always allowed for this activity session </td>
</tr>
<tr>
<td> ToolApprovalAllowed </td>
<td> Approval allowed </td>
</tr>
<tr>
<td> ToolApprovalFailed </td>
<td> Tool failed. </td>
</tr>
<tr>
<td> ToolApprovalAllowAll </td>
<td> Allow all </td>
</tr>
<tr>
<td> ToolApprovalDenyAll </td>
<td> Deny all </td>
</tr>
<tr>
<td> ToolGroupApprovalNeeded </td>
<td> Approval needed ({0}) </td>
</tr>
<tr>
<td> ToolGroupWorkingFor </td>
<td> Working for {0} </td>
</tr>
<tr>
<td> ToolGroupWorkedFor </td>
<td> Worked for {0} </td>
</tr>
<tr>
<td> ToolGroupSummarySingle </td>
<td> 1 tool call needs your approval </td>
</tr>
<tr>
<td> ToolGroupSummaryPlural </td>
<td> {0} tool calls need your approval </td>
</tr>
<tr>
<td> ToolGroupResolutionSummary </td>
<td> {0} allowed · {1} denied · {2} finished </td>
</tr>
<tr>
<td> ToolDefaultName </td>
<td> Tool </td>
</tr>
<tr>
<td> ToolApprovalExpired </td>
<td> Approval request expired </td>
</tr>
<tr>
<td> ContentNoArguments </td>
<td> (no arguments) </td>
</tr>
<tr>
<td> ContentInvalidJson </td>
<td> (invalid JSON) </td>
</tr>
<tr>
<td> ContentNoResult </td>
<td> (no result) </td>
</tr>
<tr>
<td> ContentShowAllMarker </td>
<td> [Show all content...] </td>
</tr>
<tr>
<td> UnknownPartType </td>
<td> [Unknown part type: {0}] </td>
</tr>
<tr>
<td> TemplateRenderingError </td>
<td> Template Rendering Error </td>
</tr>
<tr>
<td> ToolStatusPending </td>
<td> Pending </td>
</tr>
<tr>
<td> ToolStatusResponded </td>
<td> Responded </td>
</tr>
<tr>
<td> ToolStatusAwaitingApproval </td>
<td> Awaiting Approval </td>
</tr>
<tr>
<td> ToolStatusCompleted </td>
<td> Completed </td>
</tr>
<tr>
<td> ToolStatusError </td>
<td> Error </td>
</tr>
<tr>
<td> ToolStatusDenied </td>
<td> Denied </td>
</tr>
<tr>
<td> ToolStatusCancelled </td>
<td> Cancelled </td>
</tr>
<tr>
<td> ToolStatusInterrupted </td>
<td> Interrupted </td>
</tr>
<tr>
<td> ToolAccepted </td>
<td> Accepted </td>
</tr>
<tr>
<td> ToolRetry </td>
<td> Retry </td>
</tr>
<tr>
<td> ToolCancel </td>
<td> Cancel </td>
</tr>
<tr>
<td> ToolRunning </td>
<td> Running </td>
</tr>
<tr>
<td> ToolArgumentsHeader </td>
<td> Arguments </td>
</tr>
<tr>
<td> ToolShowAllArguments </td>
<td> Show all arguments </td>
</tr>
<tr>
<td> ToolCopyArguments </td>
<td> Copy arguments </td>
</tr>
<tr>
<td> ToolResultHeader </td>
<td> Result </td>
</tr>
<tr>
<td> ToolShowAllResult </td>
<td> Show all result </td>
</tr>
<tr>
<td> ToolCopyResult </td>
<td> Copy result </td>
</tr>
<tr>
<td> ToolFailedMessage </td>
<td> Tool failed. </td>
</tr>
<tr>
<td> ToolDeniedByUser </td>
<td> Denied by user. </td>
</tr>
<tr>
<td> HeaderExpanded </td>
<td> expanded </td>
</tr>
<tr>
<td> HeaderCollapsed </td>
<td> collapsed </td>
</tr>
<tr>
<td> UnknownErrorOccurred </td>
<td> Unknown error occurred </td>
</tr>
<tr>
<td> FallbackViewNotice </td>
<td> Using built-in fallback view. Please check the logs for details. </td>
</tr>
<tr>
<td> DurationLessThanSecond </td>
<td> less than 1 s </td>
</tr>
<tr>
<td> DurationSeconds </td>
<td> {0} s </td>
</tr>
<tr>
<td> DurationMinutes </td>
<td> {0} min </td>
</tr>
<tr>
<td> DurationMinutesSeconds </td>
<td> {0} min {1} s </td>
</tr>
<tr>
<td> DurationHours </td>
<td> {0} h </td>
</tr>
<tr>
<td> DurationHoursMinutes </td>
<td> {0} h {1} min </td>
</tr>
</table>

## Setting the CurrentUICulture in the application

Application culture can be changed by setting the `CurrentUICulture` in the `App.xaml.cs` file.

{% tabs %}
{% highlight c# tabtitle="App.xaml.cs" hl_lines="1 3 12 13" %}

using Syncfusion.Maui.AIAssistView;
using System.Globalization;
using System.Resources;

namespace MauiAssistView
{
   public partial class App : Application
   {
      public App()
      {
            InitializeComponent();             
            CultureInfo.CurrentUICulture = new CultureInfo("es");   
            SfAIAssistViewResources.ResourceManager = new ResourceManager("MauiAssistView.Resources.SfAIAssistView", Application.Current!.GetType().Assembly);
            MainPage = new MainPage();
      }
   }
}

{% endhighlight %}
{% endtabs %}

N> The required `resx` files (a default `SfAIAssistView.resx` and one or more culture-specific `SfAIAssistView.<culture code>.resx` files) must be added with `Build Action` set to `EmbeddedResource` to the `Resources` folder. The file name of culture-specific resx files must include the culture code (for example, `SfAIAssistView.es.resx` for Spanish).

## Localize application level

To localize `AI AssistView` based on `CurrentUICulture` using `resource`  files, follow these steps.

### Steps to add resource files

   1. Create a new folder named `Resources` in the application.

   2. Right-click on the `Resources` folder, select `Add`, then click on `NewItem`.

   3. In the Add New Item wizard, select the Resource File option and name the file as `SfAIAssistView.<culture code>.resx`.

      For example, use `SfAIAssistView.es.resx` for Spanish culture.

   4. The culture code identifies the language (and optionally the country/region).

   ![Syncfusion .NET MAUI AI AssistView Shows the name of resource file to be added](images/localization/maui-aiassistview-shows-the-name-of-resource-file-to-be-added.png)

   5. Now, select the `Add` option to add the resource file in the **Resources** folder.

   ![Syncfusion .NET MAUI AI AssistView Shows the added resource file for Spanish language](images/localization/maui-aiassistview-shows-the-added-resource-file-for-spanish-language.png)

   6. Set Build Action to EmbeddedResource for the culture-specific resx file.

   7. Add the Name/Value pairs in the Resource Designer of `SfAIAssistView.es.resx` and update each value for the target culture.

  ![Syncfusion .NET MAUI AI AssistView Shows the added resource file name value pair in the resource designer](images/localization/maui-aiassistview-shows-the-added-resource-file-name-value-pair-in-the-resource-designer.png)

### Activation and behavior

After configuration, the `AIAssistView` uses the localized strings when the application starts. Localization is applied based on the `CurrentUICulture` set in the App constructor. If a translated string is unavailable for a specific culture, `AIAssistView` falls back to the neutral resource file (SfAIAssistView.resx) or uses the hard coded English default. Changing the culture at runtime requires reassigning the ResourceManager and may require an application restart for the changes to take effect in all UI elements.
