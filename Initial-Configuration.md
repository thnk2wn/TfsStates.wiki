When you first launch the app the home page may tell you that TFS settings are missing and need to be entered. Click the TFS Settings link in the message or the Settings link in the header.

![Home Tfs Settings](https://github.com/thnk2wn/TfsStates/blob/master/Wiki/Config/HomeTfsSettings.png?raw=true)

On the Settings page add connection(s), test them, and save. The data input will differ according to the connection type:
* [Azure DevOps (formerly VSTS and VSO)](#azure-devops-formerly-vsts-and-vso)
* [Self Hosted TFS / NTLM Authentication](#self-hosted-tfs--ntlm-authentication)

## Azure DevOps (formerly VSTS and VSO)
Azure DevOps connections require personal access tokens for this app. Within your Azure DevOps project, click on your user profile and click security link.

![](https://github.com/thnk2wn/TfsStates/blob/master/Wiki/Config/AzureDevOpsUserMenu.png?raw=true)

Click New Token

![](https://github.com/thnk2wn/TfsStates/blob/master/Wiki/Config/AzureDevOpsPAT.png?raw=true)

Give the token a name and for permissions, check Read under Work Items. Chose a suitable expiration date; currently Azure DevOps allows you to chose an expiration date up to a year in advance. After that time authentication will fail and you will need to generate a new token here.

![](https://github.com/thnk2wn/TfsStates/blob/master/Wiki/Config/AzureDevOpsPAT-Create.png?raw=true)

Click the Copy icon to copy the token to the clipboard.
![](https://github.com/thnk2wn/TfsStates/blob/master/Wiki/Config/AzureDevOpsPAT-Copy.png?raw=true)

Back in the TfsStates App Settings screen, ensure the Connection Type is Azure DevOps and paste in the Personal Access Token then click Save.

![](https://github.com/thnk2wn/TfsStates/blob/master/Wiki/Config/AzureDevOpsTfsStatesSettings.png?raw=true)


See also [Authenticate access with personal access tokens for Azure DevOps Services and TFS](https://docs.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=vsts)

## Self Hosted TFS / NTLM Authentication

For self hosted TFS server in your network your settings might look like this:

[![Enter TFS Settings](https://github.com/thnk2wn/TfsStates/blob/master/Wiki/Config/AppSettingsEnter.png?raw=true)](https://github.com/thnk2wn/TfsStates/blob/master/Wiki/Config/AppSettingsEnter.png?raw=true)

Verify that the settings saved and the connection could be made. If not check connection settings and your connectivity.

[![Settings saved](https://github.com/thnk2wn/TfsStates/blob/master/Wiki/Config/AppSettingsSaved.png?raw=true)](https://github.com/thnk2wn/TfsStates/blob/master/Wiki/Config/AppSettingsSaved.png?raw=true)

# Next Steps
See [Running the TFS States Report](https://github.com/thnk2wn/TfsStates/wiki/Running-TFS-States-Report)