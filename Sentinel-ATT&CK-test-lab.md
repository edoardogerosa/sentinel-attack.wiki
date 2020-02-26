Within the [lab folder](https://github.com/BlueTeamLabs/sentinel-attack/tree/master/lab) a terraform script is provided to automate the deployment of a testing lab. 

**Please note: the terraform script deploys a highly insecure test environment. It is not meant to be used in production and the environment should be destroyed immediately after use.**

The terraform script provisions:
- An Azure Sentinel instance
- A Windows 10 virtual machine (PC1)
- An Windows Server 2012 Active Directory domain controller (DC1)
- Post-deployment scripts to install and configure sysmon on PC1
- Post-deployment scripts to install and configure Active Directory on DC1

## Set-up
1. Install/configure/authenticate Terraform following [these Microsoft docs](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/terraform-install-configure).
2. Create a _variables.tfvars_ file in the lab directory, using the [_variables.tfvars.txt_](https://github.com/BlueTeamToolkit/sentinel-attack/blob/master/lab/variables.tfvars.txt) file as a template and making sure to complete all fields. 

    **The _variables.tfvars_ file is the heart of the terraform playbook** and it allows:
    - To specify authentication credentials (the file is ignored by git)
    - To define the lab name, active directory domain and provisioning location (eg. west us)
    - To define workstation and server accounts
    - To define workstation and server names, vm sizes and image configurations

3. Run the following command:

    ```terraform init```

4. Run the following command:

    ```terraform apply --var-file="variables.tfvars"```

    **Note:** You can safely ignore the deprecation warnings from terraform

5. After deployment, if you intend to keep the lab running for a sustained period of time, you should run the following two clean-up commands:
    
    ```terraform destroy -target azurerm_storage_blob.utilsblob```

    ```terraform destroy -target azurerm_storage_blob.adblob```

6. The lab can be destroyed at any moment by running the following command:

    ```terraform deploy --var-file="variables.tfvars"```

As a next step you should [deploy Sentinel and onboard Sysmon data](https://github.com/BlueTeamLabs/sentinel-attack/wiki/Onboarding-sysmon-data-to-Azure-Sentinel). 
