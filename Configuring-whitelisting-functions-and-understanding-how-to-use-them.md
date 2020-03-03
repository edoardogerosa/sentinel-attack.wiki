### Whitelisting overview
Sentinel-ATT&CK comes bundled with a Sysmon whitelisting solution. Out of the box Sysmon generated large amounts of noise and Sentinel_ATT&CK whitelists provide an effective solution to exclude legitimate processes from query results.

Sentinel-ATT&CK's whitelisting solution relies on two components:

**1. Whitelist CSV storage files**: to store legitimate processes to be excluded from query results

**2. Whitelisting functions**: that allow Sentinel-ATT&CK workbooks to query CSV storage files 

In order for Sentinel-ATT&CK's dashboards and workbooks to function properly both components must be installed.

### Installing whitelisting CSV storage files

**Note**: If you deployed your Sentinel lab using the Terraform script provided in the lab folder you can skip this section and move directly to the next, as all CSV storage files will have already been deployed for you.

Whitelisting CSV storage files are located in the [lab/files](https://github.com/BlueTeamLabs/sentinel-attack/tree/master/lab/files) folder. To install the whitelisting storage folder you must:

1. Deploy an Azure Storage Account within the Resource Group of your Sentinel instance
2. Deploy an Azure Storage Container within the freshly deployed Storage Account
3. Upload all .csv files in the [lab/files](https://github.com/BlueTeamLabs/sentinel-attack/tree/master/lab/files) folder into the deployed Azure Storage Container

### Installing whitelisting functions
The most important step to get the whitelisting solution to work is to install whitelisting functions within your Sentinel environment. These functions act as general "macros" for Sentinel-ATT&CK queries to interrogate the contents of whitelisting files.

The whitelisting functions are located in the [hunting/workbooks/functions](https://github.com/BlueTeamLabs/sentinel-attack/tree/master/hunting/workbooks/functions) folder and are distributed as .txt files. Each file contains a whitelisting function. To install the whitelisting functions you must:

1. Open a **New Query** tab in the Sentinel **Logs** page found within the **General** section of the main navigation pane (on the left-hand-side)
2. Copy paste the query within the .txt files in the query box
3. Open the Azure Storage Container listing all of the whitelist CSV storage files
4. Select the CSV storage file named after the function you are installing (i.e. _dns_whitelist.txt_ > _dns_whitelist.csv_)
5. Within the Blob configuration menu that opens, you must select the **Generate SAS** option
6. Select a start and expiry date/time (making sure the time is as far apart as possible)
7. Click **Generate SAS token and URL**
8. Copy the URL within the **Blob SAS URL** box
9. Go back to the Sentinel **Logs** page containing the copy-pasted whitelisting function from the .txt file
10. Replace the bracketed section in the query ("{your_sas_token}") with the Blob SAS URL you just generated
11. Click the **Run** button on the **New Query** tab to test the function. If all works you should get an empty table back on the Log results pane.
12. Click the Save button on the **New Query** tab toolbar, making sure to save the query snippet as a **Function** and to set the name and function alias identical to the name of the .csv and .txt file (i.e. _dns_whitelist.txt_ / _dns_whitelist.csv_ > dns_whitelist)

**The process must be repeated for each file in the functions folder and must precisely follow the instructions detailed above. Any deviation from the instructions above will break Sentinel-ATT&CK's whitelisting functionality**

### Using whitelisting CSV storage files
Once all of the installation steps above have been completed you will be able to use whitelisting files to exclude legitimate processes from Sentinel-ATT&CK queries.

Sentinel-ATT&CK provides 10 whitelists, modelled against Sysmon events, for you to filter legitimate processes. The whitelists are:

* DNS whitelist - to exclude legitimate Sysmon Event ID 22 activity
* File create whitelist - to exclude legitimate Sysmon Event ID 9 activity
* File create whitelist - to exclude legitimate Sysmon Event ID 11 activity
* Image load whitelist - to exclude legitimate Sysmon Event ID 7 activity
* Network whitelist - to exclude legitimate Sysmon Event ID 3 activity
* Pipe whitelist - to exclude legitimate Sysmon Event ID 17 & 18 activity
* Process access whitelist - to exclude legitimate Sysmon Event ID 10 activity
* Process create whitelist - to exclude legitimate Sysmon Event ID 1 activity
* Registry whitelist - to exclude legitimate Sysmon Event ID 13 and 12 activity
* Remote thread whitelist - to exclude legitimate Sysmon Event ID 8 activity

To whitelist legitimate processes you simply have to fill in the CSV fields as indicated by the included headers. CSV whitelist files can be edited directly within the Azure Blob Storage pane or, better, maintained as offline files to be re-uploaded to relevant Azure Storage blobs. 

With the exception of the **process create whitelist**, you can directly copy-paste legitimate Sysmon activity data from Kusto results tables into the applicable CSV whitelist.  

In the **process create whitelist** data can be directly copy pasted from Kusto result tables into the CSV file with the exception of the _process_command_line_ field. Due to issues in the way Sysmon command line data is returned within Kusto result tables all paths entered under this header must be enclosed within single quotes (**'**) as per the example below:

    host,user,process_parent_path,process_path,process_command_line,hash_sha256,reason
    ,,,,'"C:\Program Files\Microsoft Monitoring Agent\Agent\MonitoringHost.exe" -Embedding',,
    ,,,,'"C:\windows\system32\cscript.exe" /nologo "MonitorKnowledgeDiscovery.vbs"',,

Failing to enclose path data into single quotes will break Sentinel-ATT&CK queries to the process create whitelist.