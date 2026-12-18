# Release Notes of 5.6 Series

{% include-markdown "includes/api-public-v0-deprecation.md" %}

!!! warning "Database evolution on upgrade"
    Upgrading to TheHive 5.6 triggers a database evolution on first launch. This version includes the following schema changes:

    * Adds a [type](../administration/profiles/about-profiles.md#profile-types) to existing profiles, inferred from their permissions
    * Adds the `manageCaseAccess/external` permission to existing Org-Admin profiles

    These changes only apply to profiles. Plan a maintenance window for the upgrade.

!!! warning "Avoid version 5.6.7"
    Version 5.6.7 contains a regression that drops the alert description from the description field when creating a case from an alert, fixed in version 5.6.8. If you run this version, upgrade to the latest 5.6 patch release.

## 5.6.9 - December 17, 2026

### Security

* This update fixes one vulnerability. Exploiting it requires a valid TheHive account. No exploitation has been reported to StrangeBee. Further details will be provided in our [security bulletin](https://github.com/StrangeBeeCorp/Security?tab=readme-ov-file#2025), in line with our [Responsible Vulnerability Disclosure Policy](https://github.com/StrangeBeeCorp/Security/blob/main/Policies/Vulnerability%20Disclosure%20policy.md).
* Dependencies: Patched several CVEs reported in third-party libraries.

## 5.6.8 - October 15, 2026

Last update: October 20, 2026

### Fixes

* Alerts: Restored the alert description in the description field when [creating a case from a single alert](../user-guides/analyst-corner/alerts/create-a-case-from-an-alert.md). When the selected case template also has a description, the field now shows the template description followed by the alert description. Up to version 5.6.6, the alert description replaced the template description.

## 5.6.7 - September 24, 2026

### Fixes

* Alerts: Corrected case creation from an alert, which duplicated the alert description and hid the case template description when a template was selected.
* Users: Cleared a dialog that remained open and blocked the interface after deleting a user, and revoked a deleted user's access to private cases, blocking the deletion when that user is the only one with access to a case.

### Security

* Dependencies: Patched several CVEs reported in third-party libraries.

## 5.6.6 - August 6, 2026

### Fixes

* Integrations: Prevented MISP file upload requests from following redirects.
* Notifications: Prevented locked and external users from receiving notifications.
* Search: Corrected index handling so the search index is no longer dropped when indexing is turned off, which lets a new index be created correctly.

### Security

* Dependencies: Patched several CVEs reported in a third-party library.

## 5.6.5 - July 8, 2026

### Fixes

* Cases: Resolved an issue where comments, pages, and procedures weren't removed when deleting a case.
* Search: Corrected observable data search so the `like` operator now matches substrings correctly.
* Tag autocompletion: Changed tag suggestions to match by prefix instead of substring.

### Security

* Case report: Added a banner to report previews noting that HTML is sanitized to prevent cross-site scripting (XSS).
* API: Extended the CSP security header to cover case reports and attachment downloads.
* Dependencies: Patched several CVEs reported in a third-party library.

## 5.6.4 - June 2, 2026

### Fixes

#### Performance

* Improved API responsiveness under load by running heavy queries separately from the main request pipeline, so endpoints stay available even during long-running queries.
* Optimized internal query execution to speed up case and observable searches that combine multiple filter conditions.
* Added a configuration option to turn off the legacy dashboard aggregation engine, which could become resource intensive on large datasets.

#### Dashboards

* Corrected dashboard aggregations to handle nested custom fields correctly.

### Security

* API: Added HTTP security headers to server responses.
* Case report: Sanitized HTML content in case reports to prevent cross-site scripting (XSS).
* Dependencies: Patched several CVEs reported in third-party libraries.

## 5.6.3 - May 5, 2026

Last update: May 6, 2026

### Fixes

* Cases: Resolved an issue where not all attachments were removed when a case was deleted.
* Tasks: Corrected task retrieval within a case, which could return an incomplete list under certain conditions.
* Dashboards: Partial fix for a display issue in time-based charts where the internal field path was shown instead of the configured field name. Performance issues may persist for custom date field aggregations.

### Security

* HTML, XHTML, and SVG attachments served inline are now sanitized to remove script tags and prevent XSS attacks.
* Updated third-party libraries to address known security vulnerabilities.

## 5.6.2 - March 17, 2026

Last update: May 25, 2026

### Fixes

* Cases: Creating a restricted or external case from scratch now correctly checks user permissions and the allowed user list before the case is created.
* Markdown: The standard undo and redo keyboard shortcuts are operational again in the Markdown editor.
* Case preview: Counters for tasks, observables, and TTPs now update in real time.
* Timeline: Timeline events no longer render HTML content, which keeps event details displayed as plain text.
* Global endpoints: Fixed an issue affecting the organization input field when editing global endpoints.
* Case pages: Long code lines in Markdown blocks now wrap correctly on case pages.

### Vulnerabilities

* Images: Restricted accepted branding image MIME types to PNG, JPG, and JPEG.

### Improvements

* Cases: You can now filter the case list by restricted cases.
* Organizations: The user list now includes a profile type column.

## 5.6.1 - February 25, 2026

Last update: March 25, 2026

### Regression fix

* Private cases: Resolved a regression introduced in 5.6.0 that prevented Service users from accessing private cases.

### Fixes

* Cases: Fixed an issue where case data didn’t refresh correctly when navigating between cases.
* Case templates: Resolved a display issue in the case templates list to ensure action buttons remain accessible, even when template names are very long.
* Images in description fields: You can now paste images directly into descriptions when creating a case or a task.
* Markdown: Email addresses inside code blocks are no longer altered, preventing unwanted link formatting.
* Tasks: Improved performance when marking an action as required or done.
* Observables: Improved observable search performance and accuracy by optimizing data queries and indexing attachment properties.
* Notifications: Fixed an issue where global notification endpoints weren't properly shared with organizations.
* Authentication: Resolved several issues with auto-logout to ensure inactivity timers reset correctly and users are no longer disconnected while actively using TheHive, even across multiple tabs or in read-only mode.

## 5.6.0 - February 2, 2026

Last update: February 4, 2026

### New features

#### TheHive Portal <!-- md:license Platinum -->

[TheHive Portal](../administration/thehive-portal/about-thehive-portal.md) enables secure, restricted access to case information for external stakeholders. Analysts can control what case elements are shared, allowing collaboration while preserving internal confidentiality.

* See the [administrator guide to set up TheHive Portal](../administration/thehive-portal/set-up-thehive-portal-access.md).
* See the [analyst guide to share cases with external users](../user-guides/analyst-corner/cases/case-thehive-portal/share-case-external-users.md).
* See the [external user guide to activate TheHive Portal accounts and access shared cases](../thehive-portal/activate-thehive-portal-account.md).

#### Global Search in the top bar

A new [global search in the top bar](../user-guides/analyst-corner/cases/search-for-cases/find-a-case.md#method-1-search-bar) lets you quickly find cases, alerts, observables and tasks from a single entry point. Direct case number search remains available.

#### Shared views

* Users can save custom views for any filterable list and [share them across their organization](../user-guides/analyst-corner/views/change-visibility-custom-view.md#share-a-custom-view-with-the-entire-organization).
* Views are now stored on the back end, ensuring persistence across devices and browser sessions.

!!! info "Legacy views migration"
    Legacy saved views are automatically migrated to private back-end views on login, when no equivalent back-end view exists.

### Improvements

#### Filter user experience

The filter component has been redesigned to provide a more intuitive and responsive experience across cases, alerts, and tasks. It now offers increased flexibility and finer-grained filtering, while enabling more advanced frontend customization.

### Fixes

* SSO authentication: Fixed an issue with the Spanish translation.
* LDAP sync: Corrected the placeholder to display the appropriate attribute.
* Dashboard: Fixed an issue where selecting a “By severity” dashboard widget created a filter with an incorrect value.
* Custom tag: Improved performance of tag queries for list retrieval.