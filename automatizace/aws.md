---
title: AWS
---

[https://health.aws.amazon.com/health/status](https://health.aws.amazon.com/health/status) ... informace o výpadcích v AWS  
[https://aws.amazon.com/](https://aws.amazon.com/)  

AWS CloudFormation template – textová definice pro vytvoření zdrojů, jako ARM  
Stack ... skupina zdrojů spravovaná společně šablonou v jednom regionu a účtu  
StackSet ... šablonou spravovaná množina stacků, které mohou být v různých regionech a účtech  

## AWS CLI

`~/.aws/config` ... globální nastavení pro AWS CLI  
`~/.aws/credentials` ... přihlašovací údaje pro AWS CLI  
`aws configure` ... nastaví přihlašovací údaje do konfiguračních souborů, interaktivní vstup  
`aws configure --profile AAA` ... nastaví přihlašovací údaje pro profil AAA, může jít o název účtu  
`export AWS_PROFILE=AAA` ... nastaví pro aktuální shell profil AAA  
`export AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE`  
`export AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`  
`export AWS_DEFAULT_REGION=eu-central-1`  
`aws sts get-caller-identity` ... ukáže, jaké identitě patří token, který používám v AWS CLI  
`aws sts assume-role-with-web-identity --role-arn ROLEARN --role-session-name SESSION1 --web-identity-token TOKEN` ... autentizace pomocí webového tokenu  
`aws sts assume-role --role-arn ROLEARN --role-session-name SESSION1` ... připojení k nové roli  

## IAM

`aws iam list-roles` ... seznam IAM rolí  
`aws iam list-attached-role-policies --role-name=role` ... seznam přiřazených rolí  
`aws iam list-policies` ... seznam zásad IAM  

## System Manager

`aws ssm describe-parameters` ... vypíše parametry ze SSM  
`aws ssm get-parameters --names /muj/moje` ... vypíše hodnotu parametru  

## ECR Elastic Container Registry

`aws ecr describe-repositories` ... seznam ECR repozitářů pro AWS účet  
`aws ecr get-authorization-token` ... obdrží autorizační token v base64 tvaru (jméno AWS a heslo)  
`aws ecr list-images --repository-name` ... výpis obsahu ECR repozitáře  
`aws ecr get-login-password --region region | docker login --username AWS --password-stdin aws_account_id.dkr.ecr.region.amazonaws.com` ... nastaví token ECR pro Docker  
`aws ecr create-repository --repository-name muj/repozitar` ... vytvoří ECR repo  

## EKS Elastic Kubernetes Service

`aws eks update-kubeconfig --region eu-central-1 --name czdxl-non-prod-infra-applicationeks --role-arn "ARN"`  
`aws eks describe-nodegroup --cluster-name <CLUSTER> --nodegroup-name <NODEGROUP_NAME> --query "nodegroup.subnets"`  ... ukáže, v jakých podsítích jsou uzly  

## VPC - Virtual Private Cloud - virtuální sítě

`aws ec2 describe-vpcs` ... seznam virtuálních privátních cloudů (sítí)  
`aws ec2 describe-subnets --subnet-ids <SUBNET_ID_1> <SUBNET_ID_2> --query "Subnets[*].{SubnetId:SubnetId,CidrBlock:CidrBlock}" --output table`  ... ukáže subnety a jejich IP adresové rozpětí (CIDR)  
`aws ec2 describe-nat-gateways --filter "Name=vpc-id,Values=<YOUR_VPC_ID>" --query "NatGateways[*].NatGatewayAddresses[*].{PublicIp:PublicIp,PrivateIp:PrivateIp}" --output table`  

## EC2 - Elastic Cloud Compute - virtuální počítače

`aws ec2 describe-regions` ... seznam regionů  
`aws ec2 describe-instances --region eu-central-1` ... seznam EC2 instancí - virtuálních počítačů - v regionu  
`aws ec2 describe-subnets` ... seznam podsítí  

## S3 - Storage - diskové úložiště

`aws --profile PROFIL s3 ls` ... vypíše všechna úložiště S3  
``aws s3api list-buckets --query 'Buckets[?starts_with(Name, `hands-on-cloud-example`) == `true`].[Name]' --output text``  
`aws --profile aws-automation s3api list-buckets --query "Buckets[].Name"` ... další možnost výpisu  
`aws s3 ls s3://BUCKET/ADRESAR1/ADRESAR2 --recursive --human-readable` ... výpis obsahu bucketu S3  
`aws s3 mb s3://hands-on-cloud-example-2 --region us-east-2` ... vytvoří bucket  
`aws s3 rb s3://hands-on-cloud-example-2 --force` ... smaže neprázdný bucket  
`aws s3 rm s3://BUCKET/SOUBOR.png` ... smaže soubor  
`aws s3 sync s3://ULOZISTE1/ADRESAR s3://ULOZISTE2/ADRESAR --region us-west-2 --source-region us-east-1 --sse AES256 --delete` ... synchronizace bucketů  
`aws s3 mv s3://ULOZISTE1/CESTA s3://ULOZISTE2/CESTA --recursive` ... přejmenování, přesun  
`aws s3api put-object --bucket ULOZISTE --key ADRESAR/` ... vytvoření prázdného adresáře  
`aws s3 cp s3://ULOZISTE/ADRESAR ./ADRESAR --recursive` ... rekurzivní kopírování  
`aws s3 cp ./ADRESAR s3://ULOZISTE/ADRESAR --recursive --exclude "*" --include "*.png"` ... selektivní kopírování  
`aws s3 cp ./SOUBOR.png s3://ULOZISTE --storage-class ONEZONE_IA` ... ukládání na konkrétní typ úložiště  

## Event Bridge

časovač - scheduler - cron

## Lambda

Úlohy ve formě kontejnerů

## BeanStalk

hostování webových aplikací

## Systems manager (SSM)

Správa infrastruktury - automatické záplatování atd.

## Cloudfront - CDN

## Secretsmanager

`aws secretsmanager list-secrets` ... vypíše záznamy tajných údajů  
`aws secretsmanager get-secret-value --secret-id MojeHeslo` ... vypíše hodnotu tajného údaje  
`aws secretsmanager get-secret-value --secret-id SECRET_ID --query SecretString --output text | jq -r .password` ... vypíše heslo ve formě textu (bez zpětných lomítek). Zpracuje ho pomocí jq  

## Bedrock

`aws bedrock list-foundation-models` ... seznam dostupných modelů Bedrocku včetně ID modelů a jejich možností  

### Q
