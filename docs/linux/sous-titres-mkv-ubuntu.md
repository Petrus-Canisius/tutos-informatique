---
title: Extraire et remplacer les sous-titres d’un MKV sous Ubuntu
description: Utiliser MKVToolNix pour identifier, extraire et remplacer les sous-titres SRT d’un fichier MKV, sans réencoder la vidéo ni l’audio.
tags:
  - Ubuntu
  - Linux
  - MKVToolNix
  - MKV
  - SRT
---

# Extraire et remplacer les sous-titres d’un MKV sous Ubuntu

<div class="kb-doc-meta"><span>Linux · Ubuntu</span><span>MKVToolNix</span><span>Multimédia</span></div>

## Objectif

Identifier les pistes d’un fichier Matroska (MKV), extraire ses sous-titres intégrés et les remplacer par un fichier SRT en français. MKVToolNix remuxe le conteneur sans réencoder les pistes vidéo et audio : leur qualité reste inchangée.

| Élément | Détail |
| --- | --- |
| Environnement | Ubuntu |
| Niveau | Débutant |
| Droits nécessaires | sudo pour l’installation ; utilisateur normal ensuite |
| Outils | mkvmerge, mkvextract |
| Publication | 6 décembre 2026 |
| Validation | Procédure documentaire ; exécution complète non vérifiée sur un fichier de test |

## Prérequis et précautions

Les noms suivants sont fictifs et doivent être adaptés aux fichiers utilisés :

- `Film Exemple.mkv` : vidéo originale contenant des sous-titres.
- `Sous-titres FR.srt` : nouveaux sous-titres français.
- `Film Exemple - sous-titres FR.mkv` : nouveau fichier MKV.

!!! warning "Préserver le fichier original"
    Travailler dans un dossier accessible en écriture et disposer de suffisamment d’espace libre pour un second fichier MKV. Ne pas utiliser le même chemin pour l’entrée et la sortie. Vérifier la lecture avant tout remplacement définitif.

## 1. Installer MKVToolNix

Ouvrir un terminal (Ctrl + Alt + T).

~~~bash
sudo apt update
sudo apt install -y mkvtoolnix
~~~

Vérifier l’installation :

~~~bash
mkvmerge --version
mkvextract --version
~~~

L’interface graphique est facultative :

~~~bash
sudo apt install -y mkvtoolnix-gui
~~~

## 2. Accéder au dossier des fichiers

Si les fichiers sont dans le dossier de téléchargement :

~~~bash
cd "$(xdg-user-dir DOWNLOAD)"
ls -lh
~~~

Si le chemin est différent, utiliser la commande cd avec le dossier approprié. Conserver les guillemets autour des noms comportant des espaces.

## 3. Identifier les pistes du MKV

~~~bash
mkvmerge -i "Film Exemple.mkv"
~~~

Exemple de résultat :

~~~text
Identifiant de piste 0 : video (HEVC/H.265/MPEG-H)
Identifiant de piste 1 : audio (AAC)
Identifiant de piste 2 : subtitles (SubRip/SRT)
~~~

Dans cet exemple, la piste de sous-titres est la piste 2. Les identifiants varient selon le fichier : utiliser ceux réellement affichés par mkvmerge.

Pour consulter les informations détaillées, notamment les langues déclarées :

~~~bash
mkvmerge -J "Film Exemple.mkv" | python3 -m json.tool
~~~

Chercher les pistes de type subtitles et les propriétés language, language_ietf et track_name, si elles sont présentes. La langue déclarée n’est pas nécessairement celle du texte réel.

## 4. Extraire les sous-titres intégrés

Pour une piste SubRip/SRT portant l’identifiant 2 :

~~~bash
mkvextract "Film Exemple.mkv" tracks 2:"Sous-titres originaux.srt"
~~~

Vérifier le fichier créé :

~~~bash
ls -lh "Sous-titres originaux.srt"
head -n 12 "Sous-titres originaux.srt"
~~~

Pour extraire plusieurs pistes SRT, par exemple les pistes 2 et 3 :

~~~bash
mkvextract "Film Exemple.mkv" tracks \
  2:"Sous-titres piste 2.srt" \
  3:"Sous-titres piste 3.srt"
~~~

Adapter l’extension au format de la piste :

| Format | Extension |
| --- | --- |
| SubRip | .srt |
| ASS | .ass |
| SSA | .ssa |
| PGS | .sup |
| VobSub | .idx et .sub |
| WebVTT | .vtt |

Les formats PGS et VobSub contiennent des images : leur conversion en SRT nécessite une reconnaissance optique de caractères (OCR). Modifier seulement l’extension ne convertit pas le format.

