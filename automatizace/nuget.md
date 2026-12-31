---
title: nuget
---

## HTTP

`<https://server.cz/_packaging/xxxxxxxxx/nuget/v3/query2/?q=&take=200&semverlevel=2.0.0>` ... seznam balíčků  

## PowerShell

`Register-PackageSource -Location https://server.cz/_packaging/repo/nuget/v3/index.json -Name REPO -ProviderName NuGet -Credential $cred -Trusted` ... registrace repozitáře  
`Unregister-PackageSource -Name REPO` ... odregistrace repozitáře  
`find-Package -name * -Source REPO` ... seznam balíčků v repozitáři  

## Nuget CLI

[instalace nuget cli](https://docs.microsoft.com/cs-cz/nuget/install-nuget-client-tools)

[`nuget`](https://docs.microsoft.com/cs-cz/nuget/tools/cli-ref-sources) `source list` ... seznam repozitářů  
`nuget sources Add -Name "Repozitář" -Source \\myserver\packages` ... přidá nový repozitář  
`nuget sources Disable -Name "Repozitář"` ... zakáže repozitář  
`nuget sources update -name "repozitář" -username "tomas" -password "heslo"` ... nastaví jméno a heslo pro repozitář (zapíše jen do konfiguračního souboru, např. `~/.config/NuGet/NuGet.Config`)  
`nuget list` ... seznam balíčků  
`nuget push -source "repozitář" -ApiKey APIKEY balíček.0.0.1.nupkg` ... nahraje balíček do repozitáře  

## dotnet

`dotnet nuget locals global-packages --clear` ... CLI na Linuxu například  
`dotnet restore -s https://oriflame.pkgs.visualstudio.com/_packaging/GlobalDev/nuget/v3/index.json --interactive` ... interactive – zeptá se na heslo díky [credprovider](https://github.com/Microsoft/artifacts-credprovider), `-s` určí, z jakého repozitáře  
`dotnet build -c Debug` ... provede build podle souboru `.sln`
