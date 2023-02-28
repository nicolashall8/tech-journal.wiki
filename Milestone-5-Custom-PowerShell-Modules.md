* Assigned licenses for ESXi and vCenter servers

![licenses-assigned](https://user-images.githubusercontent.com/71106483/221721228-075ac8e1-4ba7-484f-84a6-465c0d0ba9e2.PNG)

## Custom PowerShell Modules
* Created 480-DevOps directory within tech-journal repo
* Create Module Manifest: `New-ModuleManifest -Path .\480-utils.psd1 -Author 'nicolashall8' -CompanyName '480DevOps Champlain College' -RootModule 480-utils.psm1 -Description 'vsphere automation module for 480-DevOps'`
* `480-utils.psm1` will have the code for the custom PowerShell modules
* Change PowerShell environment path in VSCode: `In Microsoft.VSCode_profile.ps1` > `$env:PSModulePath = $env:PSModulePath + ":/home/nicolas/tech-journal/480-DevOps/modules"`
* Import custom PowerShell module: `Import-Module -Name /home/nicolas/tech-journal/480-DevOps/modules/480-utils/480-utils.psm1 -Force`


* **Helpful Git Commands:**
* `git add .`
* `git commit -m "changes here"`
* `git push` (generated repo access token for password)

