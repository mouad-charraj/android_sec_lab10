# Android Security Lab 10

Autheur : CHARRAJ Mouad 
* Objectifs du lab
Installer et vérifier Frida sur Windows.
Déployer et lancer frida-server sur un appareil Android.
Établir une connexion et injecter un script minimal pour valider l’environnement.
Diagnostiquer les problèmes courants d’installation.


### Étape 1 — Installation du client Frida

1.1. Préparer Python et pip

Windows: on installe Python depuis https://www.python.org/.



1.2. Installer frida et frida-tools




Vérifications CLI:






### Étape 2 — Installation des outils Android

On télécharge Platform Tools (ADB) depuis: https://developer.android.com/tools/releases/platform-tools


### Étape 3 — Récupérer et déployer frida-server 
3.1. Identifier l’architecture CPU de l’appareil

Vérification de l’architecture du processeur de l’appareil Android



3.2. Télécharger frida-server compatible

Accéder à la page officielle des publications Frida et télechargement du version convenable :
frida-server-17.9.1-android-x86_64.xz


3.3. Copier frida-server vers l’appareil Android

Le binaire doit être transféré vers un répertoire accessible en écriture sur l’appareil, par exemple /data/local/tmp



3.4. Rendre le fichier exécutable


3.5. Configurer la redirection de ports ADB




### Étape 4 — Injection minimale pour valider

4.1 Test simple avec l’API Java

On crée un fichier et on le nomme hello.js contenant le code suivant :

Exécution



4.2 Test simple avec un hook natif

Un second trest avec un fichier hook_natif.js


Exécution