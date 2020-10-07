# Projet de base utilisant la technologie "HoloLens"

## Table des matières
* [Introduction](https://github.com/divtec-cejef/2020-PO-HoloLens/wiki#introduction)
* [Matériel](https://github.com/divtec-cejef/2020-PO-HoloLens/wiki#matériel)
* [Environnement de développement](https://github.com/divtec-cejef/2020-PO-HoloLens/wiki#environnement-de-développement)
* [Installation](https://github.com/divtec-cejef/2020-PO-HoloLens/wiki#installation)
* [Configuration](https://github.com/divtec-cejef/2020-PO-HoloLens/wiki#configuration)
  * [Unity](https://github.com/divtec-cejef/2020-PO-HoloLens/wiki#unity)
  * [Player Settings](https://github.com/divtec-cejef/2020-PO-HoloLens/wiki#player-settings)
  * [Camera](https://github.com/divtec-cejef/2020-PO-HoloLens/wiki#camera)
* [Création d'un objet 3D](https://github.com/divtec-cejef/2020-PO-HoloLens/wiki#création-dun-objet-3d)
* [Ajouter une couleur](https://github.com/divtec-cejef/2020-PO-HoloLens/wiki#ajouter-une-couleur)
* [Résultat](https://github.com/divtec-cejef/2020-PO-HoloLens/wiki#résultat)

## Introduction
HoloLens est une technologie créée par Microsoft. Elle permet un affichage en réalité augmentée au travers d'un casque.
Après les portes ouvertes, nous avons dû utiliser les documentations technique d'un autre groupe et créé un petit projet de base afin de vérifier que leur documentation soit assez complète.

![](https://vbandidotnet.files.wordpress.com/2015/12/hololens.png?w=1108&h=728&crop=1)

------

## Matériel
- Microsoft HoloLens 
- Moniteur
- PC

## Environnement de développement
- Unity
- Visual Studio (C#)

## Installation
- [Unity Hub](https://unity3d.com/fr/get-unity/download)
  - [Unity 2017.4.40f1](https://unity3d.com/get-unity/download/archive) (installer **uniquement cette version**, les plus récentes ne fonctionnent pas)
  - [SDK Windows 10.0.17763.0](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/)
- [Visual Studio Community 2017](https://my.visualstudio.com/Downloads?q=visual%20studio%202017&wt.mc_id=o~msft~vscom~older-downloads) (Il faut se connecter avec son compte **Microsoft**)

## Configuration
### Unity
1. Ouvrir l'onglet ***file*** > ***Build Settings***
2. Sélectionner le **SDK** et la version de **Visual Studio** installé
3. Cliquer sur ***Build***
4. Dans le dossier généré > ouvrir le fichier **.sln** > sélectionner **Release** / **x86** / **Device**
5. Clic droit dans la fenêtre du fichier > ***Déployer***

![](https://github.com/divtec-cejef/2020-PO-HoloLens/blob/main/img/d%C3%A9ployement_solution.png)

------

### Player Settings
1. Dans ***file*** > **Build Settings**
2. Cliquer sur ***Player Settings***
3. Dans ***Publishing Settings*** > activer la capacité ***Bluetooth*** et ***SpatialPerception***

![](https://github.com/divtec-cejef/2020-PO-HoloLens/blob/main/img/player_settings.png)

------

4. Dans ***XR Settings*** > activer ***Virtual Reality Supported***

![](https://github.com/divtec-cejef/2020-PO-HoloLens/blob/main/img/player_settings_2.png)

------

### Camera
1. Paramètre ***Clear Flags*** > ***Solid Color***
2. Paramètre ***Background*** > ***NOIR***
3. Paramètre ***Clipping Planes Near*** > ***0.85***

![](https://github.com/divtec-cejef/2020-PO-HoloLens/blob/main/img/parametres_camera.png)

------

## Création d'un objet 3D
1. Clic droit sur ***SampleScene***
2. Entrer dans le menu ***GameObject***
3. Entrer dans le menu ***3D Object***
4. Choisir l'objet (Cube)

![](https://github.com/divtec-cejef/2020-PO-HoloLens/blob/main/img/creation_objet_3d.png)

------

## Ajouter une couleur
1. Créer un nouveau dossier dans les ***Assets***
2. Dans le dossier créé > Clic droit > ***Create*** > ***Material***
3. Nommer le Material
4. Sélectionner le Material
5. Dans l'onglet ***Inspector*** > Choisir la couleur
6. Glisser le Material sur l'objet 3D en question

## Résultat
Dans le dossier source du dépôt se trouve une vidéo qui représente notre résultat final.
L'exécutable est également disponible dans ce même dossier source.