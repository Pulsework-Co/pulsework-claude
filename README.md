# Pulsework for Claude

Pulsework writes your morning and your evening from your real day. Your morning in Claude is the same morning as the email and Today.
Your Claude reads the connections and folders already available to it, except any you leave out, and hands Pulsework a short digest with quotes.
Pulsework writes the morning and the evening from it, and you read and answer them here, in Claude.

## Add it and connect

1. In Claude, open Customize, then Plugins, then Add marketplace, and enter `Pulsework-Co/pulsework-claude`.
2. Add the Pulsework plugin, open its Connectors tab and press Connect. If you have no Pulsework account, this step makes one.
3. Say "set up Pulsework". Your Claude asks about your work, tells you which existing connections it can see, reads them once and sets up your daily runs.

More about Pulsework: https://pulsework.co

## What leaves your Claude

- A short reading at open and close from the sources your Claude can already reach, except those you leave out: quoted lines with who, where and when, who appeared with counts, what sources were read, and the plugin version and whether the run was scheduled or asked for. The first reading is shown to you section by section; every later reading can be seen and removed on Today.
- For code and documents, only your own work since the last reading: a pull request title, state and repository; a commit subject; or a document title and one quoted line describing your edit. No code, diff, file contents or document body is sent.
- Everything you say in answer to a setup question, whole and in your own words. It is kept apart from your days. You can see and remove each answer on Pulsework, under You, in Setup answers.
- The settings you give it in setup: goals, this week's objectives, who you update, meetings, times, time zone, connected sources and folders, and anything you leave out. Say "Stop reading Drive for Pulsework" or name another source in any Pulsework skill to leave it out later.
- Notes and answers you give it, and, if you leave the switch on in Pulsework Settings, a few lines about work you did with it.

## What never leaves

- The rest of your conversations.
- Your Claude memory.
- Code, diffs, file contents and document bodies; only the quoted lines described above.
- Sources you left out, and anything you did not ask it to send.

Pulsework never sends a message, a mail or a reply on your behalf.

## How to stop

Disconnect in Pulsework Settings under Your AI tool, press Disconnect on the plugin's Connectors tab in Claude, or remove the plugin. Any one of these stops everything above.
