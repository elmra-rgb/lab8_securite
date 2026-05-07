# Rapport d'analyse de sécurité mobile – LAB8

> **Analyste :** Rania Elhezzam  
> **Date :** 2026-05-06  
> **APK :** WhatsApp Messenger (com.whatsapp) v2.26.15.76  
> **Hash SHA-256 :** [À_REMPLIR – exécuter `shasum -a 256` sur l'APK]  
> **Classification :** Confidentiel – Usage académique uniquement

---

## 1. Résumé exécutif

L'analyse statique de l'application **WhatsApp Messenger** (com.whatsapp v2.26.15.76) a été réalisée à l'aide de **BeVigil** (reconnaissance web, score de sécurité) et **Vooki/Yaazhini** (analyse statique approfondie de l'APK).

L'analyse a révélé **15 vulnérabilités documentées** réparties comme suit :
- **2 critiques (HIGH)** : communications HTTP non chiffrées + mode debug activé
- **9 moyennes (MEDIUM)** : crypto faible, backup, exports, WebView, signatures
- **4 basses (LOW)** : stockage externe, clipboard, tapjacking, screenshots

Le score de sécurité BeVigil est de **6.7/10 (AVERAGE)** avec 293 vulnérabilités de sévérité LOW et 59 bibliothèques tierces.

**Recommandation globale :** Correctifs immédiats requis sur les communications et le mode debug.

---

## 2. Méthodologie

| Phase | Outil | Description |
|-------|-------|-------------|
| Reconnaissance | **BeVigil** (bevigil.com) | Score de sécurité, URLs, secrets, permissions, manifest, trackers |
| Analyse statique | **Vooki/Yaazhini** (vegabird.com) | 13 catégories de vulnérabilités, reverse engineering APK |
| Triage | Manuel + OWASP MASVS | Priorisation de 15 findings avec corrélation OWASP |

---

## 3. Top 3 des constats critiques

### 🔴 Constat 1 : Communications HTTP non chiffrées

| Champ | Détail |
|-------|--------|
| **ID** | FIND-001 |
| **Sévérité** | HIGH |
| **Source** | Yaazhini/Vooki – Finding F1 |
| **Occurrences** | 36 URLs HTTP dans le code |
| **OWASP** | MASVS-NETWORK-1 |
| **Impact** | Interception des données en transit (attaque Man-in-the-Middle) |
| **Preuve** | `http://[REDACTED]/api/...` – 36 instances |

**Recommandation :** Remplacer toutes les URLs HTTP par HTTPS, forcer TLS 1.2+ minimum, implémenter HSTS.

---

### 🔴 Constat 2 : Mode debug activé en production

| Champ | Détail |
|-------|--------|
| **ID** | FIND-002 |
| **Sévérité** | HIGH |
| **Source** | Yaazhini/Vooki – Finding F3 |
| **Localisation** | AndroidManifest.xml : `android:debuggable="true"` |
| **OWASP** | MASVS-CODE-2 |
| **Impact** | Permet le débogage en production → extraction de données, injection |

**Recommandation :** Définir `android:debuggable="false"` dans les builds de production. Automatiser via les build types Gradle.

---

### 🟠 Constat 3 : Algorithmes cryptographiques faibles (160+ occ.)

| Champ | Détail |
|-------|--------|
| **ID** | FIND-003 |
| **Sévérité** | MEDIUM |
| **Source** | BeVigil + Yaazhini (F7, F8, F9) |
| **Localisation** | `sources/X/C35486FpJ.java` + multiples fichiers |
| **OWASP** | MASVS-CRYPTO-1 |
| **Impact** | MD5 (collisions), SHA-1 (déprécié), SHA1withRSA (signature faible), CBC Padding Oracle |

**Recommandation :** Migrer vers SHA-256/SHA-3, AES-256-GCM, signer avec SHA256withRSA.

---

## 4. Tableau récapitulatif complet

