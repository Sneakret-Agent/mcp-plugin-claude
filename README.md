# Sneakret Agent

Sneakret Agent turns a town, park, campus or venue into self-guided, spy-themed walking missions that visitors play on their phones. This plugin connects Claude to your organization's Sneakret Agent account, so you can plan a mission in conversation, write its stops and clues, group missions into an operation for a season or event, see how missions are doing, and review machine translations. What Claude writes is saved as a draft. It goes live only when you say to publish it, here or in the Sneakret Agent studio.

## What's in this plugin

- **The Sneakret Agent connector**, which links Claude to the Sneakret Agent service. It runs on Sneakret Agent's servers, and nothing runs on your computer.
- **4 skills** that show Claude how to do larger jobs with the connector's tools:
  - `mission-authoring`: Plan and write a walking mission with the Sneakret Agent tools, from places to clues, ready for the organization to check and publish.
  - `mission-oversight`: Read Sneakret Agent analytics, ratings and operations, and turn them into a short summary with suggestions for the organization.
  - `operation-planning`: Group Sneakret Agent missions into an operation for a season or event, such as a winter operation, with its look, dates and prizes, ready for the organization to check and publish.
  - `translation-review`: Read a Sneakret Agent mission's machine translations beside the original and suggest corrections for the organization to make in the studio.

## Before you start

- You need a Sneakret Agent organization and a studio account in it. You can start one for free on the Sneakret Agent website, linked from this listing.
- The first time Claude uses the connector, you sign in to Sneakret Agent, pick your organization and choose whether Claude can only read, or can also make changes.
- What you can do depends on your organization's plan and your role. Claude can also publish when you say so, change who can open a mission or operation, and pause, archive or restore it, which applies at once, and make the secret codes that open a private one. Printing, billing and the team stay in the studio.
- An owner can turn AI Integration (MCP) off, or stop connected apps from making changes, under Settings in the studio.

## Try asking

- "Plan a one hour family mission around the town square, starting from places in our library."
- "Group our three winter missions into an operation with a sticker for finishing all of them."
- "How did our missions do over the last 30 days, and what do players say?"
- "Check the Spanish translation of our newest mission and list anything that reads wrong."

## What the plugin sends and receives

- When you ask for something, Claude calls the connector's tools on the Sneakret Agent service. Each call carries only what that tool needs, such as a mission id, a place name or the text of a clue.
- The connector reads and saves your organization's missions, library places, operations, analytics and translations, as the person who signed in, within that person's role. Every call is limited to the organization chosen at sign-in.
- The map search tool looks up a street, address or landmark with the map service the studio uses and returns names and coordinates.
- Sneakret Agent doesn't receive your conversation with Claude. Its logs record which tool was called and whether it worked, not what was sent to it.
- Sign-in uses OAuth. You can end a connection at any time under Settings, Connected apps in the studio.

## Help and support

The documentation, support, privacy and terms links on this listing cover how to connect, how to reach us, and how your information is handled.

Sneakret Agent is a product of Lemuridae Labs LLC.
