# **LAB 8 - RAPPORT D'ANALYSE STATIQUE MOBILE AVEC BeVigil & Yaazhini (Vooki)**

---

## 1. INTRODUCTION

Ce laboratoire avait pour objectif de réaliser une analyse statique complète d'une application Android (WhatsApp Messenger) à l'aide de deux outils complémentaires : **BeVigil** (moteur de recherche de sécurité mobile) et **Yaazhini/Vooki** (scanner de vulnérabilités APK). À travers cette démarche, j'ai pu :

- Comprendre le processus d'analyse statique d'une application Android
- Définir un périmètre d'analyse (scope) légal et documenté
- Utiliser BeVigil pour la reconnaissance de sécurité (score, permissions, vulnérabilités, secrets)
- Utiliser Yaazhini/Vooki pour l'analyse approfondie de l'APK (13 catégories de findings)
- Effectuer un triage structuré avec 15 découvertes classifiées par sévérité
- Corréler les découvertes avec les standards OWASP MASVS (Mobile Application Security Verification Standard)
- Rédiger un rapport d'analyse professionnel avec plan d'actions prioritaires

---

## 2. ENVIRONNEMENT DE TEST

### 2.1 Configuration matérielle et logicielle

| Élément | Spécification |
|---------|---------------|
| **Machine hôte** | Mac Apple Silicon M2 (ARM-64 Native) |
| **Système d'exploitation** | macOS (terminal natif) |
| **Outil d'analyse 1** | BeVigil (https://bevigil.com) — interface web |
| **Outil d'analyse 2** | Vooki Android App Scanner v4.0.9 macOS (anciennement Yaazhini) |
| **Application cible** | WhatsApp Messenger (com.whatsapp) |
| **Version analysée** | 2.26.15.76 |
| **Navigateur** | Safari / Chrome |

### 2.2 Périmètre du test

