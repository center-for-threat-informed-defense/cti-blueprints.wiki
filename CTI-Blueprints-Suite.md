# Overview

The CTI Blueprints Suite is a free, open-source resource comprised of two discreet tools for report production. The **CTI Authoring Tool**, is a web-based tool that allows you to select a template, fill it out, and generate a JSON file. The second tool is the **CTI Publishing Tool**, a CLI which lets you select a file format for publication. The CTI Blueprints Suite addresses a variety of use cases, and depending on your stakeholder needs, you may choose to use only one of the tools, or both. 

## Getting Started 

The quickest and easiest way to get started is to access the CTI Authoring Tool with our online option. You can access the tool here. However, we recommend running the tool on a centralized server instead of locally so that you can generate and track report numbers. You can do that by xyz. 

When you first open the CTI Authoring Tool, you will see the SplashPage, which will assist you in selecting the template that is most appropriate for your use case. From there, click on File > New File and select your template. The form will be blank. Reference the CTI Blueprints Word template for guidance on how best to fill out the form. Keep in mind that almost all of the fields are optional, and fields you do not fill out will not show up in the JSON output. 


## Choose How Data is Collected 

You can choose to enter the data in manually or leverage one of our out-of-the-box plugins to save time and reduce human error. Here are our currently available plugins: 

### **ATT&CK Auto-Suggest Plugin ** This plugin provides auto-suggest on the MITRE ATT&CK framework drop-downs. This eliminates the need to scroll through long lists of TTPs. 

### **Attack Flow Plugin ** This plugin allows you to upload an Attack Flow document to automatically populate a MITRE ATT&CK table, which can be time-consuming to fill out. 

### **D3FEND Plugin ** This plugin creates a link to the appropriate controls in D3FEND for each given TTP, removing the need to look up each D3FEND control and manually paste the link into the form. 

### **Intelligence Requirements Plugin ** This plugin provides the ability to store or recall your team's intelligence requirements from a specified location. This creates a dynamic list for the analyst to choose from as they include the requirements the report is supposed to address, supporting consistency in reporting. 

### **CSV Upload Plugin ** This plugin allows you to upload specific CSV files to automatically fill out the tables, reducing the burden on the analyst to manually add each data item in each row, which can be time exhaustive in a larger report. 

Keep in mind that since this is an extensible format, more plugins can be built to increase tool usability or tailor to your environment.  

## Choose What Data is Used

- JSON format 

## Choose How Data is Expressed 
- PDF, emailed etc. 
