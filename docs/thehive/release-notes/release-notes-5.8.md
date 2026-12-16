# Release Notes of 5.8 Series

{% include-markdown "includes/api-public-v0-deprecation.md" %}

!!! warning "Database evolution on upgrade"
    Upgrading to TheHive 5.8 triggers a database evolution on first launch. This version includes the following schema changes:

    * Adds organization and related entity fields to existing comments, to make them searchable from Global Search
    * Adds visibility and related entity fields to existing pages, to make them searchable from Global Search
    * Adds the `manageSla` permission to existing Org-Admin profiles
    * Adds a `hidden` field to existing tags

    The changes on comments, pages, and tags may take some time to complete, depending on the number of these items in your database. Upgrading from version 5.5 or earlier also applies the [schema changes of version 5.6](release-notes-5.6.md). Plan a maintenance window accordingly.

!!! warning "Avoid versions 5.8.0 and 5.8.3"
    Version 5.8.0 contains a regression that drops the alert description from the description field when creating a case from an alert, fixed in version 5.8.1. Version 5.8.3 contains a regression that reloads the login page every few seconds and clears what users are entering, fixed in version 5.8.4. If you run one of these versions, upgrade to the latest 5.8 patch release.

## 5.8.4 - December 16, 2026

### Fixes

* Authentication: Stopped the login page from reloading every few seconds and clearing what users were entering, which made it hard to log in.

## 5.8.3 - December 10, 2026

Last update: December 16, 2026

### Fixes

