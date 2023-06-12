The **CTI Blueprints Authoring Tool** is a web application for creating CTI reports based on the CTI Blueprints templates. 

# Getting Started

The easiest way to get started is to run the authoring tool in your browser–no installation required:

[![button](https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/320904/7df15605-27a6-451e-ae42-fff2c89a8bba)](https://center-for-threat-informed-defense.github.io/cti-blueprints/)

![Screenshot 2023-06-12 at 9 44 15 AM](https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/320904/2c25ab36-e84d-496d-a8dd-75ed64e81111)

For advanced users who want to run the tool locally, download the [latest release](https://github.com/center-for-threat-informed-defense/cti-blueprints/releases), extract `cti_authoring_tool.zip` to a location of your choosing, and double click on `index.html` to open the tool in you web browser.

# Features

The Authoring Tool supports a growing number of features which make authoring reports quicker and simpler.

## Splash Page

Anytime you open the application, the splash page will aid you in choosing the template that suits your current requirements. This page also allows you to open previously saved reports.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/dbb1be2d-0046-4548-91dd-bc4fe37edc74">
</p>

## Typed Fields

To help avoid input errors, the Authoring Tool limits each field to a specific data type. This ensures that date fields like *Date Reported* only receive a date, number fields like *CVE Score* only receive a number, and enumeration fields like *Patch Available* only receive one of two values. Strictly typed fields are designed to guide your authoring process and prevent you from making simple mistakes and easy-to-miss typos.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/596a03a9-0482-4e5b-bfe3-938ec5381161">
</p>

Currently, the tool supports 7 unique field types:

<table align="center" style="margin: 20px 0px;">
    <tr>
        <th>Type</th>
        <th>Examples</th>
    </tr>
    <tr>
        <td>Text</td>
        <td><code>Hello World</code>, <code>You can write anything</code>, <code>Your text here</code></td>
    </tr>
    <tr>
        <td>Integer</td>
        <td><code>1</code>, <code>12</code>, <code>100</code></td>
    </tr>
    <tr>
        <td>Float</td>
        <td><code>0.5</code>, <code>1.333</code>, <code>37.2</code></td>
    </tr>
    <tr>
        <td>Date</td>
        <td><code>Jun 11, 2023</code>, <code>May 2, 2023</code>, <code>Apr 12, 2023</code></td>
    </tr>
    <tr>
        <td>Time</td>
        <td><code>01:00</code>, <code>12:05</code>, <code>22:30</code></td>
    </tr>
    <tr>
        <td>Date + Time</td>
        <td><code>Jun 11, 2023 - 01:00</code> <code>May 2, 2023 - 12:05</code>, <code>Apr 12, 2023 - 22:30</code></td>
    </tr>
    <tr>
        <td>Enumeration</td>
        <td><code>['Yes', 'Maybe', 'No']</code>, <code>['True', 'False']</code>, <code>['Great', 'Good', 'Fair', 'Bad']</code></td>
    </tr>
</table>

## Rich Dropdowns

Nobody likes having to scroll through long dropdown lists looking for what they need. That’s why the Authoring Tool provides rich dropdown navigation and options filtering. Simply click on a dropdown and begin typing to filter the available options, scroll (or use the up/down arrow keys) to navigate, and click (or press *Enter*) on an option to select it.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/cfe0f240-96c0-465d-a443-fe816748e580">
</p>

## Table Reordering, Duplicating, and Deleting

When it comes to tables, the Authoring Tool makes it easy to duplicate, reorder, and delete rows with a click. This is especially useful when managing sophisticated tables which may contain anywhere from 5 to 7 fields per row.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/ab1f5fd5-8580-4986-be03-a1d994b5bf85">
</p>

## Undo and Redo

The Authoring Tool keeps a complete history of all the changes you make to a document. If you’ve made a mistake or want to go back to an earlier version, simply go to `Edit > Undo` (or use the shortcut `Ctrl + Z`). Alternatively, if you’ve undone too much and want to advance forward through the edit history, simply go to `Edit > Redo` (or use the shortcut `Ctrl + Y`).

## File Saving and Opening

Whether you’ve finished your report or want to come back to it later, select `File > Save` (or use the shortcut `Ctrl + S`) to save a copy of the report to your computer. The Authoring Tool will download a JSON file which is easily parsed by other applications including the **CTI Blueprints Publishing Tool**. If you want to edit a previously saved document, select `File > Open File…` (or use the shortcut `Ctrl + O`), choose the previously saved JSON file, and pick up right where you left off. 

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/0d7c3b9d-23f2-4b47-aaac-439b9cc22a3f">
</p>

## Multi-Page Editing

You can switch between multiple documents in the editor by using the tabs at the bottom of the application. These tabs allow you to choose which document to focus on and close documents you are no longer using.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/12ed116a-e397-4b6a-b951-6f7b112c8863">
</p>

## Fullscreen Mode

Looking to expand your editing experience? Select `View > Fullscreen` to put the editor into Fullscreen mode.

# Plugins

The Authoring Tool is designed to be extendable to suit your unique requirements. To that end, the Authoring Tool allows you to install custom plugins which enhance its functionality. The Authoring Tool's Plugin API supports a wide range of features which makes it easy to craft custom behaviors. With the Plugin API, you can write a plugin to upload a log file from your firewall into an _IOC Table_; auto-recommend a _Report Number_ according to your organization's policies; or provide feedback when the _Executive Summary_ fails to meet specific requirements. Currently, the tool comes pre-installed with 3 plugins out-of-the-box. If you're interested in writing your own plugins, refer to the Developer's Guide.

## Attack Flow Plugin

This plugin enables you to upload a published Attack Flow document (where applicable) to automatically populate MITRE ATT&CK tactics, techniques, and sub-techniques. It is particularly useful when you already have an existing Attack Flow built out and want to include a list of TTPs in your report.  

### Using the Plugin

If you haven't already, open an Attack Flow Builder file (`.afb`) in the [Attack Flow Builder](https://center-for-threat-informed-defense.github.io/attack-flow/ui/). Under `File` select `Publish Attack Flow` to save the published Attack Flow file.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/b76aa254-ecb6-4ec4-b079-6e299fcdd8ea">
</p>

Back in the Authoring Tool, select `Import from Attack Flow` on any field that supports the plugin.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/24ab2ad2-eecb-440d-b117-2ed90c6462e4">
</p>

Choose your published Attack Flow File (`.json`).

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/e699bb99-6c52-4172-a690-54bb3e5a9f2d">
</p>

And just like that, the plugin automatically populates a list of tactics, techniques, and sub-techniques.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/4ad5fde7-f67b-4df8-a784-1be3c08a2717">
</p>

## Import CSV Plugin

This plugin automatically populates any table with a CSV (Comma Separated Value) file. It is particularly useful when you have pre-exiting data already available and want to incorporate it into the document.

### Using the Plugin

First, copy the name of each field you want to populate into a spreadsheet editor of your choosing. Each field should be given its own column.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/fff6dcb3-f010-4cdc-9fbc-7a3a5bf4760c">
</p>

Proceed to fill out the table with one entry per line.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/a057bc66-bd9c-4269-9dc1-e14d7498d1cf">
</p>

Save the file as a `.csv` file.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/2ebaa8fd-b26e-4951-a9fb-523a85c42f8d">
</p>

Back in the Authoring Tool, select `Import from CSV`.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/a1e75de7-0dc2-4816-bc76-2f8b2551a11d">
</p>

Choose your `.csv` file.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/eafcb8c2-196f-411e-8c53-3a6ddc544bd0">
</p>

And with that, your table will now be filled with the entries from your CSV file.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/a094b223-4919-4100-a6c7-0d5aefa0d8aa">
</p>

## D3FEND Plugin
This plugin automatically creates a link to the appropriate controls in D3FEND for each given TTP. This plugin eliminates the need to look up each D3FEND control and manually paste the link in yourself.

### Using the Plugin

Simply select any technique or sub-technique...

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/05187a6b-f07c-4e5b-a75b-baeb77135c9c">
</p>

...and the D3FEND link will automatically populate for you.

<p align="center">
<img src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/79934822/a162635e-2361-4fbd-b3b0-f12b56fab68f">
</p>