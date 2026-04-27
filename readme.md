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

<img width="1092" height="98" alt="Capture d&#39;écran 2026-04-27 092619" src="https://github.com/user-attachments/assets/eb913e65-49ba-4a37-a209-f48f4c302d9d" />


1.2. Installer frida et frida-tools

<img width="1109" height="463" alt="Capture d&#39;écran 2026-04-27 092609" src="https://github.com/user-attachments/assets/abc2c42c-051a-406e-8ea5-c9c462013f86" />



Vérifications CLI:
<img width="1093" height="482" alt="Capture d&#39;écran 2026-04-16 201551" src="https://github.com/user-attachments/assets/eb9e2b02-b1e5-4669-ac8a-8d9b28c7eeb1" />






### Étape 2 — Installation des outils Android

On télécharge Platform Tools (ADB) depuis: https://developer.android.com/tools/releases/platform-tools

<img width="328" height="65" alt="Capture d&#39;écran 2026-04-16 202351" src="https://github.com/user-attachments/assets/2e51035a-d1e8-4c2c-98b0-63a292558f34" />


### Étape 3 — Récupérer et déployer frida-server 
3.1. Identifier l’architecture CPU de l’appareil

Vérification de l’architecture du processeur de l’appareil Android
<img width="575" height="50" alt="Capture d&#39;écran 2026-04-26 124833" src="https://github.com/user-attachments/assets/1cf4f972-775d-4bee-be38-634856c7afc4" />



3.2. Télécharger frida-server compatible

Accéder à la page officielle des publications Frida et télechargement du version convenable :
frida-server-17.9.1-android-x86_64.xz


3.3. Copier frida-server vers l’appareil Android

Le binaire doit être transféré vers un répertoire accessible en écriture sur l’appareil, par exemple /data/local/tmp

<img width="926" height="54" alt="Capture d&#39;écran 2026-04-26 124841" src="https://github.com/user-attachments/assets/24633c2a-74be-4adf-a445-c7c8976e033f" />


3.4. Rendre le fichier exécutable
<img width="904" height="43" alt="Capture d&#39;écran 2026-04-26 124850" src="https://github.com/user-attachments/assets/f22398f5-f3f2-4101-b6e9-18f37aa4967f" />


3.5. Configurer la redirection de ports ADB

<img width="1096" height="261" alt="Capture d&#39;écran 2026-04-26 125323" src="https://github.com/user-attachments/assets/68a7040e-a803-457e-b526-349004bccfde" />



### Étape 4 — Injection minimale pour valider

4.1 Test simple avec l’API Java

On crée un fichier et on le nomme hello.js contenant le code suivant :
<img width="412" height="107" alt="image" src="https://github.com/user-attachments/assets/f83ed97b-4fbc-4c19-8339-188aa5697137" />

Exécution :
<img width="700" height="296" alt="Capture d&#39;écran 2026-04-26 131205" src="https://github.com/user-attachments/assets/b7f82d8a-3da5-4996-b8c5-fd5bef554ac0" />



4.2 Test simple avec un hook natif

Un second trest avec un fichier hook_native.js

<img width="685" height="255" alt="Capture d&#39;écran 2026-04-26 131522" src="https://github.com/user-attachments/assets/5bb095ba-32b5-46a3-a67e-14902ec3ed6f" />

Exécution :
<img width="770" height="301" alt="Capture d&#39;écran 2026-04-26 131528" src="https://github.com/user-attachments/assets/e524f10d-1099-414d-974f-ed0ec68575a4" />


4.2 Test simple avec un hook réseau
un troisième fichier hook_network

<img width="712" height="361" alt="image" src="https://github.com/user-attachments/assets/c7c9d17a-f6c4-4658-8194-afa960e1e268" />





