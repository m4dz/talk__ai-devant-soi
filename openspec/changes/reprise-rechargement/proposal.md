## Why

Répétition R1 (2026-11-25, fabrique `experiments/runs/20261125-r1/`) : la
session de génération ne vit que dans la page. Un rechargement du deck (F5,
onglet rechargé par le navigateur) perd le run suivi : le bouton redevient
« Lancer la génération », le décompte disparaît, et la slide de lecture
reste sur « le chapitre s'écrit… » — sans décompte, le filet du zéro ne se
déclenche jamais, le repli embarqué non plus. Sur scène, un rechargement
coûte la section 7.

Deuxième constat de R1, cosmétique : une fois le repli posé, la pilule du
bas reste sur « 00:00 Écriture », dernière étape reçue avant la coupure.

## What Changes

- **`slides/lib/genClient.ts`** — le run suivi (`run_id`, instant de
  lancement, durée du décompte, relance consommée) est gardé dans le
  `sessionStorage` de l'onglet à chaque `202` (lancement et relance). Au
  chargement du module, en mode réel, un run gardé est repris : décompte
  recalé sur l'horloge murale, sondage, flux et plan rouverts comme au
  lancement ; décompte déjà à zéro → le repli se pose (dernière chance
  distante d'abord). Un run gardé plus de 15 min après son zéro est oublié.
  `stop()` l'oublie. Stockage indisponible → comportement d'avant, sans bruit.
- **`slides/lib/session.ts`** — `resume(startedAt, duration, now)` : `start`
  puis décompte recalé sur le temps écoulé.
- **`slides/lib/genClient.ts`** — `materializeFallback` efface l'étape avant
  de poser le chapitre embarqué.
- **`CLAUDE.md`** — une répétition neuve se fait dans un nouvel onglet.

## Décisions

- **`sessionStorage`, pas `localStorage`.** Propre à l'onglet : la reprise
  couvre le rechargement, pas la répétition faite le matin dans un autre
  onglet, qui ressusciterait dans le talk. Revers assumé : un onglet fermé
  puis rouvert à neuf ne reprend pas (le repli manuel `Ctrl+Alt+F` reste là).
- **Le mode mock ne reprend rien** : il rejoue une timeline, pas un run.
- **Pas de reprise du récit** : la machine renvoie sa fenêtre glissante ; le
  récit d'avant le rechargement est perdu au-delà des 5 dernières notes.
  Acceptable : le récit complet n'a pas de surface obligatoire.
