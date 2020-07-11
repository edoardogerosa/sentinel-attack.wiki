Within Sentinel, workbooks are made available as a means to build richer and more interactive dashboards over log analytics workspaces. Workbooks can be used to build more powerful dashboards with better drill-down capabilities without having to leverage the full-power and granularity offered by Jupyter notebooks.

It is recommended to read the [official Microsoft documentation](https://docs.microsoft.com/en-us/azure/azure-monitor/app/usage-workbooks) to get an understanding of how workbooks function.


## Overview

The [hunting folder](https://github.com/BlueTeamLabs/sentinel-attack/tree/master/hunting) contains a Sysmon threat hunting workbook inspired by [Olaf Hartong's](https://github.com/olafhartong) Splunk [ThreatHunting App](https://splunkbase.splunk.com/app/4305/).

The current threat hunting workbook release contains the following tabs:
- [Trigger overview tab](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Trigger-overview-tab)
- [Computer drilldown tab](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Computer-drilldown-tab)
- [File create drilldown tab](https://github.com/BlueTeamLabs/sentinel-attack/wiki/File-create-drilldown-tab)
- [Network connection drilldown tab](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Network-connection-drilldown-tab)
- [Pipe name drilldown tab](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Pipe-name-drilldown-tab)
- [Process guid drilldown tab](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Process-GUID-drilldown-tab)
- [ATT&CK drilldown tab](https://github.com/BlueTeamLabs/sentinel-attack/wiki/ATT&CK-drilldown-tab)
- [User drilldown tab](https://github.com/BlueTeamLabs/sentinel-attack/wiki/User-drilldown-tab)

### To deploy the included hunting workbooks follow the below steps:

**NOTE:** If you have already deployed Sentinel-ATT&CK by following the [getting started](https://github.com/BlueTeamLabs/sentinel-attack/wiki#getting-started) guide you can skip the below steps as the Sysmon threat hunting workbook will have already be deployed.

**Required:** First make sure you have [configured the required whitelisting functions](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Configuring-whitelisting-functions-and-understanding-how-to-use-them) in your Sentinel environment and that you [understand how to use Sentinel-ATT&CK whitelists](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Configuring-whitelisting-functions-and-understanding-how-to-use-them#using-whitelisting-csv-storage-files)
1. Sign into your [Azure portal](https://portal.azure.com)
2. Head to the Sentinel blade and then click on workbooks under the Threat Management menu
3. Download or copy to clipboard the [Sysmon threat hunting workbook JSON](https://github.com/BlueTeamLabs/sentinel-attack/blob/v.1.4.0/hunting/sysmon_threat_hunting.json) provided
4. Click Add Workbooks
5. Click the edit button
6. Click on the advanced editor button "</>"
7. Within the Gallery Template copy-paste the Sysmon threat hunting workbook json
8. Click Apply
9. Click on the Save button

A GIF outlining the process above can be seen at the link below:

![View GIF](https://github.com/BlueTeamToolkit/sentinel-attack/blob/master/docs/upload-workbooks.gif)

