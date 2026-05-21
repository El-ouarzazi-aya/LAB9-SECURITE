# LAB9-SECURITE
#  Audit de sécurité Android — InsecureBankv2 avec Drozer

> Lab de sécurité mobile réalisé dans un cadre défensif et autorisé.  
> Analyse de la surface d'attaque d'une application Android bancaire vulnérable.

---

##  Environnement

| Composant | Version |
|-----------|---------|
| OS | Windows |
| Android Emulator | API 30 (x86_64) |
| ADB | 1.0.41 |
| Drozer | v3.1.0 |
| Application cible | InsecureBankv2 v1.0 |

---
## Prérequis
<img width="397" height="116" alt="adb" src="https://github.com/user-attachments/assets/d012b04c-2c44-46f3-ae83-2496c6b2f3b3" />
<img width="946" height="476" alt="drozer" src="https://github.com/user-attachments/assets/9b525415-2884-4e90-a3ec-27564d015510" />

##  Étapes réalisées

### Étape 1 — Configuration de l'environnement

- Lancement de l'émulateur Android (API 30)
- Installation de l'agent Drozer sur l'émulateur
- Installation de l'application InsecureBankv2
- Configuration du port forwarding ADB

```bash
adb -s emulator-5556 install InsecureBankv2.apk
adb -s emulator-5556 install drozer-agent.apk
adb -s emulator-5556 forward tcp:31415 tcp:31415
```

<img width="389" height="73" alt="installation-apk" src="https://github.com/user-attachments/assets/a4fb0e0c-e671-4b7d-9ce3-827f1fadc512" />
<img width="425" height="46" alt="port-forwarding" src="https://github.com/user-attachments/assets/aed0436b-a368-471c-bef1-182c570a998f" />


---

### Étape 2 — Connexion et validation du canal Drozer

- Activation du serveur embarqué dans l'app Drozer Agent
- Connexion de la console Drozer depuis le PC hôte

```bash
drozer console connect
```
<img width="185" height="380" alt="activation-drozer" src="https://github.com/user-attachments/assets/ced85ea4-a410-4c5c-811a-be5c6f56de48" />
<img width="442" height="230" alt="console-drozer" src="https://github.com/user-attachments/assets/3723af1a-fcfe-4052-9926-3e5664e6a8a4" />


---

### Étape 3 — Cartographie des composants exposés

Identification de tous les composants Android exportés de l'application.

```
dz> run app.package.list -f insecurebank
dz> run app.package.info -a com.android.insecurebankv2
dz> run app.activity.info -a com.android.insecurebankv2
dz> run app.service.info -a com.android.insecurebankv2
dz> run app.broadcast.info -a com.android.insecurebankv2
dz> run app.provider.info -a com.android.insecurebankv2
```
<img width="626" height="466" alt="step7" src="https://github.com/user-attachments/assets/b3aae1df-b328-47ae-91f9-ce5177f253c0" />
<img width="413" height="358" alt="step8" src="https://github.com/user-attachments/assets/0935ccd3-83bb-4891-ad46-13b4981a6da0" />


#### Résultats — Tableau récapitulatif

| Type | Nom | Exporté | Protection |
|------|-----|---------|------------|
| Activity | LoginActivity | ✅ Oui | ❌ Aucune |
| Activity | PostLogin | ✅ Oui | ❌ Aucune |
| Activity | DoTransfer | ✅ Oui | ❌ Aucune |
| Activity | ViewStatement | ✅ Oui | ❌ Aucune |
| Activity | ChangePassword | ✅ Oui | ❌ Aucune |
| Service | — | ❌ Non exporté | ✅ OK |
| Receiver | MyBroadCastReceiver | ✅ Oui | ❌ Aucune |
| Provider | TrackUserContentProvider | ✅ Oui | ❌ Aucune (R/W null) |

---

### Étape 4 — Vérification des protections

Analyse du manifeste Android et des intent-filters.

```
dz> run app.package.manifest com.android.insecurebankv2
dz> run app.activity.info -a com.android.insecurebankv2 -i
dz> run scanner.provider.finduris -a com.android.insecurebankv2
dz> run app.provider.info -a com.android.insecurebankv2
```

#### Observations clés du manifeste

| Attribut | Valeur | Risque |
|----------|--------|--------|
| `debuggable` | `true` | 🔴 Accès mémoire via ADB |
| `allowBackup` | `true` | 🟠 Extraction données |
| `targetSdkVersion` | `22` | 🟠 Protections modernes absentes |
| `exported` (activités sensibles) | `true` sans permission | 🔴 Bypass authentification |

---

### Étape 5 — Analyse des risques

#### Tableau de triage

| ID | Composant | Vulnérabilité | Sévérité | Impact |
|----|-----------|--------------|----------|--------|
| V1 | PostLogin | Exportée sans permission | 🔴 Critique | Contournement authentification |
| V2 | DoTransfer | Exportée sans permission | 🔴 Critique | Virement non autorisé |
| V3 | ChangePassword | Exportée sans permission | 🔴 Critique | Modification mot de passe |
| V4 | TrackUserContentProvider | R/W null | 🔴 Critique | Fuite données utilisateurs |
| V5 | App entière | debuggable=true | 🟠 Élevée | Accès mémoire/debug |
| V6 | ViewStatement | Exportée sans permission | 🟠 Élevée | Fuite données bancaires |
| V7 | MyBroadCastReceiver | Sans permission | 🟠 Élevée | Déclenchement SMS non autorisé |
| V8 | App entière | allowBackup=true | 🟡 Moyenne | Extraction données ADB |

---

### Étape 6 — Collecte de preuves & livrables

```
/livrables/
  - rapport_final.md     ← Rapport d'audit complet
  - triage.csv           ← Tableau de priorisation des vulnérabilités
  - checklist_fin.md     ← Checklist de conformité de l'audit
  - README.md           
```


---

##  Remédiations recommandées

### 1. Désactiver les activités exportées inutilement
```xml
<!-- Avant -->
<activity name="com.android.insecurebankv2.DoTransfer" exported="true" />

<!-- Après -->
<activity name="com.android.insecurebankv2.DoTransfer" android:exported="false" />
```

### 2. Protéger le Content Provider
```xml
<provider
    android:name=".TrackUserContentProvider"
    android:exported="true"
    android:permission="com.android.insecurebankv2.permission.READ_DATA"
    android:readPermission="com.android.insecurebankv2.permission.READ_DATA"
    android:writePermission="com.android.insecurebankv2.permission.WRITE_DATA" />
```

### 3. Désactiver le mode debug en production
```xml
<!-- Supprimer ou passer à false -->
<application android:debuggable="false" ... >
```

### 4. Désactiver les backups
```xml
<application android:allowBackup="false" ... >
```

### 5. Ajouter une permission sur le Broadcast Receiver
```xml
<receiver
    android:name=".MyBroadCastReceiver"
    android:exported="true"
    android:permission="com.android.insecurebankv2.permission.BROADCAST">
```

---

##  Mapping OWASP MASVS

| ID | Vulnérabilité | Référence MASVS |
|----|--------------|-----------------|
| V1-V3, V6 | Activités exportées sans protection | MSTG-PLATFORM-1 |
| V4 | Content Provider sans permission | MSTG-STORAGE-2 |
| V5 | debuggable=true | MSTG-CODE-2 |
| V7 | Receiver sans validation | MSTG-PLATFORM-3 |
| V8 | allowBackup=true | MSTG-STORAGE-8 |

---

## Fait par:

> El Ouarzazi aya
