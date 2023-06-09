# Overview

The CTI Blueprints Suite is a free, open-source resource comprised of two easy to use tools for report production. The **CTI Blueprints Authoring Tool**, is a web-based tool that allows you to select a template, fill it out, and generate a JSON file. The **CTI Blueprints Publishing Tool** is a command line interface which lets you select a file format for publication and generate reports to address a variety of use cases. 

## Getting Started 

The quickest and easiest way to get started is to access The CTI Blueprints Authoring Tool with our online option. You can access the tool [here](https://github.com/center-for-threat-informed-defense/cti-blueprints/releases). 

When you first open the Authoring Tool, you will see the SplashPage, which will assist you in selecting the template that is most appropriate for your use case. 

<img width="1005" alt="Splash Page" src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/b724ba12-fbb2-4b70-babd-6d09dc6ede40">


The template will be blank. Reference the associated CTI Blueprints template for guidance on how best to fill out the form. Keep in mind that almost all of the fields are optional, and fields you do not fill out will simply show up as null in the JSON output and can be further tailored in the Publishing tool. 

<img width="1676" alt="Blank Campaign Form" src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/df5baac3-065e-4f9c-aa16-c82d0ad5e6e6">



### Choose How Data is Collected 

You can choose to enter the data in manually or leverage one of our out-of-the-box plugins to save time and reduce human error. Here are our currently available plugins: 

*  The **CSV Upload Plugin** allows you to upload specific CSV files to automatically fill out the tables, reducing the burden on the analyst to manually add each data item in each row, which can be time exhaustive in a larger report. 

* The **Attack Flow Plugin** allows you to upload an Attack Flow document to automatically populate a MITRE ATT&CK table, saving the analyst the time of manually filling it out.

<img width="978" alt="Screen Shot 2023-06-09 at 12 22 58 PM" src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/383721e9-619d-4c82-a986-3d6179b7793e">

* The **D3FEND Plugin** creates a link to the appropriate controls in D3FEND for each given TTP, removing the need to look up each D3FEND control and manually paste the link into the form.

<img width="926" alt="Screen Shot 2023-06-09 at 4 59 39 PM" src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/6318bfed-b378-4e5d-9740-18902a85fbd4">

The Authoring Tool also suggests entries from the drop-down lists as you type, saving the time of scrolling through long lists. 

<img width="992" alt="Auto-Suggeset TTPs" src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/bdb18045-ae81-4755-97c2-6d4f20fba2a1">

Keep in mind that since this is an extensible format, more plugins can be built to increase tool usability or tailor to your environment. 

**Save** 
Saves the file in JSON format, which can be imported back into the tool for future editing. 

 **Open** 
Allows analysts to upload a previously saved JSON file.

### Choose What Data is Used and How It is Expressed 

The CTI Blueprints Publishing tool allows analysts to select what data is used in the final product and allows for multiple file formats, including PDF and Word. Additional file formats can be added as needed. 

1) Install the Publishing tool following the instructions [here](https://github.com/center-for-threat-informed-defense/cti-blueprints/wiki/CTI-Publishing)

2) Open your machine terminal and change your directory to where the "cti_publishing_tool" folder is located. For example, if the folder is stored on your desktop, type: 

<img width="398" alt="Screen Shot 2023-06-01 at 3 53 41 PM" src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/23acaed6-b9f8-49ff-a7f4-6714bd93e8c1">


3) To begin using the tool, type: 

<img width="258" alt="Screen Shot 2023-06-01 at 3 56 21 PM" src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/feb31bc9-17c2-4b41-8b72-5710188305df">


4) The tool will run and ask you to select the type of report you would like to publish. 

 
<img width="442" alt="Screen Shot 2023-06-01 at 3 58 49 PM" src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/76168523-edaa-4816-b410-bd2bea0d20a6">


5) The tool will then prompt you to select the publication format. 
 
![image](https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/d69cce08-b678-4e19-a9a2-6e220c0d0d32)

6) Next, the tool will prompt you to select any selections you would like to exclude from the report, or select only the sections you would like to include. You can also choose to publish all fields. 

![image](https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/2177e968-6f80-44e4-973f-466a411fcd2f)



7) Input the file path of the JSON exported from the Authoring Tool. 

![image](https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/1bbf66b3-679f-4d2b-8bf8-d566402bdb3f)

8) The tool will publish your report and deposit it in the "output" file located within the "cti_publishing_tool" folder. 





