# 🛡️ Lab 16 : Inspection HTTPS Android — Désactivation du SSL Pinning avec Objection

## Repo Name : `android-security-lab16-ssl-pinning-bypass-objection`

---

## Objectif

Utiliser **Objection** pour désactiver le SSL Pinning d'une application Android, mettre en place un proxy TLS (Burp/mitmproxy) et capturer le trafic HTTPS en clair.

---

## ⚠️ Avertissement Éthique

N'appliquez ce lab que dans un **cadre légal** (appareils/apps vous appartenant ou audit autorisé). Le contournement du SSL pinning sert à analyser la sécurité réseau, pas à compromettre des systèmes en production.

---

## Objectifs Pédagogiques

- Installer et utiliser Objection pour désactiver le SSL pinning
- Mettre en place un proxy TLS et installer le certificat CA
- Lancer l'app avec Objection (`spawn` ou `attach`)
- Valider la capture du trafic HTTPS en clair
- Diagnostiquer les cas courants (Cronet, pinning natif)

---

## Prérequis

| Outil | Vérification |
|-------|-------------|
| Python 3.8+ | `python --version` |
| Objection | `objection --version` |
| Frida | `frida --version` |
| ADB | `adb devices` |
| Burp Suite / mitmproxy | Proxy TLS sur PC |
| Android 8.0+ | Débogage USB activé |

---

## Architecture

```
App Android (com.example.app)
      │
      │  HTTPS (via proxy Wi-Fi configuré)
      ▼
Burp Suite / mitmproxy (PC)
      │
      └── Trafic HTTPS déchiffré visible

PC Hôte (Objection CLI)
      │
      │  ADB / USB
      ▼
frida-server (Android)
      │
      └── android sslpinning disable
            ├── OkHttp CertificatePinner → patché
            ├── TrustManager → permissif
            ├── Conscrypt TrustManagerImpl → patché
            └── WebView onReceivedSslError → proceed
```

---

## Étape 1 — Installer Objection et Frida

```bash
# Méthode recommandée (isolation via pipx)
pip install --user pipx
pipx ensurepath
pipx install objection

# Ou via pip classique
pip install --upgrade objection frida frida-tools

# Vérifications
objection --version
frida --version
python -c "import frida; print(frida.__version__)"
```

> **Windows :** Si `objection` n'est pas reconnu, ajouter `%USERPROFILE%\AppData\Roaming\Python\Python3XX\Scripts` au PATH

---

## Étape 2 — Préparer frida-server sur l'Appareil

```bash
# Vérifier l'appareil
adb devices
# Résultat attendu : emulator-5554 device

# Identifier l'architecture CPU
adb shell getprop ro.product.cpu.abi
# ex: arm64-v8a, x86_64

# Télécharger depuis https://github.com/frida/frida/releases
# Fichier : frida-server-<version>-android-<arch>.xz

# Pousser et lancer
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"

# Redirection de ports (optionnel)
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043

# Vérification
frida-ps -Uai
```

> ⚠️ `frida --version` (PC) = version `frida-server` (Android) — correspondance obligatoire

---

## Étape 3 — Configurer le Proxy et Installer la CA

### Lancer le proxy sur le PC
```
Burp Suite  → Proxy → noter l'adresse/port (ex: 192.168.X.Y:8080)
mitmproxy   → mitmproxy -p 8080
```

### Configurer le proxy Wi-Fi sur l'appareil
```
Paramètres > Wi-Fi > Réseau actif > Options avancées
Proxy : Manuel
Adresse : [IP du PC]
Port : 8080
```

### Installer la CA sur l'appareil
```
Burp    → http://burp → Download CA Certificate
mitmproxy → http://mitm.it → Android → Installer
```
Installer comme **"Certificat CA utilisateur"**

> ℹ️ Le patch Objection neutralise la vérification des TrustManagers même si l'app ignore les CA utilisateur (Network Security Config)

---

## Étape 4 — Lancer l'App avec Objection

### Stratégie 1 — Spawn (recommandé — injection dès le démarrage)
```bash
objection -g com.example.app explore --startup-command "android sslpinning disable"
```

### Stratégie 2 — Attach (si le spawn fait crasher l'app)
```bash
# Ouvrir l'app sur le téléphone, puis :
objection -g com.example.app explore

# Dans la console Objection :
android sslpinning disable
```

### Résultat attendu dans la console
```
com.example.app on (Android: X.X) [usb] # android sslpinning disable
(agent) Registering job 1. Type: android-sslpinning-disable
(agent) [X] okhttp3.CertificatePinner.check()
(agent) [X] javax.net.ssl.X509TrustManager.checkServerTrusted()
(agent) [X] com.android.org.conscrypt.TrustManagerImpl ...
```

