# Mapping des données

Deuxième étape : dire à Conance quelle colonne du fichier alimente quel champ. Chaque partenaire a son format ; le mapping traduit ce format vers la structure Conance.

## Commencer vite

En haut de l'étape, la bannière **Complétion des champs** propose deux aides :

| Bouton | Ce qu'il fait | Coût |
|--------|---------------|------|
| **Complétion basique** | Reconnaît les colonnes d'après leur nom (« Montant », « N° contrat », « Date »…) | Gratuit |
| **Complétion IA** | Envoie les en-têtes et au plus trois lignes d'exemple (valeurs tronquées) à un modèle, qui propose un mapping complet. Vous validez suggestion par suggestion dans une fenêtre de confirmation | Gratuit (fonctionnalité IA, nécessite le [consentement du cabinet](/settings/ai-features)) |

Ou, mieux : **Charger une configuration** déjà sauvegardée pour ce partenaire. L'assistant ne propose que les configurations **compatibles avec les colonnes** du fichier, et les **modèles Conance** (configurations fournies pour des formats de partenaires connus).

→ [Configurations sauvegardées](/features/import/saved-configs)

## En-tête du mapping

| Champ | Description |
|-------|-------------|
| **Partenaire** | Le partenaire du bordereau. **Manuel** (un seul partenaire pour tout le fichier) ou **Colonne** (le partenaire varie ligne par ligne). Un bouton permet de créer le partenaire à la volée |
| **Numéro de contrat** | Contrat unique pour tout le fichier, si le format n'a pas de numéro de contrat (voir [Contrats](#contrats)) |
| **Période** | Le libellé du bordereau (Mensuel, Bimensuel, Trimestriel, Semestriel, Annuel + valeur), fixé pour le fichier ou lu dans une colonne |
| **Date des commissions** | Date unique appliquée à tout le fichier, si le fichier n'en contient pas |
| **Type d'opération** | Type unique appliqué à tout le fichier, si le fichier n'en contient pas |
| **Produit** | Produit unique, si le fichier n'en contient pas |
| **Détail partenaire** | [Détail partenaire](/settings/partner-details) unique |
| **Entité / Cabinet** | [Entité](/settings/entities) unique |
| **Numéro de facture** | Référence de facturation du bordereau (ex. `26.001`) |

Chaque champ marqué *(optionnel)* peut rester vide.

::: info Période ≠ périodicité
La période est le libellé du **bordereau** : quand le partenaire a facturé. Elle n'a aucun rapport avec la périodicité de commissionnement des contrats — un bordereau trimestriel peut contenir un contrat commissionné une fois par an. Conance n'utilise jamais la période pour deviner une périodicité.
:::

## Les quatre sections

Chaque section s'active par un interrupteur. Une section désactivée n'écrit rien.

### Contrats

