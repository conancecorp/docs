# Natures d'opération

La **nature** est la catégorie commune à toutes les commissions, quel que soit le partenaire : c'est elle qui alimente les répartitions du tableau de bord, le [Pilotage](/features/pilotage/) et la [FRA](/features/reglementaire). Les [types d'opération](/settings/operation-types) de chaque partenaire y sont rattachés.

## Natures livrées

| Nature | Couleur | Description |
|--------|---------|-------------|
| Encours | bleu | Commission récurrente sur l'encours |
| Droit d'entrée | vert | Commission à la souscription ou au versement |
| Structurés | orange | Commission sur produits structurés |
| Avances/Reprises | rouge | Avances sur commissions, reprises, régularisations |
| Honoraires | couleur principale | Rémunération facturée au client |

Ces natures sont marquées *Nature livrée avec l'application* : elles ne se modifient ni ne se suppriment.

## Natures personnalisées

Le cabinet ajoute les natures dont il a besoin : rétrocession apporteur, bonus de production, commission de performance…

1. **Nouvelle nature**
2. Saisissez le **nom** (unique pour votre entreprise)
3. Choisissez une **couleur** — elle identifie la nature dans les graphiques et les étiquettes
4. **Créer**

Une nature personnalisée se renomme, change de couleur, et se supprime si aucun type d'opération ne l'utilise. On peut aussi la créer à la volée depuis l'étape *Configuration* de l'import.

::: tip Rétrocession apporteur
La rétrocession versée à un apporteur ou mandataire se traite comme une commission ponctuelle, au nom de la personne : créez une nature dédiée, non récurrente. Pas besoin d'entité ou de module spécifique.
:::

## Récurrente ou ponctuelle

L'interrupteur **Récurrente** dit si une nature est attendue à intervalle régulier sur un contrat.

| Récurrente | Conséquence |
|------------|-------------|
| **Oui** | Son absence prolongée sur un contrat crée une [commission attendue](/features/pilotage/expected-commissions) ; elle est projetée dans le [prévisionnel](/features/pilotage/forecast) |
| **Non** | Aucune attente : une nature ponctuelle peut ne jamais revenir sans que ce soit anormal |

Par défaut, seule **Encours** est récurrente. Un cabinet qui facture des **honoraires de suivi annuels** peut rendre *Honoraires* récurrente ; le réglage est propre au cabinet.

::: info La périodicité n'est pas ici
Le réglage dit *quelles* natures reviennent, pas *à quelle fréquence* : la périodicité de chaque contrat est **observée** sur son historique, jamais saisie.
:::

## Comptée au Pilotage

La colonne **Pilotage** dit ce que la base de calcul (l'assiette) d'une nature alimente dans le [Pilotage](/features/pilotage/) :

| Pilotage | Effet |
|----------|-------|
| **Encours** | Sa dernière base de calcul, contrat par contrat, compte dans l'encours retenu |
| **Production** | La somme de ses bases de calcul sur la période compte dans la production |
| **Non comptée** | Elle n'entre ni dans l'encours ni dans la production |

**Encours** et **Droit d'Entrée** sont fixées par l'application : la première compte toujours dans l'encours, la seconde dans la production. Toute autre nature, livrée ou personnalisée, est *Non comptée* tant que vous ne la réglez pas. Par exemple, un fonds en euros suivi sous sa propre nature passe en **Encours**, des versements programmés en **Production**.

Choisir **Encours** rend aussi la nature **récurrente** : un encours revient à intervalle régulier. Vous pouvez ensuite désactiver la récurrence. Sortir une nature de l'encours ne touche pas à sa récurrence. Les deux réglages restent distincts : des honoraires de suivi peuvent être récurrents sans compter dans l'encours.

Le réglage vaut pour tout le Pilotage (tuiles, évolution, répartition, couverture), pour la [FRA](/features/reglementaire) et pour les [exports](/features/export) qui donnent l'encours retenu et la production. L'aide des deux tuiles du Pilotage liste les natures comptées. Une nature renommée garde son réglage.

::: warning Une base comptée une seule fois
Si deux natures d'encours portent la même base de calcul sur un contrat, l'encours la compte deux fois. Ne passez en **Encours** qu'une nature qui a sa propre base.
:::

## Permissions

`operation_natures:view` pour consulter, `operation_natures:edit` pour créer, modifier et régler la récurrence et le Pilotage.
