# Customization Guide

This guide explains how to customize alerts using CSS classes and JSON files. Aswell as going over general things that are avialable for customization.

## Text Variables
Certain text variables can be used in alert text templates.
Even though it might seem like you can use any variable anywhere, they are currently hardcoded based on what Archipelago sends.

For example, the connected alert uses the following text: `{{slot}} connected!`
Here, slot is a text variable that you can move or remove — but you cannot add new ones like player, since the available variables depend on the received data from Archipelago.

## CSS Classes
Alerts come with several built-in CSS classes to make styling easier:

- `.alert-container` -> The container where all alerts are displayed.
- `.alert-image` -> The image used by an alert.
- `.alert-text` -> The text displayed by an alert.
- `.alert-audio` -> The audio element used by an alert.

### Variable Classes
Each text variable also has automatically applied CSS classes:

- `.variable` -> A general-purpose class applied to all text variables.
- `.<variable name>` -> The specific variable class, e.g. .slot.
- `.<alert name>-<variable name>` -> A scoped variable class for styling a variable within a specific alert. For example, in the connected alert, the `slot` variable can be targeted with `.connected-slot`.

## How to modify the JSON files
For deeper customization (changing text, adding images or sounds, etc.), you can clone the repository and edit the JSON configuration files directly.

It’s simpler than it sounds — most fields are self-explanatory.

All json files:
- `alerts.json` -> Contains base alert configurations.
- `animations.json` -> Defines available animations and their keyframes.
- `media.json`-> Stores image and audio references used by alerts.