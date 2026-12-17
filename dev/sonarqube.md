---
title: SonarQube
---

## API

`curl -k -s -H "Authorization: Bearer $TOKEN" https://$HOSTNAME/api/users/current` ... Vypíše informaci o uživateli, kterému patří token  
`curl -k -s -H "Authorization: Bearer $TOKEN" https://$HOSTNAME/api/authentication/validate` ... vypíše, zda je token platný, nebo ne  
`curl -k -s -H "Authorization: Bearer $TOKEN" 'https://$HOSTNAME/api/components/show?component=$PROJEKT'`  ... informace o projektu  
`curl -i -k -X POST -H "Authorization: Bearer $TOKEN" -d "project=$PROJECT&tags=TAG1,TAG2" "https://$HOSTNAME/api/project_tags/set"` ... nastavení tagů pro projekt  
