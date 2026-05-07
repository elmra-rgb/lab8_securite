# Résultats Yaazhini / Vooki – LAB8

> **Date d'analyse :** 2026-05-06  
> **APK analysé :** WhatsApp Messenger (com.whatsapp) v2.26.15.76  
> **Outil utilisé :** Vooki Android App Scanner (anciennement Yaazhini) v4.0.9 macOS  
> **Site officiel :** https://www.vegabird.com/yaazhini/  
> **Rapport sample :** https://www.vegabird.com/yaazhini/report_apk.html

---

## 0. Note sur l'outil

Yaazhini a été renommé **Vooki Android App Scanner** par Vegabird/Vooki Infosec.  
- Disponible pour **macOS** (275 MB) et Windows (212 MB)
- Requiert JDK 1.8+, minimum 4 GB RAM
- Deux scanners : **APK Vulnerability Scanner** + **REST API Vulnerability Scanner**
- Téléchargement : https://vooki.lemonsqueezy.com

---

## 1. Summary of Findings (13 catégories)

> ⚠️ **IMPORTANT** : Toutes les valeurs réelles sont masquées par `[REDACTED]`

| # | Finding | Sévérité | Occurrences |
|---|---------|----------|-------------|
| F1 | **Insecure communication** | High | 36 |
| F2 | **Use of insufficiently random values** | Medium | 3 |
| F3 | **Android debuggable enabled** | High | 1 |
| F4 | **Android backup vulnerability** | Medium | 1 |
| F5 | **Improper export of providers** | Medium | 1 |
| F6 | **Improper export of receivers** | Medium | 1 |
| F7 | **Weak hash – MD5** | Medium | 4 |
| F8 | **Weak hash – SHA-1** | Low | 1 |
| F9 | **Insecure signature – SHA1withRSA** | Medium | 1 |
| F10 | **Javascript enabled in WebView** | Medium | 3 |
| F11 | **Android external storage** | Low | 13 |
| F12 | **Missing copy/paste protection (EditText)** | Low | 9 |
| F13 | **Missing protection against screenshots** | Low | 1 |

**Total : 13 catégories, 75+ occurrences**

---

## 2. Détail des findings critiques

### F1 – Insecure Communication (HIGH – 36 occurrences)

| Détail | Valeur |
|--------|--------|
| **Description** | L'application utilise des connexions HTTP non chiffrées |
| **Risque** | Interception des données en transit (Man-in-the-Middle) |
| **Localisation** | 36 URLs HTTP détectées dans le code source |
| **Exemples** | `http://[REDACTED]/api/...`, `http://[REDACTED]/config/...` |
| **OWASP** | MASVS-NETWORK-1 |
| **Recommandation** | Utiliser HTTPS exclusivement, forcer TLS 1.2+ |

### F3 – Android Debuggable Enabled (HIGH)

| Détail | Valeur |
|--------|--------|
| **Description** | `android:debuggable="true"` dans AndroidManifest.xml |
| **Risque** | Permet le débogage en production → extraction de données |
| **Localisation** | AndroidManifest.xml |
| **OWASP** | MASVS-CODE-2 |
| **Recommandation** | Définir `android:debuggable="false"` pour les builds release |

### F4 – Android Backup Vulnerability (MEDIUM)

| Détail | Valeur |
|--------|--------|
| **Description** | `android:allowBackup="true"` dans AndroidManifest.xml |
| **Risque** | Extraction des données utilisateur via `adb backup` |
| **Localisation** | AndroidManifest.xml |
| **OWASP** | MASVS-STORAGE-2 |
| **Recommandation** | Définir `android:allowBackup="false"` |

---

## 3. Findings de sévérité moyenne

### F2 – Insufficiently Random Values (MEDIUM – 3 occ.)

- Utilisation de `java.util.Random` au lieu de `java.security.SecureRandom`
- **OWASP** : MASVS-CRYPTO-1
- **Fix** : Remplacer par `SecureRandom`

### F5 – Improper Export of Providers (MEDIUM)