---

## Étape 5 — Commandes Utiles dans la Console Objection

```
# Aide sur le SSL pinning
help android sslpinning

# Rechercher des classes liées au pinning
android hooking search classes pin
android hooking search classes trust
android hooking search classes okhttp
android hooking search classes conscrypt

# Combinaison root + SSL bypass au démarrage
objection -g com.example.app explore \
  --startup-command "android root disable" \
  --startup-command "android sslpinning disable"
```

---

## Étape 6 — Validation

| Vérification | Résultat attendu |
|--------------|----------------|
| Console Objection | Messages confirmant les hooks installés |
| Proxy (Burp/mitmproxy) | Requêtes HTTPS de l'app visibles en clair |
| App | Plus d'erreurs de certificat |

**Générer du trafic :**
- Naviguer dans l'app (login, requêtes API)
- Vérifier dans Burp/mitmproxy que les URL + en-têtes sont visibles

---

## Comparaison Spawn vs Attach

| Critère | Spawn (`-f`) | Attach (`-n`) |
|---------|-------------|--------------|
| Injection | Dès le démarrage | Sur app déjà lancée |
| Pinning précoce | ✅ Bypass avant le check | ❌ Peut rater les checks précoces |
| Stabilité | Parfois instable | Plus stable |
| Recommandation | Premier essai | Si spawn crash |

---

## Objection vs Frida Pur pour SSL Bypass

| Aspect | Objection | Frida Pur |
|--------|-----------|-----------|
| Commande | `android sslpinning disable` | Script JS manuel |
| OkHttp | ✅ Patché automatiquement | Script `CertificatePinner.check` |
| TrustManager | ✅ Patché automatiquement | Script `X509TrustManager` |
| Conscrypt | ✅ Patché automatiquement | Script `TrustManagerImpl` |
| Pinning natif | ❌ Limité | ✅ `sslpin_bypass_native.js` |
| Facilité | ✅ Une commande | ❌ Scripts à écrire |

---

## Cas Avancé — Pinning Natif (Cronet/BoringSSL)

Si Objection ne suffit pas (app utilisant Cronet ou une lib native) :

```bash
# Tracer les symboles TLS natifs
frida-trace -U -i SSL_* -i X509_* com.example.app

# Combiner Objection + script Frida natif
frida -U -f com.example.app \
  -l sslpin_bypass_native.js \
  --no-pause
```

---

## Checklist de Fin de Lab

- [ ] `objection`, `frida`, `frida-server` installés et versions alignées
- [ ] Proxy opérationnel (Burp/mitmproxy) et CA installée sur le téléphone
- [ ] Proxy Wi-Fi configuré sur l'appareil
- [ ] Lancement Objection (spawn ou attach) avec `android sslpinning disable`
- [ ] Trafic HTTPS de l'app visible dans le proxy
- [ ] CA supprimée et `frida-server` arrêté après les tests

---

## Livrables

- [ ] Capture de `objection --version`, `frida --version`, `frida-ps -Uai`
- [ ] Commande exacte de lancement (spawn ou attach)
- [ ] Capture du proxy montrant une requête HTTPS (URL + en-têtes)
- [ ] Journal Objection avec les hooks confirmés

---

## Dépannage

| Problème | Solution |
|---------|---------|
| `unable to connect to remote frida-server` | Aligner versions + `adb shell ps \| grep frida` |
| App crash au spawn | Utiliser l'attach (ouvrir l'app puis `explore`) |
| Proxy ne voit rien | Vérifier config proxy Wi-Fi + CA installée |
| SSL pinning persistant | Relancer `android sslpinning disable` après chargement des classes réseau |
| Cronet/pinning natif | Script Frida natif `SSL_get_verify_result` complémentaire |
| Classes obfusquées | `android hooking search classes pin` + adapter les hooks |

---

## Ressources

| Ressource | URL |
|-----------|-----|
| Objection | https://github.com/sensepost/objection |
| Frida | https://frida.re/ |
| mitmproxy | https://mitmproxy.org/ |
| ADB Platform Tools | https://developer.android.com/tools/releases/platform-tools |

---

## Référence du Lab

- **Numéro du lab :** 16 (Sécurité Android)
- **Titre :** Inspection HTTPS Android — Désactivation du SSL Pinning avec Objection
- **Outil principal :** Objection
- **Proxy TLS :** Burp Suite / mitmproxy
- **Concepts clés :** SSL Pinning, `android sslpinning disable`, TrustManager, OkHttp, Conscrypt, proxy MITM
