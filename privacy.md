---
title: mail-mcp — privacy policy
---

# Privacy policy

**Last updated:** 9 December 2026

mail-mcp ("the app") is a personal tool, used only by its owner with Google accounts the owner controls.

## What the app accesses

With the owner's consent, the app searches and reads messages, threads, labels and existing drafts.

- On most of the owner's accounts it uses only the Gmail read-only permission (`https://www.googleapis.com/auth/gmail.readonly`). There it cannot change anything.
- At present, on one account, it uses the Gmail modify permission (`https://www.googleapis.com/auth/gmail.modify`) instead. The app uses it only to read mail and to add and remove labels, create labels, archive, star, mark messages as read, and move messages to Trash. Each of these changes can be undone. It never deletes mail permanently.

Google's consent screen describes the modify permission as allowing an app to read, compose and send email. This app never sends mail and does not create drafts. That limit comes from how the app is built: it has no tool for sending, it refuses Gmail's sending functions, and it only calls an approved list of Gmail functions.

## Where data goes

- The app runs on the owner's own computer. It has no server of its own and does not collect data for the developer.
- Access tokens are held on the owner's computer by a separate Windows account. The part of the app that the AI assistant talks to never holds or sees them. Tokens are never published or shared.
- When the owner asks their AI assistant a question about their mail, or asks it to make one of the changes above, the relevant message content is passed to that assistant (Anthropic's Claude) under the owner's own account. Nothing is sent anywhere else.
- Content passed to Claude is handled under the owner's Anthropic account terms and settings.
- Data is not sold, not used for advertising, and not shared with anyone else.
- Data received from Google APIs is not used to develop, improve or train AI or machine-learning models.

## Retention and removal

The app keeps no copy of message content. It keeps a local activity log on the owner's computer:

- For reads and searches: the time, the action, the outcome, the number of results, a short account label (not an email address) and the length of any search. The search text itself is never stored.
- For changes: the time, the action, the account label, the thread and message IDs, label IDs (never label names), what is needed to undo the change, the outcome and the type of any error.

For every action, including undo, the log never includes message bodies, subjects, snippets, email addresses, search text or label names. The owner's own account addresses may appear in local diagnostic logs on the owner's computer.

The owner can remove the app's access to any account at any time from that account's Google settings (myaccount.google.com/connections). Removing access stops the app from reading or changing that account.

## Google API Services

The app's use of information received from Google APIs follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including its Limited Use requirements.

## Contact

Use the support email shown on the Google consent screen for this app.
