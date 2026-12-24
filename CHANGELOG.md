# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.12.2, 2026-12-24

- Added six constants to `ActivityLogActivityType`: `ActivityLogActivityTypeActivityTypeDeletion` (`activity_type_deletion`), `ActivityLogActivityTypeActivityTypeUpdate` (`activity_type_update`), `ActivityLogActivityTypeScheduleEventChange` (`schedule_event_change`), `ActivityLogActivityTypeScheduleEventsChanged` (`schedule_events_changed`), `ActivityLogActivityTypeWfmCalendarEventsBulkCreate` (`wfm_calendar_events_bulk_create`) and `ActivityLogActivityTypeWorkstreamDeletion` (`workstream_deletion`). `Valid` now returns true for all six.
- Generated code: the `DynamicContentCreateRequestContentType` and `DynamicContentList` declarations moved from `client_001.gen.go` to `client_002.gen.go`. Behavior is the same.

## v0.12.1, 2026-12-23

- Added the `ActivityLogActivityTypeInternalAgentInstructionChange` constant (`internal_agent_instruction_change`) to `ActivityLogActivityType`. `Valid` now returns true for it.

## v0.12.0, 2026-12-18

- Breaking: `AiCallResponse.IntercomConversationId` changed from `*int` to `*string`.
- Breaking: `FindTagResponse.JSON200` and `GetJSON200` now return `*Tag` instead of `*TagBasic`.
- Breaking: the `Data` field of `EcommerceProductEventRequest` gained `Order`, `OrderId` and `UpdatedAt`, so its anonymous struct type changed. Code that builds that struct literal must be updated.
- Added bulk company operations: `BulkCreateCompanies`, `BulkUpdateCompanies`, `BulkDeleteCompanies` and `ShowBulkCompaniesJob`, with `WithBody` and `WithResponse` variants, request builders and parsers. New types include `CompaniesBulkJob` and its state enums.
- Added API template source operations: `CreateApiTemplateSource`, `GetApiTemplateSource`, `UpdateApiTemplateSource` and `SyncApiTemplateSource`, with the `ApiTemplate` and `ApiTemplateSource` types.
- Added `UpdateTag`, `FindAdminByEmail`, `DeleteCallRecording`, `TriggerProcedure`, `GetSlaRule` and `ListSlaRules`, with their `WithBody` and `WithResponse` variants. Added the `SlaRule` and `SlaRuleList` types.
- Added ecommerce order events: `EcommerceOrderEventOrder`, `EcommerceOrderEventLineItem` and the `EcommerceProductEventRequestTypeOrderCreated`, `OrderUpdated` and `OrderDeleted` constants. Added `EcommerceProductEventResponse.OrderId`, plus `JSON403` on `SubmitEcommerceProductEventResponse` and `JSON422` on `DeleteCompanyResponse`.
- Added fields `Admin.AvailableChannels`, `Tag.Archived`, `TagCreateResponse.Archived`, `ConversationScorecard.ReviewId`, `ListExternalPagesParams.ExternalId` and `SourceId`, and `SearchArticlesParams.Locale`.
- Added the `IntercomVersionN219` constant for API version 2.19.
- Added the new methods to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add them.

## v0.11.4, 2026-12-15

- Updated the doc comments on `AdminPriorityLevel` and `Team.AdminPriorityLevel`: the field is only present when the team's distribution type is load balanced.
- Updated the doc comment on `Team.DistributionMethod`: values are `round_robin`, `load_balanced` or `manual`, or `null` when the team has no distribution method saved.

## v0.11.3, 2026-12-11

- Added the `MessageType` field (`*string`) to `CreateConversationRequest`. Set it to `email` to create the conversation on the email channel, which requires `subject`. When omitted, the conversation is an in-app message.
- Documentation: the `CreateConversation` methods on `Client`, `ClientWithResponses` and both interfaces, plus the `WithBody` and `WithResponse` variants, no longer say a conversation can only be an in-app message. No other exported API changes.
- Documentation: `Article.Statistics` and `ArticleStatistics` now say statistics come back on the single-article endpoints and not on list and search. `ArticleStatistics.Views` is described as a single total, not per period.
- Raised the pinned Go toolchain from 1.26.11 to 1.26.12 in `go.mod`, `Dockerfile.dev` and the setup reference, because 1.26.11 had the `net/http` vulnerabilities GO-2026-7049, GO-2026-7051 and GO-2026-7052. Builds now need Go 1.26.12 or newer.
- Generated code: the `GrantedCompanyList` declaration moved from `client_001.gen.go` to `client_002.gen.go`. Behavior is the same.

## v0.11.2, 2026-12-09

