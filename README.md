# AFA Suisse — entraînement 🛡️

Site d'entraînement à l'examen **Intermédiaire en assurance AFA** (Association
pour la formation professionnelle en assurance / VBV).

**Modules 1 à 5** : industrie de l'assurance, droit de l'assurance, compliance,
assurances non-vie, et le profil **Vie et prévoyance** — assurances sociales,
les trois piliers, LAA, assurance-vie individuelle, et la préparation à
l'examen oral. Cours, quiz, examen blanc chronométré, flashcards, suivi de
progression et duels.

## Utilisation

Ouvrir le lien, c'est tout. Pas de compte, pas d'installation, pas de serveur.
La progression reste dans le navigateur de chacun : rien n'est envoyé nulle
part, rien n'est partagé.

Le fichier `index.html` se suffit également à lui-même : téléchargé, il
fonctionne hors ligne d'un simple double-clic.

## Le duel

Deux personnes peuvent s'affronter sur la même série de questions sans aucun
compte. Le secret tient dans le code du duel :

- son **premier caractère** porte le périmètre (Base, Non-vie ou Vie) et la
  longueur (10 ou 20 questions) ;
- les **quatre suivants** servent de graine à un tirage déterministe.

Deux joueurs qui saisissent le même code tirent donc exactement les mêmes
questions, sans que rien ne circule entre eux. À la fin, chacun obtient un
jeton de résultat à transmettre à l'autre ; celui qui le colle voit le
classement et le vainqueur.

## Avertissement

Support d'entraînement **non officiel**, à but pédagogique. Les valeurs
chiffrées (rentes, seuils, plafonds) correspondent à l'année **2026** pour les
modules de base et à l'année **2027** pour le module Vie et prévoyance ; elles
doivent être vérifiées pour l'année de l'examen. Seuls les textes légaux
publiés font foi.

## Publication

Le site est servi par GitHub Pages directement depuis la branche `main`
(réglage : *Settings → Pages → Deploy from a branch → main / root*). Remplacer
`index.html` et pousser suffit donc à mettre le site à jour, sans workflow.
