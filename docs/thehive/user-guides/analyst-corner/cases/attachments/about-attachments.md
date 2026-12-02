# About Attachments

Attachments are files linked to an organization, case, or alert. They store supporting materials—such as images, documents, or reports—that provide context or evidence.

## Where to add attachments

### Organizations

Attachments can be manually added to organizations.

### Cases

Attachments can be added to cases. Case reports, images in case descriptions, summaries, and task logs, are automatically saved as attachments. Files can also be added manually to the case or reports tabs.

Removing an image from a description, summary, or task log doesn't automatically remove it from the list of attachments.

### Alerts

Attachments can be added to alerts. Images in case descriptions and summaries are automatically saved as attachments. Files can also be added manually.

Removing an image from a description or summary doesn't automatically remove it from the list of attachments.

## Format

Any file format is supported for attachments.

## Sanitization

To reduce the risk of cross-site scripting (XSS) attacks, TheHive filters unsafe content out of HTML, XHTML, and SVG attachments when it displays them. As a result, a displayed attachment can look different from the downloaded file.

TheHive can't display SVG attachments as images. Download the file to view the original image.

Downloaded files contain the original attachment and aren't filtered.

{% include-markdown "includes/attachment-download-warning.md" %}

## Permissions

* Only users with the `manageKnowledgeBase` permission can manage attachments at the organization level in TheHive.
* Only users with the `manageCase/update` and `manageAlert/update` permissions can add and remove attachments at the case and alert levels in TheHive.

Adding an attachment grants all users permission to view or download it.

<h2>Next steps</h2>

* [Add an Attachment to an Organization](../../../organization/configure-organization/manage-attachments/add-an-attachment-organization.md)
* [Remove an Attachment from an Organization](../../../organization/configure-organization/manage-attachments/remove-an-attachment-organization.md)
* [Share an Attachment from an Organization](../../../organization/configure-organization/manage-attachments/share-an-attachment-organization.md)
* [Download an Attachment from an Organization](../../../organization/configure-organization/manage-attachments/download-an-attachment-organization.md)
* [Add an Attachment to a Case or an Alert](add-an-attachment-case-alert.md)
* [Remove an Attachment from a Case or an Alert](remove-an-attachment-case-alert.md)
* [Share an Attachment from a Case or an Alert](share-an-attachment-case-alert.md)
* [Download an Attachment from a Case or an Alert](download-an-attachment-case-alert.md)