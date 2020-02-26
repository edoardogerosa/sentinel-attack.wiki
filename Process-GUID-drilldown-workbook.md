The Process GUID drilldown workbook provides insights into all indicators related to the specified process GUID within the specified timespan.

![alt text](https://github.com/BlueTeamLabs/sentinel-attack/blob/master/docs/process_guid_drilldown.PNG)

The Process GUID drilldown workbook displays the following tables:
- A general overview of Sysmon process create activity and associated GUIDs
- An overview of Sysmon process create activity associated to known ATT&CK techniques and associated GUIDs
- Grid providing a drilldown into Sysmon activity for the selected GUID
- Grid listing all child processes spawned by the selected process parent of the specified GUID
- Drilldown tables for the selected GUID to examine:
    - Process create activity
    - Process access activity
    - File create activity
    - Image loaded activity
    - Network connection activity
    - Registry access activity
    - DNS request activity

A higher definition picture of the Process GUID drilldown workbook can be found [here](https://github.com/BlueTeamLabs/sentinel-attack/blob/master/docs/process_guid_drilldown.PNG).