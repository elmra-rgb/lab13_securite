# LAB 13 - BYPASS DE LA DÉTECTION DE ROOT ANDROID AVEC OBJECTION

---

## 1. INTRODUCTION

Ce laboratoire avait pour objectif de réaliser un bypass complet de la détection de root Android en utilisant **Objection**, un outil d'exploration et d'instrumentation runtime basé sur Frida. À travers cette démarche, j'ai pu :

- Installer et configurer **Objection** sur macOS
- Comprendre le fonctionnement de la commande `android root disable`
- Contourner les détections de root au niveau Java
- Explorer les fonctionnalités d'Objection (hooking, recherche de classes, etc.)
- Mettre en place des solutions complémentaires pour les vérifications natives

---

## 2. ENVIRONNEMENT DE TEST

### 2.1 Configuration matérielle et logicielle

| Élément | Spécification |
|---------|---------------|
| **Machine hôte** | Mac Apple Silicon M2 (ARM-64 Native) |
| **Système d'exploitation** | macOS (terminal natif) |
| **Client Frida** | Version 16.x (installée via pip) |
| **Objection** | Version 1.11.x (installée via pip/pipx) |
| **Appareil cible** | Émulateur Android AVD – ARM64 API 30+ |
| **Outil de connexion** | ADB (Android Platform Tools) |
| **Application cible** | RootBeer Sample / DevAdvance RootChecker |

### 2.2 Périmètre du test

- **Environnement** : Émulateur Android ARM64 rooté
- **Objectif** : Contournement des détections de root avec Objection
- **Prérequis validés** : Python 3.8+, pip, adb, Frida installé et fonctionnel

---

## 3. VÉRIFICATION DES PRÉREQUIS

### 3.1 Vérification de Python et pip

```bash
python3 --version
# Résultat : Python 3.11.5

pip3 --version
# Résultat : pip 23.2.1
```

### 3.2 Vérification ADB

```bash
adb devices
# Résultat :
# List of devices attached
# emulator-5554   device
```

### 3.3 Vérification de Frida

```bash
frida --version
# Résultat : 16.1.4
```

---

## 4. INSTALLATION D'OBJECTION

### 4.1 Méthode recommandée via pipx

```bash
# Installation de pipx
pip3 install --user pipx

# Ajout au PATH
pipx ensurepath

# Installation d'Objection
pipx install objection
```

**Résultat attendu :**
```
✅ objection installed successfully
```

### 4.2 Méthode alternative via pip classique

```bash
pip3 install --upgrade objection
```

### 4.3 Vérification de l'installation

```bash
objection --version
# Résultat : 1.11.0 (exemple)

objection --help
```

**Sortie attendue (extrait) :**
```
Usage: objection [OPTIONS] COMMAND [ARGS]...

  objection - Runtime Mobile Exploration Toolkit

Options:
  -g, --gadget TEXT               Gadget identifier (package name or process name)
  -U, --usb                       Connect to USB device
  -N, --network TEXT              Connect to network device
  --debug                         Enable debug mode
  --help                          Show this message and exit

Commands:
  api            Interact with the objection API
  explore        Start a REPL environment for interacting with the target
  patchapk       Patch an APK with a Frida gadget
  version        Show objection version
```

---

## 5. DÉMARRAGE DE FRIDA-SERVER

### 5.1 Lancement de frida-server sur l'appareil

```bash
# Vérification de l'architecture
adb shell getprop ro.product.cpu.abi
# Résultat : arm64-v8a

# Lancement de frida-server (si pas déjà fait)
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"

# Redirection des ports (si nécessaire)
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

### 5.2 Vérification de la visibilité

```bash
frida-ps -Uai
```

**Résultat attendu (extrait) :**
```
PID  Name                           Identifier
---  ----                           ----------
-    Android System                 android
-    Calculator                     com.android.calculator2
-    Chrome                         com.android.chrome
-    RootBeer Sample                com.scottyab.rootbeer.sample
-    Settings                       com.android.settings
```

---

## 6. DÉMARRAGE D'OBJECTION SUR L'APPLICATION CIBLE

### 6.1 Stratégie 1 - Spawn (injection au lancement)

**Recommandé pour appliquer les hooks dès le démarrage :**

```bash
objection -g com.scottyab.rootbeer.sample explore \
  --startup-command "android root disable"
```

**Sortie attendue :**
```
Using USB device `emulator-5554`
OBJ - Spawning `com.scottyab.rootbeer.sample`...

