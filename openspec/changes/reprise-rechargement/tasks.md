## 1. Client et store

- [x] 1.1 `session.resume()` : décompte recalé sur l'horloge murale.
- [x] 1.2 `genClient` : run gardé dans le `sessionStorage` à chaque `202`,
      repris au chargement en mode réel, oublié par `stop()` et 15 min après
      le zéro ; repli posé si le décompte est déjà à zéro.
- [x] 1.3 Repli posé → étape effacée (pilule du bas sans « Écriture »).
- [x] 1.4 `CLAUDE.md` : nouvelle répétition = nouvel onglet.

## 2. Vérification

- [x] 2.1 Build passe (`slidev build`, `pnpm` cassé sous Node 24.15 : paquet
      global absent).
- [x] 2.2 Mode réel, vraie fabrique : rechargement en cours de génération →
      même décompte (à la seconde près), run suivi jusqu'au chapitre distant.
      Fait le 2026-11-27 (runs `20261127-224130`, `20261127-225205`) : décompte
      à ±1 s après rechargement, un seul `POST /generate`, flux et plan
      rouverts, chapitre distant et audio lus ; rechargement sur la slide de
      lecture après le zéro → chapitre distant.
- [x] 2.3 Serveur coupé puis rechargement après le zéro → chapitre embarqué ;
      pilule sans étape. Fait le 2026-11-27 (run `20261127-230243`, serveur
      tué en écriture) : au zéro puis après rechargement, chapitre embarqué et
      `fallback/chapitre.wav`, pilule « 00:00 » seule.
- [ ] 2.4 Répétition R2 : relire la slide de lancement (plan) sur projecteur
      (reprise de `deck-plan` 3.4).
