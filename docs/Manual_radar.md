



# Radar
  
Module to interact with Radar from Rocketbot through its REST API.  

*Read this in other languages: [English](Manual_radar.md), [Português](Manual_radar.pr.md), [Español](Manual_radar.es.md)*
  
![banner](imgs/Banner_radar.jpg)
## How to install this module
  
To install the module in Rocketbot Studio, it can be done in two ways:
1. Manual: __Download__ the .zip file and unzip it in the modules folder. The folder name must be the same as the module and inside it must have the following files and folders: \__init__.py, package.json, docs, example and libs. If you have the application open, refresh your browser to be able to use the new module.
2. Automatic: When entering Rocketbot Studio on the right margin you will find the **Addons** section, select **Install Mods**, search for the desired module and press install.  


## Description of the commands

### Connection to Radar
  
Enter the data for the connection
|Parameters|Description|example|
| --- | --- | --- |
|E-mail|User mail|user@rocketbot.com|
|ApiToken|Api Token to validate user|dc79a6bc-de3c-5bc7-a877-712bea708d8f|
|Url|URL to connect with Radar|https://api.somosradar.com/v1|
|Session|Session Name|Session|
|Optional timeout (seconds)|Maximum wait time for a response from Radar, in seconds. Default 60.|60|
|Assign result to a Variable|Result of the connection|Variable|

### Get Balance
  
Enter the data to obtain the balance
|Parameters|Description|example|
| --- | --- | --- |
|Session|Name Session|Session|
|Assign result to a Variable|Result of the connection|Variable|

### create Transaction
  
Enter the data to create a new transaction
|Parameters|Description|example|
| --- | --- | --- |
|RUT|RUT number of the user|15380535-0|
|Name|User name|Bruce Wayne|
|E-mail|User mail|bruce@wayne.com|
|SBIF Number|SBIF number of the user's bank|037|
|Account Number|User bank account number|3680210608|
|Message to addressee|Message that will be sent with the transaction to the addressee|Pago correspondiente a semana 41|
|Amount to transfer|Amount to be sent in the transfer|15000|
|Session|Session Name|Session|
|Assign result to a Variable|Result of the connection|Variable|
