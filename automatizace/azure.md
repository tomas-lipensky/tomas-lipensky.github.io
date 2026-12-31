---
title: Azure
---

## Externí odkazy

[docs.microsoft.com/en-us/learn/](https://docs.microsoft.com/en-us/learn/)  
[docs.microsoft.com/en-us/azure/](https://docs.microsoft.com/en-us/azure/)  
[docs.microsoft.com/en-us/azure/architecture/](https://docs.microsoft.com/en-us/azure/architecture/)  
[azure.microsoft.com/en-us/solutions/architecture/](https://azure.microsoft.com/en-us/solutions/architecture/)  
[azureinteractives.azurewebsites.net/Azure101Cards](http://azureinteractives.azurewebsites.net/Azure101Cards/default.html?wt.mc_id=AID625426_QSG_SCL_242981)  
[Migrace VM z ASM do ARM](https://blogs.technet.microsoft.com/diegoviso/2015/12/10/migrating-azure-virtual-machines-from-asm-to-arm/)  
[Více informací k přípravě](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/migration-classic-resource-manager-overview)  
[azureinteractives.azurewebsites.net/CloudDesignPatterns/default.html](https://azureinteractives.azurewebsites.net/CloudDesignPatterns/default.html)  
[MS Channel 9](https://channel9.msdn.com/) ... portál videí pro vývojáře z Microsoftu  
[Microsoft Virtual Academy](https://mva.microsoft.com/)  
[Cenová kalkulačka mezi datacentry](https://azureprice.net/?region=southindia)  
[Omezení a limity](https://docs.microsoft.com/cs-cz/azure/azure-subscription-service-limits) předplatných v ARM Azure  
[CCO Dashboard](https://github.com/Azure/ccodashboard) ... Power BI dashboard s přehledem zdrojů v předplatných  
[https://feedback.azure.com/](https://feedback.azure.com/) ... UserVoice - místo pro zadávání nových nápadů k Azure a hlasování o nich  
[https://play.google.com/store/apps/details?id=com.microsoft.azure](https://play.google.com/store/apps/details?id=com.microsoft.azure) ... Androidová aplikace pro sledování událostí z Azure  
[https://status.azure.com/en-us/status/history/](https://status.azure.com/en-us/status/history/) ... historie stavů, problémů a výpadků Azure  
[https://www.azurenotes.tech/](https://www.azurenotes.tech/) ... novinky v Azure  
[https://azurecharts.com/](https://azurecharts.com/) ... Azure Heat Map - analýza nejčastěji se měnících funkcí Azure  

[https://github.com/Azure-Samples/aci-helloworld](https://github.com/Azure-Samples/aci-helloworld) ... PHP aplikace Hello World pro App Service, repozitář obsahuje mnoho demonstračních kódů  
[https://github.com/MicrosoftLearning](https://github.com/MicrosoftLearning) ... cvičení Microsoft Learning  
[https://github.com/godeploy/](https://github.com/godeploy/) ... cvičení pro GoDeploy  

## Dodatečné nástroje

[azcopy](https://azure.microsoft.com/cs-cz/blog/azcopy-5-1-release/) ... nástroj pro kopírování do/z Azure Blob, File a Table  

## Interní odkazy

[AZCLI](azcli)  
[PowerShellAzure](PowerShellAzure)  
[AzureRestApi](azurerestapi)  
[Azure dotazy na logy a diagnostiku](azure-dotazy) ... Kusto Query Language  
[azure-runbook](azure-runbook)  
[azure-arm](azure-arm)  

### Komponenty a agenti

[azure agenti](azure-agent)

## Webové nástroje

[portal.azure.com](https://portal.azure.com)  
[https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FGoDeploy%2FAZ300%2Fmaster%2Fxg-azure-master%2FmainTemplate.json](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FGoDeploy%2FAZ300%2Fmaster%2Fxg-azure-master%2FmainTemplate.json) ... spuštění šablony ARM z portálu  
[resources.azure.com](https://resources.azure.com/)  
[ARM Vizualizer for Azure Templates](http://armviz.io/designer)  
`http://169.254.169.254/metadata/instance?api-version=2019-08-01` ... aktivní URL z virtuálního počítače pro zjištění metadat o sobě  

## Nástroje na lokální počítač

[SSMS](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-2017) ... SQL Server Management Studio – grafické procházení MSSQL a Azure Database  
Microsoft Azure Storage Explorer ... grafické procházení úložiště účtu, tabulek, souborů atd.  
[Portal](https://preview.portal.azure.com/app/Download) ... lokální aplikace s Azure Portalem  

## Funkce

[PIM](https://docs.microsoft.com/en-us/azure/active-directory/privileged-identity-management/pim-configure) - dočasné přidělení vyšších práv uživateli  
[Update management](https://docs.microsoft.com/cs-cz/azure/automation/pre-post-scripts) včetně pre/post skriptu pro aktualizaci Windows/Linux OS  

## PowerShell Az

[`Install-Module Az`](https://azure.microsoft.com/en-us/blog/azure-powershell-cross-platform-az-module-replacing-azurerm/) ... instalace modulu Az (Win, Linux, ...) funguje na všech platformách  
`Login-AzAccount` ... připojení k Azure  
`Get-AzSubscription` ... seznam předplatných  
`Get-AzSubscription` ... seznam předplatných  
`Set-AzContext $(Get-AzSubscription -SubscriptionName AAA)` ... výběr předplatného  
`Enable-AzAlias [-Module <string>] [-Scope Process | CurrentUser | LocalMachine]` ... nastavení kompatibility mezi Az a AzureRM pomocí aliasu  
`Disable-AzAlias [-Module <string[]>] [-Scope Process | CurrentUser | LocalMachine]` ... vypnutí aliasu  

## PowerShell AzureRm

`Login-AzureRmAccount` ... připojení k Azure  
`Add-AzureRmAccount`  
`Get-AzureRmSubscription` ... seznam předplatných  
`Set-AzureRmContext $(Get-AzureRmSubscription -SubscriptionName AAA)` ... výběr předplatného  
`Select-AzureRmSubscription -SubscriptionId "yoursubscriptionid"` ... výběr předplatného  

## Resources a Resource groups (zdroje a skupiny/množiny zdrojů)

`Get-AzResourceGroup` ... seznam všech skupin prostředků  
`Get-AzResourceGroup | Export-AzResourceGroup -IncludeParameterDefaultValue` ... uloží skupiny prostředků jako šablonu JSON  
`Get-AzResource -ResourceGroupName ExampleGroup -ResourceType Microsoft.ClassicCompute/virtualMachines` ...  

## Virtuální stroje - Virtual Machine

`Get-AzVm -ResourceGroupName RGtlipensky -name VMtlipensky` ... informace o VM  
`Get-AzVMDiagnosticsExtension -ResourceGroupName RGtlipensky -vmname VMtlipensky` ... ukáže diagnostické rozšíření ([skript na aktivaci rozšířených metrik](https://github.com/Cloudyn/azure-enable-diagnostics))  
`Get-AzPublicIpAddress -Name $publicIpName -ResourceGroupName $rgName` ... seznam veřejných adres  
[`Invoke-AzVMRunCommand`](https://docs.microsoft.com/en-us/powershell/module/az.compute/invoke-azvmruncommand?view=azps-1.4.0)`  -ResourceGroupName RG -VMName VM -CommandId 'RunPowerShellScript' -ScriptPath 'C:\a.ps1'` ... spustí skript na serveru (z agenta Azure)  
`Set-AzVMCustomScriptExtension -ResourceGroupName az104-08-rg01 -VMName az104-08-vm0 -Location EastUS -ExtensionName "IIS" -FileURI 'https://raw.githubusercontent.com/godeploy/AZ104/master/Module08/az104-08-install_IIS.ps1' -Run 'az104-08-install_IIS.ps1'` ... přidá rozšíření Custom Script a provede jím daný skript  

## Audit - Activity log

`Get-AzLog -StartTime 2018-10-10T10:30 | where-object { $_.HttpRequest.Method -eq "DELETE" } | select-object Caller,EventTimestamp,Authorization` ... výpis akcí DELETE  
`Get-AzLog -StartTime (Get-Date).AddDays(-7) | Where-Object {$_.Authorization.Action -like 'Microsoft.sql/servers/*'}` ... výpis za poslední týden na serverech MSSQL  

## Databáze

`Find-AzResource -ResourceType 'Microsoft.Sql/servers'` ... seznam databází  
`(Find-AzResource).ResourceType | Sort-Object -Unique` ... seznam všech objektů v předplatném  

## Automatizace

[`Find-WhoAmI.ps1`](https://github.com/azureautomation/runbooks/blob/master/Utility/ARM/Find-WhoAmI) ... zjistí, který automatizační účet spustil runbook a který runbook

Automatizace prostředků Azure a plánování. Vytvoření nového spojení s jiným účtem popisuje [blog](https://blogs.endjin.com/2015/02/generating-and-using-a-certificate-to-authorise-azure-automation/).

`Get-AzAutomationAccount` ... seznam automatizačních účtů  
[`Get-AzureRmAutomationConnection`](https://docs.microsoft.com/cs-cz/azure/automation/automation-connections) ... seznam automatizačních spojení (na jiný účet v předplatném)  
[`Get-AzureRmAutomationCertificate`](https://docs.microsoft.com/cs-cz/azure/automation/automation-certificates) ... seznam automatizačních certifikátů  
[`Get-AzureAutomationCredential`](https://docs.microsoft.com/cs-cz/azure/automation/automation-credentials) ... spravované přihlašovací údaje automatizačního účtu  
[`Get-AzureRmAutomationVariable`](https://docs.microsoft.com/cs-cz/azure/automation/automation-variables) ... seznam proměnných automatizačního účtu  
`Get-AzAutomationRunbook RG AutomationAccount` ... seznam runbooků  
`Get-AzAutomationSchedule RG AutomationAccount` ... seznam naplánovaných úloh  
`Get-AzAutomationJob RG AutomationAccount -StartTime ( (Get-Date).AddHours(-1))` ... úlohy za poslední hodinu  
[`New-AzureRmAutomationCertificate`](https://docs.microsoft.com/en-us/azure/automation/automation-certificates) ... vytvoření nového certifikátu  
`Connect-AzAccount -ServicePrincipal -ApplicationId  "http://my-app" -Credential $pscredential -TenantId $tenantid` ... připojí se jako Service Principal  
[`Register-AzAutomationScheduledRunbook`](https://docs.microsoft.com/en-us/powershell/module/az.automation/register-az-automationscheduledrunbook?view=azps-1.2.0) `-ResourceGroupName RG -AutomationAccountName AutomAccount -RunbookName cisteni_db -ScheduleName kazdou_hodinu` ... nastavení plánu pro runbook v automatizačním účtu  
`Unregister-AzAutomationScheduledRunbook -ResourceGroupName RG -AutomationAccountName AutomAccount -JobScheduleId 123143` ... zrušení plánování runbooku  
`Get-AzAutomationScheduledRunbook -ResourceGroupName RG -AutomationAccountName AutomAccount` ... seznam plánů runbooků ([Více o plánování](https://docs.microsoft.com/en-us/azure/automation/automation-schedules))  
`Get-AzAutomationJob` ... seznam úloh (provedení runbooku)  

## Certifikáty

### Vygenerování kořenového certifikátu

New-SelfSignedCertificate -Type Custom -KeySpec Signature -Subject "CN=P2SRootCert" -KeyExportPolicy Exportable `
1.HashAlgorithm sha256 -KeyLength 2048 -CertStoreLocation "Cert:\CurrentUser\My" -KeyUsageProperty Sign -KeyUsage CertSign

#### Vygenerování klientského certifikátu

New-SelfSignedCertificate -Type Custom -DnsName P2SChildCert -KeySpec Signature `
1.Subject "CN=P2SChildCert" -KeyExportPolicy Exportable -HashAlgorithm sha256 -KeyLength 2048 `
2.CertStoreLocation "Cert:\CurrentUser\My" -Signer $cert `
3.TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.2")

## Role

`Get-AzRoleDefinition | FT Name, Description` ... seznam [rolí](https://docs.microsoft.com/en-us/azure/active-directory/users-groups-roles/directory-assign-admin-roles)  
`Get-AzRoleAssignment -ResourceGroupName pharma1` ... seznam přiřazení rolí ve skupině prostředků pharma1  
`Get-AzRoleAssignment -SignInName tomas@example.com` ... seznam přiřazených rolí pro uživatele  
`Get-AzRoleAssignment | where {$_.RoleDefinitionName -eq "User Access Administrator" -and $_.Scope -eq "/"}` ... výpis globálních rolí  
[`New-AzRoleAssignment`](https://docs.microsoft.com/en-us/azure/role-based-access-control/role-assignments-powershell) `-SignInName tomas@a.b -RoleDefinitionName "Reader" -ResourceGroupName RG` ... přiřadí roli Reader uživateli ve skupině prostředků RG  
`Remove-AzRoleAssignment -SignInName tomas@aaa.bbb -RoleDefinitionName "User Access Administrator" -Scope "/"` ... odebrání globální role  
`$scope = (Get-AzRoleAssignment -RoleDefinitionName 'Support Request Contributor (Custom)').Scope` ... najde roli Support Request Contributor  
`Remove-AzRoleAssignment -ObjectId '[object_ID]' -RoleDefinitionName 'Support Request Contributor (Custom)' -Scope $scope` ... odstraní roli  
`Remove-AzRoleDefinition -Name 'Support Request Contributor (Custom)' -Force`  

## Azure Active Directory

`Get-AzADApplication` ... seznam aplikací AAD  
`Get-AzADServicePrincipal -SearchString "aad"` ... seznam Service Principal AAD s podřetězcem aad ve jménu  
`Get-AzureADServicePrincipal -All $true` ... seznam všech SP  
`Get-AzADGroup -SearchString admins` ... seznam skupin s podřetězcem „admins“  
`Get-AzADUser -SearchString Tomas` ... seznam uživatelů s podřetězcem Tomas ve jménu nebo ID  
`Get-AzADGroupMember -GroupObjectId 792dac6f-12bc-4f40-a9e0-ea58e795d0324` ... seznam členů skupiny  
`New-AzRoleAssignment -ObjectId 7777 -RoleDefinitionName "Reader" -Scope /subscriptions/00000` ... přidá aplikaci nebo skupině s ID 7777 roli Reader v předplatném 0000  
`New-AzRoleAssignment -SignInName tomas@example.com -RoleDefinitionName "Virtual Machine Contributor" -ResourceGroupName pharma1 -ResourceName TomasVM` ... přidá uživateli práva  
`Remove-AzRoleAssignment -SignInName tomas@example.com -RoleDefinitionName "Virtual Machine Contributor" -ResourceGroupName pharma1` ... odebere roli  

### Nastavení nové aplikace a účtu Service Principal

`Add-Type -Assembly System.Web` ... iniciuje modul pro generování hesla  
`$password = [System.Web.Security.Membership]::GeneratePassword(16,3)` ## vygeneruje heslo  
`$securePassword = ConvertTo-SecureString -Force -AsPlainText -String $password` ... vytvoří zašifrovaný řetězec  
`$ap = new-AzADApplication -DisplayName "AAD:perf-monitoring-stgasia" -IdentifierUris "http://localhost/AADperf-minitoring-stgasia" -Password $securePassword` ... vytvoří novou aplikaci  
`$sp=`[`New-AzADServicePrincipal`](https://docs.microsoft.com/en-us/powershell/azure/create-azure-service-principal-azureps?view=Azps-6.11.0) `-ApplicationId $ap.ApplicationId -Password $securePassword` ... vytvoří nový Service Principal (SP)  
`New-AzRoleAssignment -ObjectId $sp.Id -RoleDefinitionName "Reader" -ResourceGroupName RG` ... přiřadí roli skupině prostředků pro SP  
`$s = Get-AzSubscription -SubscriptionId a-b-c-d` ... získá tenant ID z předplatného  
`$mycreds = New-Object System.Management.Automation.PSCredential ($ap.ApplicationId, $securePassword)` ... vytvoří proměnnou s přihlašovacími údaji  
`Connect-AzAccount -ServicePrincipal -Credential $mycreds -TenantId $s.TenantId` ... připojí se jako Service Principal  

#### Nastavení nové role a práv

[Nastavení nové role](https://docs.microsoft.com/en-us/azure/role-based-access-control/custom-roles-powershell)
  $role = Get-AzRoleDefinition "Virtual Machine Operator"
$role.Actions.Add("Microsoft.Insights/diagnosticSettings/*")
  Set-AzRoleDefinition -Role $role
`$svcprincipal.AppRoles | FT ID, DisplayName` ... ukáže aplikační práva  
`$svcprincipal.Oauth2Permissions | FT ID, UserConsentDisplayName` ... ukáže delegovaná práva  
`$reqGraph = New-Object -TypeName "Microsoft.Open.AzureAD.Model.RequiredResourceAccess"` ... objekt reprezentující přístup k Microsoft Graph  
[Pěkný článek o nastavení práv](http://blog.octavie.nl/index.php/2017/09/19/create-azure-ad-app-registration-with-powershell-part-2)

## Storage account

`$storageAccount = Get-AzStorageAccount -ResourceGroupName RG -Name SA` ... najde účet úložiště  
`Install-Module` [`AzStorageTable`](https://docs.microsoft.com/en-us/azure/storage/tables/table-storage-how-to-use-powershell) ... nainstaluje modul pro Storage Table  
`Install-Module` [`AzStorageTable.TravisEz13`](https://www.powershellgallery.com/packages/AzStorageTable.TravisEz13/1.0.3) ... totéž pro Az. Ostatní moduly nefungují  
`$storageTable = Get-AzureStorageTable -Name TABULKA -Context $storageAccount.Context` ... vybere tabulku  
`Get-AzureStorageTableRowAll -table $storageTable` ... všechny záznamy z tabulky  
`Get-AzureStorageTableRowByColumnName -table $storageTable -columnName "jmeno" -value "Tomas" -operator Equal` ... záznamy, kde je hodnota sloupce "jmeno" rovna "Tomas"  
`Get-AzureStorageTableRowByCustomFilter -table $storageTable -customFilter "(roky eq 1)"` ... záznamy, kde je hodnota sloupce "roky" rovna 1  
`$ctx=New-AzureStorageContext -StorageAccountName STORAGEACCOUNT -StorageAccountKey 'KEY'`  
`Set-AzureStorageBlobContent -Container BLOBKONTEJNER -Context $ctx -Blob CESTA_V_BLOBU -File SOUBOR` ... nahrání souboru do Blobu  

## Metriky, statistiky VM, logy a upozornění

`Get-AzActionGroup` ... seznam skupin akcí  
`Get-AzActivityLogAlert` ... seznam prostředků upozornění v protokolu  
`Get-AzAlertHistory` ... historie upozornění  
`Get-AzAlertRule` ... seznam pravidel upozornění  
`Get-AzAutoscaleHistory` ... historie automatického škálování  
`Get-AzAutoscaleSetting` ... nastavení automatického škálování  
`Get-AzDiagnosticSetting` ... získá kategorie protokolů a plánování  
`Get-AzLog` ... zobrazení protokolu  
`Get-AzLogProfile` ... profily protokolů  
`Get-AzMetricDefinition -ResourceId (Get-Azvm RG VM).Id` ... [seznam metrik](https://docs.microsoft.com/en-us/azure/log-analytics/log-analytics-azure-storage) pro daný prostředek  
`Get-AzMetric -ResourceId (Get-AzVM RG VM).Id -DetailedOutput -StartTime (get-date).AddMinutes(-5) -MetricName "Network In" | Select-Object -expand data` ... výpis metriky Network In za posledních 5 minut  
`Get-AzDiagnosticSetting` ... zobrazí nastavení diagnostiky (boot diagnostika, protokoly, ...)  
`Set-AzDiagnosticSetting -ResourceId x/y/z` ... zobrazí nastavení diagnostiky (boot diagnostika, ...) pro VM x/y/z  
`$actionEmail = New-AzAlertRuleEmail -CustomEmail me@contoso.com` ... vytvoření nového e-mailu pro pravidla upozornění  
`Add-AzLogAlertRule -Name StartAlert -Location 'East Asia' -ResourceGroup myRG -OperationName Microsoft.Compute/virtualMachines/start/action -TargetResourceGroup myRG -Actions $actionEmail` ... nastavení upozornění při spuštění VM  
Add-AzMetricAlertRule -Name "Cpu_pres_90" -Location westus -ResourceGroup RG
1.Description "CPU > 90" -SendToServiceOwners -RuleType Metric -Operator GreaterThan -Threshold 90
2.WindowSize 00:05:00 -ResourceId '/sub/a/resGr/RG/prov/aaa/VM' -MetricName '\Processor(_Total)\% Processor Time' -TimeAggregationOperator Average ... vytvoření upozornění na CPU přes 90 %  

### Tagy

`Get-AzVm | Where-Object { $_.tags['tagkey'] -eq 'aaa' }` ... filtrování VM podle značky  
`Get-AzTag` ... seznam objektů s daným názvem značky  
$VM-AzVm -Name Server -ResourceGroupName RG  
$VM.Tags.Add("jmeno", "hodnota")  
$VM.Tags['jmeno'] = "jina hodnota"  
`Set-AzResource -Tag $VM.Tags -ResourceId $VM.Id -Force` ... uložení  

## Analytic Log Workspace

`Get-AzOperationalInsightsSavedSearch` ... vypsání/informace o uložených hledáních (dotazech v protokolu)  
`Set-AzOperationalInsightsSavedSearch` ... vytvoření/úprava uložených dotazů – nepodporuje nové dotazy Kusto. Podpora dotazů Kusto je v API verzi 2017-03-10-preview  

## Webové služby - App Service

[Skripty Octavie van Haaften](http://blog.octavie.nl/index.php/assets) pro manipulaci s webovými službami  
`azverify.subdomena.domena.naddomena` ... DNS záznam, který umožní vytvořit vlastní doménu pro App Service bez výpadku  

## Služby CDN

`cdnverify.subdomena.domena.naddomena` ... DNS záznam, který umožní vytvořit vlastní doménu pro koncový bod CDN  

## Managed Identity

`Invoke-RestMethod -Uri 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fmanagement.azure.com%2F' -Headers @{Metadata="true"}` ... získání tokenu pro systémově přiřazenou identitu  
`$content=Invoke-RestMethod -Uri 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02
1.01&client_id=aaaabbbb-cccc-dddd-eeee-111122223333&resource=https%3A%2F%2Fmanagement.azure.com%2F' -Headers @{Metadata="
true"}` ... získání tokenu pro jinou identitu - uživatelem přiřazenou identitu  
`$access_token = $content.access_token` ... získání nosného tokenu  
`Invoke-WebRequest -Uri 'https://management.azure.com/subscriptions/<SUBSCRIPTION-ID>/resourceGroups/<RESOURCE-GROUP>/providers/Microsoft.Compute/virtualMachines/<VM-NAME>?api-version=2017-12-01' -Method GET -ContentType "application/json" -Headers @{ Authorization ="Bearer $access_token"}` ... použití nosného tokenu  

``response=$(curl 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fmanagement.azure.com%2F' -H Metadata:true -s)  
access_token=$(echo $response | python -c 'import sys, json; print (json.load(sys.stdin)["access_token"])')`` ... příklad použití curl  

## Vault

`https://contoso-vault2.vault.azure.net/` ... URL pro Vault  
$secretvalue = ConvertTo-SecureString 'hVFkk965BuUv' -AsPlainText -Force  
$secret = Set-AzKeyVaultSecret -VaultName 'Contoso-Vault2' -Name 'ExamplePassword' -SecretValue $secretvalue  
(Get-AzKeyVaultSecret -vaultName "Contoso-Vault2" -name "ExamplePassword").SecretValueText  

## Scaling Sets

[https://raw.githubusercontent.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/master/Allfiles/Labs/08/az104-08-configure_VMSS_disks.ps1](https://raw.githubusercontent.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/master/Allfiles/Labs/08/az104-08-configure_VMSS_disks.ps1) ... přidání rozšíření VM pro použití datových disků  

## Virtual Network

### P2S spojení

`apt-get install -y strongswan libcharon-extra-plugins libcharon-standard-plugins libstrongswan-standard-plugins libstrongswan-extra-plugins  
https://docs.microsoft.com/en-us/azure/storage/files/storage-files-configure-p2s-vpn-linux`
