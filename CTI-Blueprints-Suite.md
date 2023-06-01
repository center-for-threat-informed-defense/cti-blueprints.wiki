# Overview

The CTI Blueprints Suite is a free, open-source resource comprised of two easy to use tools for report production. The **CTI Blueprints Authoring Tool**, is a web-based tool that allows you to select a template, fill it out, and generate a JSON file. The **CTI Blueprints Publishing Tool** is a command line interface which lets you select a file format for publication and generate reports to address a variety of use cases. 

## Getting Started 

The quickest and easiest way to get started is to access The CTI Blueprints Authoring Tool with our online option. You can access the tool [here](https://github.com/center-for-threat-informed-defense/cti-blueprints/releases). 

When you first open the Authoring Tool, you will see the SplashPage, which will assist you in selecting the template that is most appropriate for your use case. 


//screenshot of SplashPage


From there, click on File > New File and select your template. 

<img width="491" alt="Create new report" src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/43f4be19-1e7c-46a9-80c0-3039e5e904d4">

The template will be blank. Reference the associated CTI Blueprints template for guidance on how best to fill out the form. Keep in mind that almost all of the fields are optional, and fields you do not fill out will simply show up as null in the JSON output and can be further tailored in the Publishing tool. 

<img width="1676" alt="Blank Campaign Form" src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/23bfd58f-8719-4e69-848c-b2e340a92b03">


### Choose How Data is Collected 

You can choose to enter the data in manually or leverage one of our out-of-the-box plugins to save time and reduce human error. Here are our currently available plugins: 

* The **Auto-Suggest Plugin** auto-suggests entries on the drop-downs, saving the time of scrolling through long lists. 

<img width="992" alt="Auto-Suggeset TTPs" src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/bef96193-9356-4216-baaf-04f2e6321e65">

*  The **CSV Upload Plugin** allows you to upload specific CSV files to automatically fill out the tables, reducing the burden on the analyst to manually add each data item in each row, which can be time exhaustive in a larger report. 

<img width="1006" alt="Import from CSV - IOC Tables" src="https://github.com/center-for-threat-informed-defense/cti-blueprints/assets/104849589/ae4aee20-3d02-4969-8ca1-e238b47cb2c7">


Keep in mind that since this is an extensible format, more plugins can be built to increase tool usability or tailor to your environment. 

**Save** 
Saves the file in JSON format, which can be imported back into the tool for future editing. 

 **Open** 
Allows analysts to upload a previously saved JSON file.

### Choose What Data is Used and How It is Expressed 

The CTI Blueprints Publishing tool allows analysts to select what data is used in the final product and allows for multiple file formats, including PDF and Word. Additional file formats can be added as needed. 

After installing the Publishing tool following the instructions 


