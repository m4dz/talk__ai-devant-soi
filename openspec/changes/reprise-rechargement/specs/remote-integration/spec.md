## ADDED Requirements

### Requirement: Reprise du run après un rechargement

Le deck SHALL reprendre, après un rechargement de la page dans le même
onglet, le run qu'il suivait : même décompte (recalé sur le temps écoulé
depuis le lancement), même run suivi, sans nouveau lancement. Un rechargement
après le zéro du décompte SHALL poser le chapitre comme le zéro le pose. Un
run lancé dans un autre onglet NE SHALL PAS être repris. La reprise SHALL
rester silencieuse : un stockage indisponible ramène au comportement sans
reprise, sans message.

#### Scenario: Rechargement pendant la génération

- **WHEN** le speaker recharge le deck pendant la génération
- **THEN** le décompte reprend au temps qu'il affichait, et le chapitre
  distant arrive sur la slide de lecture comme sans rechargement

#### Scenario: Rechargement après le zéro, machine perdue

- **WHEN** le deck est rechargé après le zéro du décompte et la machine ne
  répond plus
- **THEN** la slide de lecture porte le chapitre embarqué

### Requirement: Pas d'étape après le repli

Une fois le chapitre embarqué posé, le rappel discret NE SHALL PAS montrer
d'étape de la machine.

#### Scenario: Repli posé après une coupure

- **WHEN** la machine est coupée pendant l'écriture et le repli se pose au
  zéro
- **THEN** le rappel discret ne montre que le temps, sans « Écriture »
