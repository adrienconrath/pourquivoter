# Actualisation de l’édition — 22 décembre 2026

Nouvelle recherche sur les 250 cases (10 candidatures × 25 thèmes), un mois après l’édition du 22 novembre.

## Candidatures

- **Marine Tondelier est retirée** : elle a renoncé le 13 décembre, Les Écologistes soutenant Jean-Luc Mélenchon. Ses 25 fiches, son profil et son portrait sont supprimés.
- **Aucune candidature ajoutée.** La sélection reste partielle ; la liste officielle n’est pas publiée.
- Le profil de Jean-Luc Mélenchon mentionne le soutien des Écologistes ; celui de Marine Le Pen, l’audience en cassation prévue le 4 mars 2027.

## Méthode

Des agents d’intelligence artificielle ont, pour chaque case :

1. rouvert les sources de la fiche et cherché les nouveautés (sites de campagne, programmes, entretiens et débats transcrits, presse, textes officiels), puis rédigé la nouvelle fiche ;
2. fait contrôler la fiche par un second agent, chargé de réfuter chaque phrase ;
3. relu l’ensemble par candidature puis par thème (cohérence, neutralité, lisibilité, longueur des résumés) ;
4. rétabli les critiques de l’édition précédente encore valables que la mise à jour avait perdues ;
5. soumis le résumé et chaque phrase réécrite à un contrôle indépendant, puis contrôlé les corrections de ce contrôle ;
6. harmonisé les formulations et les dates entre les cases, retiré les déductions qu’aucune source n’énonçait, vérifié l’actualité du jour, puis contrôlé ces dernières retouches.

Chaque ligne de détail repose sur au moins une citation retrouvée mot pour mot dans le texte d’une source citée. Ces citations ont servi au contrôle ; elles ne sont pas publiées.

## Résultat

| | 22 novembre | 22 décembre |
| --- | ---: | ---: |
| Candidatures · cases | 11 · 275 | 10 · 250 |
| Notes publiées | 4 605 | 5 670 |
| dont points critiques | 1 093 | 1 065 |
| Sources au catalogue | 2 225 | 3 062 |
| Termes du glossaire reliés | 281 | 392 |

- Les résumés gardent leur longueur : chacun reste à 5 % près de celui de l’édition précédente (+ 2,8 % au total).
- Les détails sont environ 40 % plus longs, et **presque toutes leurs phrases ont été réécrites** : la relecture porte sur des textes nouveaux, pas sur quelques retouches.
- Le glossaire perd 58 termes qui n’apparaissent plus et en gagne 169. Le générateur relie désormais aussi un terme précédé d’une élision (« l’accise », « d’accise »).

Pour chaque case, [modifications.json](modifications.json) donne le résumé avant et après et les motifs des changements, tels que notés à chaque passe. Les détails se comparent dans l’historique de `data/positions.tsv`.

## Limites

- Les relecteurs sont des modèles d’intelligence artificielle : les contrôles réduisent le risque d’erreur sans l’annuler.
- Certaines pages refusent la lecture automatique (notamment Le Monde, Le Parisien, Légifrance). Le blocage n’a pas été contourné : une affirmation qui ne pouvait plus être revérifiée a été reprise sur une autre source, ou retirée.
- Plusieurs citations orales viennent de transcriptions automatiques qui n’ont pas été comparées à la vidéo.
- Les budgets 2027, adoptés le 18 décembre, sont devant le Conseil constitutionnel et ne sont pas en vigueur. La loi sur la protection des enfants, votée le 17 décembre, n’était pas promulguée au 22 décembre.
- Les dates du scrutin (18 avril et 2 mai, ou 11 et 25 avril) n’étaient pas arrêtées au 22 décembre.

## Points à trancher par l’éditeur

- **À revérifier avant publication** : la date du premier tour (un avancement au 11 avril ramènerait la limite des candidatures au 19 mars, et la note des profils serait à corriger) ; la promulgation de la loi sur la protection des enfants et de celle sur l’usage des armes par la police ; la décision du Conseil constitutionnel sur les budgets 2027.
- **Bruno Retailleau** reste candidat. Le 17 décembre, il a dit qu’il faudrait à terme une seule candidature et s’est [donné jusqu’à fin janvier ou début février](https://www.ici.fr/auvergne-rhone-alpes/drome-26/valence/je-prendrai-ma-responsabilite-a-valence-bruno-retailleau-n-exclut-pas-de-renoncer-a-la-presidentielle-6061341).
- **Édouard Philippe, Mercosur** : la position exprimée sur RTL en novembre 2024 ne se vérifie qu’en écoutant la vidéo ; la fiche cite à la place ses propos aux agriculteurs du Havre.
- **Réunion d’Éric Zemmour à Colmar** : datée du 12 décembre d’après la billetterie de Reconquête ; un article de presse indique le 11.
- **Calculs de la rédaction** : les totaux, écarts et verdicts qu’aucune source n’énonce ont été retirés (par exemple le total des financements annoncés par Gabriel Attal pour la CSG). Ils peuvent être rétablis si le site assume ses propres calculs.
- **Critiques inégales** : certaines candidatures en ont moins (Dominique de Villepin, Raphaël Glucksmann) ; une partie de celles visant Fabien Roussel vient de sites d’évaluation peu connus.
- **Marine Le Pen, justice** : la fiche mentionne sa condamnation en appel et le pourvoi en cassation.
- La [vidéo de présentation](../../../video/instagram/README.md) montre encore onze portraits.
