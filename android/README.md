# Synapse 0.7 — Android personnel
Application Android native contenant les mêmes fichiers pédagogiques que la PWA. Aucun accès réseau ni compte requis pour cette version. Identifiant : com.synapse.apprentissage. Android 8.0 minimum.

## Installer le premier APK
Dans GitHub : Actions → Synapse Android APK → dernière exécution réussie → Artifacts → Synapse-0.7-Android-test. Décompresser le ZIP puis ouvrir Synapse-0.7-test.apk sur le téléphone. Autoriser l’installation depuis la source utilisée uniquement si Android le demande ; vérifier la provenance. L'APK est une version de test, pas une publication Play Store.
Compilation locale : JDK 17, Android SDK 35, Gradle 8.9. À la racine du dépôt : gradle -p android assembleDebug.

## Historique
Les données de la PWA et du WebView Android sont séparées. Dans la PWA, ouvrir Sauvegarde / transfert de progression, afficher la sauvegarde et copier le texte. Dans Android, ouvrir le même écran et coller puis confirmer le remplacement. Conserver le texte en privé. Pas de synchronisation cloud.
Avant de remplacer ou désinstaller une version, sauvegarder la progression.

## Signature
Les APK debug d'exécutions GitHub différentes peuvent avoir des signatures différentes. Une mise à jour peut alors être refusée. Ne pas désinstaller sans sauvegarde. Avant les mises à jour régulières, créer et conserver une clé de signature privée stable, hors dépôt ; ne jamais publier la clé ou les mots de passe. La compilation actuelle est réservée au premier test.

## ChatGPT — étape 0.8, pas encore active
L'identité mobile documentée par OpenAI (https://developers.openai.com/siwc/native-mobile) est distincte de la permission d'utiliser les quotas de l'abonnement.
Pour l'inférence : https://developers.openai.com/siwc/token-sharing-open-source/sign-in. Le flux documenté de plan usage utilise un callback loopback 127.0.0.1, OAuth avec PKCE, state, nonce, identité vérifiée, scopes effectivement accordés, stockage protégé et révocation. Valider sa compatibilité Android avant de l'intégrer. Ne jamais demander ni conserver un mot de passe ChatGPT dans Synapse, ni placer des tokens dans le JavaScript, le dépôt ou les sauvegardes. Aucun coût API engagé.
Le coach transmettra le référentiel Synapse et uniquement le contexte pédagogique nécessaire, sur consentement ; l'accès à la mémoire ou aux conversations ChatGPT n'est pas automatique.