- Documentation: the `ManageConversation` method on `ClientInterface` and `ClientWithResponsesInterface`, and its `WithBody`, `WithResponse` variants on `Client` and `ClientWithResponses`, now say that opening a conversation with no admin assignee, or closing it with a message, can assign it to the admin given in `admin_id`, when that admin can be assigned conversations in the workspace. No exported API changes.

## v0.11.1, 2026-12-03

- Documentation: `EnforceAuth` on `CreateDataConnectorRequest` and `UpdateDataConnectorRequest` now says turning customer authentication off needs an access token with the `write_data_connector_security_settings` scope, from an app owned by the workspace.
- Documentation: `CustomerAuthentication` on `CreateDataConnectorRequest` now describes OTP verification.
- Documentation: the `CreateDataConnector` and `UpdateDataConnector` methods on the client interfaces and their `WithBody`, `WithResponse` variants describe the same scope requirement. No exported API changes.

## v0.11.0, 2026-12-02

- Breaking: `AiCallResponse.Data` changed from `*map[string]interface{}` to `*AiCallResponse_Data`, a union of an object or a string. Read it with `AsAiCallResponseData0` (object) or `AsAiCallResponseData1` (string).
- Breaking: `RegisterFinVoiceCallRequest.Data` changed from `*map[string]interface{}` to `*RegisterFinVoiceCallRequest_Data`. Set it with `FromRegisterFinVoiceCallRequestData0` (object) or `FromRegisterFinVoiceCallRequestData1` (string).
- Breaking: `AiCallResponse.IntercomConversationId` changed from `*string` to `*int`.
- Added the types `AiCallResponseData0`, `AiCallResponseData1`, `RegisterFinVoiceCallRequestData0` and `RegisterFinVoiceCallRequestData1`, with `As`, `From`, `Merge`, `MarshalJSON` and `UnmarshalJSON` methods on the two union types.
- Added a `JSON422` field and a `GetJSON422` method on `RegisterFinVoiceCallResponse`, decoded as `Error`.
- Documentation: the `Contacts` limit on `BulkCreateContactsRequest` and `BulkUpdateContactsRequest` is now 1,000 per request, not 100.
- Documentation: `ConversationToLinkId` on `CreateTicketRequest` and the create ticket bodies says it needs API version 2.14 or later.

## v0.10.5, 2026-11-27

- Added the `ActivityLogActivityTypeFinProcedureTeammateInputSubmitted` constant (`fin_procedure_teammate_input_submitted`) and the `ActivityLogActivityTypeFinSkillTeammateInputSubmitted` constant (`fin_skill_teammate_input_submitted`) to `ActivityLogActivityType`. `Valid` now returns true for both.
- Generated code: the `GrantedCompanyListType` declaration moved from `client_001.gen.go` to `client_002.gen.go`. Behavior is the same.

## v0.10.4, 2026-11-25

- Added a `JSON403` field and a `GetJSON403` method on `ListActivityLogsResponse` and `SearchActivityLogsResponse`.
- `ParseListActivityLogsResponse` and `ParseSearchActivityLogsResponse` now decode a JSON 403 response body into `JSON403` as `Error`.

## v0.10.3, 2026-11-20

- Documentation: the warning on `DeleteConversation` in `Client`, `ClientWithResponses` and both interfaces, plus the `DeleteConversationWithResponse` variant, now says deletion is permanent with `retain_metrics=false`. With the default `retain_metrics=true`, the data is kept for 7 days before deletion, and the API cannot recover it in that window. No exported API changes.

## v0.10.2, 2026-11-19

- Documentation: the OAuth scope comment on `ListAllCompanies` in `Client`, `ClientWithResponses` and both interfaces, plus the `ListAllCompaniesWithResponse` variant, now says the `read_users_companies` or `write_users_companies` scope is accepted. It no longer says a token with only read scopes cannot call the endpoint. No exported API changes.

## v0.10.1, 2026-11-18

- Documentation: the comment on `ListDataConnectorExecutionResultsParams.IncludeBodies` now says it is ignored for third-party apps, meaning apps owned by another workspace, which never receive bodies.
- Documentation: the comments on `ListDataConnectorExecutionResults` and `ShowDataConnectorExecutionResult` in `Client`, `ClientWithResponses` and both interfaces, plus the `WithResponse` variants, now say that request and response bodies are omitted for third-party apps. No exported API changes.

## v0.10.0, 2026-11-14

- Breaking: `CreateMessageRequest.From` is an inline struct type that now has a `WhatsappNumber` field (`*string`), the WhatsApp number of the workspace to send from. Code that builds or assigns that anonymous struct type must add the field.
- Added `CreateMessageResponse.JSON500` and `GetJSON500`, a typed `Error` body for HTTP 500 responses. `ParseCreateMessageResponse` now fills it.
- Documentation: the comments on `CreateMessageRequest.From`, `Template`, `CreateConversationWithoutContactReply`, `CreateMessageRequestTo1` and `CreateMessageRequestTo2` now describe `whatsapp` messages, and say `from` is required.
- Documentation: the message response comments now say that for `whatsapp` messages the conversation is created on send and its id is returned as `conversation_id`.
- Generated code in `client_001.gen.go` to `client_006.gen.go` has `GroupContent` moved, which makes part of the diff larger. Behavior is the same.

