# Pré-requis
* On part du principe que `flutter doctor` ***ne vous renvoie aucune erreur*** (sauf celle du no plugged device si l'émulateur est éteint).
# On commence avec
* `git clone https://github.com/stanfrbd/flutter_app_komeet.git`  

On récupère ensuite toutes les dépendances (dependencies du `pubspecs.yaml`)

* `cd flutter_app_komeet && flutter packages get`  

# Android

On peut utiliser `Android Studio` (1 à 3 Go de RAM) sans compter `JDK binary` qui tourne en arrière-plan (environ 1 Go de RAM)
Utilisation intensive du processeur (+ de 50%)

***Attention*** les `plateform-tools` de `Android SDK` doivent être à la version 28 et non 29, erreur de compilation dûe à `flutter` et au `SDK Android` (pas notre code :))

* On peut aussi choisir de lancer l'émulateur ou de brancher son smartphone afin de lancer la compilation
* `flutter run` 

Pour générer un exécutable Android `.apk` 
* `flutter build apk` 

# iOS

* Il est nécessaire d'avoir un Mac (ou un Hackintosh :)) pour compiler un exécutable iOS
* Il faut avoir [`HomeBrew`](https://brew.sh/) et `cocoapods` installés (pour la gestion des dépendances)

Dans le cas où on utilise `Xcode`  

* `cd ios && pod install && open .`
 pod (de cocoapods) installe les dépendances du Podfile généré par `pubspecs.yaml` après la commande `flutter packages get`
* On lance ensuite `Runner.xcworkspace`  

* Il faut que les réglages de Workspace soient définis sur Legacy Build System
* Il faut avoir paramétré un compte Apple dans les réglages de `Xcode`