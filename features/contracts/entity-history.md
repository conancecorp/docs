# Historique de l'entité

Un contrat peut passer d'une [entité](/settings/entities) de votre cabinet à une autre : d'une agence à l'autre, d'un cabinet rattaché à un autre. Conance garde dans quelle entité il était et depuis quand : chaque commission reste à l'entité qui portait le contrat à sa période, même quand le contrat change d'entité.

La logique est celle de l'[historique du conseiller](/features/contracts/advisor-history).

## La règle

Une commission va à **l'entité du contrat au premier jour de sa période** : une commission de mars va à l'entité qui portait le contrat le 1er mars. Sans période, c'est sa date qui compte ; sans date, son jour d'import.

| Situation | Résultat |
|-----------|----------|
| Le contrat change d'entité le 15 mars | Mars reste à l'ancienne entité, avril va à la nouvelle |
| Une commission plus ancienne que l'entrée du contrat dans Conance | Elle va à la première entité du contrat |
| Un contrat sans entité en reçoit une | Il la reçoit pour **tout** son historique : « aucune entité » veut dire « inconnue » |

Le tableau des commissions, le filtre *Entité*, le graphique *Commissions par entité* du [tableau de bord](/features/dashboard), le filtre *Entité* de l'onglet [Réglementaire](/features/reglementaire) et l'export des commissions suivent cette règle. Tout ce qui concerne les contrats (liste, filtres, export des contrats) montre l'entité **actuelle**.

## Voir l'historique

Sur la page **Contrats**, ouvrez un contrat (**Voir**). Sous le champ *Entité*, l'**Historique de l'entité** s'affiche en deux vues :

- **Frise** : une barre de l'*Entrée dans Conance* à *Aujourd'hui*, une couleur par entité. Si le contrat a des commissions plus anciennes que son entrée dans Conance, la frise part de la *Première commission*. Survolez une partie pour voir l'entité, les dates et l'origine du changement.
- **Tableau** : la période, l'entité et l'origine de chaque changement (*Entrée dans Conance*, *Import · nom du fichier*, *Modifié par …*, *Historique corrigé par …*).

Si des commissions du contrat sont rattachées à une autre entité, une ligne le signale (« 2 commissions rattachées à une autre entité »).

Un contrat qui n'a jamais eu d'entité n'affiche pas ce bloc, et un cabinet sans entités ne le voit jamais.

## Changer l'entité d'un contrat

Dans le formulaire du contrat (**Modifier**), choisissez la nouvelle entité. Si le contrat en avait déjà une, deux choix apparaissent sous le champ :

- **À partir du** [date] : aujourd'hui par défaut. Les commissions à partir de cette date vont à la nouvelle entité, celles d'avant restent à l'ancienne. La date ne peut pas être dans le futur.
- **Corriger tout l'historique** : pour réparer une erreur. Toutes les commissions du contrat passent à la nouvelle entité, sauf celles [rattachées à la main](#rattacher-des-commissions-a-une-autre-entite).

Une phrase indique ce que le changement va déplacer, par exemple « 9 commissions sur 34 passent à Lyon ».

Le même choix existe dans la [modification en masse](/features/bulk-actions) des contrats, pour déplacer un portefeuille d'une agence à une autre en une fois.

## À l'import

### Base contrats

Quand une base contrats donne une autre entité pour un contrat existant, la nouvelle entité le prend **à partir du jour de l'import**, même si vous aviez choisi l'entité précédente à la main. Les commissions dont la période a commencé avant l'import restent à l'ancienne entité, et celles rattachées à la main ne bougent pas.

Le contrôle de l'import, à l'étape de [pré-analyse](/features/import/pre-analysis), l'annonce avant de lancer :

- **Contrat modifié à la main** : c'est un point à vérifier (« 1 contrat modifié à la main change d'entité »), et l'assistant s'arrête sur cette étape.
- **Autres contrats** : c'est une simple information (« 3 contrats changent d'entité »), et l'étape peut être sautée si elle n'a rien d'autre à montrer.

Pour garder votre choix, corrigez le fichier ou ne reliez pas l'entité à l'étape des correspondances.

### Bordereau de commissions

Un bordereau qui indique une autre entité que celle du contrat **change l'entité à partir de la période de ses lignes** : un bordereau d'octobre qui place un contrat de Paris à Lyon le fait passer à Lyon au 1er octobre. Les commissions d'avant restent à Paris.

Le contrôle de l'import en fait un point à vérifier (« 2 contrats sont dans une autre entité sur ce bordereau ») et vous laisse choisir, pour cet import seulement :

- **Entité du bordereau** (par défaut) : les contrats passent dans l'entité du fichier à partir de la période de ses lignes.
- **Entité des contrats** : les contrats gardent leur entité, et les commissions du bordereau vont à l'entité qu'avait le contrat à leur période.

**Voir les lignes** montre les lignes concernées. Ce choix n'est jamais enregistré dans la [configuration](/features/import/saved-configs) : il se refait à chaque bordereau.

Un bordereau [sans numéro de contrat](/features/import/mapping) (contrat retrouvé par le client) ne change jamais l'entité d'un contrat : il la renseigne seulement quand elle manque.

[Annuler l'import](/features/import/undo) remet l'entité d'avant, l'historique et l'entité des commissions comme avant l'import.

## Rattacher des commissions à une autre entité

Une commission peut revenir à une autre entité que celle du contrat, sans changer le contrat.

**Une commission** : dans sa fenêtre **Modifier** (ou à sa création), champ **Entité**. Vide, il indique *Entité du contrat (Paris)* : la commission suit le contrat. Choisissez une entité pour l'y rattacher ; videz le champ pour la rendre à l'entité du contrat.

**Plusieurs commissions** :

1. Sur la page **Commissions**, sélectionnez les commissions concernées
2. **Modifier**, champ **Entité** → *Rattacher à une autre entité*, puis choisissez-la
3. **Appliquer**

Pour annuler : même chemin, *Revenir à l'entité du contrat*.

Ces commissions gardent cette entité quoi qu'il arrive ensuite au contrat. Dans le tableau, une icône suit le nom de l'entité (*Rattachée à la main : ne suit plus l'entité du contrat* au survol), et leur fiche indique l'entité actuelle du contrat.

Dans un cabinet sans entités, le champ *Entité* n'apparaît pas dans les fenêtres des commissions.

## Points d'attention

- Une entité qui porte encore des commissions ne peut pas être supprimée.
- Les données d'avant cette fonctionnalité n'ont pas d'historique : chaque contrat commence avec son entité actuelle, et chaque commission reçoit l'entité actuelle de son contrat. Corrigez les cas que vous connaissez avec *À partir du*.
