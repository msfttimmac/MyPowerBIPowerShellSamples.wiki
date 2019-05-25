Welcome to the MyPowerBIPowerShellSamples wiki!


**# BE-AWARE ITEMS**

**Throttling**: Noticed that when looping through a massive amount of workspaces, the script may begin throwing an exception.  Depending on how you use the -ErrorAction switch of the Get-PowerBIReport, you may see the exception or you may not.  

If you do encounter throttling, the recommendation is to use the Start-Sleep (https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/start-sleep?view=powershell-6) PowerShell command to add a wait.  

**Links/Information on Throttling**

Throttling Resource Manager Requests: https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-manager-request-limits