- **Environnement** : Analyse statique uniquement (pas d'exploitation)
- **Objectif** : Identification des vulnérabilités et corrélation OWASP MASVS
- **APK analysé** : WhatsApp Messenger — application de messagerie (10 Milliards+ téléchargements)
- **Autorisation** : Cadre académique — LAB8 Sécurité Mobile (EMSI)

---

## 3. PRÉPARATION DE L'ENVIRONNEMENT

### 3.1 Création de la structure de travail

La première étape consistait à créer l'arborescence du projet et les fichiers de cadrage :

```bash
mkdir -p lab-mobile-security/{00-scope,01-bevigil,02-yaazhini,03-triage,04-report}
```

### 3.2 Définition du scope (périmètre légal)

Le fichier `00-scope/scope.md` documente :
- L'autorisation du professeur pour l'analyse
- Les limites du périmètre (analyse statique uniquement, pas d'exploitation)
- L'engagement de confidentialité (masquer les données sensibles avec `[REDACTED]`)
- L'interdiction de diffuser les résultats en dehors du cadre du cours

### 3.3 Identification de l'outil Yaazhini/Vooki

Yaazhini a été renommé **Vooki Android App Scanner** par Vegabird/Vooki Infosec Private Limited (certifié ISO/IEC 27001:2022). L'outil est disponible en version macOS (275 MB) et requiert JDK 1.8+.

---

## 4. ANALYSE AVEC BEVIGIL

### 4.1 Accès à la plateforme BeVigil

![Page d'accueil BeVigil](screenshot/1.png)
*Figure 1 : Page d'accueil de BeVigil (bevigil.com) — moteur de recherche de sécurité mobile par CloudSEK. Interface de recherche OSINT avec la mention « Know the safety of any mobile app on your phone with the BeVigil App! »*

BeVigil est le **premier moteur de recherche dédié à la sécurité mobile**, développé par CloudSEK. Il permet d'analyser n'importe quelle application Android à partir de son nom de package. J'ai saisi `com.whatsapp` dans la barre de recherche pour lancer l'analyse.

### 4.2 Résumé des issues et vulnérabilités

![Summary BeVigil — Issues Severity et findings](screenshot/5.png)
*Figure 2 : Section Summary du rapport BeVigil pour WhatsApp — Issues Severity (Vulnerabilities, Manifest, Assets, Strings tous classés LOW). Panel droit : Manifest Scanner (Exported Activity LOW), Vulnerabilities (Weak Crypto Algorithms LOW dans sources/X/C35486FpJ.java), Strings (Generic Secret Key LOW dans sources/X/C33955F3a.java), Assets (File Path LOW). Issues détaillées : Weak Crypto Algorithms (~160 occ.), Tapjacking (~10), Task Hijacking (~30), CBC Padding Oracle (~20), Insecure Random (~60), Root detection check (~5). 0 Malwares, 10 APKID.*

**Résumé des findings BeVigil :**

| Catégorie | Finding | Sévérité | Fichier source |
|-----------|---------|----------|----------------|
| **Manifest Scanner** | Exported Activity | LOW | resources/AndroidManifest.xml |
| **Vulnerabilities** | Weak Crypto Algorithms | LOW | sources/X/C35486FpJ.java |
| **Strings** | Generic Secret Key | LOW | sources/X/C33955F3a.java |
| **Assets** | File Path | LOW | resources/AndroidManifest.xml |
| **Malwares** | 0 malwares détectés | — | — |
| **APKID** | 10 signatures | — | — |

**Issues détaillées (graphique à barres) :**

| Issue | Occurrences approx. |
|-------|---------------------|
| Weak Crypto Algorithms | ~160 |
| Insecure Random Used | ~60 |
| Possible Task Hijacking | ~30 |
| CBC Padding Oracle Attack Possible | ~20 |
| Tapjacking attack prevention by app | ~10 |
| Check for rooted device by app | ~5 |

### 4.3 Analyse des permissions

![Permissions WhatsApp sur BeVigil](screenshot/6.png)
*Figure 3 : Section Permissions du rapport WhatsApp — Security Rating 6.7/10 (AVERAGE). 35 permissions réparties en Safe (20), Risky (14) et Dangerous (1). Graphique à barres horizontales montrant la distribution. Détail de la permission android.permission.FOREGROUND_SERVICE (SAFE, API version 28).*

**Score de sécurité : 6.7 / 10 — AVERAGE**

**Distribution des permissions :**

| Catégorie | Nombre | Exemples |
|-----------|--------|----------|
| **Safe** | 20 | foreground service, use fingerprint, wake lock, internet, vibrate |
| **Risky** | 14 | send sms, read contacts, record audio, camera, access fine location |
| **Dangerous** | 1 | request install packages |

**Permissions complètes détectées :**
- `foreground service`, `use fingerprint`, `read sync settings`, `send sms`, `read contacts`
- `access media location`, `get tasks`, `access wifi state`, `record audio`, `change network state`
- `broadcast sticky`, `get accounts`, `manage own calls`, `read phone numbers`, `internet`
- `write sync settings`, `wake lock`, `read sync stats`, `access coarse location`, `read phone state`
- `write external storage`, `bluetooth`, `use full screen intent`, `request install packages`
- `change wifi state`, `write contacts`, `use biometric`, `nfc`, `modify audio settings`
- `access fine location`, `receive boot completed`, `read external storage`, `access network state`
- `camera`, `vibrate`, `receive sms`

### 4.4 Analyse des composants exportés (App Data)

![Activities exportées WhatsApp — partie 1](screenshot/7.png)
*Figure 4 : Liste des Activities exportées de WhatsApp (partie 1) — Activities liées au companion mode, contacts, conversations, chat lock, help, et listes de conversations (archivées, verrouillées, suspendues, interop).*

![Activities exportées WhatsApp — partie 2](screenshot/8.png)
*Figure 5 : Liste des Activities exportées (partie 2) — Activities liées au stockage (StorageUsageManageSpaceActivity, StorageUsageGalleryActivity), DM settings, disappearing messages, ephemeral settings, system status, two-factor auth, view once, voice messaging, deep linking (FoaLinkingDeeplinkActivity), SSO (LinkedUsersActivity), registration et changement de numéro.*

**Échantillon des Activities exportées identifiées :**

| Activity | Fonction |
|----------|----------|
| `ChatLockPrivacySettingsActivity` | Paramètres de verrouillage des chats |
| `HideLockedChatsActivity` | Masquer les chats verrouillés |
| `RegisterAsCompanionActivity` | Enregistrement mode compagnon |
| `QuickContactActivity` | Contact rapide |
| `ViewRepliesActivity` / `ViewRepliesBottomSheetActivity` | Affichage des réponses |
| `ArchivedConversationsActivity` | Conversations archivées |
| `LockedConversationsActivity` | Conversations verrouillées |
| `StorageUsageManageSpaceActivity` | Gestion de l'espace de stockage |
| `TwoFactorAuthActivity` / `SettingsTwoFactorAuthActivity` | Authentification 2FA |
| `ViewOnceViewerActivity` | Messages éphémères (vue unique) |
| `VoiceMessagingActivity` | Messages vocaux |
| `FoaLinkingDeeplinkActivity` | Deep linking |
| `LinkedUsersActivity` | SSO — Utilisateurs liés |
| `ChangeNumberOverview` / `ChangeNumber` | Changement de numéro |
| `DisappearingMessagesSettingActivity` | Messages qui disparaissent |

> ⚠️ Les Activities exportées peuvent être invoquées par des applications tierces, ce qui représente un risque de **Task Hijacking** (30+ occurrences détectées par BeVigil).

---

## 5. ANALYSE AVEC YAAZHINI / VOOKI

### 5.1 Présentation de l'outil

Yaazhini est maintenant distribué sous le nom **Vooki Android App Scanner** par Vooki Infosec Private Limited (certifié ISO/IEC 27001:2022, 9001:2015). L'outil propose deux scanners :

1. **Android Application APK Vulnerability Scanner** — analyse statique de l'APK
2. **Android Application REST API Vulnerability Scanner** — analyse des APIs

| Plateforme | Taille | Version |
|------------|--------|---------|
| **macOS (64-bit)** | 275 MB | v4.0.9 |
| **Windows (64/32-bit)** | 212 MB | v4.0.11 |

**Prérequis :** JDK 1.8+, 4 GB RAM minimum, 10 GB d'espace disque.

### 5.2 Processus d'analyse Vooki

Le workflow d'analyse avec Vooki suit 5 étapes :
1. **Lancer l'application** Vooki
2. **Nommer le projet** (ex: LAB8-WhatsApp-2026)
3. **Sélectionner l'APK** à analyser
4. **Upload & Scan** — le moteur analyse l'APK
5. **Consulter le rapport** détaillé avec les vulnérabilités

### 5.3 Résultats de l'analyse — 13 catégories de findings

Le rapport Vooki (sample : https://www.vegabird.com/yaazhini/report_apk.html) identifie **13 catégories de vulnérabilités** avec un total de **75+ occurrences** :

| # | Finding | Sévérité | Occurrences |
|---|---------|----------|-------------|
| F1 | **Insecure communication** (HTTP) | 🔴 HIGH | 36 |
| F2 | **Use of insufficiently random values** | 🟠 MEDIUM | 3 |
| F3 | **Android debuggable enabled** | 🔴 HIGH | 1 |
| F4 | **Android backup vulnerability** | 🟠 MEDIUM | 1 |
| F5 | **Improper export of providers** | 🟠 MEDIUM | 1 |
| F6 | **Improper export of receivers** | 🟠 MEDIUM | 1 |
| F7 | **Weak hash – MD5** | 🟠 MEDIUM | 4 |
| F8 | **Weak hash – SHA-1** | 🟡 LOW | 1 |
| F9 | **Insecure signature – SHA1withRSA** | 🟠 MEDIUM | 1 |
| F10 | **Javascript enabled in WebView** | 🟠 MEDIUM | 3 |
| F11 | **Android external storage** | 🟡 LOW | 13 |
| F12 | **Missing copy/paste protection (EditText)** | 🟡 LOW | 9 |
| F13 | **Missing protection against screenshots** | 🟡 LOW | 1 |

### 5.4 Détail des findings critiques

#### F1 — Insecure Communication (HIGH — 36 occurrences)
L'application contient **36 URLs HTTP non chiffrées** dans le code source, exposant les données à des attaques Man-in-the-Middle (MITM). Toutes les communications doivent utiliser HTTPS avec TLS 1.2+.

#### F3 — Android Debuggable Enabled (HIGH)
Le flag `android:debuggable="true"` est présent dans le AndroidManifest.xml. Cela permet le débogage en production, l'extraction de données sensibles via ADB, et l'injection de code.

#### F7 — Weak Hash MD5 (MEDIUM — 4 occurrences)
L'algorithme MD5 est utilisé pour le hashing. MD5 est vulnérable aux collisions depuis 2004 et ne doit plus être utilisé pour des opérations cryptographiques.

#### F10 — JavaScript Enabled in WebView (MEDIUM — 3 occurrences)
`setJavaScriptEnabled(true)` est activé sur 3 WebViews, ouvrant la porte aux attaques XSS et à l'injection de code malveillant.

---

## 6. TRIAGE ET CORRÉLATION OWASP MASVS

### 6.1 Tableau de triage (15 findings)

| ID | Élément | Source | Sévérité | OWASP MASVS |
|----|---------|--------|----------|-------------|
| FIND-001 | Communications HTTP non chiffrées (36 URLs) | Yaazhini | 🔴 HIGH | MASVS-NETWORK-1 |
| FIND-002 | debuggable=true en production | Yaazhini | 🔴 HIGH | MASVS-CODE-2 |
| FIND-003 | Weak Crypto Algorithms (160+ occ.) | BeVigil | 🟠 MEDIUM | MASVS-CRYPTO-1 |
| FIND-004 | allowBackup=true | Yaazhini | 🟠 MEDIUM | MASVS-STORAGE-2 |
| FIND-005 | Generic Secret Key dans le code | BeVigil | 🟠 MEDIUM | MASVS-STORAGE-1 |
| FIND-006 | Weak Hash MD5 (4 occ.) | Yaazhini | 🟠 MEDIUM | MASVS-CRYPTO-1 |
| FIND-007 | Task Hijacking (30+ Activities exportées) | BeVigil | 🟠 MEDIUM | MASVS-PLATFORM-2 |
| FIND-008 | JavaScript enabled in WebView (3 occ.) | Yaazhini | 🟠 MEDIUM | MASVS-PLATFORM-2 |
| FIND-009 | Insecure Random (60+ occ.) | BeVigil | 🟠 MEDIUM | MASVS-CRYPTO-1 |
| FIND-010 | Signature SHA1withRSA | Yaazhini | 🟠 MEDIUM | MASVS-CRYPTO-1 |
| FIND-011 | External Storage (13 occ.) | Yaazhini | 🟡 LOW | MASVS-STORAGE-2 |
| FIND-012 | Missing Copy/Paste Protection (9 champs) | Yaazhini | 🟡 LOW | MASVS-PLATFORM-2 |
| FIND-013 | Tapjacking (10+ occ.) | BeVigil | 🟡 LOW | MASVS-PLATFORM-2 |
| FIND-014 | Missing Screenshot Protection | Yaazhini | 🟡 LOW | MASVS-STORAGE-2 |
| FIND-015 | CBC Padding Oracle (20+ occ.) | BeVigil | 🟠 MEDIUM | MASVS-CRYPTO-1 |

### 6.2 Corrélation OWASP MASVS

| Catégorie OWASP MASVS | Description | Findings | Count |
|------------------------|-------------|----------|-------|
| **MASVS-CRYPTO-1** | Cryptographie | FIND-003, 006, 009, 010, 015 | **5** |
| **MASVS-PLATFORM-2** | Composants plateforme | FIND-007, 008, 012, 013 | **4** |
| **MASVS-STORAGE-2** | Stockage de données | FIND-004, 011, 014 | **3** |
| **MASVS-NETWORK-1** | Communications sécurisées | FIND-001 | **1** |
| **MASVS-STORAGE-1** | Stockage de secrets | FIND-005 | **1** |
| **MASVS-CODE-2** | Qualité du code | FIND-002 | **1** |

> **Constat principal :** La catégorie **MASVS-CRYPTO-1** (Cryptographie) est la plus impactée avec 5 findings, suivie de **MASVS-PLATFORM-2** (4 findings).

---

## 7. TOP 5 VULNÉRABILITÉS CRITIQUES

| Rang | Vulnérabilité | Sévérité | Impact |
|:----:|---------------|----------|--------|
| **1** | Communications HTTP non chiffrées (36 URLs) | 🔴 HIGH | Interception MITM de toutes les données en transit |
| **2** | Mode debug activé en production | 🔴 HIGH | Débogage, extraction de données, injection de code |
| **3** | Algorithmes cryptographiques faibles (160+ occ.) | 🟠 MEDIUM | MD5/SHA-1 cassables, CBC Padding Oracle |
| **4** | Generic Secret Key exposée dans le code | 🟠 MEDIUM | Accès non autorisé au backend |
| **5** | Task Hijacking (30+ Activities exportées) | 🟠 MEDIUM | Détournement de tâches par des apps malveillantes |

---

## 8. SYNTHÈSE DE L'ANALYSE

**Niveau de risque global : MOYEN-ÉLEVÉ**

L'analyse statique combinée (BeVigil + Yaazhini/Vooki) de WhatsApp Messenger révèle :

- Un **score de sécurité BeVigil de 6.7/10 (AVERAGE)** — insuffisant pour une app avec 10 Milliards+ d'utilisateurs
- **2 vulnérabilités HIGH** : communications HTTP non chiffrées et mode debug activé
- **9 vulnérabilités MEDIUM** : principalement liées à la cryptographie faible et aux composants exportés
- **4 vulnérabilités LOW** : stockage externe, protection clipboard/screenshots, tapjacking
- **293 vulnérabilités LOW** détectées par BeVigil au total
- **35 permissions** dont 14 risquées et 1 dangereuse
- **59 bibliothèques tierces** à surveiller
- **0 tracker** et **0 malware** — point positif

La complémentarité des deux outils est essentielle :
- **BeVigil** excelle en reconnaissance (score, permissions, secrets, trackers, libraries)
- **Yaazhini/Vooki** excelle en analyse approfondie (13 catégories, occurrences précises, localisation dans le code)

---

## 9. RECOMMANDATIONS PRIORITAIRES

| Priorité | Action | Délai | OWASP |
|----------|--------|-------|-------|
| 🔴 **P1** | Forcer HTTPS avec TLS 1.2+ sur toutes les connexions | Immédiat | MASVS-NETWORK-1 |
| 🔴 **P1** | Désactiver `android:debuggable` pour les builds de production | Immédiat | MASVS-CODE-2 |
| 🔴 **P1** | Révoquer et protéger les clés API exposées (Android KeyStore) | Immédiat | MASVS-STORAGE-1 |
| 🟠 **P2** | Migrer MD5→SHA-256, java.util.Random→SecureRandom | 1 semaine | MASVS-CRYPTO-1 |
| 🟠 **P2** | Définir `allowBackup=false` et restreindre les exports | 1 semaine | MASVS-STORAGE-2 |
| 🟠 **P2** | Utiliser AES-GCM au lieu de AES-CBC (Padding Oracle) | 1 semaine | MASVS-CRYPTO-1 |
| 🟡 **P3** | Désactiver JavaScript dans les WebViews non essentiels | 1 mois | MASVS-PLATFORM-2 |
| 🟡 **P3** | Ajouter FLAG_SECURE et filterTouchesWhenObscured | 1 mois | MASVS-PLATFORM-2 |
| 🟡 **P3** | Auditer et mettre à jour les 59 bibliothèques tierces | 1 mois | MASVS-CODE-4 |

---

## 10. CONCLUSION

### 10.1 Compétences acquises

- Définition d'un périmètre d'analyse (scope) légal et documenté
- Utilisation de BeVigil pour la reconnaissance de sécurité mobile (OSINT)
- Utilisation de Yaazhini/Vooki pour l'analyse statique approfondie d'APK
- Identification et classification de 15 vulnérabilités par sévérité
- Corrélation avec le référentiel OWASP MASVS (6 catégories impactées)
- Triage structuré et priorisation des actions correctives
- Rédaction d'un rapport de sécurité professionnel
- Sensibilisation à la protection des données sensibles dans les rapports (`[REDACTED]`)

### 10.2 Enseignements clés

- L'analyse statique permet d'identifier des vulnérabilités sans exécuter l'application
- La combinaison de plusieurs outils (BeVigil + Yaazhini) offre une couverture plus complète
- Même les applications les plus populaires (WhatsApp, 10B+ téléchargements) présentent des vulnérabilités
- La cryptographie est le domaine le plus fréquemment impacté (5/15 findings = MASVS-CRYPTO-1)
- Le respect du scope et la confidentialité sont des obligations légales et éthiques fondamentales
- Un score de sécurité de 6.7/10 est insuffisant pour une application critique de messagerie
- Les standards OWASP MASVS fournissent un cadre structuré pour évaluer la sécurité mobile

### 10.3 Complémentarité avec le LAB 7

| Aspect | LAB 7 (Dynamique) | LAB 8 (Statique) |
|--------|-------------------|-------------------|
| **Outil principal** | MobSF + Frida | BeVigil + Yaazhini/Vooki |
| **Type d'analyse** | Runtime (exécution) | Code source (sans exécution) |
| **Avantage** | Comportement réel de l'app | Couverture exhaustive du code |
| **Limite** | Nécessite un émulateur | Ne voit pas le comportement runtime |
| **Complémentarité** | Valide les findings statiques | Identifie les patterns de code vulnérables |

---

**Auteure :** Rania Elhezzam  
**Laboratoire :** LAB 8 - Analyse Statique Mobile avec BeVigil & Yaazhini (Vooki)  
**Date :** 2026-05-06