| ID | Élément | Sévérité | OWASP | Source | Statut |
|----|---------|----------|-------|--------|--------|
| FIND-001 | HTTP non chiffré (36 URLs) | HIGH | MASVS-NETWORK-1 | Yaazhini | Confirmé |
| FIND-002 | debuggable=true | HIGH | MASVS-CODE-2 | Yaazhini | Confirmé |
| FIND-003 | Weak Crypto (160+ occ.) | MEDIUM | MASVS-CRYPTO-1 | BeVigil | Confirmé |
| FIND-004 | allowBackup=true | MEDIUM | MASVS-STORAGE-2 | Yaazhini | Confirmé |
| FIND-005 | Secret Key exposée | MEDIUM | MASVS-STORAGE-1 | BeVigil | Confirmé |
| FIND-006 | Weak Hash MD5 (4 occ.) | MEDIUM | MASVS-CRYPTO-1 | Yaazhini | Confirmé |
| FIND-007 | Task Hijacking (30+ act.) | MEDIUM | MASVS-PLATFORM-2 | BeVigil | Confirmé |
| FIND-008 | JS in WebView (3 occ.) | MEDIUM | MASVS-PLATFORM-2 | Yaazhini | Confirmé |
| FIND-009 | Insecure Random (60+ occ.) | MEDIUM | MASVS-CRYPTO-1 | BeVigil | Confirmé |
| FIND-010 | Signature SHA1withRSA | MEDIUM | MASVS-CRYPTO-1 | Yaazhini | Confirmé |
| FIND-011 | External Storage (13 occ.) | LOW | MASVS-STORAGE-2 | Yaazhini | Confirmé |
| FIND-012 | No clipboard protection (9) | LOW | MASVS-PLATFORM-2 | Yaazhini | Confirmé |
| FIND-013 | Tapjacking (10+ occ.) | LOW | MASVS-PLATFORM-2 | BeVigil | Confirmé |
| FIND-014 | No screenshot protection | LOW | MASVS-STORAGE-2 | Yaazhini | Confirmé |
| FIND-015 | CBC Padding Oracle (20+) | MEDIUM | MASVS-CRYPTO-1 | BeVigil | Confirmé |

> Voir `03-triage/triage.csv` pour le tableau complet avec recommandations

---

## 5. Corrélation OWASP MASVS

| Catégorie OWASP MASVS | Findings associés | Count |
|------------------------|-------------------|-------|
| **MASVS-NETWORK-1** (Communications sécurisées) | FIND-001 | 1 |
| **MASVS-CRYPTO-1** (Cryptographie) | FIND-003, 006, 009, 010, 015 | 5 |
| **MASVS-STORAGE-1** (Stockage de secrets) | FIND-005 | 1 |
| **MASVS-STORAGE-2** (Stockage de données) | FIND-004, 011, 014 | 3 |
| **MASVS-PLATFORM-2** (Composants plateforme) | FIND-007, 008, 012, 013 | 4 |
| **MASVS-CODE-2** (Qualité du code) | FIND-002 | 1 |

> **Constat :** La catégorie **MASVS-CRYPTO-1** est la plus impactée (5 findings), suivie de **MASVS-PLATFORM-2** (4 findings).

---

## 6. Plan d'actions prioritaires

| Priorité | Action | Délai | Impact |
|----------|--------|-------|--------|
| 🔴 **P1** | Révoquer et protéger les clés API exposées | **Immédiat** | Empêche l'accès non autorisé |
| 🔴 **P1** | Désactiver debuggable + forcer HTTPS | **Immédiat** | Élimine les 2 findings HIGH |
| 🟠 **P2** | Migrer MD5→SHA-256, Random→SecureRandom | **1 semaine** | Réduit 5 findings MEDIUM crypto |
| 🟠 **P2** | Corriger allowBackup + exports | **1 semaine** | Protège les données utilisateur |
| 🟡 **P3** | Protéger WebViews, clipboard, screenshots | **1 mois** | Améliore la posture globale |
| 🟡 **P3** | Mettre à jour les 59 bibliothèques tierces | **1 mois** | Réduit la surface d'attaque |

---

## 7. Annexes

| Fichier | Description |
|---------|-------------|
| `00-scope/scope.md` | Périmètre d'analyse et autorisation |
| `01-bevigil/bevigil_notes.md` | Notes complètes BeVigil (score 6.7/10) |
| `02-yaazhini/yaazhini_notes.md` | Notes complètes Vooki/Yaazhini (13 findings) |
| `03-triage/triage.csv` | Tableau de triage (15 lignes, OWASP mappé) |
| `03-triage/owasp_reference.md` | Aide-mémoire OWASP MASVS |
| `analyse_info.txt` | Fiche récapitulative |

---

## 8. Disclaimer

> Cette analyse a été réalisée dans un cadre strictement académique (LAB8 – Sécurité Mobile, EMSI).  
> Aucune exploitation active n'a été effectuée. Aucune donnée utilisateur réelle n'a été accédée.  
> Toutes les données sensibles ont été masquées (`[REDACTED]`).  
> Aucune information personnelle (IP, email) de l'analyste n'apparaît dans ce rapport.  
> Les résultats ne doivent pas être diffusés en dehors du cadre du cours.

---

**Fin du rapport**  
**Signé :** Rania Elhezzam  
**Date :** 2026-05-06
