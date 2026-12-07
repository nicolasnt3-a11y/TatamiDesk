# Changelog

## v1.0.7 (2026-12-07)

- **Mise à jour automatique via GitHub Releases** :
  - Vérification silencieuse en arrière-plan (au démarrage puis toutes les 6 h) de la dernière release publiée sur GitHub.
  - Téléchargement vérifié (taille + en-tête exécutable), remplacement atomique de `TatamiDesk.exe` (avec rollback automatique en cas d'erreur) et redémarrage transparent — fonctionne aussi bien avec l'installation Inno Setup qu'avec la version portable.
  - **Préservation totale du profil utilisateur** : `%APPDATA%\TatamiDesk` (`config.json`, zones, Post-it, thèmes, règles, fichiers rangés) n'est jamais effacé, et une copie de sécurité `avant-mise-a-jour-v*.json` est enregistrée avant chaque mise à jour.
  - Activation/désactivation dans **Paramètres > Général > Mises à jour** et bouton manuel **Vérifier les mises à jour** dans les Paramètres et le menu de l'icône près de l'horloge.

## v1.0.6 (2026-12-07)

- Ajout des **cases Post-it** intégrées (« Nouvelle zone Post-it » et « Nouvel onglet Post-it ») :
  - Prise de notes rapide directement sur le bureau avec sauvegarde automatique dans `config.json`.
  - Bouton **Effacer** en un clic (annulable avec `Ctrl+Z` ou `Ctrl+Shift+Retour`).
  - Cases à cocher cliquables (`☐` / `☑`, raccourci `Ctrl+L` et continuation automatique avec Entrée).
  - Couleur de fond personnalisable (Jaune Post-it, Rose, Bleu, Vert, Pêche, Violet, ou transparent suivant le thème Tatami) et taille de texte ajustable (`A-` / `A+` ou `Ctrl+Molette`).
- Les onglets Post-it et Performances sont protégés contre le glisser-déposer de fichiers et exclus des destinations de rangement automatique.

## v1.0.2 – v1.0.5 (2026-11-19)

- Ajout de la zone native **Performances** (CPU, RAM, Disque, Réseau) et correctifs d'affichage/arrêt.
- Numéro de version inclus dans le nom de l'installeur `TatamiDesk-Setup-{version}.exe`.

## v1.0.1 (2026-11-19)

- Ajout de l'installeur Windows `TatamiDesk-Setup.exe` (Inno Setup) généré automatiquement dans les releases GitHub.

## v1.0.0 (2026-11-18)

Première version publique.

- Zones à onglets posées sur le bureau, glisser-déposer depuis le bureau, réordonnancement, fusion et détachement d'onglets.
- Éléments Windows (Corbeille avec icône vide / pleine, Ce PC, Réseau, Documents, Téléchargements, Panneau de configuration, Paramètres).
- Double-clic sur le bureau pour masquer icônes et zones.
- Aimantation, tailles calées sur les voisins et sur la grille d'icônes, positions mémorisées par configuration d'écrans.
- Rangement automatique par règles.
- 13 thèmes personnalisables, flou Windows.
- Fenêtre de paramètres, sauvegardes quotidiennes et restauration, installation dans le menu Démarrer, lancement au démarrage.