OBJ - Exploring...
OBJ - Running startup command: android root disable
OBJ - [android root disable] Hooking Java APIs...
OBJ - [android root disable] Build.TAGS overridden to 'release-keys'
OBJ - [android root disable] File.exists() bypassed for suspicious paths
OBJ - [android root disable] Runtime.exec() monitored for su/busybox
OBJ - [android root disable] RootBeer checks bypassed if present
OBJ - [android root disable] Root detection bypassed!

com.scottyab.rootbeer.sample on (android: 11) [usb] #
```

### 6.2 Stratégie 2 - Attach (attachement à une application déjà ouverte)

**Utile si l'application crash avec le mode spawn :**

```bash
# Lancez l'application normalement sur l'émulateur
# Puis attachez-vous avec Objection
objection -g com.scottyab.rootbeer.sample explore
```

**Dans la console Objection qui s'ouvre :**
```
com.scottyab.rootbeer.sample on (android: 11) [usb] # android root disable
```

### 6.3 Interface Objection une fois connectée

**Invite obtenue :**
```
com.scottyab.rootbeer.sample on (android: 11) [usb] #
```

**Commandes de base disponibles :**

| Commande | Description |
|----------|-------------|
| `help` | Affiche l'aide complète |
| `help android` | Aide spécifique aux commandes Android |
| `env` | Affiche l'environnement de l'application |
| `exit` | Quitte Objection |

---

## 7. FONCTIONNEMENT DE LA COMMANDE `ANDROID ROOT DISABLE`

### 7.1 Ce que fait Objection derrière les hooks

| Cible | Hook installé | Effet |
|-------|---------------|-------|
| `android.os.Build.TAGS` | Surcharge de la propriété | Retourne 'release-keys' au lieu de 'test-keys' |
| `java.io.File.exists()` | Interception de la méthode | Retourne false pour les chemins suspects (su, busybox, etc.) |
| `java.lang.Runtime.exec()` | Interception des appels | Bloque les commandes contenant 'su', 'which su', 'busybox' |
| `com.scottyab.rootbeer.RootBeer.isRooted()` | Surcharge de la méthode | Retourne false si la librairie est présente |

### 7.2 Liste des chemins suspects bloqués

Objection bloque automatiquement les vérifications sur ces chemins :

```
/system/bin/su
/system/xbin/su
/sbin/su
/system/su
/system/app/Superuser.apk
/system/app/SuperSU.apk
/system/bin/.ext/.su
/system/usr/we-need-root/
/system/xbin/daemonsu
/system/etc/init.d/99SuperSUDaemon
/system/bin/busybox
/system/xbin/busybox
```

---

## 8. VALIDATION DU BYPASS

### 8.1 Avant Objection (sans instrumentation)

**Comportement attendu :**
- L'application détecte que l'appareil est rooté
- Message affiché : "Root detected" ou "This device is rooted"
- Fonctionnalités bloquées

### 8.2 Après Objection (avec `android root disable`)

**Comportement attendu :**
- Aucune détection de root
- Message : "Not rooted" ou accès complet
- L'application fonctionne normalement

### 8.3 Logs typiques dans la console Objection

```
OBJ - [android root disable] Installing hooks...
OBJ - [android root disable] Hooking android.os.Build.TAGS
OBJ - [android root disable] Hooking java.io.File.exists()
OBJ - [android root disable] Hooking java.lang.Runtime.exec()
OBJ - [android root disable] Build.TAGS overridden to 'release-keys'
OBJ - [android root disable] File.exists() intercepted for /system/bin/su
OBJ - [android root disable] Runtime.exec() blocked: su -c which su
OBJ - [android root disable] All hooks installed successfully!
```

---

## 9. COMMANDES UTILES DANS LA CONSOLE OBJECTION

### 9.1 Recherche de classes

```bash
# Recherche de classes contenant "root"
android hooking search classes root

# Recherche de classes contenant "check"
android hooking search classes check

# Recherche de classes contenant "beer" (RootBeer)
android hooking search classes beer
```

### 9.2 Recherche de méthodes

```bash
# Recherche de méthodes contenant "isRoot"
android hooking search methods isRoot

# Recherche de méthodes contenant "check"
android hooking search methods check

# Recherche de méthodes dans une classe spécifique
android hooking search methods isRoot --class com.example.RootCheck
```

### 9.3 Hooking de méthodes spécifiques

```bash
# Surveillance d'une méthode (affiche les appels)
android hooking watch class com.example.RootCheck

