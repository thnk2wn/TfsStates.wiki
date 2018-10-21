Within your Azure DevOps project, click on your user profile and click security link.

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