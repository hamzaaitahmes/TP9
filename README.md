# TP9
# LAB 9 – Analyse de la Surface d’Attaque Android avec Drozer

## Présentation du laboratoire

Ce laboratoire s'inscrit dans le cadre d'un audit de sécurité Android réalisé dans un environnement contrôlé et autorisé. L'objectif principal est d'étudier la surface d'attaque d'une application Android volontairement vulnérable, **AndroGoat**, à l'aide de **Drozer**, un framework spécialisé dans l'analyse de sécurité des applications Android.

Cette étude vise à identifier les composants exposés par l'application susceptibles d'être accessibles depuis l'extérieur, notamment :

* Les activités exportées ;
* Les services accessibles par d'autres applications ;
* Les broadcast receivers recevant des intents externes ;
* Les content providers exposant des données.

L'ensemble des manipulations réalisées durant ce laboratoire a été effectué dans un cadre pédagogique. Aucune donnée réelle n'a été consultée, extraite ou modifiée.

---

# Environnement de travail

| Élément               | Description                          |
| --------------------- | ------------------------------------ |
| Système hôte          | Windows                              |
| Environnement Android | Android Studio Emulator              |
| Drozer Agent          | Installé et exécuté dans l'émulateur |
| Drozer Console        | Exécutée depuis Docker               |
| Application cible     | AndroGoat                            |
| Package Android       | `owasp.sat.agoat`                    |

---

## Étape 1 : Démarrage du Drozer Agent

La première étape consiste à lancer l'application **Drozer Agent** dans l'émulateur Android puis à activer son serveur embarqué.

Ce serveur permet à la console Drozer exécutée sur la machine hôte de communiquer directement avec l'environnement Android et d'interagir avec les composants de l'application cible.

<img width="397" height="852" alt="Drozer Agent démarré" src="https://github.com/user-attachments/assets/7bdeaf35-e1ab-45d7-ab01-45446f4f5502" />

---

## Étape 2 : Mise en place de la redirection de port ADB

Afin d'établir la communication entre la console Drozer et l'émulateur Android, une redirection de port est configurée à l'aide d'ADB :

```bash
adb forward tcp:31416 tcp:31415
adb forward --list
```

Cette configuration redirige le port **31416** de la machine hôte vers le port **31415** utilisé par le serveur Drozer dans l'émulateur.

<img width="1424" height="578" alt="ADB port forwarding" src="https://github.com/user-attachments/assets/3c0c39e5-9b34-40ab-abad-47f7f23a0403" />

---

## Étape 3 : Connexion à la console Drozer

Une fois la redirection configurée, la console Drozer est lancée depuis Docker et connectée à l'émulateur :

```bash
drozer console --server host.docker.internal:31417 connect
```

L'apparition de l'invite de commande `dz>` confirme que la connexion est correctement établie et que Drozer est prêt à interagir avec l'application cible.

<img width="1032" height="603" alt="Console Drozer connectée" src="https://github.com/user-attachments/assets/89c1fdb4-ce2e-4cfa-a094-5a2cad7907db" />

---

## Étape 4 : Validation de l'environnement

Avant de commencer l'analyse, un premier module est exécuté afin de vérifier le bon fonctionnement de l'environnement :

```bash
run information.deviceinfo
```

Une erreur relative à l'accès au fichier `/proc/version` peut apparaître. Cette limitation est liée aux restrictions du système Android et n'empêche pas la poursuite des investigations.

<img width="954" height="147" alt="Validation device" src="https://github.com/user-attachments/assets/fcc145e8-e06e-4592-bf1f-19e0d5f86dd0" />

---

## Étape 5 : Identification de l'application cible

La recherche de l'application AndroGoat parmi les applications installées est réalisée à l'aide de la commande suivante :

```bash
run app.package.list -f goat
```

Le package identifié est :

```text
owasp.sat.agoat
```

<img width="748" height="79" alt="Package identifié" src="https://github.com/user-attachments/assets/68e30bf3-994d-4686-8a6b-aae9a73e5c12" />

---

## Étape 6 : Collecte des informations générales

Afin de confirmer l'identité de l'application et d'obtenir ses principales métadonnées, la commande suivante est exécutée :

```bash
run app.package.info -a owasp.sat.agoat
```

Cette étape permet notamment d'obtenir des informations relatives à la version de l'application, ses permissions et ses composants déclarés.

<img width="1043" height="543" alt="Informations du package" src="https://github.com/user-attachments/assets/41da41b7-4fc2-4fc9-9782-c6f2ef759a92" />

---

## Étape 7 : Évaluation de la surface d'attaque

Drozer fournit une vue synthétique de l'ensemble des composants exposés grâce à la commande :

```bash
run app.package.attacksurface owasp.sat.agoat
```

Cette analyse permet d'identifier :

* Le nombre d'activités exportées ;
* Les services accessibles ;
* Les broadcast receivers exposés ;
* Les content providers disponibles ;
* Le statut de débogage de l'application.

<img width="727" height="189" alt="Surface d'attaque" src="https://github.com/user-attachments/assets/1ebf5d75-cc6d-4e23-8c40-d64e4440075a" />