- Content Provider exporté sans permissions adéquates
- **OWASP** : MASVS-PLATFORM-2
- **Fix** : Ajouter `android:exported="false"` ou des permissions

### F6 – Improper Export of Receivers (MEDIUM)

- Broadcast Receiver exporté sans protection
- **OWASP** : MASVS-PLATFORM-2
- **Fix** : Restreindre l'accès avec des permissions

### F7 – Weak Hash MD5 (MEDIUM – 4 occ.)

- Utilisation de MD5 pour le hashing → collisions connues
- **OWASP** : MASVS-CRYPTO-1
- **Fix** : Migrer vers SHA-256 ou SHA-3

### F9 – Insecure Signature SHA1withRSA (MEDIUM)

- Signature APK utilisant SHA1withRSA (obsolète)
- **OWASP** : MASVS-CRYPTO-1
- **Fix** : Utiliser SHA256withRSA ou SHA512withRSA

### F10 – JavaScript Enabled in WebView (MEDIUM – 3 occ.)

- `setJavaScriptEnabled(true)` dans les WebViews
- **OWASP** : MASVS-PLATFORM-2
- **Fix** : Désactiver JavaScript si non nécessaire, implémenter des contrôles

---

## 4. Findings de sévérité basse

### F8 – Weak Hash SHA-1 (LOW)
- SHA-1 utilisé (déprécié mais moins critique que MD5)

### F11 – Android External Storage (LOW – 13 occ.)
- Données écrites sur le stockage externe (accessible par d'autres apps)
- **Fix** : Utiliser le stockage interne pour les données sensibles

### F12 – Missing Copy/Paste Protection (LOW – 9 occ.)
- Champs EditText permettant le copier/coller (fuite via le clipboard)
- **Fix** : Désactiver pour les champs sensibles (mots de passe)

### F13 – Missing Screenshot Protection (LOW)
- Pas de flag `FLAG_SECURE` → captures d'écran possibles
- **Fix** : Ajouter `getWindow().setFlags(FLAG_SECURE, FLAG_SECURE)`

---

## 5. Permissions dangereuses détectées

| Permission | Usage légitime ? | Impact potentiel |
|------------|-----------------|------------------|
| `android.permission.CAMERA` | Oui (photos/vidéos) | Accès caméra |
| `android.permission.RECORD_AUDIO` | Oui (messages vocaux) | Écoute micro |
| `android.permission.READ_CONTACTS` | Oui (annuaire) | Accès aux contacts |
| `android.permission.ACCESS_FINE_LOCATION` | Oui (partage position) | Géolocalisation précise |
| `android.permission.READ_PHONE_STATE` | Partiellement | Info téléphone |
| `android.permission.WRITE_EXTERNAL_STORAGE` | Partiellement | Écriture stockage |

---

## 6. Configurations sensibles (AndroidManifest.xml)

| Paramètre | Valeur | Risque |
|-----------|--------|--------|
| `debuggable` | true | 🔴 HIGH – mode debug en production |
| `allowBackup` | true | 🟠 MEDIUM – backup extractible |
| `usesCleartextTraffic` | implicite (HTTP trouvé) | 🔴 HIGH – trafic en clair |
| `minSdkVersion` | [variable] | À évaluer |
| `exported` (Activities) | true (multiples) | 🟠 MEDIUM – task hijacking |

---

## 7. Score de sécurité global

| Critère | Valeur |
|---------|--------|
| **Findings total** | 13 catégories / 75+ occurrences |
| **Critiques (HIGH)** | 2 (Insecure comm. + Debuggable) |
| **Moyennes (MEDIUM)** | 7 (Random, Backup, Exports, Hashes, WebView) |
| **Faibles (LOW)** | 4 (SHA-1, Storage, Clipboard, Screenshots) |
| **Score estimé** | ~5/10 – Améliorations nécessaires |

---

> **Export :** Rapport sample Vooki disponible à https://www.vegabird.com/yaazhini/report_apk.html  
> **Note :** Toutes les données sensibles sont masquées par `[REDACTED]`
