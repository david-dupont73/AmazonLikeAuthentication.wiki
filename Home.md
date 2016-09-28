# Amazon Like Authentication
## L'Architecture:

Modèle d'architecture type MVC appliqué aux REST API.

Le controller `RestApiAuthenticateController.cs` ( expose les appels REST)
Le modèle  RepositoryAuthenticateData (positionné derrière une interface `IRepositoryAuthenticateData`) pilote l'authentification ( _login/password _and _AmazonLikeAuthentication_)
Les données (_login/password_, _SecretKey_, _AccessKey_ ) sont stockées dans un objet "**mocké**" (`MyMockedDatabase.cs`) derrière une interface `IDatabaseAccess`
Le module d'authentification "AmazonLike" est intégré dans un objet `SINGLETON` (`SecurityManagementProvider.cs`) défini dans la couche de service.

=====================================================================================================================
## Le controller RepositoryAuthenticateData gère Les appels REST API suivants:

### Appel avec simple authentification (_Login/Password_) passé en paramètre
----------------------------------------------------------------------
`http://localhost:<port>/api/authenticate/guest/mySuperPassword23$`

### Appel authentifié avec signature passée dans la clé `authorisation` de l'entete HTTP 
----------------------------------------------------------------------------------

`http://localhost:<port>/api/confidentials/david.dupont@gmail.com`

Ajouter la clé `Authorisation` : AWS AKIAIOSFODNN7EXAMPLE:OB1j8iM3JMfNSEODyLQ+agJtYeE=77 dans le `header HTTP`
(Utiliser un outil type Postman pour tester cette fonctionnalité)


### Appel authentifié avec signature passé en parametre
--------------------------------------------------------
`http://localhost:<port>/api/confidentials/david.dupont@gmail.com/QQBXAFMAIABBAEsASQBBAEkATwBTAEYATwBEAE4ATgA3AEUAWABBAE0AUABMAEUAOgBPAEIAMQBqADgAaQBNADMASgBNAGYATgBTAEUATwBEAHkATABRACsAYQBnAEoAdABZAGUARQA9AA2`


### Appel permettant de signer une adresse email
-------------------------------------------------
Cette fonction n'est pas sécurisée, elle a été developpée uniquement pour les besoins de cette démo.

Son URL:
`http://localhost:<port>/api/signature/david.dupont@gmail.com`

Cette méthode d'API restitue deux types de clés:

1. Donne une signature sans encodage HTTP: 
    `AWS AKIAIOSFODNN7EXAMPLE:OB1j8iM3JMfNSEODyLQ+agJtYeE=` 


2. Donne une signature avec encodage HTTP: 

`QQBXAFMAIABBAEsASQBBAEkATwBTAEYATwBEAE4ATgA3AEUAWABBAE0AUABMAEUAOgBPAEIAMQBqADgAaQBNADMASgBNAGYATgBTAEUATwBEAHkATABRACsAYQBnAEoAdABZAGUARQA9AA2`

## Idées d'évolutions:

- Afin de **découpler** encore un peu plus ce modèle MVC, il est possible d'ajouter une couche d'**injection de dépendance** entre le _Controller_ et le _Repository_ (Modèle) et entre _le modèle_ et l_'accés aux données_.
- Possibilité de publier ce webService dans un container **Docker** (via la couche Mono) afin de déployer le service dans le Cloud et le load-balancer pour piloter au mieux la **montée en charge**.
- Aller un peu plus loin dans le "_split_" de la solution (Controller, Model, Module d'authentification) dans le but d'en faire **une architecture de microservices** interconnectés.
- Dans une logique **TDD** & **CleanCode**, Ajouter une couche de Test Unitaire (xUnit)