## v0.9.2, 2026-11-13

- Documentation: the OAuth scope comments on the article and help center methods in `Client` and `ClientWithResponses` now say `create_update_articles` is accepted as an alternative to `read_articles_scope` or `read_write_articles_scope`. No exported API changes.
- Raised the pinned Go toolchain from 1.26.10 to 1.26.11 in `go.mod`, `Dockerfile.dev` and the setup reference, because 1.26.10 had the `net/http` vulnerability GO-2026-6859. Builds now need Go 1.26.11 or newer.

## v0.9.1, 2026-11-11

- Added the conversation rating endpoint: `Client.RateConversation` and `RateConversationWithBody`, with the `ClientWithResponses` methods `RateConversationWithResponse` and `RateConversationWithBodyWithResponse`.
- Added `RateConversationRequest`, also available as `RateConversationJSONRequestBody`. It has `IntercomUserId`, `Rating` and `Remark`. Added `RateConversationParams`, `RateConversationResponse`, `NewRateConversationRequest`, `NewRateConversationRequestWithBody` and `ParseRateConversationResponse`.
- Added `RatedConversation`, the CSAT rating recorded on a conversation, with the enum types `RatedConversationType`, `RatedConversationCustomerType` and `RatedConversationTeammateType` and their constants, for example `RatedConversationTypeConversationRating` and `RatedConversationTeammateTypeBot`.
- `ClientInterface` and `ClientWithResponsesInterface` gain the new methods and their `WithBody` and `WithResponse` variants. Custom implementations of these interfaces must add them.
- Generated code in `client_001.gen.go` to `client_006.gen.go` is reordered, which makes the diff large. Behavior is the same.

## v0.9.0, 2026-11-10

- Breaking: `Error_Errors_Code`, `ErrorErrorsCode0` and `ErrorErrorsCode1` are removed. The error `Code` field is now a plain `string`, so calls to `AsErrorErrorsCode0` must be replaced by reading `Code` directly.
- Breaking: `CreateHelpCenterRedirectRequest.TargetId` changes from `string` to `*string`. The constant `CreateHelpCenterRedirectRequestTargetTypeHelpCenter` is added.
- Breaking: `ConversationScorecard.ScorecardVersionId` and `ConversationScorecardEvaluatorResult.ReasonIds` are removed.
- Breaking: the `JSON200` field and `GetJSON200` method change type on `CreateContactResponse`, `MergeContactResponse`, `ShowContactResponse`, `ShowContactByExternalIdResponse` and `UpdateContactResponse`. `ListCallsWithTranscriptsResponse` changes the same way, and so does `BulkUpdateContactsRequest.Contacts`.
- Added auth token endpoints: `Client.ListAuthTokens`, `CreateAuthToken`, `CreateAuthTokenWithBody`, `RetrieveAuthToken`, `UpdateAuthToken` and `UpdateAuthTokenWithBody`, with the types `AuthToken`, `AuthTokenList`, `CreateAuthTokenRequest` and `CreateAuthTokenParams`.
- Added `Client.ListRoles` and `RetrieveRole`, `ListTeamHandlingSegments`, and the granted company methods `ListGrantedCompaniesForAContact`, `ReplaceGrantedCompaniesForAContact`, `ReplaceGrantedCompaniesForAContactWithBody` and `RemoveGrantedCompanyFromAContact`.
- Added e-commerce methods `SubmitEcommerceProductEvent`, `SubmitEcommerceProductEventWithBody` and `UploadEcommerceCatalogWithBody`, with `EcommerceCatalogProduct` and `EcommerceCatalogUploadConflictError`.
- Added the matching `ClientWithResponses` methods. `ClientInterface` and `ClientWithResponsesInterface` gain all new methods, so custom implementations must add them.
- Added fields `Contact.WhatsappNumber`, `Email` on `ContactArchived`, `ContactBlocked`, `ContactDeleted`, `ContactReference` and `ContactUnarchived`, `CallTranscriptTurn.SpeakerName`, `ConversationPart.Receipts`, `ConversationPart.UserIp`, `ConversationParts.Pages` and `ConversationSource.UserIp`, plus the receipt state and error code constants.
- Added `EventDetails.FromStandalonePlatformHandoff` and `MergeStandalonePlatformHandoff`.
- Added `IntercomVersionN218` for Intercom API version 2.18. The spec moves from 2.17 to 2.18.
- Updated `TestShowContactUnauthorized` to compare `Errors[0].Code` with `"unauthorized"` directly.

