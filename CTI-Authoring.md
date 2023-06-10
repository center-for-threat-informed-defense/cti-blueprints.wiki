# Overview

The **CTI Blueprints Authoring Tool** is a web-based application which allows you to easily author a CTI reports following one of the four CTI templates. To begin using the tool, simply download the [latest release](https://github.com/center-for-threat-informed-defense/cti-blueprints/releases), extract `cti-authoring-tool.zip` to a location of your choosing, and double click on `index.html`. This will open the editor in your computer's default web browser.

![interface](https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/79d3b7e4-97c0-42a2-a0e7-8727a9b53a63)

# Plugins
The Authoring Tool is designed to be extendable to suit your unique requirements. To that end, the authoring tool allows you to install custom plugins which extend its functionality. Currently, the tool comes pre-installed with 3 major plugins.

## The Attack Flow Plugin
This plugin enables you to upload a published Attack Flow document (where applicable) to automatically populate MITRE ATT&CK tactics, techniques, and sub-techniques.

### How to Use the Plugin

If you haven't already, open an Attack Flow Builder file (`.afb`) in the [Attack Flow Builder](https://center-for-threat-informed-defense.github.io/attack-flow/ui/). Under `File` select `Publish Attack Flow` to save the published Attack Flow file.

![attack_flow_guide_2](https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/b76aa254-ecb6-4ec4-b079-6e299fcdd8ea)

From there, select `Import from Attack Flow` on any template field that supports the plugin.

![attack_flow_guide_2 2](https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/34de36e5-3b45-416f-9b31-a0772ed7489b)

Choose your published Attack Flow File (`.json`).

![attack_flow_guide_3 2](https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/92a3679c-ed55-4e60-948d-5cdf5630fc2a)

And just like that, the plugin automatically populates the tactic, technique, and sub-technique fields.

![attack_flow_guide_4 1](https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/9fe0f203-2dd9-4774-a4c5-be99a158ffe6)

## The Import CSV Plugin
This plugin enables you automatically populate any table with a CSV (Comma Separated Value) file.

### How to Use the Plugin

First, copy the name of each field you want to populate into a spreadsheet editor of your choosing. Each field should be given its own column.

![csv_guide_1 1](https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/f21b7c20-1526-4f31-8525-4109c9e4fd3b)