---

## Étape 8 : Analyse des activités exportées

Les activités accessibles depuis d'autres applications sont recensées avec :

```bash
run app.activity.info -a owasp.sat.agoat
```

Une activité exportée peut potentiellement être lancée par une application tierce. En l'absence de contrôles d'accès appropriés, cela peut permettre d'accéder à des fonctionnalités sensibles sans authentification préalable.

**Preuve :**

```text
preuves/activities/exported_activities.txt
```

<img width="816" height="174" alt="Activités exportées" src="https://github.com/user-attachments/assets/ad681b29-c3ac-490c-b069-8ffe78ed7cfa" />

---

## Étape 9 : Analyse des services exportés

Les services exposés sont identifiés à l'aide de la commande :

```bash
run app.service.info -a owasp.sat.agoat
```

Un service exporté sans contrôle de permission peut être invoqué par une application externe afin d'exécuter certaines opérations internes à l'insu de l'utilisateur.

**Preuve :**

```text
preuves/services/exported_services.txt
```

<img width="744" height="128" alt="Services exportés" src="https://github.com/user-attachments/assets/a2bc4025-f81f-4a48-9ee1-9f47ec961151" />

---

## Étape 10 : Analyse des Broadcast Receivers

Les receivers déclarés dans l'application sont analysés via :

```bash
run app.broadcast.info -a owasp.sat.agoat
```

Les broadcast receivers exportés peuvent recevoir des intents provenant d'applications externes. En l'absence de validation adéquate, ils peuvent être utilisés pour provoquer des comportements non prévus.

**Preuve :**

```text
preuves/receivers/exported_receivers.txt
```

<img width="684" height="175" alt="Broadcast receivers" src="https://github.com/user-attachments/assets/f4bb19ea-64a1-4437-ab6b-58dff7a736d7" />

---

## Étape 11 : Analyse des Content Providers

Les content providers exposés sont recensés grâce à :

```bash
run app.provider.info -a owasp.sat.agoat
```

Les content providers permettent le partage de données entre applications via des URI. Lorsqu'ils sont mal configurés, ils peuvent exposer des informations sensibles ou autoriser des modifications non prévues.

**Preuve :**

```text
preuves/providers/exported_providers.txt
```

<img width="867" height="278" alt="Content providers" src="https://github.com/user-attachments/assets/17fbb54e-6754-40f9-9a7a-23ffab6f1bda" />

---

## Étape 12 : Analyse du fichier AndroidManifest

Le fichier manifeste représente la configuration centrale de l'application Android.

Il contient notamment :

* Les composants déclarés ;
* Les permissions utilisées ;
* Les intent-filters ;
* Les paramètres d'exportation des composants.

Son analyse est réalisée avec :

```bash
run app.package.manifest owasp.sat.agoat
```

Cette étape permet d'identifier rapidement d'éventuelles erreurs de configuration ou mauvaises pratiques de sécurité.

<img width="1527" height="984" alt="Manifest - partie 1" src="https://github.com/user-attachments/assets/9c54bf3d-f8d5-434c-b87b-dd229e4e11eb" />

<img width="1599" height="1001" alt="Manifest - partie 2" src="https://github.com/user-attachments/assets/50d946c7-c0c3-4730-aa9f-94a03f592737" />

<img width="1469" height="1035" alt="Manifest - partie 3" src="https://github.com/user-attachments/assets/d083de14-59c9-4912-8ed0-72e5b68ed60e" />

<img width="1917" height="995" alt="Manifest - partie 4" src="https://github.com/user-attachments/assets/73e78c8d-3276-4262-8932-2bdf536ae9ca" />

---

## Étape 13 : Découverte des URI des Content Providers

La recherche des URI référencées dans l'application est réalisée avec :

```bash
run scanner.provider.finduris -a owasp.sat.agoat
```

Cette commande permet d'identifier les URI potentiellement accessibles et d'évaluer leur niveau d'exposition.

Aucune donnée n'a été consultée ni extraite durant cette phase d'analyse.

<img width="1256" height="370" alt="URI des providers" src="https://github.com/user-attachments/assets/20f6b758-f52f-4e27-9772-f284c6720c4a" />

---

# Organisation des preuves

L'ensemble des résultats collectés a été sauvegardé dans des fichiers texte organisés par catégorie :

```text
preuves/
├── activities/
│   └── exported_activities.txt
├── services/
│   └── exported_services.txt
├── receivers/
│   └── exported_receivers.txt
└── providers/
    └── exported_providers.txt
```

---

# Conclusion

Ce laboratoire a permis d'explorer méthodiquement la surface d'attaque d'une application Android à l'aide de Drozer. L'analyse a mis en évidence les différents composants exposés par l'application ainsi que les risques potentiels associés à leur mauvaise configuration.

Cette démarche constitue une étape essentielle dans un audit de sécurité Android, car elle permet d'identifier rapidement les points d'entrée accessibles depuis l'extérieur et d'évaluer leur impact potentiel sur la sécurité globale de l'application.
