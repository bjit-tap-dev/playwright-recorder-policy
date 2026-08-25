# Privacy Policy for TAP Playwright Recorder

## What information does the extension collect?

While a recording is active — and only while it is active — the extension records what you do
on the pages you are recording, so it can reproduce those steps as a Playwright script:

- Interactions: clicks, typing, dropdown and checkbox changes, deliberate hovers,
  drag-and-drop, and key presses
- **The values you type into form fields, including password fields.** These are captured as
  typed so that login and sign-up flows replay correctly
- Responses to native browser dialogs (alert / confirm / prompt), including text entered
  into a prompt
- Page content needed to identify elements reliably: element text, attributes, CSS classes,
  and on-screen position
- URLs of the pages visited during the recording, including single-page-app route changes
- The size of your browser viewport, so the script replays at the layout you tested

The extension does not record anything when a recording is not running.

## How is your information used?

Solely to generate a Playwright Python automation script that reproduces the flow you
recorded. This is the extension's only function.

## Where your information goes

The extension makes no network requests of its own. It does not send your data to us, to any
analytics service, or to any third party.

Recorded steps are held in your browser's local extension storage while the recording is in
progress. When you stop, the generated script is delivered to the TAP web application, and
only to an explicit allow-list of TAP origins built into the extension — no other website can
start a recording or receive a script. What the TAP application subsequently does with that
script is governed by TAP's own policies.

**Because the generated script contains the values you typed, it can contain credentials.**
Please record using dedicated test accounts rather than personal or production logins, and
treat generated scripts as sensitive material.

## Data retention

Recorded steps are cleared from the extension's storage as soon as the recording stops, and
also if a stale recording is detected when the browser or extension restarts. Uninstalling the
extension removes any remaining extension storage.

## Third-party disclosure

We do not sell, trade, or otherwise transfer your information to outside parties.

## Updates to this policy

This policy may be updated from time to time. Please check this page occasionally for changes.

## Contact

Questions about this privacy policy can be raised as an issue on the GitHub repository hosting
this document, or with BJIT Limited.

**Last updated: 25/08/2026**
 