## v0.8.2, 2026-11-07

- Added `Client.CreateConversationStreamToken` and `CreateConversationStreamTokenWithBody`, which issue a conversation stream token for a contact by `external_id`. The request body is `CreateConversationStreamTokenRequest`, also available as `CreateConversationStreamTokenJSONRequestBody`.
- Added `Client.RevokeConversationStreamTokens`, which revokes every active stream token for a contact. It takes `RevokeConversationStreamTokensParams` with a required `ExternalId`.
- Added the matching `ClientWithResponses` methods `CreateConversationStreamTokenWithResponse`, `CreateConversationStreamTokenWithBodyWithResponse` and `RevokeConversationStreamTokensWithResponse`, the `New...Request` builders, the `Parse...Response` functions, `CreateConversationStreamTokenParams` and the response types.
- Added `ConversationStreamToken`, with `ExpiresAt` and `Links`, and the `ConversationStreamTokenType` type with the constant `ConversationStreamTokenTypeConversationStreamToken`.
- `ClientInterface` and `ClientWithResponsesInterface` gain the three new methods and their `WithBody` and `WithResponse` variants. Custom implementations of these interfaces must add them.
- Generated code in `client_001.gen.go` to `client_006.gen.go` is reordered, which makes the diff large. Behavior is the same.

## v0.8.1, 2026-11-05

- Download the official specification repository archive and select its highest stable numeric version without using GitHub's unauthenticated API quota.

## v0.8.0, 2026-11-03

- Breaking: `AttachContactToConversationRequest_Customer` is removed, with `AttachContactToConversationRequestCustomer0`, `AttachContactToConversationRequestCustomer1`, `AttachContactToConversationRequestCustomer2` and their `As`, `From` and `Merge` methods. `AttachContactToConversationRequest` now has `Email`, `IntercomUserId` and `UserId` fields.
- Breaking: `Body` is now `*string` on `ContactReplyBaseRequest`, `ContactReplyEmailRequest`, `ContactReplyIntercomUserIdRequest` and `ContactReplyUserIdRequest`. `Original` is now `*string` on `ConversationPart_Translations`, `TicketPart_Translations` and `TicketReply_Translations`.
- Breaking: `CreatePhoneSwitchRequest.CustomAttributes` is now `*map[string]CreatePhoneSwitchRequest_CustomAttributes_AdditionalProperties` instead of `*CustomAttributesRequest`.
- Breaking: `TicketCustomAttributes3` is now `[]FileAttribute` and `TicketRequestCustomAttributes3` is now `[]int`, which changes the matching `As`, `From` and `Merge` methods. `TicketRequestCustomAttributes4` is added.
- Breaking: the `JSON200` field and `GetJSON200` method on `CreateConversationResponse` have a changed type.
- Added `RemoveAdmin`, `AttachTagToExternalPage` and `DetachTagFromExternalPage`, with `WithResponse` variants, `ClientInterface` and `ClientWithResponsesInterface` entries, `New...Request` builders, `Parse...Response` functions and params and response types.
- Added `BotReplyConversationRequest` as a `ReplyConversationRequest` variant, and `CustomerRequest` variants `CustomerRequest0`, `CustomerRequest1` and `CustomerRequest2`.
- Added `AssigneeId` and `SkipNotifications` on `OpenConversationRequest` and `CloseConversationRequest`, `SkipNotifications` on `AssignConversationRequest`, and `AssigneeId` and `SkipReopen` on `AdminReplyConversationRequest`.
- Added `CreateMessageRequest.BrandId`, `Components` and `Locale`, `CreateMessageRequestTo2` and the `CreateMessageRequestMessageTypeInapp` constant.
- Added `Message.ExternalId`, `Owner`, `Template` and `WhatsappMessageId`, the `MessageMessageTypeWhatsapp` constant, `ConversationListItem.Ticket` and `Topics`, and `SearchRequest.Sort` with `SearchRequestSortOrder`.
- Added `CreatePhoneSwitchRequest.Body`, `Country`, `SendNotification` and `UserInputPhone`, and `RetrieveConversationParams.IncludeEmailHistory`, `PartsCreatedAfter` and `PartsCreatedBefore`.
- Added typed error bodies (`JSON400`, `JSON401`, `JSON403`, `JSON404`, `JSON422` and their `GetJSON` methods) on responses for conversations, messages, activity log search and `SetAwayAdminResponse`.
- Generated code in `client_001.gen.go` to `client_006.gen.go` is also reordered, which makes the diff large.

## v0.7.0, 2026-10-30

