# Guide d’installation et de mise à jour — Genesis AI

## Choisir le bon fichier

| Système | Architecture | Fichier à télécharger |
| --- | --- | --- |
| Windows 10/11 | x64 | `GenesisAI-<version>-Windows-x64-Setup.exe` |
| macOS | Apple Silicon (M1/M2/M3/M4 et suivants) | `GenesisAI-<version>-macOS-arm64.dmg` |
| macOS | Intel | `GenesisAI-<version>-macOS-x64.dmg` |
| Android 7.0+ | universel | `GenesisAI-<version>-Android-universal.apk` |

Tous les fichiers sont publiés dans `https://github.com/genesisprojet702-dev/Genesis-Downloads/releases`. Le manifeste `latest.json` de la branche `main` décrit la dernière version stable et, lorsqu’elle existe, la dernière préversion.

## Windows

1. Télécharger l’installateur `.exe`.
2. Vérifier l’empreinte SHA-256 :

   ```powershell
   Get-FileHash .\GenesisAI-<version>-Windows-x64-Setup.exe -Algorithm SHA256
   ```

   Cette première distribution BETA n’est pas signée Authenticode (aucun certificat Windows configuré), donc `Get-AuthenticodeSignature` ne retournera pas de statut `Valid` pour l’instant. Windows peut afficher un avertissement SmartScreen ou « éditeur inconnu » ; une confirmation manuelle peut être requise.
3. Exécuter l’installateur. Il installe l’application dans `%LOCALAPPDATA%\Programs\Genesis AI` sans demander de droits administrateur, crée les raccourcis et enregistre le protocole `genesisai://` utilisé pour la connexion Google.
4. Lancer Genesis AI. Le menu du profil contient **Check for updates** pour vérifier les mises à jour.
5. Désinstallation : Paramètres > Applications > Genesis AI, ou `%LOCALAPPDATA%\Programs\Genesis AI\Uninstall.exe`.

Un build interne non publié peut être non signé ; dans ce cas SmartScreen peut afficher un avertissement. Cette première distribution BETA n’est pas signée Authenticode.

## macOS

1. Vérifier le type de processeur : menu Apple > À propos de ce Mac. Utiliser `arm64` pour Apple Silicon et `x64` pour Intel.
2. Télécharger le `.dmg` correspondant.
3. Vérifier l’empreinte et la signature ad hoc :

   ```bash
   shasum -a 256 GenesisAI-<version>-macOS-arm64.dmg
   ```

   Après installation :

   ```bash
   codesign --verify --deep --strict --verbose=2 "/Applications/Genesis AI.app"
   ```

4. Ouvrir le DMG et glisser **Genesis AI** dans Applications.
5. Au premier lancement, Gatekeeper peut afficher un avertissement car les builds sont signés ad hoc et **non notariés** par Apple. Ouvrir via clic droit > Ouvrir, ou Réglages Système > Confidentialité et Sécurité > « Ouvrir quand même ».
6. Mises à jour : l’application affiche un bandeau lorsqu’une version plus récente correspond à l’architecture du Mac. Le bouton ouvre la Release officielle ; il faut ensuite remplacer l’application dans Applications.

> Pour supprimer l’avertissement Gatekeeper sur toutes les machines, il faut signer avec un certificat Developer ID Apple et notariser le DMG. Cette étape nécessite des secrets Apple qui ne sont pas inclus dans ce dépôt.

## Android

> La compilation Android est temporairement en pause ; aucun APK n’est publié dans la BETA actuelle (`native-v1.0.0-beta.1`). Les étapes ci-dessous s’appliquent aux futures versions Android.

1. Télécharger `GenesisAI-<version>-Android-universal.apk`.
2. Autoriser l’installation d’applications depuis le navigateur ou le gestionnaire de fichiers utilisé.
3. Ouvrir l’APK et confirmer l’installation (Android 7.0 minimum).
4. Vérifier l’empreinte :

   ```bash
   sha256sum GenesisAI-<version>-Android-universal.apk
   ```

5. Les mises à jour publiées utilisent la même clé release : installer un APK de version supérieure met l’application à jour sans effacer vos données de connexion. L’application affiche un bandeau quand une version plus récente est disponible ; le téléchargement reste manuel et s’ouvre dans le navigateur.
6. Le mode Roblox Studio n’est pas disponible sur Android ; le chat et les autres fonctions web restent accessibles.

## Mises à jour et canaux

- **Canal stable** : sélectionné par défaut ; `latest.json` contient la dernière version stable.
- **Canal beta** : optionnel, activable depuis le bandeau de mise à jour ou le panneau de vérification manuelle. Le canal stable n’est jamais remplacé par une préversion.
- Les applications comparent leur version installée à celle du manifeste, pour leur plateforme et leur architecture. Une version plus récente déclenche un bandeau non bloquant avec les notes, la taille, le bouton de téléchargement officiel et **Later**.
- **Later** mémorise le report pendant 24 heures pour cette version ; une version plus récente ou une vérification manuelle peut réafficher le bandeau.
- Aucun programme n’est téléchargé ou exécuté automatiquement. Le bouton de téléchargement ouvre uniquement une URL HTTPS du dépôt officiel via le navigateur système.
- En cas d’absence de réseau, l’application continue de fonctionner normalement ; l’erreur n’est affichée que lors d’une vérification manuelle.

## Sécurité et confidentialité

- Les installeurs ne contiennent aucun secret d’application, clé Supabase ou jeton utilisateur.
- La session est conservée dans le stockage sécurisé du système (Keychain/DPAPI via `safeStorage` sur desktop, Android Keystore sur mobile).
- La connexion Google utilise PKCE et le lien profond `genesisai://auth/callback`. Les applications ouvrent la page OAuth dans le navigateur système ou une vue externe selon la plateforme.
- Le pont Roblox Studio local n’est disponible que dans l’application desktop, via des appels IPC restreints à l’origine HTTPS de Genesis et à une liste d’outils autorisés.
- Signaler un problème : ouvrir une issue dans ce dépôt public en précisant la plateforme, l’architecture et la version, sans jamais joindre de jeton ou de donnée personnelle.
