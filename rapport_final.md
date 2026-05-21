# Rapport d'audit de sécurité - Application Android

## Informations générales
- **Application** : InsecureBankv2
- **Package** : com.android.insecurebankv2
- **Version** : 1.0
- **Date d'audit** : 2026-05-21
- **Auditeur** : El Ouarzazi Aya
- **Environnement** : Émulateur Android API 30 / Drozer v3.1.0

---

## Résumé exécutif

L'audit de sécurité de l'application InsecureBankv2 a permis d'identifier **8 vulnérabilités** dont 4 de sévérité critique. L'application expose sans protection l'ensemble de ses activités sensibles (transfert, changement de mot de passe, relevé de compte), permettant à une application malveillante de contourner totalement le mécanisme d'authentification. Le Content Provider de suivi des utilisateurs est accessible en lecture et en écriture sans aucune permission. Par ailleurs, l'application est compilée avec les flags `debuggable=true` et `allowBackup=true`, ce qui aggrave significativement la surface d'attaque.

---

## Méthodologie

- Analyse statique du manifeste Android via Drozer (`app.package.manifest`)
- Cartographie des composants exposés (activités, services, receivers, providers)
- Vérification des permissions et protections en place
- Analyse des risques potentiels pour chaque composant
- Mapping des vulnérabilités selon le standard OWASP MASVS

---

## Découvertes principales

### 🔴 V1 — Activités sensibles exportées sans permission
Les activités `PostLogin`, `DoTransfer`, `ViewStatement` et `ChangePassword` sont toutes déclarées `exported="true"` dans le manifeste sans aucune permission associée. Un attaquant peut les lancer directement via un intent, contournant l'écran de login.

**Preuve (manifeste) :**
```xml
<activity name="com.android.insecurebankv2.DoTransfer" exported="true">
```

### 🔴 V2 — Content Provider sans protection
`TrackUserContentProvider` est exporté avec `Read Permission: null` et `Write Permission: null`. Toute application installée sur l'appareil peut lire ou modifier les données de suivi des utilisateurs.

### 🔴 V3 — Application en mode debug (`debuggable=true`)
L'attribut `debuggable="true"` dans le manifeste permet à un attaquant disposant d'un accès ADB d'attacher un débogueur au processus, d'inspecter la mémoire vive, d'extraire des tokens ou des mots de passe en clair.

### 🟠 V4 — Backup non restreint (`allowBackup=true`)
L'attribut `allowBackup="true"` permet d'extraire l'intégralité des données de l'application via la commande `adb backup` sans nécessiter de droits root.

### 🟠 V5 — Broadcast Receiver sans permission
`MyBroadCastReceiver` est exporté et écoute l'action `theBroadcast` sans aucune permission. N'importe quelle application peut envoyer un broadcast malveillant pour déclencher des actions (envoi de SMS, etc.).

---

## Recommandations prioritaires

1. **Définir `exported="false"`** sur toutes les activités internes (PostLogin, DoTransfer, ViewStatement, ChangePassword)
2. **Ajouter une permission de signature** sur le Content Provider (`android:permission` de niveau `signature`)
3. **Supprimer `debuggable=true`** du manifeste pour les builds de production
4. **Définir `allowBackup="false"`** pour empêcher l'extraction des données
5. **Ajouter une permission** sur `MyBroadCastReceiver` et valider le contenu des intents reçus

---

## Annexes

- Annexe A : Tableau de triage complet → voir `triage.csv`
- Annexe B : Captures d'écran des preuves (à joindre manuellement)
- Annexe C : Mapping OWASP MASVS → voir section ci-dessous

---

## Annexe C — Mapping OWASP MASVS

| ID | Vulnérabilité | Référence MASVS | Description |
|----|--------------|-----------------|-------------|
| V1 | Activités exportées sans protection | MSTG-PLATFORM-1 | L'application ne doit exposer que les composants nécessaires |
| V2 | Content Provider sans permission | MSTG-STORAGE-2 | Les données sensibles doivent être protégées par des permissions adéquates |
| V3 | debuggable=true | MSTG-CODE-2 | L'application ne doit pas être en mode debug en production |
| V4 | allowBackup=true | MSTG-STORAGE-8 | Les sauvegardes doivent être désactivées pour les apps sensibles |
| V5 | Receiver sans permission | MSTG-PLATFORM-3 | L'application doit valider les intents reçus |
| V6 | targetSdkVersion obsolète | MSTG-CODE-1 | L'application doit cibler une API récente pour bénéficier des protections modernes |