## 5. Remplacer les anciens sous-titres par les sous-titres français

Vérifier la présence du nouveau fichier SRT :

~~~bash
ls -lh "Sous-titres FR.srt"
~~~

Créer un nouveau MKV :

~~~bash
mkvmerge -o "Film Exemple - sous-titres FR.mkv" \
  --no-subtitles "Film Exemple.mkv" \
  --language 0:fre \
  --track-name 0:"Français" \
  --default-track-flag 0:yes \
  "Sous-titres FR.srt"
~~~

| Option | Fonction |
| --- | --- |
| --no-subtitles | Exclut toutes les pistes de sous-titres de l’entrée MKV. |
| --language 0:fre | Déclare la langue française de la piste du fichier SRT. |
| --track-name 0:"Français" | Nomme cette piste dans le lecteur multimédia. |
| --default-track-flag 0:yes | Marque cette piste comme piste par défaut. |
| -o | Définit le nouveau fichier de sortie. |

L’identifiant 0 de ces options concerne le fichier SRT externe, qui ne contient normalement qu’une piste. Il ne correspond pas à la piste vidéo du MKV. Les options propres à une entrée doivent être placées avant le fichier correspondant.

La piste par défaut peut être sélectionnée automatiquement, selon les préférences du lecteur. Cette option ne force pas l’affichage dans tous les lecteurs.

Pour conserver les anciens sous-titres et ajouter le français à côté, retirer uniquement l’option --no-subtitles de la commande. Si nécessaire, désactiver le statut par défaut des anciennes pistes à l’aide de leurs identifiants.

## 6. Vérifier le résultat

~~~bash
mkvmerge -i "Film Exemple - sous-titres FR.mkv"
mkvmerge -J "Film Exemple - sous-titres FR.mkv" | python3 -m json.tool
~~~

Comparer avec la liste des pistes d’origine. La vidéo et toutes les pistes audio doivent toujours être présentes ; les anciens sous-titres doivent avoir été remplacés par la piste SRT française.

Ouvrir la vidéo dans le lecteur multimédia :

~~~bash
xdg-open "Film Exemple - sous-titres FR.mkv"
~~~

Vérifier la langue, les accents et la synchronisation des dialogues à plusieurs moments du film. Le remuxage ne corrige pas automatiquement un décalage temporel.

## 7. Remplacer le fichier original (facultatif)

Après validation, garder une sauvegarde de l’original et donner son nom au nouveau fichier. Exécuter uniquement si les noms de destination sont libres :

~~~bash
mv -i "Film Exemple.mkv" "Film Exemple - sauvegarde.mkv" &&
mv -i "Film Exemple - sous-titres FR.mkv" "Film Exemple.mkv"
~~~

Si une commande demande une confirmation d’écrasement, refuser et choisir un autre nom de destination avant de poursuivre. Ne supprimer la sauvegarde qu’après avoir confirmé le bon fonctionnement du nouveau fichier.

## Problèmes possibles

| Symptôme | Vérification / solution |
| --- | --- |
| Commande introuvable | Installer le paquet mkvtoolnix. |
| Fichier introuvable | Vérifier le dossier courant avec pwd et les noms avec ls. |
| Identifiant de piste incorrect | Relancer mkvmerge -i. |
| Sous-titres illisibles ou accents incorrects | Vérifier que le fichier SRT est correctement encodé en UTF-8. |
| Sous-titres non affichés | Sélectionner la piste française dans le lecteur. |
| Sous-titres décalés | Vérifier que le SRT correspond à la même version du film ; corriger sa synchronisation avant le remuxage. |
| Espace disque insuffisant | Vérifier l’espace disponible avec df -h . |
| Fichier de sortie incomplet | Consulter les messages de mkvmerge et recommencer avec un nom de sortie libre. |

## Retour arrière

Tant que le fichier original n’a pas été renommé, il est intact. Si l’étape 7 a été réalisée, déplacer le nouveau MKV vers un autre nom libre, puis restaurer la sauvegarde :

~~~bash
mv -i "Film Exemple.mkv" "Film Exemple - version modifiée.mkv" &&
mv -i "Film Exemple - sauvegarde.mkv" "Film Exemple.mkv"
~~~

Vérifier que les chemins de destination sont libres avant d’exécuter ces commandes.

## Références

- [MKVToolNix](https://mkvtoolnix.download/)
- [Manuel de mkvmerge](https://mkvtoolnix.download/doc/mkvmerge.html)
- [Manuel de mkvextract](https://mkvtoolnix.download/doc/mkvextract.html)

## Historique

| Date | Modification |
| --- | --- |
| 2026-12-06 | Première version de la procédure. |
