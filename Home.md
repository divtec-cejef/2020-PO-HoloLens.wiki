# Projet de base utilisant la technologie "HoloLens"

## Introduction
HoloLens est une technologie créée par Microsoft. Elle permet un affichage en réalité augmentée au travers d'un casque.
Après les portes ouvertes, nous avons dû utiliser les documentations technique d'un autre groupe et créé un petit projet de base afin de vérifier que la documentation soit assez complète.

------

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

### Player Settings
1. Dans ***file*** > **Build Settings**
2. Cliquer sur ***Player Settings***
3. Dans ***Publishing Settings*** > activer la capacité ***Bluetooth*** et ***SpatialPerception***
4. Dans ***XR Settings*** > activer ***Virtual Reality Supported***

### Camera
1. Paramètre ***Clear Flags*** > ***Solid Color***
2. Paramètre ***Background*** > ***NOIR***
3. Paramètre ***Clipping Planes Near*** > ***0.85***