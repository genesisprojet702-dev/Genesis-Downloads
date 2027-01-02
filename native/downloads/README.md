# Genesis AI — téléchargements officiels

Ce dépôt public héberge les versions officielles de l’application **Genesis AI** pour Windows, macOS et Android, ainsi que le manifeste de mises à jour utilisé par les applications installées.

## Télécharger

Les fichiers se trouvent dans l’onglet **[Releases](../../releases)** :

| Plateforme | Architecture | Fichier |
| --- | --- | --- |
| Windows | x64 | `GenesisAI-<version>-Windows-x64-Setup.exe` |
| macOS | Apple Silicon (arm64) | `GenesisAI-<version>-macOS-arm64.dmg` |
| macOS | Intel (x64) | `GenesisAI-<version>-macOS-x64.dmg` |
| Android | universel | `GenesisAI-<version>-Android-universal.apk` |

> **BETA actuelle (`native-v1.0.0-beta.1`)** : seuls Windows x64 et macOS (arm64/x64) sont publiés. La compilation Android est temporairement en pause ; aucun APK n’est inclus dans cette Release.

- **Manifeste de mises à jour** : [`latest.json`](https://raw.githubusercontent.com/genesisprojet702-dev/Genesis-Downloads/main/latest.json)
- **Guide détaillé** : [`INSTALL.md`](INSTALL.md)

## Installation

### Windows

1. Télécharger `GenesisAI-<version>-Windows-x64-Setup.exe` depuis une Release de ce dépôt.
2. Exécuter l’installateur (installation par utilisateur, sans droits administrateur).
3. Lancer **Genesis AI** depuis le menu Démarrer ou le bureau.
4. Pour désinstaller : Paramètres Windows > Applications > Genesis AI.
5. **Signature** : cette première distribution BETA n’est pas signée Authenticode (aucun certificat Windows n’a été configuré). Windows peut afficher un avertissement SmartScreen ou « éditeur inconnu » ; une confirmation manuelle peut être requise.

### macOS

1. Choisir `arm64` pour un Mac Apple Silicon ou `x64` pour un Mac Intel.
2. Ouvrir le fichier `.dmg`, puis glisser **Genesis AI** dans le dossier Applications.
3. Les builds sont **signés ad hoc** et ne sont pas notariés par Apple : au premier lancement, Gatekeeper peut demander une confirmation (clic droit sur l’application > Ouvrir, ou Réglages Système > Confidentialité et Sécurité > Ouvrir quand même).
4. Les mises à jour macOS nécessitent un certificat Developer ID et une notarisation Apple ; sans ces éléments, un avertissement Gatekeeper est normal.

### Android

> La compilation Android est temporairement en pause ; aucun APK n’est publié dans la BETA actuelle. Les étapes ci-dessous s’appliquent aux futures versions Android.

1. Télécharger `GenesisAI-<version>-Android-universal.apk`.
2. Autoriser l’installation depuis cette source dans les réglages Android si le système le demande.
3. Ouvrir le fichier pour installer l’application (Android 7.0 ou version ultérieure).
4. Les applications Android signées avec la clé release peuvent être mises à jour en installant un APK de version plus récente.

## Vérifier un fichier

Chaque Release indique les tailles et empreintes **SHA-256** des fichiers. Elles sont aussi présentes dans `latest.json`.

```powershell
Get-FileHash .\GenesisAI-<version>-Windows-x64-Setup.exe -Algorithm SHA256
```

> Les builds BETA Windows ne sont pas signés Authenticode : `Get-AuthenticodeSignature` ne retournera pas de statut `Valid`.

```bash
shasum -a 256 GenesisAI-<version>-macOS-arm64.dmg
codesign --verify --deep --strict --verbose=2 "/Applications/Genesis AI.app"
```

```bash
sha256sum GenesisAI-<version>-Android-universal.apk
```

## Mises à jour

Les applications natives vérifient le manifeste `latest.json` et affichent un bandeau discret lorsqu’une version plus récente correspond à leur plateforme et à leur architecture :

- canal **stable** par défaut ;
- canal **beta** facultatif, activable manuellement ;
- aucun téléchargement ni lancement automatique : le bouton ouvre la page officielle dans le navigateur système ;
- report possible avec « Later » (mémorisé 24 h pour cette version) ;
- vérification manuelle depuis le menu du profil dans l’application.

## Sécurité et périmètre

- Ne télécharger les applications que depuis ce dépôt officiel.
- **Windows** : cette première distribution BETA n’est pas signée Authenticode (aucun certificat Windows n’a été configuré). Un avertissement SmartScreen ou « éditeur inconnu » peut s’afficher.
- **Android** : les APK publiés sont signés avec la clé release Genesis ; la perte de cette clé empêcherait les mises à jour.
- **macOS** : signature ad hoc, sans notarisation Apple.
- Genesis AI est un espace de travail web sécurisé dans une enveloppe native ; il nécessite une connexion Internet et le service Genesis déployé en HTTPS.
- La connexion **Roblox Studio** (MCP local) fonctionne uniquement depuis l’application de bureau Windows/macOS installée sur le même ordinateur que Roblox Studio. Android et le navigateur web ne disposent pas de cette connexion.
- Aucune clé secrète ni aucun jeton n’est embarqué dans les installeurs.
