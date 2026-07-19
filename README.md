# Nettoyeur de Fichiers — Version Web

Version 100% navigateur (HTML/CSS/JS, aucun serveur) de l'outil de nettoyage.

## Fonctionne comme un vrai site
1. Ouvre `index.html` dans **Chrome ou Edge**
2. Clique **"Sélectionner un dossier"** → choisis un dossier sur ton PC
3. Les fichiers vides sont listés automatiquement, avec un bouton pour les supprimer
4. (Optionnel) Entre une clé API VirusTotal gratuite pour vérifier les autres fichiers

## Limites à connaître
- La suppression de fichiers nécessite l'API File System Access, supportée par
  **Chrome et Edge uniquement** (pas Firefox/Safari pour l'instant).
- La vérification VirusTotal peut être bloquée par le navigateur (règle de sécurité CORS
  imposée par VirusTotal, pas par ce site). Si ça échoue, la version Python
  (`nettoyeur.py`, dans le repo `nettoyeur_fichiers`) reste la solution fiable à 100%.
- Rien n'est envoyé nulle part sauf directement vers VirusTotal — aucun serveur intermédiaire.

## Déployer sur GitHub Pages
1. Crée un repo `nettoyeur_fichiers_web`
2. Ajoute `index.html`
3. Settings → Pages → Source → branch `main` → root → Save
4. Le site sera visible sur `https://imanebouyzem5-max.github.io/nettoyeur_fichiers_web/`
