# Release Notes of 5.7 Series

{% include-markdown "includes/api-public-v0-deprecation.md" %}

!!! warning "Database evolution on upgrade"
    TheHive 5.7 includes no schema changes. Upgrading from version 5.5 or earlier applies the [schema changes of version 5.6](release-notes-5.6.md) on first launch. Plan a maintenance window for the upgrade.

!!! warning "Avoid versions 5.7.1 and 5.7.6"
    Version 5.7.1 contains a bug that prevents TheHive from retrieving Cortex job results, fixed in version 5.7.2. Version 5.7.6 contains a regression that drops the alert description from the description field when creating a case from an alert, fixed in version 5.7.7. If you run one of these versions, upgrade to the latest 5.7 patch release.

## 5.7.9 - December 17, 2026

### Fixes

* Authentication: Prevented TheHive from gradually running out of threads. Each change to the authentication providers created unused copies of the authentication service that were never released.

### Security

* This update fixes one vulnerability. Exploiting it requires a valid TheHive account. No exploitation has been reported to StrangeBee. Further details will be provided in our [security bulletin](https://github.com/StrangeBeeCorp/Security?tab=readme-ov-file#2025), in line with our [Responsible Vulnerability Disclosure Policy](https://github.com/StrangeBeeCorp/Security/blob/main/Policies/Vulnerability%20Disclosure%20policy.md).
* Dependencies: Patched several CVEs reported in third-party libraries.

## 5.7.8 - October 22, 2026

### Fixes

* Dashboards: Ensured the field picker in dashboard widget and report template filters stays open, instead of closing on its own when the filter panel refreshes.
* Cortex integration: Prevented TheHive from freezing while importing a Cortex analyzer report that contains a large number of artifacts (+1000).

### Security

* Dependencies: Patched several CVEs reported in third-party libraries.

## 5.7.7 - October 7, 2026

Last update: October 20, 2026

### Fixes

* Alerts: Restored the alert description in the description field when [creating a case from a single alert](../user-guides/analyst-corner/alerts/create-a-case-from-an-alert.md). When the selected case template also has a description, the field now shows the template description followed by the alert description. Up to version 5.7.5, the alert description replaced the template description.
* Observables: Corrected file observables in cases created from alerts, which were counted but not listed as related observables in other cases and alerts containing the same file.
* Audit: Ensured the audit log keeps the full details of a deleted case or alert, instead of only its identifiers.

### Security

* Dependencies: Patched several CVEs reported in third-party libraries.

## 5.7.6 - September 1, 2026

Last update: September 24, 2026

### Improvements

* Alerts: Alert feeder authentication keys and bearer tokens now accept up to 8192 characters, so long OAuth and JWT tokens can be saved.
* Users: Extended the audit trail to cover all user management actions.

### Fixes

* Alerts: Corrected case creation from an alert, which duplicated the alert description and hid the case template description when a template was selected.
* Cases: Ensured the time to resolve is calculated when a case is closed directly from the "New" status.
* Custom fields: Resolved erratic deduplication of custom field values, and corrected the handling of fields inherited from a case template, which can no longer be removed but can now be filled in when the template leaves them empty.
* Observables: Restored tag removal on observables, so clearing all tags is now saved.
* Users: Removed the "License required" message displayed for users with an external profile, cleared a dialog that remained open and blocked the interface after deleting a user, and revoked a deleted user's access to private cases, blocking the deletion when that user is the only one with access to a case.
* Integrations: Repaired case creation from a MISP JSON file, which failed to load the custom fields tab and left the close button disabled.
* Search: Corrected index handling so the search index is no longer dropped when indexing is turned off, which lets a new index be created correctly.
* Other: Preserved user and organization details in log entries during asynchronous request processing.

### Security

* Dependencies: Patched several CVEs reported in third-party libraries.

## 5.7.5 - July 29, 2026

### Fixes

* Custom fields: Corrected custom field updates so a new value replaces the existing one instead of being added to the list.
* Notifications: Prevented locked and external users from receiving notifications.

### Security

* Updated third-party libraries to address known security vulnerabilities.

## 5.7.4 - July 23, 2026

### Fixes

* Cases: Restored similar case and alert suggestions, which had stopped appearing due to an incompatible search query.
* Observable search: Corrected observable data search so the `like` operator now matches substrings correctly.
* Tasks: Clarified the tooltip for a task's handling time, which now describes the duration from the last move to "In progress" through completion.
* Users and organizations: Resolved an issue preventing roles from being resolved when their profile, user, or organization had no label.
* Dashboards: Corrected radar widgets so case status and stage values display the correct label instead of appearing blank, and corrected dashboard widgets so sub-aggregation filters combined with custom field aggregations return accurate results.
* Integrations: Prevented MISP file upload requests from following redirects.

### Security

* Case report: Added a banner to report previews noting that HTML is sanitized to prevent cross-site scripting (XSS).
* API: Extended the CSP security header to cover case reports and attachment downloads.
* Dependencies: Patched several CVEs reported in third-party libraries.

## 5.7.3 - June 4, 2026

Last update: September 14, 2026

### Improvements

* Authentication: Added informational logs to the LDAP synchronization process, covering sync start and end, search parameters, and per-user group and profile mappings.
* Alerts: The `externalLink` field accepts up to 4096 characters when [creating](https://docs.strangebee.com/thehive/api-docs/#tag/Alert/operation/Create%20Alert){target=_blank} or [updating](https://docs.strangebee.com/thehive/api-docs/#tag/Alert/operation/Update%20Alert){target=_blank} an alert through the API.

### Fixes

#### Cases

* Resolved an issue where deleting a case left some attachments behind in storage.
* Corrected validation of custom field options to reject invalid configurations.

#### Alerts

* Removed an unsupported sort by observable count from the linked alerts tab of a case, which caused the list to render empty.

#### Tasks

* Repaired attachment download links in task logs, which returned a 404 since version 5.7.0.

#### Dashboards

* Corrected the legend on time-based charts to display the full property name instead of an internal identifier.
* Addressed broken aggregations on dashboard widgets that used nested properties.
* Turned off the legacy dashboard.

#### Search

* Changed tag suggestions to match by prefix instead of substring.
* Resolved a Global Search issue where re-running the same query after navigating away required a manual refresh.

#### Performance

* Improved query execution by reordering filter steps and removing an unnecessary barrier.

### Security

* API: Added HTTP security headers to server responses.
* Case report: Sanitized HTML content in case reports to prevent cross-site scripting (XSS).
* Dependencies: Patched several CVEs reported in third-party libraries.

## 5.7.2 - April 30, 2026

### Fixes

* Analyzers reports: Resolved an error that prevented Cortex jobs from being processed correctly.

## 5.7.1 - April 20, 2026

Last update: May 12, 2026

### Fixes

#### Cases

* Fixed an issue where tags from the case template were automatically merged into the case when creating it via the API, even when the request included an explicit tag list.
* Corrected a caching issue that caused outdated tag values to continue appearing in tag suggestions after an update.
* Enforced the share management permission check when updating task and observable rules on cases. Users without this permission now receive an error.

#### Custom fields

* Eliminated silent failures when an integer custom field value falls outside the valid 32-bit range: the form now shows an inline validation error and blocks submission.
* Corrected two issues with the `customFields` field when updated using the API on [cases](https://docs.strangebee.com/thehive/api-docs/#tag/Case/operation/Update%20case){target=_blank}, [alerts](https://docs.strangebee.com/thehive/api-docs/#tag/Alert/operation/Update%20Alert){target=_blank}, and [case templates](https://docs.strangebee.com/thehive/api-docs/#tag/CaseTemplate/operation/Update%20CaseTemplate){target=_blank}. The object format (`{"custom_field_name": "value", ...}`) now appends each entry without modifying or removing any existing custom field values. Array values inside the object format now return an error. To replace the full set of custom field values, use the array format (`[{"name": "custom_field_name", "value": "value", "order": 0}, ...]`) instead.

#### Observables

* Restored the option to import observables from analyzer reports when viewing alert observables. The import button was previously only shown for case observables.
* Fixed the display of past analyzer executions on the observable page for analyzers that are no longer listed in Cortex.

#### Notifications

* Corrected notification template rendering to fall back to the user's login when no email address is configured.
* Removed user-context template variables from the autocomplete in notifier inputs when user context isn't available.

#### Integrations

* Improved the sanitization of IP addresses in email content processed by the email intake connector.
* Corrected the OAuth 2.0 authority field handling in the email intake connector for Microsoft Graph API configurations.

#### Other

* Log entries now correctly include user and request context when Kamon monitoring is turned off.

### Security

* HTML, XHTML, and SVG attachments served inline are now sanitized to remove script tags and other unsafe content, preventing cross-site scripting (XSS) attacks.

## 5.7.0 - April 9, 2026

Last update: May 25, 2026

### New features

#### Case-insensitive observable management

Observable types can now [be configured as case-insensitive](../administration/observable-types/set-an-observable-type-case-insensitive.md). When enabled, new observables of these types are automatically normalized to lower case. Existing observables aren't affected.

#### New KPI: Time to handle tasks

A new KPI, [Time to handle](../user-guides/key-performance-indicators/key-performance-indicators.md#time-to-handle-tasks), is now available for tasks. Based on start and end timestamps, it helps identify bottlenecks and measure team efficiency at the task level.

#### Status display customization

Users can now [choose between two display styles for status labels](../user-guides/manage-user-settings.md#customize-status-style) in their personal settings.

#### Enforced multifactor authentication (MFA)

Administrators can now [enforce MFA for all users](../administration/authentication/configure-authentication.md). Users without MFA configured must set it up at their next login. This strengthens security and ensures consistent authentication policies.

### Improvements

#### (Beta) Improved browser multi-tab management

Enhances multi-tab performance, allowing up to 10 tabs to be opened simultaneously. Tabs refresh quickly and reliably using SSE, with a single shared stream across all open tabs. This feature is available in beta and can be enabled by Administrators in the **Platform management** view, under the **General settings** tab.

#### OAuth 2.0 support for Alert Feeder

Alert Feeder [now supports OAuth 2.0 authentication](../user-guides/organization/configure-organization/manage-feeders/create-a-feeder.md) using the client credentials flow.

#### Comments and Knowledge Base page sharing

[Comments](../user-guides/analyst-corner/cases/case-comments/share-a-comment.md) and [Knowledge Base pages](../user-guides/knowledge-base/share-a-knowledge-base-page.md) can now be shared via direct URLs.

#### Alphabetical tag sorting

Tags are now sorted in ascending alphabetical order.

#### Bulk execution of responders on observables

Users can now [run responders on multiple observables](../user-guides/analyst-corner/cases/observables/run-responders-on-an-observable.md).

#### Improved case merging workflow

The case merging interface has been redesigned for better usability. Recent cases are now highlighted, and search has been simplified to help users quickly find relevant cases.

#### Direct link to documentation

A direct link to the documentation has been added to the help menu for quicker access.

### Fixes

* Improved QR code readability for multifactor authentication (MFA) in dark mode.
* Fixed a crash related to date format settings.
* Fixed an issue where pages and comments could be deleted after case removal.
* Prevented data loss in the connector creation form (MISP and Cortex) after prolonged inactivity.
* Updated the behavior of the Invoke function, Invoke function on an object, and Run an alert feeder endpoints to return errors from the underlying function as HTTP 500 responses.

### Security

* Images: Restricted accepted branding image MIME types to PNG, JPG, and JPEG.