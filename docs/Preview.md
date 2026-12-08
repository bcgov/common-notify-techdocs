# Preview Notifications

## Overview

The Preview feature allows users to review how a notification template will appear before using it to send notifications.

Users can enter sample values for the template variables and view the rendered content. This helps verify that the message is displayed correctly and that the personalized values are populated as expected.

![Email Notification Preview](features/images/notify-email-preview.png)

## Previewing a Notification Template

To preview a notification template:

1. Open the notification template you want to review.
2. Select **Preview**.
3. The Email Notification Preview window opens.
4. Enter sample values for the required template variables in the **Preview data** section.
5. Review the generated content in the **Show preview** section.

## Preview Options

The preview window provides two views:

### Rendered Preview

The **Rendered Preview** tab displays the final message after the template variables have been replaced with the values entered in the Preview data section.

Review the rendered content to confirm that:

- All required variables have been populated.
- Personalized values appear correctly.
- The message content is complete and readable.

### Raw Template

The **Raw Template** tab displays the original template content, including its variable placeholders.

Use this view to review the template structure and confirm that the expected variables are included.

## Applying the Preview

After reviewing the generated content, select **Apply to template** to return to the template editor.

You can make any required changes before saving the template.

## Further Technical Details

For technical information about preview endpoints, request parameters, API payloads and preview responses, refer to the [Preview Before Sending](README_REPO.md#preview-before-sending).