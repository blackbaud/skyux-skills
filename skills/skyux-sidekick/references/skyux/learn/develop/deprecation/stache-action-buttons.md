---
Title: Stache action buttons
Reference: https://developer.blackbaud.com/skyux/learn/develop/deprecation/stache-action-buttons
---

# Stache action buttons

The Stache action buttons component is deprecated in favor of the [action button](../../../components/action-button.md) component.

## How to migrate

SKY UX didn't create a migration script because of differences between the Stache and SKY UX action buttons. Instead, SKY UX created the following AI prompt to manually migrate your code. An AI tool will speed up the migration, but be sure to review the output carefully because AI responses may not be 100 percent complete and accurate.

AI migration prompt - Markdown

    Scan the .html files in this repository, find the files that use the
    `stache-action-buttons` element, and use the instructions at
    https://github.com/blackbaud/skyux/blob/main/docs/migrating-deprecated-components/stache-action-buttons/README.md
    to convert the `stache-action-buttons` elements to
    `sky-action-button-container` elements. If you find any cases where the
    conversion is not clear, please ask questions.