- Breaking: `CreateConversationAttributeListRequest.Options` is now `[]CreateConversationAttributeOptionRequest` instead of a pointer to the slice. The struct is no longer comparable.
- Breaking: `CreateConversationAttributeRelationshipRequest.Reference` is now a struct value, and its `ObjectTypeId` is a `string` instead of `*string`.
- Breaking: `Contacts` is now a pointer to the slice on `CreateTicketRequest`, `CreateTicketJSONBody`, `CreateTicketJSONRequestBody`, `EnqueueCreateTicketJSONBody` and `EnqueueCreateTicketJSONRequestBody`.
- Breaking: `CreateTicketTypeAttributeRequest.Description` is now `*string`.
- Breaking: `TicketStateDetailed.TicketTypes` data items are now an inline struct instead of `*TicketType`, with a typed `Category` of `TicketStateDetailedTicketTypesDataCategory`.
- Added `TicketStateDetailedTicketTypesDataCategory` with the constants `TicketStateDetailedTicketTypesDataCategoryBackOffice`, `TicketStateDetailedTicketTypesDataCategoryCustomer` and `TicketStateDetailedTicketTypesDataCategoryTracker`, plus a `Valid` method.
- Added `Ticket.CompanyId`, `TicketReply.AppPackageCode` and `TicketType.IsInternal`.
- Added typed error bodies and their `GetJSON` methods: `JSON400`, `JSON404` and `JSON500` on `CreateTicketResponse`, `JSON400` on `CreateTicketTypeAttributeResponse`, `CreateTicketTypeResponse` and `SearchTicketsResponse`, `JSON404` on `GetTicketResponse` and `GetTicketTypeResponse`, `JSON500` on `EnqueueCreateTicketResponse`, and `JSON422` on `DeleteTicketResponse`, `UpdateTicketResponse`, `DeleteConversationAttributeResponse` and `UpdateConversationAttributeResponse`.
- Documentation: the `AdminId` comment on the conversation attribute types now says it is `null` when there is no admin.

## v0.6.0, 2026-10-29

- Breaking: the Fin Voice call methods take a new params argument. `CollectFinVoiceCallById`, `CollectFinVoiceCallByExternalId`, `CollectFinVoiceCallByPhoneNumber` and `CollectFinVoiceCallsByConversationId` now take `*CollectFinVoiceCallByIdParams`, `*CollectFinVoiceCallByExternalIdParams`, `*CollectFinVoiceCallByPhoneNumberParams` and `*CollectFinVoiceCallsByConversationIdParams`. `RegisterFinVoiceCall` and `RegisterFinVoiceCallWithBody` take `*RegisterFinVoiceCallParams` before the body. This also changes the `ClientWithResponses` methods, `ClientInterface`, `ClientWithResponsesInterface` and the `NewCollectFinVoiceCall*Request` and `NewRegisterFinVoiceCallRequest*` builders.
- Breaking: `CursorPages.Next` is now `*string` instead of a struct with `Page` and `StartingAfter`. `CursorPages` also has a new `Prev` field.
- Breaking: `CreateOfficeHoursScheduleRequest.TimeZoneName`, `ListActivityLogsParams.CreatedAtAfter`, `SearchActivityLogsJSONBody.CreatedAtAfter` and `SearchActivityLogsJSONRequestBody.CreatedAtAfter` are now pointers.
- Breaking: the `JSON200` field and `GetJSON200` method on `ListCallsWithTranscriptsResponse` have a changed type. `ValidationError` is removed.
- Breaking: removed the constants `ActivityLogActivityTypeConversationDeletionScheduleDeletion`, `ActivityLogActivityTypeRulesetActivationTitlePreview`, `ActivityLogActivityTypeSearchBrowseEnabledChange` and `ActivityLogActivityTypeSearchBrowseRequiredChange`.
- Added about 270 `ActivityLogActivityType*` constants, for example `ActivityLogActivityTypeQaMonitorCreation`, `ActivityLogActivityTypeScimGroupCreation` and `ActivityLogActivityTypeRulesetActivation`.
- Added `ListActivityLogsParams.Page` and `PerPage`, `ActivityLog.Type`, `AdminWithApp.Role` and `App.Secure`.
- Added `Call.Duration`, `Call.HoldTime`, `Call.QueueTime` and `Call.TalkTime`, plus `AiCallResponse.FinCallDuration`, `Language` and `VendorInternalId`.
- Added `RegisterFinVoiceCallRequest.VendorInternalId` and the source constants `RegisterFinVoiceCallRequestSourceDialpad`, `RegisterFinVoiceCallRequestSourceGeneric` and `RegisterFinVoiceCallRequestSourceNiceCxone`.
- Added typed error bodies (`JSON400`, `JSON401`, `JSON404`, `JSON405`, `JSON422` and their `GetJSON` methods) on responses for office hours, `ListActivityLogs`, `ListCalls`, `IdentifyAdmin`, `SetAwayAdmin` and `ShowCallTranscript`.

