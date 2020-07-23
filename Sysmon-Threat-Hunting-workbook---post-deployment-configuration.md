If you deploy Sentinel-ATT&CK's Sysmon Threat Hunting workbook via Azure Sentinel's workbooks gallery you'll have to perform the additional configuration steps below to make the workbook function:

1. Click on the deployment button below:

    [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FBlueTeamLabs%2Fsentinel-attack%2Fmaster%2Fdeployment%2Fgallery.azuredeploy.json)

2. You will be redirected to a _custom deployment_ page. Within the _Basics_ section, click on the _Resource group_ drop-down list and select the resource group within which your Sentinel instance is deployed. Additionally, within the _Settings_ section, fill in the _Workspace_name_ parameter making sure to add the exact workspace name of the underlying log analytics workspace of your Sentinel instance. Accept the terms and conditions and click the _Purchase_ button. Sentinel-ATT&CK will be automatically deployed for you. 

    **Note:** Besides the _Workspace_name_ parameter, the default settings in the _Settings_ section should not be changed with the exception of the _signedExpiry_ parameter in the _Account Sas Properties_ setting. In order to work properly Sentinel-ATT&CK makes use of [whitelisting functions](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Configuring-whitelisting-functions-and-understanding-how-to-use-them) which require a Sas token to be configured. By default the expiration date on the token is set to expire on March 1st 2050 (2050-03-01T00:00:01Z). If this expiration date doesn't work for you you can change it through the _signedExpiry_ parameter in the _Account Sas Properties_ setting.

3. Once the deployment is complete you must upload the 10 whitelisting files in the [lab/files](https://github.com/BlueTeamLabs/sentinel-attack/tree/master/lab/files) folder in Sentinel-ATT&CK's whitelist blob storage container. The container can be found by browsing the [storage account list](https://portal.azure.com/#blade/HubsExtension/BrowseResource/resourceType/Microsoft.Storage%2FStorageAccounts) for your subscription and selecting the storage account named _[YOUR_WORKSPACE_ID]blobstore_. The whitelist storage blob, named _[YOUR_WORKSPACE_ID]-store_ can be found in the _Blob service_ section of the menu list by clicking on the _Containers_ option. Once you click on the whitelist storage blob link you will be redirected to the blob configuration page where you can use the _Upload_ button to upload the whitelisting files.

After uploading the whitelist files your deployment will be complete and you will have a working Sysmon Threat Hunting workbook ready to analyze Sysmon data.  

At this point you have two options to begin analyzing Sysmon data:

1. You can [spin up Sentinel-ATT&CK's test lab](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Sentinel-ATT&CK-test-lab) within the same resource group to automatically provision virtual machines pre-configured with Sysmon and Sentinel-ATT&CK's sysmon configuration file.

2. If you already have virtual machines deployed in the resource group, you can onboard Sysmon data to your Sentinel instance by following the dedicated [Sysmon data onboarding guide](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Onboarding-sysmon-data-to-Azure-Sentinel).