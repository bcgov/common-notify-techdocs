# Sending Notifications

## Overview

The Send Batch Notification feature allows users to send notifications to multiple recipients using a selected notification channel and reusable template.

Users can select Email or SMS, choose a notification template, review the template preview, and upload a CSV file containing recipient information and the values required to personalize the notification.

![Send Batch Notification](features/images/notify-send-batch-notification.png)

## Selecting a Notification Channel

Select the notification channel to use for the batch:

- **Email notification** – Sends notifications through the email channel.
- **SMS notification** – Sends notifications through the SMS channel.

The notification channel is required.

## Selecting a Template

Select a template from the **Template** dropdown.

The available templates depend on the selected notification channel. The selected template determines the content and personalization fields used for the notifications.

## Reviewing the Template Preview

After selecting a template, the **Template Preview** section displays the notification content.

Review the subject line and message body to understand which template variables need to be populated using the recipient information in the CSV file.

## Preparing the CSV File

Select **Download sample CSV** to download a sample file showing the expected columns and format.

Complete the CSV with the recipient information and the values required by the selected template.

- Use the sample CSV to understand the expected column names and format.
- Include the information required by the selected template.
- Complete the CSV before uploading it.

## Previewing and Sending Notifications

After selecting the notification channel, template and CSV file:

1. Select **Preview** to review the notifications before sending.
2. Review the generated notification content and recipient information.
3. Select **Send notifications** when the notifications are ready to be sent.

## Further Technical Details

For more information about notification submission, API endpoints, request payloads and integration options, refer to the technical documentation in the [Mail Merge technical documentation](README_REPO.md#4-mail-merge-bulk-send).