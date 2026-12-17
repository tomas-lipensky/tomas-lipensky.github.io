---
title: terraform
---

Terraform je abstrakce pro konfiguraci infrastruktury (jako ARM, možná Cloud Foundry, ...)

## Komponenty

`tflint` ... linter - zkontroluje kód a navrhne změny kvůli čitelnosti a standardizaci kódu  
`terraform-doc` ... automatické generování dokumentace  
Terratest ... testování Terraformových šablon  
Terragrunt ... umí generovat terraformy podle terragrunt parametrů - terraform soubory jsou šablona s parametry  
Yeoman ... pro práci s moduly  

### Soubory

`main.tf` ... povinný soubor, který se odkazuje na další  
`inputs.tf` ... nadefinované vstupní proměnné  
`terraform.tfvars` ... pevně definované výchozí proměnné  
`terraform.tfstate` ... stav nasazených zdrojů, může obsahovat citlivé údaje  

### Systémové proměnné

`TF_LOG=TRACE` ... úroveň logování, DEBUG, INFO, WARN, ERROR  
`TF_LOG_CORE, TF_LOG_PROVIDER` ... úroveň logování jednotlivých složek  
`TF_LOG_PATH=./terraform.log` ... logování do souboru  
`TF_INPUT=0` ... vypne vstup  
`TF_VAR_promenna=hodnota` ... nastavení hodnoty proměnné pro tf soubory  
`TF_WORKSPACE=prod` ... nastavení workspace  
`TF_DATA_DIR=/prod` ... kde se nachází složka .terraform  

### Příkazy

`cd /adresar` .. přejdu do adresáře, který obsahuje main.tf  
`terraform init` ... vytvoří dočasné soubory, kde se kompilují soubory tf  
`terraform validate` ... ověří syntaxi  
`terraform plan` ... pokusí se provést deployment nanečisto  
`terraform apply -autoapprove` ... aplikuje změnu, nevyžaduje schvalování  
`terraform apply --var-file=dev.tfvars -var user=tomas` ... vezme vstupní parametry ze souboru dev.tfvars a nadefinuje proměnnou user=tomas  
`terraform apply --target='docker_service.vault[1]'` ... aplikuje změny pouze pro tento resource  
`terraform destroy -auto-approve` ... smaže, co je nadefinováno v definici terraformu  
`terraform import` ... naimportuje do tfstate objekty z cloudu podle tf definic (objekty zmíněné v tf se načtou do tfstate)  
`terrafrom state rm azuread_service_principal.sp[3]` ... odebere tento objekt z tfstate  
`terraform state list` ... seznam objektů v tfstate  
`terraform state show vault_mount.volume` ... ukáže nastavení daného objektu  
`terraform show -json` ... ukáže kompletní tfstate, včetně secretů  
`terraform force-unlock 9db590f1-b6fe-c5f2-2678-8804f089deba` ... odemknutí tfstate, pokud předchozí běh terraformu selže  

`terraform workspace list` ... vylistuje workspaces – prostředí = instance souboru tfstate  
`terraform workspace select prod` ... vybere workspace prod a nastaví ho jako výchozí  

## Moduly tf

[terraform-aws](terraform-aws)  

## Soubory tf

### locals {}

`seznam_jmen = [for i in var.jmena: "$i.txt"]`  

### variable "region" {}

```terraform
variable "muj_tuple" {
  description = "example tuple"
  type        = tuple([string, number, bool])
  default     = ["jablko", 1, true]
  validation {
    condition = length(var.name)
    error_message = "nesprávná délka"
  }
}
```

#### datové struktury

`list` ... uspořádaný seznam hodnot stejného typu  
`tuple` ... uspořádaný seznam hodnot různých typů  
`set` ... neuspořádaný seznam unikátních hodnot stejného typu  
`map` ... asociativní pole  
`object` ... seznam objektů  
`toset()`  

### output "timestamp" {}

### import

### moved

přejmenuje v tfstate (při refaktoringu objektů)  

```terraform
moved {
from = resource.id
to = resource.id
}
```

### remove

odstraní z tfstate (jako `terraform state rm`)  

```terraform
remove {
from = resource.id
lifecycle {
 destroy = false
}
}
```

### provider {}

### check {}

`data` ... získá data pro test  
`assert` ... condition a error_message  

### provisioner {}

`local-exec`  
`remote-exec`  
`file`  

### resource {}

`terraform_data` ... například local  
`null_resource`  

`for_each = toset(local.seznam_jmen)` ... iterace celého resourcu

```terraform
dynamic "statemen" {
  for_each = var.dpc_s3_designer-postfixes
  content {
    parametr = "${statement.value}"
  }
}
```

 ... iterace bloku v resourcu

```terraform
lifecycle{
 precondition {}
 postcondition {}
}
```

`timeout` ... timeout pro ukončení aktivity na resourcu, zachrání to tfstate, když to zvenčí někdo ukončí násilně  
`provider = aws-we` ... použití provideru s daným aliasem  

### podmínky a iterace

`count=var.istest == true ? 1 : 0` ... podmínka  
`count=3` ... provede blok 3x  
`for_each = [for i in local.instances: "i.name"]`  

### funkce

`sensitive()` ... obsah se považuje za důvěrný, nezobrazí se ve výstupech  
`merge()` ... sloučí mapy, poslední má přednost  
`lookup(local.clovek, "vek", 12)` ... vrátí buď hodnotu z mapy, pokud existuje, nebo default hodnotu  
`trimsuffix("abcd", "cd")` ... odřízne koncovku z řetězce, pokud se shoduje, v tomto případě vrátí ab  
`base64encode()` ... zakóduje řetězec do base64  
`templatefile("a.tftpl", {a=["bb", "cc"]})` ... vezme hodnoty a doplní je do vzoru z a.tftpl a vrátí to jako text  
`file("a.txt")` ... načte obsah souboru  
`yamldecode(file("a.yaml"))` ... dekóduje YAML do objektu  
`join("-", ["aa", "bb"])` ... spojí řetězce, výsledek aa-bb  
`concat(["a", "c"], ["b", "c"])` ... spojí seznamy, výsledek ["a", "b", "c"]  
`formatdate("YYYYMMDDhhmmss", timestamp())` ... časová známka a formátování data  
`endswith("abc.txt", ".txt")` ... vrátí true, pokud 1. řetězec končí 2. řetězcem  
`can` ... true, pokud výraz uvnitř platí bez chyby  
`contains("pes", local.savci)` ... vrátí true, pokud je "pes" členem pole local.savci  