* Alert feeders:
    * Ensured alert feeders run reliably after TheHive restarts, such as a nightly maintenance restart. Feeders no longer fail when many of them start at the same time, or when many are created in a row while TheHive is running. After a restart, alert feeders wait between 5 and 6 minutes by default before their first run. The [`alertFeeder.scheduling.startupDelay`](../configuration/update-service-configuration.md#adjust-the-alert-feeder-startup-delay) setting controls this delay.
    * Resolved the error that made **Test connection** fail in the alert feeder drawer, even for a valid configuration. An invalid configuration now returns a validation error instead of a server error.
* Alerts: Corrected the start date suggested when creating a case from an alert in the alert list, the alert preview, or the similar alerts lists. The form now shows the alert date, as it already did from the alert details page, instead of the current date.
* Observables: Prevented observables imported from a Cortex analyzer report from showing a similarity indicator caused by the report itself. Matches in other cases and alerts still show.
* Cases: Refreshed the assignee list of a case as soon as its ownership or sharing changes, instead of listing the users of the previous organization until the page was reloaded.
* Users: Ensured that deleting a user also deletes the private views they created, and that removing a user from an organization deletes their private views in that organization. Shared views are kept.
* Case reports: Added the time to every date in case reports, including task, observable, TTP, and alert dates, and date custom fields.
* Markdown: Restored correct editing after pasting text with Windows line breaks into a Markdown editor in Safari or a Chromium-based browser.
* Audit: Recorded an entry in the audit log when a license is added, activated, deactivated, or deleted.
* API:
    * Corrected the MITRE ATT&CK catalog import status returned by `GET /api/v1/status/public`, which stayed `Idle` after a restart instead of `Complete` when the catalog was already imported.
    * Documented the format of error responses in the OpenAPI specification.

### Security

* This update includes one patch addressing a vulnerability. It hasn't been exploited in the wild. Further details will be provided in our [security bulletin](https://github.com/StrangeBeeCorp/Security?tab=readme-ov-file#2025), in line with our [Responsible Vulnerability Disclosure Policy](https://github.com/StrangeBeeCorp/Security/blob/main/Policies/Vulnerability%20Disclosure%20policy.md).

## 5.8.2 - November 19, 2026

### Fixes

* SLA: Ensured that the Time to acknowledge and Time to qualify SLAs of an alert are resolved as soon as the alert is merged into a case or used to create one. The SLAs of the case are evaluated at the same time.
* Alert feeders: Resolved OAuth 2.0 authentication failures when the token endpoint answers with a success status other than 200, such as 201. This unblocks alert ingestion from CrowdStrike and from any other source whose token endpoint answers this way. When the response contains no access token, TheHive no longer writes the response body to its logs.
* Cortex integration: Prevented TheHive from freezing while importing a Cortex analyzer report that contains a large number of artifacts (+1000).
* Organizations: Restored the content of the **Templates**, **Notifications**, **Functions**, and **Endpoints** tabs in the **Organizations** view when Cortex, MISP, or email intake isn't enabled in the configuration file.
* Pages: Kept the copy link and delete actions reachable in the page lists of cases and the Knowledge Base when a page title is long. Long titles are now shortened, and the full title appears on hover.
* Dashboards: Ensured the field picker in dashboard widget and report template filters stays open, instead of closing on its own when the filter panel refreshes.

### Security

* Docker image: Updated the bundled Java 11 runtime and removed the eMudhra emSign root certificate authorities from the trusted certificates.
* Dependencies: Patched several CVEs reported in third-party libraries.

## 5.8.1 - October 12, 2026

Last update: October 20, 2026

### Improvements

* Lists: The case number in the alert list and the links in the Details column of the case and alert lists can now be opened in a new browser tab.

### Fixes

* Alerts: Restored the alert description in the description field when [creating a case from a single alert](../user-guides/analyst-corner/alerts/create-a-case-from-an-alert.md). When the selected case template also has a description, the field now shows the template description followed by the alert description. Before versions 5.6.7 and 5.7.6, the alert description replaced the template description.
* Cases: Ensured that removing a case share through the API revokes the organization's access to the case.
* Custom fields: Prevented the values "true" and "false" entered in a text custom field from being converted to booleans, which caused case creation or update to fail.
* Observables: Corrected file observables in cases created from alerts, which were counted but not listed as related observables in other cases and alerts containing the same file.
* Attachments: Adjusted image previews to fit the screen, instead of being limited to a small fixed size on large displays.
* Filters: Resolved a blank page that appeared when switching an existing text filter to the "is empty" operator.
* Audit: Ensured the audit log keeps the full details of a deleted case or alert, instead of only its identifiers.

### Security

* Dependencies: Patched several CVEs reported in third-party libraries.

## 5.8.0 - September 14, 2026

### New features

#### SLA management <!-- md:license Platinum -->

[Service level agreement (SLA) management](../user-guides/sla-management/about-sla-management.md) lets organization administrators define time-based response objectives for alerts, cases, and tasks, then track compliance against those objectives. Each rule builds on one of the [Time-To metrics](../user-guides/key-performance-indicators/key-performance-indicators.md) TheHive already calculates, and applies to the entities matching its conditions.

* [Configure SLA rules](../user-guides/organization/configure-organization/manage-sla/configure-sla-rules.md)
* [Monitor SLA](../user-guides/sla-management/monitor-sla.md)
* [Configure SLA notifications](../user-guides/sla-management/configure-sla-notifications.md)

#### Global Search for Knowledge Base pages and comments

[Knowledge Base pages](../user-guides/knowledge-base/about-knowledge-base.md), [case pages](../user-guides/knowledge-base/about-case-pages.md), and [comments](../user-guides/analyst-corner/cases/case-comments/comment-on-case.md) are now searchable from Global Search and from the top bar.

#### Taxonomy tag deactivation

[Individual tags in a taxonomy](../administration/taxonomies/about-taxonomies.md) can now be deactivated. A deactivated tag is no longer suggested when tagging an alert, a case, or an observable, and TheHive rejects any attempt to add it. Tags already applied keep their value and stay visible.

### Improvements

#### API documentation

The [API documentation](https://docs.strangebee.com/thehive/api-docs/) has been reworked:

* Get started section rewritten
* Query section rewritten, listing the operations and `extraData` available for each entity
* More complete endpoint descriptions
* Clearer parameter descriptions, with default values and enums where available
* Realistic examples throughout, with ready-to-use Python and curl payloads

Only the documentation for this release is covered. Other versions are unchanged.

The API itself—endpoints, parameters, request and response behavior—is unchanged, so existing integrations keep working.

#### Collapsible left panel on detail pages

The left panel on case, alert, and organization detail pages can now be collapsed to free up horizontal space. Each page keeps its own panel state between visits.

#### Merging an alert into the current case

Alerts in the similar alerts list of a case can now be merged into that case directly from the list, without opening the alert first.

#### Custom fields and tags in dashboard table widgets

Table widgets on dashboards can now show custom fields and tags as columns for cases and alerts.

#### Sorting in the similar observables list

The similar observables list on alerts and cases can now be sorted by observable creation date.

#### Expandable long content

Long descriptions and task logs written in Markdown are now collapsed by default, with a **Show more** button to reveal the full content.

#### Cortex analyzer and responder discovery in functions

Function scripts can now [list the Cortex analyzers and responders available to the organization](../user-guides/organization/configure-organization/manage-functions/functions-objects.md#cortex).

#### Faster list loading

List views load faster.

#### Single health indicator for connectors

The separate Cortex and MISP status icons at the bottom of the left navigation bar are replaced by a single health indicator that covers every configured connector, including Cortex, MISP, and Email Intake.

#### IAM authentication for S3 storage on AWS EKS

TheHive running on Amazon EKS can now authenticate to Amazon S3 with IAM Roles for Service Accounts (IRSA) or EKS Pod Identity, instead of a static access key and secret key stored in the configuration file.

### Fixes

#### API

* Rejected invalid request bodies on the authentication configuration endpoints, which previously accepted malformed payloads.
* Clarified the validation message returned when an enum value is invalid.

### Security

* Dependencies: Patched several CVEs reported in third-party libraries.
