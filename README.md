# Objectif TOEIC

Application web en français pour préparer le TOEIC Listening and Reading et progresser en anglais.

- Séance du jour réglée sur la date d'examen et sur les points faibles
- Questions originales pour les 7 parties, avec corrections expliquées en français
- Audio en anglais américain et britannique (voix de synthèse), en vitesse normale ou lente
- 15 leçons de grammaire, dont 3 pour les grands débutants
- 120 mots de vocabulaire, qui reviennent après 1, 3, 7, 16 puis 35 jours
- Tests blancs chronométrés avec une seule écoute
- Dialogues à répéter à voix haute

## Mettre en ligne avec GitHub Pages

1. Envoyer **tous** les fichiers de ce dossier à la racine du dépôt, y compris les `.mp3`.
2. Ouvrir **Settings**, puis **Pages**.
3. Choisir **Deploy from a branch**, la branche `main` et le dossier `/ (root)`, puis **Save**.

Le son ne marche pas si on ouvre `index.html` directement depuis un dossier : il faut passer par l'adresse du site.

## Fichiers

- `index.html` : l'application
- `data.js` : les textes, questions et leçons
- `audio.js` : la position de chaque extrait dans les fichiers `.mp3`

Si un texte lu à voix haute change dans `data.js`, son audio doit être refait.

## Limites

- Application indépendante. TOEIC est une marque d'ETS, qui n'a ni validé ni approuvé ce contenu.
- Les pourcentages affichés ne sont pas des scores TOEIC.
- Les fonctions qui font appel à Claude n'apparaissent que dans la version ouverte dans Claude.
- Voix générées avec le modèle Kokoro.
