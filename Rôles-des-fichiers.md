# Code source et fichiers utiles créés
* Tous les fichiers `/lib/*.dart`

Fichiers de code source en langage `Dart` avec le framework `flutter` développé par Google

* `.gitignore`

Fichier qui permet d'exclure des fichiers à enregistrer dans le dépôt git : les fichiers volumineux de notre projet ne sont pas pris en compte car ils sont générés à chaque nouvelle compilation avec flutter. Cela n'a pas d'intérêt en terme de sécurité (pas de binaire dans un dépôt git !) et de pratique (pour un `git pull` par exemple).

* `README.md`

Vitrine de notre projet, recommandé pour tout projet sur GitHub ou pour une bonne communication.

# Android
* `pubspec.yaml`

Fichier de dépendances `flutter`, donne des informations précises sur les paquets à utiliser lors de la compilation, utile pour les import dans les fichiers `*.dart`.

* `.metadata`

Contient des information sur la version de `flutter` (qui change très souvent), il est intéressant de connaître la bonne version au moment de la compilation. Certaines instructions peuvent ainsi être marquées comme `deprecated` (obsolètes).

* `android/app/build.gradle`

Informations pour le compilateur et gestionnaire de paquets `gradle`, notamment les dépendances propres à `Android`, les sources à utiliser...

* `android/app/google-services.json`

Fichier généré par `Firebase` qui permet de lier de façon unique l'application avec notre base de données (`Android` uniquement) en utilisant une clé `SHA1`, un numéro de client inversé, le nom de package etc.

* `android/app/src/debug/AndroidManifest.xml`
* `android/app/src/main/AndroidManifest.xml`

Fichiers contenant les autorisations de l'application (internet...) mais aussi le nom affiché à l'écran. Contient aussi le nom de package.

* `android/app/src/main/java/komeet/flutter_app_komeet/MainActivity.java`

Fichier `.java` généré pour la compilation.
# Fichiers d'icône de l'application (générés avec `flutter_icon`)
* `android/app/src/main/res/drawable-hdpi/ic_launcher_background.png`
* `android/app/src/main/res/drawable-hdpi/ic_launcher_foreground.png`
* `android/app/src/main/res/drawable-mdpi/ic_launcher_background.png`
* `android/app/src/main/res/drawable-mdpi/ic_launcher_foreground.png`
* `android/app/src/main/res/drawable-xhdpi/ic_launcher_background.png`
* `android/app/src/main/res/drawable-xhdpi/ic_launcher_foreground.png`
* `android/app/src/main/res/drawable-xxhdpi/ic_launcher_background.png`
* `android/app/src/main/res/drawable-xxhdpi/ic_launcher_foreground.png`
* `android/app/src/main/res/drawable-xxxhdpi/ic_launcher_background.png`
* `android/app/src/main/res/drawable-xxxhdpi/ic_launcher_foreground.png`
* `android/app/src/main/res/drawable/launch_background.xml`
* `android/app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml`
* `android/app/src/main/res/mipmap-hdpi/ic_launcher.png`
* `android/app/src/main/res/mipmap-mdpi/ic_launcher.png`
* `android/app/src/main/res/mipmap-xhdpi/ic_launcher.png`
* `android/app/src/main/res/mipmap-xxhdpi/ic_launcher.png`
* `android/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png`
* `android/app/src/main/res/values/styles.xml`
# Fichiers propres à `gradle`, générés
* `android/app/src/profile/AndroidManifest.xml`
* `android/build.gradle`
* `android/gradle.properties`
* `android/gradle/wrapper/gradle-wrapper.properties`
* `android/settings.gradle`

# assets : fichiers source d'icône
* `assets/launcher/background.png`
* `assets/launcher/foreground.png`
* `assets/launcher/icon.png`
# images
* `images/MCD.png`

Notre modèle conceptuel de données pour la base de données.

* `images/SR.png`

Notre schéma relationnel pour la base de données.

* `images/issueURL.png`

Configuration de l'URLScheme dans `Xcode`. (en cas de non fonctionnement de `Google Sign In`).
# iOS
* `ios/Flutter/AppFrameworkInfo.plist`
* `ios/Flutter/Debug.xcconfig`
* `ios/Flutter/Release.xcconfig`
* `ios/GoogleService-Info.plist`

Fichier généré par `Firebase` pour l'accès à la base de données (`iOS` uniquement).

* `ios/Podfile`

Fichier de dépendances `iOS cocoapods`.
* `ios/Podfile.lock`

# Interprétés par `Xcode`
* `ios/Runner.xcodeproj/project.pbxproj`
* `ios/Runner.xcodeproj/project.xcworkspace/contents.xcworkspacedata`
* `ios/Runner.xcodeproj/project.xcworkspace/xcshareddata/IDEWorkspaceChecks.plist`
* `ios/Runner.xcodeproj/project.xcworkspace/xcshareddata/WorkspaceSettings.xcsettings`
* `ios/Runner.xcodeproj/xcshareddata/xcschemes/Runner.xcscheme`
* `ios/Runner.xcworkspace/contents.xcworkspacedata`
* `ios/Runner.xcworkspace/xcshareddata/IDEWorkspaceChecks.plist`