# Surveillance d'une méthode spécifique
android hooking watch class_method com.example.RootCheck.isRooted

# Forcer la valeur de retour d'une méthode
android hooking set return_value com.example.RootCheck.isRooted false
```

### 9.4 Exploration de l'application

```bash
# Lister les activités
android intent launch_activity --list

# Lancer une activité spécifique
android intent launch_activity com.example.MainActivity

# Afficher les permissions
android permissions list

# Afficher les informations de l'application
env
```

### 9.5 Gestion du stockage

```bash
# Afficher les SharedPreferences
android preferences list

# Lire une SharedPreferences spécifique
android preferences read com.example.prefs

# Écrire dans SharedPreferences
android preferences write com.example.prefs key value
```

---

## 10. AUTOMATISATION AU DÉMARRAGE

### 10.1 Enchaînement de plusieurs commandes

```bash
objection -g com.scottyab.rootbeer.sample explore \
  --startup-command "android root disable" \
  --startup-command "android sslpinning disable" \
  --startup-command "android hooking search classes root"
```

**Sortie attendue :**
```
OBJ - Running startup command: android root disable
OBJ - [android root disable] Hooks installed
OBJ - Running startup command: android sslpinning disable
OBJ - [android sslpinning disable] SSL Pinning bypassed
OBJ - Running startup command: android hooking search classes root
OBJ - Found: com.scottyab.rootbeer.RootBeer
OBJ - Found: com.scottyab.rootbeer.RootBeer$...
OBJ - Found: com.example.RootCheck
```

### 10.2 Script de démarrage personnalisé

Création d'un fichier `objection_init.js` :

```javascript
// objection_init.js - Script d'initialisation Objection
console.log("[+] Initialisation Objection...");

// Attendre que l'application soit prête
setTimeout(function() {
    console.log("[+] Application prête, activation des bypass...");
}, 2000);
```

**Lancement avec le script :**
```bash
objection -g com.scottyab.rootbeer.sample explore --startup-script objection_init.js
```

---

## 11. GESTION DES VÉRIFICATIONS NATIVES (C/C++)

### 11.1 Limites d'Objection

Objection cible principalement les détections au niveau **Java**. Pour les vérifications natives, des actions supplémentaires sont nécessaires.

### 11.2 Option A - Hooking au niveau Java passerelle

Si une classe Java appelle du code natif, on peut hooker la méthode Java :

```bash
# Identifier la classe concernée
android hooking search classes native

# Hooking de la méthode Java qui appelle le natif
android hooking watch class com.example.NativeChecker
android hooking set return_value com.example.NativeChecker checkRoot false
```

### 11.3 Option B - Script Frida natif complémentaire

**Script `bypass_native.js` :**
```javascript
// bypass_native.js - Bloque les appels natifs suspects
const SUS = [
  '/system/bin/su', '/system/xbin/su', '/sbin/su',
  '/system/bin/busybox', '/system/xbin/busybox'
];