## v0.5.1, 2026-10-29

- Documentation only. No exported identifiers changed.
- The doc comments on `BulkUpdateContacts` and `BulkDeleteContacts` (and their `WithBody` and `WithResponse` variants) now give the limit as 1,000 contacts per request instead of 100.
- Updated doc comments for the article, collection, content snippet, content import source, workflow export and Fin ask and escalate methods. They now describe the `404` and `422` response bodies, the `help_center_id` rules on collection updates, the IPv4 allowlist lockout `422`, the workflow ruleset ID versus `workflow.id`, and that `Title` on content snippet requests may be missing, null or empty.
- Updated field comments: `Name` on folders is returned HTML-escaped, `Page` above 5001 returns a `400`, `Query` should stay under 500 characters, and `TotalCount` on content import source lists includes deleted sources.
- Moved `ParsePreviewMergeContactResponse` and `ParseSearchContactsResponse` to a different generated file, and reordered some response types between files. Behavior is the same.

## v0.5.0, 2026-10-28

- Breaking: the note methods take a string ID instead of an int. This changes `(*Client).CreateNote`, `CreateNoteWithBody`, `DeleteNote` and `RetrieveNote`, the matching `ClientWithResponses` methods, `ClientInterface`, `ClientWithResponsesInterface`, and `NewCreateNoteRequest`, `NewCreateNoteRequestWithBody`, `NewDeleteNoteRequest` and `NewRetrieveNoteRequest`.
- Breaking: the reporting export and download endpoints no longer send `app_id`, `client_id` or `job_identifier` query parameters. `GetExportReportingDataJobIdentifierParams` loses `AppId`, `ClientId` and `JobIdentifier`, and `GetDownloadReportingDataJobIdentifierParams` loses `AppId` and `JobIdentifier`.
- Breaking: `SegmentList.Pages` is removed, `NoteList.Pages` is now `*PagesLink`, `ConvertVisitorRequest.User` is now a pointer, and `ConvertVisitorRequestVisitor2` and its union methods are removed.
- Breaking: `ListTagsResponse.JSON200` is now `*ListTags200JSONResponseBody`, and `LisDataEventsParams.Type` is now `LisDataEventsParamsType`.
- Breaking: `Metadata` on `DataEvent` and `CreateDataEventRequest`, and `CustomAttributes` on `Visitor`, `UpdateVisitorRequest` and `CustomObjectInstance`, are now maps of union types instead of `map[string]string`. `Error.Errors[].Code` is a string-or-integer union, read with `AsErrorErrorsCode0()`.
- Breaking: the inline structs on `Admin.Avatar`, `Visitor.Companies`, `Visitor.Segments`, `TagCompanyRequest.Companies`, `UntagCompanyRequest.Companies`, `TagMultipleUsersRequest.Users` and `CreateConversationRequest.From` changed shape, and `CreateConversationRequestFromTypeContact` is removed.
- Added `CreateOrUpdateTagRequest.IdsToAdd` and `TaggableType`, `CreateDataEventSummariesRequest` union methods, `ConvertVisitorRequestUser2`, and `JSON400`, `JSON401`, `JSON404`, `JSON422`, `JSON429` and `JSON500` fields on many response types.
- Fixed the spec patch tool: Intercom changed the `/tags` create body from `oneOf` to `anyOf`, which left `CreateTagJSONRequestBody` without JSON marshaling so it sent `{}`. The patch now hoists `anyOf` bodies too, and `CreateTagJSONRequestBody` is an alias of the new `ClientBodyCreateTag` union.

## v0.4.3, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.4.2, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.4.1, 2026-10-27

- Documentation only. The doc comment on `CreateDataConnectorRequest.Headers` and `UpdateDataConnectorRequest.Headers` now warns against putting credentials in header values, because they appear unmasked in execution logs except `Authorization`, and points to `token_ids` instead.

## v0.4.0, 2026-10-24

