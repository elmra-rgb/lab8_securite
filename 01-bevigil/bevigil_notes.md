# Résultats BeVigil – LAB8

> **Date d'analyse :** 2026-05-06  
> **APK analysé :** WhatsApp Messenger (com.whatsapp) v2.26.15.76  
> **URL du rapport :** https://bevigil.com/report/com.whatsapp  
> **Security Rating :** 6.7 / 10 – **AVERAGE**

---

## 1. Résumé du rapport BeVigil

| Métrique | Valeur |
|----------|--------|
| **Security Rating** | 6.7 / 10 (AVERAGE) |
| **Vulnérabilités totales** | 293 (toutes LOW) |
| **Trackers détectés** | 0 |
| **Third Party Libraries** | 59 |
| **Malwares** | 0 |
| **APKID signatures** | 10 |

---

## 2. Issues de sévérité identifiées

Le graphique "Issues Severity" montre que toutes les catégories (Vulnerabilities, Manifest, Assets, Strings) sont classées **LOW**.

### Détail des issues (graphique Issues) :

| Issue | Occurrences (approx.) |
|-------|----------------------|
| Weak Crypto Algorithms | ~160 |
| Tapjacking attack prevention by app | ~10 |
| Possible Task Hijacking | ~30 |
| CBC Padding Oracle Attack Possible | ~20 |
| Insecure Random Used | ~60 |
| Check for rooted device by app | ~5 |

---

## 3. Manifest Scanner

| Constat | Sévérité | Fichier |
|---------|----------|---------|
| Exported Activity | LOW | `resources/AndroidManifest.xml` |
| File Path | LOW | `resources/AndroidManifest.xml` |

### Activities exportées identifiées (échantillon) :

- `com.whatsapp.storage.StorageUsageManageSpaceActivity`
- `com.whatsapp.storage.StorageUsageGalleryActivity`
- `com.whatsapp.dmsetting.ChangeDMSettingActivity`
- `com.whatsapp.dmsetting.DisappearingMessagesSettingActivity`
- `com.whatsapp.dmsetting.ephemeral.ChangeEphemeralSettingActivity`
- `com.whatsapp.systemstatus.ui.SystemStatusActivity`
- `com.whatsapp.twofactor.ui.SettingsTwoFactorAuthActivity`
- `com.whatsapp.twofactor.ui.TwoFactorAuthActivity`
- `com.whatsapp.twofactor.ui.AddEmailActivity`
- `com.whatsapp.viewonce.ui.messaging.ViewOnceViewerActivity`
- `com.whatsapp.voicemessaging.productinfra.VoiceMessagingActivity`
- `com.whatsapp.waffle.foalinking.ui.FoaLinkingDeeplinkActivity`
- `com.whatsapp.waffle.sso.ui.LinkedUsersActivity`
- `com.whatsapp.registration.app.phonenumberentry.ChangeNumberNotifyContacts`
- `com.whatsapp.registration.app.ChangeNumberOverview`
- `com.whatsapp.registration.app.NotifyContactsSelector`
- `com.whatsapp.registration.app.phonenumberentry.ChangeNumber`
- `com.whatsapp.registration.app.VerifyTwoFactorAuth`
- `com.whatsapp.registration.app.EULA`
- `com.whatsapp.registration.app.flashcall.PrimaryFlashCallEducationScreen`
- `com.whatsapp.registration.app.directmigration.RequestPermissionFromSisterAppActivity`

> ⚠️ Les Activities exportées peuvent être appelées par d'autres apps → risque de **Task Hijacking**

---

## 4. Vulnérabilités détectées

| Vulnérabilité | Sévérité | Fichier source |
|---------------|----------|----------------|
| Weak Crypto Algorithms | LOW | `sources/X/C35486FpJ.java` |

> Note : BeVigil indique l'utilisation d'algorithmes cryptographiques faibles dans le code source.

---

## 5. Strings (Secrets)

| Type | Sévérité | Fichier source |
|------|----------|----------------|
| Generic Secret Key | LOW | `sources/X/C33955F3a.java` |

> ⚠️ Clé secrète générique détectée dans le code source. Valeur : `[REDACTED]`

---

## 6. Assets

| Constat | Sévérité | Fichier |
|---------|----------|---------|
| File Path exposé | LOW | `resources/AndroidManifest.xml` |

---

## 7. Informations de contact

| Champ | Valeur |
|-------|--------|
| Website | http://www.whatsapp.com/ |
| Email | android@support.whatsapp.com |

> ⚠️ Le site web utilise **HTTP** (non sécurisé) au lieu de HTTPS dans les métadonnées du manifest.

---

## 8. Catégories analysées (sidebar BeVigil)

| Section | Accès | Statut |
|---------|-------|--------|
| Summary | ✅ Libre | Analysé |
| Vulnerabilities | 🔒 Login requis | Données partielles via summary |
| Strings | 🔒 Login requis | Données partielles via summary |
| Manifest Scanner | 🔒 Login requis | Données partielles via summary |
| Assets | 🔒 Login requis | Données partielles via summary |
| APKID | 🔒 Login requis | Non accessible |
| Malware | 🔒 Login requis | 0 malware (visible dans summary) |
| Permissions | ✅ Libre | Analysé |
| App Data | ✅ Libre | Analysé |
| Trackers | 🔒 Login requis | 0 tracker (visible dans summary) |
| Third Party Libraries | 🔒 Login requis | 59 libs (visible dans summary) |

---

## 9. Points d'attention prioritaires

- 🔴 **Weak Crypto Algorithms** (160+ occurrences) → utilisation d'algorithmes faibles
- 🟠 **Insecure Random** (60+ occurrences) → générateur aléatoire non sécurisé
- 🟠 **Possible Task Hijacking** (30+ occurrences) → Activities exportées vulnérables
- 🟡 **CBC Padding Oracle** (20+ occurrences) → attaque cryptographique possible
- 🟡 **Generic Secret Key** dans le code source
- 🟡 **Tapjacking** (10+ occurrences) → overlay attack possible

---

> **Note :** Toutes les clés API et données sensibles sont remplacées par `[REDACTED]`  
> **Capture d'écran :** Sauvegardée dans ce dossier (si applicable)
