# Capitale Chaos (anciens noms : Guerre of Paris, Game of Paris)

Jeu 3D en monde ouvert dans le navigateur (three.js), en français : villes, missions, véhicules, police, mode Battle Royale, multijoueur.

## Fichier
- `index.html` : tout le jeu dans un seul fichier (environ 14,5 Mo, 25 000 lignes). Certaines lignes sont énormes (images, sons et modèles codés en texte) : chercher avec grep et lire par morceaux, jamais en entier.
- Copie de la version en ligne du 25 décembre 2026 (version 1798179779-3833).

## Version en ligne
- https://claude.ai/artifact/Po538XgQpapAH3chUvsBtn
- La version en ligne et ce dossier ne se synchronisent PAS tout seuls. Avant de travailler, comparer avec la version en ligne et repartir de la plus récente.
- Une tâche planifiée (« coach ») peut modifier la version en ligne chaque matin. Ses changements sont notés dans le commentaire `COACH-JOURNAL` : ne pas l'effacer.

## Règles
- Le multijoueur utilise la capacité `room` des artifacts Claude (`window.claude.use`). Il n'est pas prévu pour marcher en ouvrant le fichier hors de claude.ai.
- Ne pas casser les sauvegardes ni le multijoueur.
- Commandes à garder compatibles avec clavier AZERTY, Magic Mouse et téléphone.
- Dépôt public : ne jamais y mettre de mot de passe, de clé ni d'information personnelle.
- Expliquer les changements en français, avec des mots simples.
