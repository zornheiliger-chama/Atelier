# Atelier · Craft & Profit

## Langue / Language

| Langue / Language | Installation ZIP | Documentation |
| --- | --- | --- |
| Français (FR) | [Télécharger FR](https://github.com/zornheiliger-chama/Atelier/releases/download/v0.3.1-beta/Atelier_v0.3.1.zip) | [Guide français](#installation-sur-ton-mac) |
| English (EN) | [Download EN](https://github.com/zornheiliger-chama/Atelier/releases/download/v0.3.1-beta-en/Atelier_v0.3.1_EN.zip) | [English guide](README_EN.md) |

Même version 0.3.1, mêmes fonctionnalités. Installer une seule édition à la fois dans le dossier `Atelier`.

Same 0.3.1 features. Install one language edition at a time in the `Atelier` folder. Item names and native tooltips follow the game client language.

## Guide français (FR)

**Par Chamalla · WoW Forever · version 0.3.1 bêta**

**[Télécharger directement Atelier_v0.3.1.zip](https://github.com/zornheiliger-chama/Atelier/releases/download/v0.3.1-beta/Atelier_v0.3.1.zip)**

[Notes de version](https://github.com/zornheiliger-chama/Atelier/releases/tag/v0.3.1-beta)

Le ZIP contient l’add-on, son code source complet, la documentation et les tests. Après extraction, copier uniquement le dossier `Atelier` dans le dossier `_forever_/Interface/AddOns/` du jeu. Pour une mise à jour, remplacer ce dossier puis saisir `/reload`.

Version bêta : **290 assertions réussies** ; les nouvelles infobulles restent à valider en jeu.

## Nouveautés de la version 0.3.1

Survoler un composant du panneau de droite ou son bouton de prix affiche ses propriétés natives et un encart de vérification : quantité nécessaire, coût retenu, prix HV et marchand, saisies manuelles et ancienneté des relevés. Les coûts des intermédiaires fabriqués et les surplus restent distincts des cotations d’achat direct.

Les prix proviennent des derniers relevés disponibles. **Vérifier à l’HV** actualise les cotations HV ; ouvrir le marchand concerné relève ses prix d’achat par unité et par lot.

## Captures en jeu

*Captures de la version 0.3.0. Les nouvelles infobulles de composants 0.3.1 ne sont pas représentées.*


### Thème Alliance et choix de l’apparence

Le menu propose trois apparences : **Atelier Look**, **Horde** et **Alliance**.

![Liste des crafts avec le thème Alliance et le menu des apparences](Atelier_Alliance_Themes.png)

### Infobulle des objets

Survoler un objet affiche ses propriétés dans l’infobulle du jeu.

![Propriétés d’un objet affichées au survol dans Atelier](Atelier_Alliance_Infobulle.png)

### Historique des ventes avec le thème Horde

L’onglet **Ventes & bénéfices** permet de consulter les ventes et les bénéfices sur la période choisie.

![Historique des ventes et bénéfices avec le thème Horde](Atelier_Horde_Historique.png)

Version 0.3.1 bêta, par **Chamalla**, interface française, conçue pour WoW Forever 1.60.1 / interface 16001.
Le numéro du client a été lu dans l'installation locale. Aucun fichier du jeu n'a été modifié.

## Installation sur ton Mac

1. Décompresser le ZIP.
2. Copier **le dossier `Atelier`** dans `/Applications/World of Warcraft/_forever_/Interface/AddOns/`.
3. Le chemin final doit être `.../AddOns/Atelier/Atelier.toc`, sans dossier intermédiaire supplémentaire.
4. Relancer le jeu si l'add-on vient d'être ajouté. L'activer dans la liste des add-ons.
5. Saisir `/atelier`. `/atelier demo` permet de découvrir l'interface avec des prix fictifs.

## Premier parcours

1. Ouvrir chacun des métiers du personnage. Atelier mémorise uniquement ses recettes apprises, jamais celles d'un métier lié par un autre joueur.
2. Rendre visite à un marchand de fournitures : Atelier mémorise les **prix d'achat**, par unité, et les stocks observés. Il ne confond pas prix d'achat et prix de revente au marchand.
3. Ouvrir l'hôtel des ventes, puis cliquer sur **Scanner tout l'HV**. Garder l'HV ouvert et éviter les recherches simultanées d'autres add-ons.
4. Régler la taille du lot, la commission et les trois curseurs : gain sur coût, bénéfice minimal, budget maximal. Un budget de 0 signifie sans limite.
5. Sélectionner une recette pour consulter ses composants. Cliquer sur un montant pour ouvrir la saisie manuelle. Les montants sont en **pièces d'or par unité**, avec virgule ou point, jusqu'à la précision du cuivre : `0,1250` = 12 pa 50 pc.
6. Cliquer sur **Vérifier à l'HV** avant un achat. **Actualiser mes prix** vérifie les composants et produits des métiers synchronisés.

**Vérifier à l'HV** actualise aussi les matières premières des intermédiaires connus. **Plan & achats** détaille les achats, les sous-crafts puis le craft final. **Intermédiaires : auto** compare l'achat des composants et leur fabrication. Cliquer dessus passe en mode **achat**, pour comparer les deux hypothèses.

Chaque recette présente son icône. Survoler cette icône ou sa ligne affiche **l'infobulle native de l'objet fabriqué**, avec les propriétés que le client WoW expose, comme dans l'inventaire. La version démo utilise des objets fictifs et affiche donc une explication à la place des propriétés. Les propriétés ne sont pas reconstituées par Atelier.

### Vérifier les composants au survol

Dans le panneau de droite, survoler **la carte, l'icône, le nom ou le bouton de prix d'un composant** affiche son infobulle native, suivie d'un encart **Atelier · Prix d'achat**. Cet encart indique :

- La quantité nécessaire et le coût retenu pour cette quantité dans le plan du lot.
- La méthode retenue : HV, marchand, combinaison des deux, saisie manuelle, fabrication ou surplus déjà payé dans ce lot.
- Le coût moyen par unité requise ; les premiers paliers réellement utilisés si l'achat combine plusieurs prix ou sources.
- Séparément, le prix minimal observé à l'HV et le prix d'achat au marchand mémorisé par ce personnage, avec la taille et le prix du lot marchand si cette information a été relevée.
- L'ancienneté de chaque source, les relevés HV partiels et le stock marchand observé. Un prix manquant reste inconnu.

Les prix de l'encart proviennent des **derniers relevés disponibles**. Le survol ne déclenche pas de recherche à l'HV. **Vérifier à l'HV** actualise les cotations HV ; ouvrir le marchand concerné relève son prix d'achat et ses remises. Le prix marchand par unité est le prix du lot divisé par son nombre d'objets. Il ne faut pas le confondre avec le **prix de revente au marchand** éventuellement affiché dans l'infobulle native du jeu.

Le minimum HV concerne seulement le palier le moins cher. Le coût retenu prend en compte la quantité nécessaire et les paliers encore disponibles dans le plan. Si fabriquer un intermédiaire est préférable, le coût de ses matières premières reste utilisé ; sa cotation HV est présentée comme une observation distincte. **Plan & achats** donne les étapes et matières premières. Les montants au survol conservent les pièces de cuivre même au-delà d'une pièce d'or ; `~` signale un prix unitaire ou moyen arrondi au cuivre.

Cliquer sur le montant permet toujours de saisir un prix d'achat direct. Une saisie est prioritaire pour l'achat direct ; le plan peut encore préférer fabriquer le composant. Une valeur marquée **Marchand manuel (déclaré)** reste une déclaration, distincte d'un prix relevé auprès d'un marchand. Les infobulles de démonstration annoncent explicitement leurs prix fictifs.

Le bouton **Automatique** dans l'éditeur supprime seulement la correction du prix concerné. Un scan ne remplace jamais une saisie manuelle. La démonstration est accessible uniquement par la commande **`/atelier demo`**, qui permet aussi de la quitter. Aucun bouton de démo n'apparaît dans l'interface. Le mode démo ne modifie ni les recettes ni les prix réels ; les filtres sont communs.

## Apparence et tri des tableaux

Le menu déroulant en haut à droite propose exactement trois apparences :

| Apparence | Présentation |
| --- | --- |
| Atelier Look | Style initial, fonds sobres, bordures fines et police standard. |
| Horde | Cuir sombre, rouge et bronze, parchemin assombri, blason et titres de style grimoire. |
| Alliance | Bleu royal, or vieilli, parchemin assombri, blason et titres de style grimoire. |

Au premier lancement, l'apparence de faction suit celle du personnage. Le choix reste ensuite mémorisé, y compris Atelier Look. Il s'applique immédiatement aux crafts, à l'historique et aux fenêtres de saisie. Ce choix est purement visuel : il ne modifie ni la faction, ni le marché, ni les prix et les recettes. Les textures et blasons sont fournis par le client WoW ; aucun téléchargement ni add-on graphique supplémentaire n'est requis. Le menu, les onglets et le bouton de fermeture sont alignés sur une seule ligne.

**Cliquer sur un en-tête de colonne pour trier**, puis cliquer à nouveau pour inverser le sens. Une flèche indique la colonne active et la direction. Les colonnes de texte commencent en ordre alphabétique, les colonnes numériques en ordre décroissant. Les choix sont conservés séparément pour les crafts et les ventes.

- Crafts : recette, coût du lot, vente nette du lot, bénéfice du lot et gain sur coût.
- Ventes : date, objet, quantité, net de vente, coût total, bénéfice et valorisation du coût.

Les prix, quantités et bénéfices inconnus restent en fin de liste, dans les deux sens du tri. Ils ne sont jamais assimilés à zéro. Par défaut, les crafts sont triés par bénéfice décroissant et les ventes par date décroissante. Les totaux et filtres ne changent pas avec l'ordre d'affichage.

## Historique des ventes et bénéfices

L'onglet **Ventes & bénéfices** conserve les opérations dans les données sauvegardées de l'add-on, pour le personnage connecté. Il propose **7 jours**, **30 jours**, **90 jours**, **Tout**, une recherche par objet et une plage libre en **JJ/MM/AAAA** (bornes inclusives).

**Relevé automatique :** ouvrir la boîte aux lettres puis cliquer sur **Relever le courrier**. L'add-on lit aussi le courrier à son ouverture et lors des mises à jour. Seules les factures de vente terminée de l'HV sont importées. Les achats, les ventes en attente, les courriers personnels et les remboursements ne sont pas assimilés à des ventes. Aucun argent ni objet n'est récupéré, envoyé ou supprimé par Atelier.

Le montant net correspond à l'argent de la facture **moins la caution remboursée**. La commission de l'HV a déjà été prélevée : elle n'est pas soustraite à nouveau. Ce montant représente le produit net de la vente, même si son courrier n'a pas encore été encaissé.

Trois états de coût sont affichés :

| État | Traitement |
| --- | --- |
| Coût estimé | Estimation avec les recettes et prix récents disponibles au relevé, figée dans l'historique. Elle ne prouve pas ce qui a réellement été payé à la fabrication. |
| Coût déclaré | Coût total renseigné par l'utilisateur dans le bouton **Coût…**. |
| Coût inconnu | Aucun coût fiable ou déclaré disponible. La vente reste dans le total des ventes nettes, mais son bénéfice est exclu des totaux. |

Le bouton **Coût…** permet de saisir un coût total, de demander une estimation aux prix actuels ou de rétablir l'état inconnu. Modifier un prix de l'HV ne modifie pas rétroactivement les coûts déjà enregistrés. Les gains sur coûts déclarés et les gains estimés sont récapitulés séparément sous le tableau.

**+ Vente** ajoute une opération manuelle : date, identifiant ou nom de l'objet, quantité, montant net total et coût total facultatif. Le montant saisi est déjà net de commission et hors caution.

**Limites de l'import :** seules les factures encore accessibles dans la boîte aux lettres peuvent être récupérées. Les ventes anciennes dont les courriers ont disparu ne peuvent pas être reconstituées. Le client ne donne pas une heure de vente exacte dans cette facture : les dates automatiques précédées de **~** estiment l'arrivée du courrier selon son expiration. À défaut, la date du premier relevé est utilisée. Les dates saisies manuellement sont déclaratives.

**Déduplication prudente :** les relectures ne doivent pas réimporter les mêmes courriers. Les factures identiques présentes simultanément sont comptées séparément. Comme le client ne fournit pas d'identifiant unique de courrier dans cette API, certains cas très rapprochés de courriers identiques, de collecte et de listes partielles peuvent rester ambigus. Vérifier les chiffres après import. Aucun nom d'acheteur, expéditeur privé ou corps de courrier n'est sauvegardé.

## Ce que calcule la version 0.3.1

- Coût économique du lot, y compris les composants déjà possédés : aucun composant n'est présumé gratuit.
- Composants intermédiaires : pour chaque quantité nécessaire, comparaison de son achat direct avec sa fabrication via les seules recettes apprises. Les recettes peuvent appartenir à l'un ou l'autre des métiers synchronisés.
- Décomposition sur plusieurs niveaux, par exemple étoffe → rouleau → sac. Les prix marchands et manuels entrent aussi dans la comparaison.
- Arrondi au nombre entier de crafts selon le rendement minimal, réutilisation des surplus dans le même lot et affichage des surplus restants. Leur coût est payé dans le lot ; une revente hypothétique n'est jamais déduite.
- Profondeur du marché partagée entre les branches d'un même plan : les mêmes unités bon marché ne sont pas achetées fictivement plusieurs fois.
- Achat des composants aux différents paliers de prix disponibles, en combinant si nécessaire HV et fournitures marchandes observées.
- Quantité minimale produite par chaque craft, multipliée par la taille du lot.
- Produit de la vente, moins une commission **estimée et modifiable** (5 % par défaut).
- Bénéfice du lot, rendement sur coût `(bénéfice / coût) × 100` et prix de vente minimal unitaire pour couvrir le coût et la commission.
- Priorité aux opportunités dont les prix ne sont ni incomplets ni anciens. Les prix de plus de 30 minutes sont signalés et ne sont plus promus comme opportunités.
- Prix absents, absence d'annonce et manque de stock restent explicitement inconnus ; ils ne deviennent jamais un coût de zéro. Un zéro n'est autorisé que par saisie volontaire.
- Conservation des données entre sessions, par personnage pour les recettes et marchands, par région/royaume/faction pour les prix HV. La démo utilise un contexte en mémoire distinct.

Le classement porte sur un **bénéfice estimé si vendu**, pas un profit garanti. Le nombre d'annonces concurrentes n'est pas un volume de ventes. Les prix de l'HV sont des instantanés ; le marché peut bouger pendant le scan.

## Limites à connaître

- **À valider en jeu** : les tests fournis simulent les API et événements WoW ; aucun scan n'a été exécuté dans une session de jeu réelle.
- Le scan complet utilise `C_AuctionHouse.ReplicateItems`, avec un délai local de 15 minutes entre demandes, y compris celles d'autres add-ons détectées après le chargement d'Atelier. Le serveur peut imposer d'autres limites. Un délai dépassé conserve les anciens prix.
- La réception du scan n'offre pas de marqueur atomique de fin. Atelier attend que le nombre de lots se stabilise, puis lit par paquets pour éviter de figer le jeu. Une liste qui change est relue ; les données invalides signalent un instantané partiel.
- Les recherches ciblées respectent la disponibilité de l'HV et attendent une réponse complète. Certains objets non empilables peuvent nécessiter une clé de variante propre au client ; sans réponse, le prix précédent est conservé avec sa date. Un autre scan ou une autre recherche peut interrompre l'opération pour éviter les mélanges.
- Les 100 paliers les moins chers par objet sont conservés. Une demande dépassant les quantités couvertes est signalée comme insuffisante, sans extrapolation.
- La comparaison est faite par identifiant d'objet. Les qualités multiples, compositions au choix, monnaies spéciales et recettes de recyclage détectées sont exclues des recommandations. Les variantes d'équipement non détectables par cette première version nécessitent une vérification manuelle du produit exact.
- Les bonus aléatoires de métier, ressources récupérées, cooldowns et limites journalières ne sont pas simulés. Le rendement minimal est retenu. La taille du lot reste une simulation économique, pas une promesse de quantité réalisable immédiatement.
- L'optimisation des intermédiaires compare l'achat de toute la quantité encore nécessaire à sa fabrication complète. Elle ne recherche pas encore toutes les combinaisons mixtes achat/fabrication d'un même composant, ni l'optimum global entre toutes les branches du plan. En cas d'égalité, l'achat est conservé. La recherche est bornée à 10 niveaux et 500 nœuds par recette ; une limite atteinte est signalée dans le plan. Les cycles de conversion sont interrompus.
- Dans les simulations, la caution n'est pas soustraite dans l'hypothèse d'une vente qui la rembourse. Dans l'historique, son remboursement est exclu du produit de vente. Les pertes liées aux expirations, annulations, remises en vente et taxes particulières ne sont pas modélisées.
- Les prix marchands sont ceux de la dernière visite du personnage, avec ses remises éventuelles. Une offre avec coût supplémentaire en objets/monnaie n'est pas assimilée à un prix en or.
- L'add-on ne fabrique pas et n'achète pas automatiquement. Cette version sert à choisir et vérifier les crafts.

## Compatibilité et mises à jour

Atelier détecte les fonctions disponibles au lieu de bloquer sur un numéro de build. Les données de recettes viennent du client : aucun catalogue Wowhead à mettre à jour à la main. Le client WoW impose néanmoins une métadonnée `Interface` dans le fichier `.toc` ; un add-on ne peut pas réécrire ses propres fichiers depuis le jeu.

L'utilitaire `tools/update_interface.py` lit l'installation Forever et propose la métadonnée correspondante, sans avoir à saisir le numéro de release :

```sh
python3 tools/update_interface.py
python3 tools/update_interface.py --write
```

Il actualise uniquement le manifeste de la copie du projet indiquée. Cela ne remplace pas une validation des API après une mise à jour de Blizzard. Pour Windows, fournir le chemin de `.build.info` avec `--build-info`.

Modules : `Core.lua` (état, sauvegarde, commandes), `Sorting.lua` (tris), `Themes.lua` (apparences), `Professions.lua` (recettes/marchands), `Auction.lua` (acquisition HV), `Pricing.lua` (calcul), `Planning.lua` (intermédiaires et achats), `History.lua` (ventes/courrier), `HistoryUI.lua` (onglet historique), `UI.lua` (interface), `Demo.lua` (données synthétiques). Les changements d'API se concentrent dans les modules d'acquisition.

## Commandes

| Commande | Action |
| --- | --- |
| `/atelier` ou `/atl` | Ouvrir l'interface |
| `/atelier demo` | Entrer/quitter la démonstration |
| `/atelier scan` | Demander un scan complet, HV ouvert |
| `/atelier sync` | Lire le métier actuellement ouvert |
| `/atelier diag` | Afficher version, build, interface et présence des API |
| `/atelier ventes` ou `/atelier sales` | Ouvrir directement l'historique |

## Vérification

Avec Lua 5.1 installé : `lua tests/run.lua`. Les tests couvrent le calcul avec profondeur de marché, marchands et corrections manuelles, les commissions, les prix absents/anciens, la réception des scans, leur interruption et le chargement des éléments de l'interface avec des widgets simulés.

L'aperçu HTML autonome permet de comparer les trois styles et de tester le tri des colonnes sur des données fictives. Il s'agit d'une esquisse en CSS, et non d'une capture du client : les blasons et textures Warcraft réels s'affichent dans l'add-on. L'aperçu ne présente pas les intermédiaires, les infobulles natives ou l'historique. Le mode **`/atelier demo` dans le jeu** permet de voir le plan étoffe → rouleau → sac et un historique fictif de trois ventes. L'HTML ne se connecte pas au jeu et ne synchronise pas ses réglages avec l'add-on.

## Références techniques consultées

- API client : https://github.com/Gethe/wow-ui-source
- Notes publiques Forever : https://github.com/matejkadlec/forever-addons/blob/master/docs/forever-api-notes.md
- Principes d'ergonomie métiers et correction des prix : https://www.curseforge.com/wow/addons/craftsim

Le code est original et n'embarque aucune bibliothèque tierce. Les icônes référencées sont celles du client WoW.
