Within Sentinel, workbooks are made available as a means to build richer and more interactive dashboards over log analytics workspaces. Workbooks can be used to build more powerful dashboards with better drill-down capabilities without having to leverage the full-power and granularity offered by Jupyter notebooks.

It is recommended to read the [official Microsoft documentation](https://docs.microsoft.com/en-us/azure/azure-monitor/app/usage-workbooks) to get an understanding of how workbooks function.


## Overview

The [hunting/workbooks folder](https://github.com/BlueTeamLabs/sentinel-attack/tree/master/hunting/workbooks) contains eight threat hunting workbooks built to replicate the structure of [Olaf Hartong's](https://github.com/olafhartong) Splunk [ThreatHunting App](https://splunkbase.splunk.com/app/4305/).

The current release contains the following drilldown workbooks:
- [Trigger overview workbook](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Trigger-overview-workbook)
- [Computer drilldown workbook](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Computer-drilldown-workbook)
- [File create drilldown workbook](https://github.com/BlueTeamLabs/sentinel-attack/wiki/File-create-drilldown-workbook)
- [Network connection drilldown workbook](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Network-connection-drilldown-workbook)
- [Pipe name drilldown workbook](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Pipe-name-drilldown-workbook)
- [Process guid drilldown workbook](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Process-GUID-drilldown-workbook)
- [ATT&CK drilldown workbook](https://github.com/BlueTeamLabs/sentinel-attack/wiki/ATT&CK-drilldown-workbook)
- [User drilldown workbook](https://github.com/BlueTeamLabs/sentinel-attack/wiki/User-drilldown-workbook)

### To deploy the included hunting workbooks follow the below steps:
**Required:** First make sure you have [configured the required whitelisting functions](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Configuring-whitelisting-functions-and-understanding-how-to-use-them) in your Sentinel environment and that you [understand how to use Sentinel-ATT&CK whitelists](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Configuring-whitelisting-functions-and-understanding-how-to-use-them#using-whitelisting-csv-storage-files)
1. Sign into your [Azure portal](https://portal.azure.com)
2. Head to the Sentinel blade and then click on workbooks under the Threat Management menu
3. Download the [ATT&CK trigger overview](https://github.com/BlueTeamToolkit/sentinel-attack/blob/master/hunting/workbooks/trigger_overview.json) provided
4. (**Applicable only to the trigger overview workbook**) Change the {Subscription_Id}, {Resource_group} and {Workspace_name} in the JSON and insert those reflecting your environment
5. Click Add Workbooks
6. Click the edit button
7. Click on the advanced editor button "</>"
8. Within the Gallery Template type copy-paste the workbook json
9. Click Apply
10. Click on the Save button

A GIF outlining the process above can be seen at the link below:

![View GIF](https://github.com/BlueTeamToolkit/sentinel-attack/blob/master/docs/upload-workbooks.gif)

In addition to hunting workbooks, you should consider [deploying available Jupyter threat hunting notebooks to your Sentinel workspace](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Deploying-Jupyter-hunting-notebooks).