- Breaking: `DeleteCustomObjectInstancesByExternalId` and `DeleteCustomObjectInstancesById` change arguments on `Client`, `ClientWithResponses` and both interfaces. `DeleteCustomObjectInstancesByExternalId` drops one string argument, `DeleteCustomObjectInstancesById` gains one, and `NewDeleteCustomObjectInstancesByExternalIdRequest` and `NewDeleteCustomObjectInstancesByIdRequest` change the same way. `DeleteCustomObjectInstancesByIdParams.ExternalId` moves to `DeleteCustomObjectInstancesByExternalIdParams.ExternalId`.
- Breaking: `UpdateNewsItem` and `UpdateNewsItemWithResponse` now take `UpdateNewsItemRequest` as the body. `UpdateNewsItemJSONRequestBody` changes from `NewsItemRequest` to it. Added `UpdateNewsItemRequestState` with `Draft` and `Live` values.
- Breaking: `CustomObjectInstancesPaginatedList` loses `Data`, `Pages`, `TotalCount` and `Type`, and is no longer comparable. `ListCustomObjectInstances200JSONResponseBody` is a new union with `AsCustomObjectInstance`, `AsCustomObjectInstanceNotFound`, `AsCustomObjectInstancesPaginatedList` and matching `From`, `Merge` and JSON methods.
- Breaking: `CreateOrUpdateCustomObjectInstanceRequest.CustomAttributes` is now a map of `CreateOrUpdateCustomObjectInstanceRequest_CustomAttributes_AdditionalProperties` instead of `map[string]string`.
- Breaking: `NewsItem.Labels`, `NewsItem.Reactions` and `NewsItemRequest.Reactions` are now `*[]string` instead of `*[]*string`. `Predicate.Value` is now `interface{}`. `PaginatedResponse.Pages` is now `*PagesLink`. Removed `PaginatedResponseTypeConversationList`.
- Breaking: removed `BulkContentActionsResponse.JSON403` and `GetJSON403`.
- Added `NewsItemRequest.CoverImageUrl`, `Predicate.Predicates`, `InternalArticleListItem.Tags`, `Locale` and `JsonBlocks` on the internal article create and update requests, and `AdminId` on `DetachTagFromContentSnippetParams` and `DetachTagFromInternalArticleParams`.
- Added `Page` and `PerPage` on `ListInternalArticlesParams`, `SearchInternalArticlesParams`, `ListLiveNewsfeedItemsParams`, `ListNewsItemsParams` and `ListNewsfeedsParams`.
- Added `JSON400`, `JSON401`, `JSON404`, `JSON422` and `JSON403` response fields with `GetJSON` methods on many content snippet, internal article, news item, newsfeed, folder, audience, conversation, dynamic content, custom object and search responses.

## v0.3.0, 2026-10-23

- Breaking: `AskFinResponse.JSON200`, `ReplyToFinResponse.JSON200`, `EscalateFinConversationResponse.JSON200` and `ListFinCapabilitiesResponse.JSON200` have new body types, and `SseSubscriptionUrl` is removed from the Ask Fin body. `CreateContactResponse.JSON200` and `MergeContactResponse.JSON200` also have new body types, as do their `GetJSON200` methods.
- Breaking: `AttachSubscriptionTypeToContactJSONBody.ConsentType` is now `*string`. `FinAgentMessage.Timestamp` is now `*time.Time`. `UpdateExternalPageRequest.ExternalId` is now `string` and `Url` is now `*string`. `ListAllCompaniesParams.Order` is now `*ListAllCompaniesParamsOrder`.
- Breaking: `Contact.Avatar` is now `*string`. `Company.Notes` is now a struct with `Data`, `HasMore` and a total count. `CompanyList.Pages` is now `*PagesLink` and `CompanyScroll.Pages` is now `*map[string]interface{}`.
- Breaking: `CreateDataConnectorRequest` and `UpdateDataConnectorRequest` `DataInputs` and `Headers` have new item types, and header `Name` and `Value` are now plain strings. `RunFinProcedureJSONBody.Message` is now an inline struct with a `RunFinProcedureJSONBodyMessageAuthor` author.
- Breaking: removed `CompanyNote.Author`, `Company` and `CreatedAt`, `ContactAttachedCompanies.Companies` (use `Data`), `UpdateExternalPageRequest.FinAvailability`, `ContactsBulkJobStatePending`, and `ExportWorkflowResponse.JSON403` with `GetJSON403`.
- Breaking: removed `CreateExternalPageRequestLocale`, `ExternalPageLocale`, `UpdateExternalPageRequestLocale` and their `En` constants and `Valid` methods.
- Added `ResponseFormat` with `Html` and `Markdown` values on the Fin start, reply and ask request bodies.
- Added `CompanyUserList`, `CompanySearchResponse`, `ContactSubscriptionTypes`, and the `AsCompanyUserList`, `FromCompanyUserList` and `MergeCompanyUserList` union methods on the company retrieve body. `RetrieveCompanyParams` and `RetrieveACompanyByIdParams` gain `Type`, and the latter also `Page` and `PerPage`.
- Added contact fields `SmsConsent`, `UnsubscribedFromSms`, `LanguageOverride`, `Referrer`, `Utm*` fields, `OptedInSubscriptionTypes`, `OptedOutSubscriptionTypes`, `EnabledPushMessaging`, and `ContinentCode` and `CountryCode` on `ContactLocation`.
- Added `PerPage`, `StartingAfter`, `Page`, `Order` and `EscapeIdentity` params on the contact, company, external page and content import source list calls, and `IncludeMergeHistory` on `ListAttachedContactsParams`.
- Added `EnforceAuth` and `InternalDescription` on data connector types, `TransformCodeBlock` on `DataConnectorDetail`, new data connector error type and source constants, `ExternalPage.Tags`, `AiAgentAvailability`, `AiCopilotAvailability` and `AiSalesAgentAvailability` on external page requests, `CreateOrUpdateCompanyRequest.Id`, `UpdateCompanyRequest.UpdateLastRequestAt` and `CompanyNote.Url`.
- Added `JSON401`, `JSON403`, `JSON404` and `JSON422` response fields on several contact, content import source, external page and Fin responses.