| Champ | Description |
|-------|-------------|
| Numéro de contrat | **Colonne** : l'identifiant du contrat chez le partenaire, lu ligne par ligne. **Par le client** : le bordereau n'a pas de numéro, le contrat est retrouvé à partir du nom du client. **Manuel** : un seul contrat pour tout le fichier (ex. relevé PDF d'un seul client) — voir ci-dessous |
| Partenaire | Manuel ou colonne (voir en-tête) |
| Produit | **Manuel** ou **Colonne**. En mode colonne, une **colonne discriminante d'activité** optionnelle permet de scinder un produit selon la valeur observée (cas des produits multi-activités CIF / Courtage) — voir [Configuration produits](/features/import/pre-analysis#scinder-les-produits-multi-activites) |
| Détail partenaire | Manuel ou colonne |
| Entité / Cabinet | Manuel ou colonne |

#### Bordereau sans numéro de contrat

Deux solutions, selon le bordereau.

**Par le client**, quand le bordereau porte plusieurs clients et que leurs contrats sont déjà dans Conance : choisissez la colonne du nom du client, et celle du prénom s'il est à part. Le contrat est cherché ligne par ligne parmi les contrats de **ce partenaire**, quelle que soit la forme du nom (« BORDE Jean », « Jean BORDE », « SAS MAVERICK IMMO », nom de famille seul) :

| Ce que Conance trouve | Ce qui se passe |
|---|---|
| Le même nom en au moins deux mots, et un seul contrat | La ligne va sur ce contrat, sans question |
| Un seul mot (« BORDE », « 5B ») ou un nom incomplet (« M ou Mme BORDE », « BORDE J. », nom coupé) | Le contrat est proposé, à valider la première fois |
| Un contrat, mais sur un autre produit que la ligne | Le contrat est proposé, marqué « Autre produit » |
| Plusieurs contrats pour ce client | Vous choisissez. Si le bordereau a un produit, il écarte d'abord les autres contrats |
| Plusieurs contrats et plusieurs lignes dans le fichier | Vous choisissez ligne par ligne, avec le contenu de la ligne sous les yeux |
| Aucun contrat | Vous en cherchez un, vous créez un **contrat sans numéro** (voir ci-dessous), ou vous laissez les lignes de côté : elles rejoignent le fichier des lignes en erreur |

Un choix peut être **retenu** pour les prochains bordereaux, ou redemandé à chaque fois (case à cocher dans la fenêtre). Il vaut pour ce client chez ce partenaire et se retire dans les [associations mémorisées](/features/import/smart-matching#associations-memorisees). Un choix fait pour une seule ligne n'est jamais retenu : l'ordre des lignes change d'un bordereau à l'autre.

Dans ce mode, les clients du fichier ne sont pas importés (c'est eux que l'on cherche). L'import complète un contrat retrouvé (produit, entité, détail partenaire vides) mais ne remplace jamais ce qu'il contient déjà. Un contrat sans client rattaché ne peut pas être retrouvé automatiquement.

##### Contrat sans numéro

Un placement que votre logiciel n'a jamais remonté n'a pas de contrat dans Conance. Plutôt que de laisser ses lignes de côté, choisissez **Créer un contrat sans numéro** dans la fenêtre : Conance le numérote lui-même d'après son client (`SANS-NUMERO-JEAN-BORDE-1`, puis `-2` pour un deuxième placement du même client chez ce partenaire).

- Le client est obligatoire : c'est par lui que les bordereaux suivants retrouvent le contrat. La fenêtre propose le client de vos fiches qui porte le même nom, sinon un client à créer d'après le bordereau, à compléter si le nom est incomplet.
- **Sans numéro pour les clients sans contrat** crée d'un coup ceux des clients pour lesquels Conance n'a trouvé aucun contrat chez ce partenaire. Les autres restent à choisir.
- Le contrat peut rester sans numéro aussi longtemps que nécessaire. Le jour où une [base](/features/import/) apporte le vrai contrat, il prend son numéro et garde ses commissions, si la base apporte **un seul** nouveau contrat pour ce client chez ce partenaire. Sinon, le contrôle de l'import le signale (« 1 contrat sans numéro à rapprocher ») et vous le [fusionnez](/features/contracts/merge) avec le bon contrat après l'import.

**Manuel**, quand tout le fichier concerne un seul contrat, choisissez le contrat qui recevra toutes les lignes :

- **un contrat existant**, dans la liste avec recherche (numéro, client, conseiller…). Si le partenaire est en mode manuel, seuls ses contrats sont proposés ; sinon, le partenaire s'affiche sous chaque numéro ;
- **un nouveau contrat** : bouton **+**, puis saisissez son numéro. Il est créé à l'import, chez le partenaire du fichier, sans passer par la résolution des numéros inconnus.

Le contrat choisi n'est jamais enregistré dans une [configuration](/features/import/saved-configs) : seul le mode l'est, et le contrat est redemandé à chaque bordereau.

### Commissions

| Champ | Description |
|-------|-------------|
| Montant | La commission |
| Date | Avec un **format de date** : automatique, `JJ/MM/AAAA`, `AAAA-MM-JJ`, `AAAAMMJJ`, `JJMMAAAA`, `MM/JJ/AAAA`, `JJ.MM.AAAA`, `MM/AAAA`, `MM/AA`, ou `MM` seul avec une **année à préciser** |
| Type d'opération | Colonne contenant les libellés du partenaire (ex. « COM. S/ENCOURS ») — ils seront rattachés à une nature à l'étape suivante |
| Taux | Colonne des taux de commission (en pourcentage). Option **Normaliser** pour multiplier ou diviser par un coefficient si le fichier exprime le taux autrement |
| Base de calcul (assiette) | Colonne de l'assiette : c'est elle qui alimente l'**encours retenu** dans [Pilotage](/features/pilotage/). Sans elle, la couverture de l'encours est incomplète |
| Numéro de facture | Colonne ou valeur unique |
| Code ISIN | Colonne |
| Code apporteur | Colonne |
| Période | Colonne ou valeur unique (voir en-tête) |
| **Commissions sans numéro de contrat** | **Créer un contrat générique** (`SANS_CONTRAT`) ou **Mettre ces commissions en erreur**. Sans objet quand le numéro de contrat est en mode manuel ; en mode **Par le client**, vaut pour les lignes sans nom |

### Conseillers

| Champ | Description |
|-------|-------------|
| Code conseiller | Optionnel — généré automatiquement si absent. C'est lui qui rattache les commissions au bon conseiller d'un import à l'autre |
| Nom | **Nom complet (une colonne)** ou **Prénom + Nom (deux colonnes)** |
| Email | Optionnel |

### Clients

| Champ | Description |
|-------|-------------|
| Numéro client | Optionnel — généré automatiquement si absent |
| Nom | **Nom complet (une colonne)** ou **Prénom + Nom (deux colonnes)** |
| Adresse, email, téléphone | Optionnels |

Avec une colonne **Nom complet**, l'ordre du nom et du prénom est reconnu sur toute la colonne, pour les clients comme pour les conseillers : « DUPONT Jean » et « Jean DUPONT » par les majuscules, « DUPONT JEAN » par les prénoms. La civilité est retirée, et une société (SCI, SARL…) garde son nom entier, sans prénom.

## Options avancées

Repliées par défaut, elles évitent de retoucher le fichier avant l'import. Le bouton **Prévisualiser le résultat** montre l'effet sur les premières lignes.

### Colonnes calculées

Créez une colonne à partir de celles du fichier : somme, concaténation, texte avant ou après un séparateur, texte retiré (« T1 2026 »), condition, valeur de section… Une colonne calculée peut partir d'une autre colonne calculée, et s'utilise ensuite dans le mapping comme une colonne du fichier.

### Filtres de lignes

Excluez des lignes (sous-totaux, lignes de regroupement) ou arrêtez la lecture à une ligne donnée (bloc « Total » en fin de relevé), d'après le contenu d'une colonne du fichier ou calculée.

→ [Colonnes calculées et filtres de lignes](/features/import/computed-columns) : chaque calcul avec ses exemples, l'enchaînement des colonnes calculées et un exemple complet.

## Valider

Les erreurs de validation s'affichent en bas de l'étape : un champ obligatoire de section active non mappé, un format de date incohérent… Corrigez puis **Continuer**.

**Sauvegarder la configuration** mémorise l'ensemble (colonnes, modes, options avancées, réglages Excel) pour les prochains bordereaux du même partenaire. Si vous ne l'avez pas fait, l'assistant vous le propose avant de lancer l'import.

## Prochaine étape

→ [Configuration produits et types](/features/import/pre-analysis)
