# Overview

The CTI Blueprints Suite is a free, open-source resource comprised of two discreet tools for report production. The **CTI Blueprints Authoring Tool**, is a web-based tool that allows you to select a template, fill it out, and generate a JSON file. The **CTI Blueprints Publishing Tool** is a command line interface which lets you select a file format for publication and generate human and machine-readable assets to address a variety of use cases. 

## Getting Started 

The quickest and easiest way to get started is to access The CTI Blueprints Authoring Tool with our online option. You can access the tool here. We recommend running the tool on a centralized server instead of locally so that you can generate and track report numbers. You can do that by xyz. 

When you first open the Authoring Tool, you will see the SplashPage, which will assist you in selecting the template that is most appropriate for your use case. From there, click on File > New File and select your template. The form will be blank. Reference the associated CTI Blueprints template for guidance on how best to fill out the form. Keep in mind that almost all of the fields are optional, and fields you do not fill out will simply show up as null in the JSON output and can be further tailored in the Publishing tool. 


### Choose How Data is Collected 

You can choose to enter the data in manually or leverage one of our out-of-the-box plugins to save time and reduce human error. Here are our currently available plugins: 

* The **ATT&CK Auto-Suggest Plugin** provides auto-suggest on the MITRE ATT&CK framework drop-downs, which saves time scrolling through long lists of TTPs. 

* The **Attack Flow Plugin** allows you to upload an Attack Flow document to automatically populate a MITRE ATT&CK table, saving the analyst the time of manually filling it out. 

* The **D3FEND Plugin** creates a link to the appropriate controls in D3FEND for each given TTP, removing the need to look up each D3FEND control and manually paste the link into the form. 

* The **Intelligence Requirements Plugin**  provides the ability to store or recall your team's intelligence requirements from a specified location. This creates a dynamic list for the analyst to choose from as they include the requirements the report is supposed to address, supporting consistency in reporting. 

*  The **CSV Upload Plugin** allows you to upload specific CSV files to automatically fill out the tables, reducing the burden on the analyst to manually add each data item in each row, which can be time exhaustive in a larger report. 

Keep in mind that since this is an extensible format, more plugins can be built to increase tool usability or tailor to your environment. 

**Save** 
Saves the file in JSON format, which can be imported back into the tool for future editing. 

**Import**
Allows analysts to select a specific template to import a saved JSON file back into the tool for continued editing. 

**Open** 
Allows analysts to upload a JSON file, and the tool will do its best to populate the fields with the data.

### Choose What Data is Used and How It is Expressed 

After filling out the form, the Authoring tool exports a JSON file. The CTI Blueprints Publishing tool allows analysts to select what data is used in the final product and allows for multiple file formats, including PDF, email, etc. Additional file formats can be added as needed. 