## v0.2.0, 2026-10-22

- Added `GetSubscriptionType` on `Client` and `ClientWithResponses`, with `GetSubscriptionTypeParams`, `GetSubscriptionTypeResponse`, `NewGetSubscriptionTypeRequest` and `ParseGetSubscriptionTypeResponse`.
- Added `DataEvent`, `DataEventList` and `LisDataEvents200JSONResponseBody`, a union with `AsDataEventList`, `AsDataEventSummary` and matching `From`, `Merge` and JSON methods.
- Added `CallTranscriptTurn`, and `ShowCallTranscriptResponse` now has `JSON200`. `Headers200` and `ShowCallTranscriptResponse200Headers` are removed.
- Added article fields `AudienceIds`, `ContentId`, `Locale` and `ParentIds`, `Page` and `PerPage` on the list and search params, `SearchArticlesParamsState`, and `JSON400` and `JSON422` response fields on several article and collection responses.
- Breaking: `Pages` on article, collection, internal article and help center redirect lists is now `*PagesLink` instead of `*CursorPages`. `CursorPages.Next` is now an inline struct instead of `*StartingAfterPaging`.
- Breaking: `CustomAttributes` is now a struct with `AITopicAndSubtopic`, `CXScoreReasons` and `AdditionalProperties`. `AiTopicSubtopicList`, `CxScoreReasonList` and their `As`, `From` and `Merge` methods are removed. Added `AiTopicSubtopic` and `CxScoreReason`.
- Breaking: `CustomAttributes` on company requests is now a map of union types instead of `map[string]string`. This affects `Company`, `CreateOrUpdateCompanyRequest` and `UpdateCompanyRequest`.
- Breaking: `CreateArticleRequest.AuthorId` and `Title` and `CreateCollectionRequest.Name` are now pointers. `CreateArticleRequest.ParentType` and `UpdateArticleRequest.ParentType` are removed.
- Breaking: `CreateDataEventSummariesRequest.EventSummaries` is now a slice of structs, and the type is no longer comparable. `DataEventSummary` loses `Email`, `Events`, `IntercomUserId`, `Type` and `UserId`.
- Breaking: `GetCustomObjectInstancesByIdResponse.JSON200` and `RetrieveCompanyResponse.JSON200` have new body types.
- Breaking: removed `ArticleStatistics.Conversions` (use `Conversations`), `AwayStatusReason.CreatedAt` and `UpdatedAt`, `ConversationPartMetadata.QuickReplyUuid`, `ConversationTeammates.Teammates` (use `Admins`), `PhoneSwitch.Phone`, `Visitor.LasRequestAt` (use `LastRequestAt`) and `TicketTypeAttributeList.TicketTypeAttributes`.
- Breaking: `InternalArticleListItem.Id` is now `*int` and its `Type` is removed. `CreateTicketTypeRequest.Category` is no longer a pointer. `Error.Errors` items have `Data` instead of `Field`.
- Breaking: renamed `SlaAppliedSlaStatusCancelled` to `SlaAppliedSlaStatusCanceled` and `UpdateContentImportSourceRequestSyncBehaviorAutomated` to `UpdateContentImportSourceRequestSyncBehaviorAutomatic`.
- Raised the Go requirement in `go.mod` from 1.26.9 to 1.26.10 to pick up the `crypto/x509` fix for GO-2026-6809. The development image and the setup reference match.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `intercom`, a REST client generated with oapi-codegen from Intercom's OpenAPI document (Intercom API, spec version 2.17, OpenAPI 3.0.1). It covers all 258 operations across 182 paths, including admins, contacts, companies, conversations, messages, articles, tickets and exports.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- The spec patch adds missing reporting job path parameters, resolves two inline enum Go name collisions, collapses single-branch contact body unions, and names four other inline union schemas so typed requests retain their JSON methods and serialize their fields.
- `make generate` selects the newest numbered stable spec from Intercom's public repository and regenerates the client. Initial source: https://raw.githubusercontent.com/intercom/Intercom-OpenAPI/main/descriptions/2.17/api.intercom.io.yaml. The spec is not committed.
- Added the `go-intercom` agent skill and Claude Code and Codex plugin manifests.
