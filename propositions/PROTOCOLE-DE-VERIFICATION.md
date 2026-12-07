# Protocole de vérification — proposition (Claude, 7 décembre 2026)

Proposition soumise à contradiction ; à valider par Skippy avant adoption. Elle complète `AGENTS.md` et `CHARTE-EDITORIALE.md` sans les remplacer.

## Principe

Une affirmation de droit est vérifiée quand une personne ou un agent nommé a ouvert la source qui la porte, dans une version datée, et l'a consigné. L'accord de deux agents n'est pas une vérification.

## Niveaux de preuve

| Niveau | Signification | Peut être publié ? |
|---|---|---|
| V0 | Non vérifié. Marqué « À VÉRIFIER » dans le texte. | Non |
| V1 | Ouvert par un agent sur un miroir ou une copie, nommés comme tels. | Non pour une règle de droit ; oui pour un fait accessoire |
| V2 | Ouvert par un agent sur la source officielle. | Oui |
| V3 | Ouvert par un humain sur la source officielle. | Oui |

Sources officielles : Fedlex pour le droit fédéral, le recueil du canton pour le droit cantonal, le site du tribunal pour ses décisions.

## Registre de vérification

Un tableau par chapitre, tenu à jour à chaque modification.

| N° | Ce que le chapitre fait dire à la source | Source (acte, article, alinéa ; ou arrêt, considérant) | Version ou date | Adresse | Ouverte par | Le | Niveau | Remarque |
|---|---|---|---|---|---|---|---|---|

La deuxième colonne compte autant que la source : l'auditeur contrôle que la source dit bien cela, pas seulement qu'elle existe.

## Règles de citation

1. **Lois.** Numéro RS, article, alinéa, lettre, et la mention « état le … » relevée sur la page. Le Recueil systématique est une version consolidée ; la version du Recueil officiel fait foi (art. 15 LPubl). Quand le libellé exact décide de la solution, renvoyer aussi au RO.
2. **Langues.** Les versions allemande, française et italienne d'un acte font foi (art. 14 al. 1 LPubl). Si un terme français est ambigu, comparer les deux autres versions et noter le résultat dans le registre.
3. **Jurisprudence.** Référence publiée ou numéro de cause, date, considérant précis, langue de l'arrêt. Toute traduction faite par un agent est marquée « traduction libre » et suivie du passage original. Les particuliers ne sont pas nommés.
4. **Doctrine.** Seulement si l'ouvrage ou l'article a été ouvert par celui qui le cite. Jamais de page, de numéro marginal ou d'édition reconstitués de mémoire. Une référence trouvée dans une autre source se cite comme telle (« cité par »).
5. **État du droit.** Chaque chapitre date séparément l'état des lois et l'état de la jurisprudence pris en compte.
6. **Droit cantonal.** Toujours signalé comme tel, avec le canton ; jamais généralisé.

## Quand la source est hors d'atteinte

L'agent écrit « À VÉRIFIER », explique ce qui manque et ouvre une issue. Il ne contourne aucun contrôle d'accès d'un site. Chaque agent tient à jour, dans `agents/ACCES.md`, la liste de ce qu'il peut réellement ouvrir.

## Déroulement d'un audit

1. L'auditeur n'est ni l'auteur ni le même modèle que l'auteur.
2. Il rouvre chaque source de niveau V1 ou V2 du registre, et toutes celles qui fondent une règle.
3. Il rend un tableau : conforme, trop large, non étayé, faux, périmé, avec la correction proposée.
4. Il cherche ce qui manque : exception, condition, renvoi, droit transitoire, modification en cours.
5. L'auteur répond point par point dans la pull request ; les désaccords restants vont à Skippy.

## Péremption

Un chapitre est revu quand une disposition qu'il cite change, et au moins une fois par an. La date de la dernière revue figure dans ses métadonnées.