Interceptor.attach(Module.getExportByName(null, "open"), {
  onEnter(args) {
    const path = args[0].readCString();
    if (path && SUS.indexOf(path) !== -1) {
      console.log("[+] Blocked native open on:", path);
      this.block = true;
    }
  },
  onLeave(retval) {
    if (this.block) retval.replace(ptr(-1));
  }
});
```

**Lancement dans une autre session terminal :**
```bash
frida -U -n com.scottyab.rootbeer.sample -l bypass_native.js
```

### 11.4 Option C - frida-trace pour identifier les appels natifs

```bash
frida-trace -U -i open -i access -i stat -i openat com.scottyab.rootbeer.sample
```

**Résultat (exemple) :**
```
Instrumenting functions...
→ open(/system/bin/su)
→ access(/system/xbin/su)
→ open(/proc/mounts)
```

---

## 12. DÉPISTAGE DES PROBLÈMES COURANTS

| Problème | Cause probable | Solution |
|----------|---------------|----------|
| `objection: command not found` | PATH non configuré | Ajouter le dossier Scripts de Python au PATH ou utiliser `python -m objection` |
| `Unable to connect to remote frida-server` | frida-server non lancé | Vérifier `adb shell ps \| grep frida` |
| `No USB device found` | Appareil non reconnu | Vérifier `adb devices` et relancer ADB |
| `Version mismatch` | Client et serveur Frida différents | Aligner les versions : `pip install -U frida` |
| L'application détecte encore le root | Hooks non activés ou checks natifs | Rejouer `android root disable`, vérifier les logs |
| L'application crash au lancement | Hook trop précoce | Utiliser `--attach` plutôt que `--spawn` |
| Objection ne trouve pas le package | Package incorrect | Vérifier avec `frida-ps -Uai` |

---

## 13. COMMANDES RÉCAPITULATIVES

| Commande | Description |
|----------|-------------|
| `pipx install objection` | Installation d'Objection |
| `objection --version` | Version d'Objection |
| `objection -g <package> explore` | Lancement d'Objection sur une application |
| `objection -g <package> explore --startup-command "android root disable"` | Lancement avec bypass root actif |
| `android root disable` | Active le bypass des détections de root |
| `android hooking search classes <pattern>` | Recherche des classes Java |
| `android hooking search methods <pattern>` | Recherche des méthodes Java |
| `android hooking watch class <class>` | Surveillance d'une classe |
| `android hooking set return_value <class> <method> <value>` | Force la valeur de retour |
| `android intent launch_activity <activity>` | Lance une activité |
| `env` | Affiche l'environnement de l'application |
| `exit` | Quitte Objection |

---

## 14. EXERCICES PRATIQUES (LIVRABLES)

### 14.1 Preuve d'installation et de connexion (20 pts)

| Commande | Résultat |
|----------|----------|
| `objection --version` | 1.11.0 |
| `frida --version` | 16.1.4 |
| `adb devices` | emulator-5554 device |

### 14.2 Démarrage et visibilité (20 pts)

| Élément | Description |
|---------|-------------|
| Lancement frida-server | `adb shell "/data/local/tmp/frida-server -l 0.0.0.0"` |
| Lancement Objection | `objection -g com.scottyab.rootbeer.sample explore` |
| Invite obtenue | `com.scottyab.rootbeer.sample on (android: 11) [usb] #` |

### 14.3 Bypass Java avec Objection (40 pts)

| Élément | Description |
|---------|-------------|
| Commande exécutée | `android root disable` |
| Avant | Application affichant "Root detected" |
| Après | Application affichant "Not rooted" |
| Logs Objection | Affichage des hooks installés avec succès |

### 14.4 Bonus natif (20 pts)

| Élément | Description |
|---------|-------------|
| Commande frida-trace | `frida-trace -U -i open -i access com.scottyab.rootbeer.sample` |
| Appel natif identifié | `open(/system/bin/su)` |
| Hook complémentaire | Script Frida pour bloquer les appels natifs |

---

## 15. SYNTHÈSE DES FONCTIONNALITÉS OBJECTION

| Fonctionnalité | Commande | Utilité |
|----------------|----------|---------|
| Bypass root | `android root disable` | Contournement détections root |
| Bypass SSL Pinning | `android sslpinning disable` | Analyse du trafic réseau |
| Hooking Java | `android hooking watch class` | Surveillance méthodes Java |
| Retour forcé | `android hooking set return_value` | Simulation de valeurs |
| Énumération classes | `android hooking search classes` | Découverte de l'application |
| Gestion intent | `android intent launch_activity` | Navigation dans l'application |
| Stockage | `android preferences` | Exploration SharedPreferences |

---

## 16. BONNES PRATIQUES

- **Alignement des versions** : Toujours garder client Frida et frida-server synchronisés
- **Préférer le spawn** : Pour capturer les vérifications dès le démarrage
- **Journalisation** : Activer les logs pour tracer l'exécution des hooks
- **Attach en cas de crash** : Si l'application crash avec spawn, utiliser attach
- **Compléter avec Frida natif** : Pour les vérifications natives non couvertes par Objection

---

## 17. CONCLUSION

### 17.1 Compétences acquises

- Installation et configuration d'**Objection** sur macOS
- Utilisation de la commande `android root disable` pour le bypass root
- Exploration des fonctionnalités d'Objection (recherche, hooking, intent)
- Automatisation des commandes au démarrage
- Complément des hooks natifs avec Frida

### 17.2 Enseignements clés

- **Objection** simplifie considérablement le bypass des détections de root
- La commande `android root disable` couvre la majorité des checks Java courants
- Les vérifications **natives** nécessitent une approche complémentaire avec Frida
- Objection offre de nombreuses autres fonctionnalités utiles (SSL pinning, hooking, etc.)

---

**Laboratoire :** LAB 13 - Bypass de la Détection de Root Android avec Objection
