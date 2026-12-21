---
title: Corriger l’heure de Windows 11 après un redémarrage
description: Réactiver le service Temps Windows, synchroniser l’heure et corriger un décalage RTC en double démarrage Windows et Ubuntu.
tags:
  - Windows
  - PowerShell
  - Ubuntu
  - NTP
---

# Corriger l’heure de Windows 11 après un redémarrage

<div class="kb-doc-meta"><span>Windows 11</span><span>PowerShell</span><span>NTP</span><span>Dépannage</span></div>

## Objectif

Corriger une heure incorrecte au démarrage et l’erreur 0x80070426 (service non démarré). En double démarrage, un décalage d’une heure en hiver ou de deux heures en été en France peut aussi provenir d’une convention différente pour l’horloge matérielle (RTC).

## Informations générales

| Élément | Valeur |
| --- | --- |
| Environnement | Windows 11, Ubuntu si double démarrage |
| Droits | Administrateur |
| Niveau | Intermédiaire |
| Dernière vérification | 21 décembre 2026 — synchronisation Windows confirmée par l’utilisateur |

## 1. Ouvrir PowerShell en administrateur

Depuis PowerShell :

```powershell
Start-Process powershell -Verb RunAs
```

Accepter l’autorisation UAC. Exécuter les commandes suivantes **une par une, dans l’ordre indiqué**.

## 2. Vérifier et activer le service Temps Windows

```powershell
Get-Service W32Time
Get-CimInstance Win32_Service -Filter "Name='W32Time'" | Select-Object StartMode, State
Set-Service -Name W32Time -StartupType Automatic
Start-Service W32Time
Get-Service W32Time
```

Le statut attendu est `Running`. Si le démarrage échoue, ne pas poursuivre avant le diagnostic.

## 3. Configurer le fuseau horaire et synchroniser

Pour un poste situé en France métropolitaine :

```powershell
tzutil /s "Romance Standard Time"
```

Sur un PC personnel non géré par un domaine, relever la configuration précédente puis configurer les serveurs NTP :

```powershell
w32tm /query /configuration
w32tm /config /manualpeerlist:"time.windows.com,0x8 time.cloudflare.com,0x8" /syncfromflags:manual /update
w32tm /resync /force
```

!!! warning "Poste professionnel"
    Sur un poste joint à un domaine Active Directory, conserver la politique de synchronisation de l’organisation. Ne pas imposer de serveurs publics.

## 4. Cas particulier : double démarrage Windows et Ubuntu

Uniquement si le décalage apparaît lors du passage entre les deux systèmes, harmoniser la convention RTC sur UTC. Windows utilise normalement l’heure locale, Ubuntu l’UTC.

### Pourquoi deux systèmes indépendants peuvent-ils se désynchroniser ?

Windows et Ubuntu possèdent chacun leur propre horloge logicielle et leurs propres paramètres. Ils utilisent cependant une même horloge matérielle, appelée **RTC (Real-Time Clock)**, située sur la carte mère et alimentée lorsque le PC est éteint par une pile.

La RTC conserve une date et une heure, sans indiquer à elle seule le fuseau horaire auquel elles correspondent. Chaque système interprète donc cette valeur selon sa configuration :

- **Windows**, par défaut, considère que la RTC contient l’heure locale.
- **Ubuntu**, par défaut, considère que la RTC contient l’heure universelle coordonnée (UTC).

Prenons un exemple en France métropolitaine, en hiver (UTC+1). Il est réellement 21 h. Ubuntu, après synchronisation, inscrit 20 h UTC dans la RTC. Au redémarrage sous Windows, celui-ci lit 20 h et l’interprète comme une heure locale. Il affiche alors une heure de retard, avant une éventuelle synchronisation réseau.

| Élément | Avant correction | Après correction |
| --- | --- | --- |
| Horloge matérielle (RTC) | 20 h | 20 h |
| Windows | 20 h (heure locale supposée) | 21 h (UTC+1) |
| Ubuntu | 21 h (UTC+1) | 21 h (UTC+1) |

En été, le décalage peut atteindre deux heures (UTC+2). Le passage d’un système à l’autre peut également produire un décalage dans le sens inverse si Windows a enregistré l’heure locale dans la RTC.

La valeur de registre `RealTimeIsUniversal = 1` indique à Windows d’interpréter la RTC en UTC, comme Ubuntu. Les deux systèmes continuent de fonctionner indépendamment, mais adoptent une convention commune pour cette ressource matérielle.

!!! note "RTC et synchronisation réseau : deux problèmes distincts"
    Un conflit de convention RTC peut expliquer un décalage après un changement de système. Un service W32Time arrêté empêche quant à lui la synchronisation automatique par le réseau. Ces deux causes peuvent coexister, mais l’une ne prouve pas l’autre.

Sous Windows, relever la valeur existante puis appliquer la modification :

```powershell
reg query "HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal
reg add "HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /t REG_DWORD /d 1 /f
```

Sous Ubuntu :

```bash
sudo timedatectl set-local-rtc 0
sudo timedatectl set-ntp true
sudo timedatectl set-timezone Europe/Paris
timedatectl
```

Redémarrer et vérifier les deux systèmes. Cette modification du registre n’est pas nécessaire sur un poste Windows seul.

## 5. Validation

```powershell
w32tm /query /status
w32tm /query /source
Get-Date
```

Vérifier la source et la dernière synchronisation réussie, puis contrôler l’heure après redémarrage.

## Problèmes possibles

| Symptôme | Vérification |
| --- | --- |
| Accès refusé | Ouvrir PowerShell en administrateur |
| 0x80070426 | Démarrer W32Time avant la synchronisation |
| Service impossible à démarrer | Exécuter `sc.exe start W32Time` et relever le code d’erreur |
| Aucune donnée horaire disponible | Vérifier la connexion, DNS et UDP 123 |
| Date réinitialisée après extinction | Vérifier l’horloge UEFI et la pile RTC |

## Retour arrière

Restaurer le mode de démarrage et les paramètres NTP relevés avant intervention. Si la valeur RealTimeIsUniversal était absente avant la modification, la supprimer :

```powershell
reg delete "HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /f
```

Si elle existait, restaurer sa valeur initiale. En double démarrage, rétablir une convention RTC cohérente sur les deux systèmes.

## Références

- [Microsoft — Outils et paramètres du service de temps Windows](https://learn.microsoft.com/fr-fr/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)

## Historique

| Date | Modification |
| --- | --- |
| 21 décembre 2026 | Première version et ajout d’une explication du conflit RTC |
