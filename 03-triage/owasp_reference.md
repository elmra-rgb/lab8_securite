# Référence rapide OWASP MASVS – LAB8

> Aide-mémoire pour mapper tes découvertes aux catégories OWASP MASVS

---

## Catégories MASVS

| Code | Catégorie | Description |
|------|-----------|-------------|
| **MASVS-STORAGE** | Stockage des données | Stockage sécurisé des données sensibles |
| **MASVS-CRYPTO** | Cryptographie | Utilisation correcte de la cryptographie |
| **MASVS-AUTH** | Authentification | Mécanismes d'authentification |
| **MASVS-NETWORK** | Communications réseau | Sécurité des communications |
| **MASVS-PLATFORM** | Interaction avec la plateforme | Utilisation sécurisée des APIs de la plateforme |
| **MASVS-CODE** | Qualité du code | Bonnes pratiques de développement |
| **MASVS-RESILIENCE** | Résilience | Protection contre le reverse engineering |
| **MASVS-PRIVACY** | Vie privée | Protection des données personnelles |

---

## Mappings fréquents (LAB8)

| Découverte typique | Référence MASVS |
|---------------------|-----------------|
| Clé API en dur dans le code | MASVS-STORAGE-1 |
| Mot de passe stocké en clair | MASVS-STORAGE-1 |
| allowBackup=true | MASVS-STORAGE-2 |
| Données en SharedPreferences non chiffré | MASVS-STORAGE-2 |
| HTTP au lieu de HTTPS | MASVS-NETWORK-1 |
| usesCleartextTraffic=true | MASVS-NETWORK-1 |
| Pas de certificate pinning | MASVS-NETWORK-2 |
| Certificat SSL ignoré | MASVS-NETWORK-2 |
| debuggable=true | MASVS-CODE-2 |
| Bibliothèque obsolète | MASVS-CODE-4 |
| Code obfusqué ou non | MASVS-RESILIENCE-1 |
| Permissions excessives | MASVS-PLATFORM-1 |
| Activity/Service exporté | MASVS-PLATFORM-2 |
| Intent non protégé | MASVS-PLATFORM-2 |
| Tracker tiers sans consentement | MASVS-PRIVACY-1 |

---

> 💡 **Astuce** : Dans ton triage.csv, utilise ces codes pour remplir la colonne "Référence OWASP"
