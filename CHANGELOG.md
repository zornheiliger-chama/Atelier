# Atelier · Changements

## 0.3.1-beta

- Infobulle native sur les cartes des composants du panneau de droite et leurs boutons de prix.
- Icônes des composants et encart de vérification des prix : quantité nécessaire, coût retenu, coût moyen, méthode d'approvisionnement et premiers paliers utilisés.
- Présentation distincte du prix HV minimal, du prix d'achat marchand, des montants saisis et du coût de fabrication des intermédiaires.
- Ancienneté par source, stocks marchands et relevés HV partiels explicités ; aucune recherche automatique déclenchée par le survol.
- Conservation du nombre d'objets et du prix total du lot marchand pour vérifier le calcul unitaire, sans utiliser le prix de revente au marchand.
- Montants des infobulles avec précision au cuivre, y compris au-delà d'une pièce d'or.
- Actualisation d'une infobulle ouverte après mise à jour des prix ou changement du composant affiché ; fermeture au retrait de la carte ou de la fenêtre.
- Conservation du type « marchand » lors de la réouverture d'un prix marchand saisi manuellement.

## 0.3.0-beta

- Menu déroulant **Atelier Look / Horde / Alliance**, avec mémorisation du choix.
- Conservation du style initial ; habillages de faction avec textures du client, cuir, parchemin, bordures métalliques et titres de grimoire.
- Changement d'apparence immédiat dans les tableaux et les fenêtres de saisie déjà ouvertes.
- Alignement du menu, des onglets et du bouton de fermeture sur la même ligne.
- En-têtes cliquables pour trier chaque colonne de données des crafts et de l'historique, avec inversion du sens et indicateur visuel.
- Ordres de tri distincts et mémorisés ; valeurs inconnues toujours en fin de liste.
- Aperçu HTML enrichi des trois apparences et du tri des crafts sur données fictives.
- La démo reste disponible uniquement en ligne de commande.

## 0.2.1-beta

- Retrait du bouton de démonstration de l'interface et réorganisation des onglets dans l'en-tête.
- La commande `/atelier demo` permet toujours d'activer et de quitter la démonstration.

## 0.2.0-beta

- Identité d'auteur, interface, exemples et démonstration sous le pseudonyme **Chamalla**.
- Aucun nom de personnage conservé dans les profils ; les GUID séparent les données.
- Nouvel onglet **Ventes & bénéfices**, sauvegardé par personnage et filtrable par période ou par objet.
- Lecture des factures de ventes terminées de l'HV dans le courrier, avec déduplication prudente, commission et caution distinctes.
- Coûts estimés, déclarés et inconnus différenciés. Les coûts manquants ne créent pas un bénéfice fictif.
- Saisie manuelle des ventes et modification du coût historique d'une opération.
- Dates automatiques de courrier explicitement approximatives ; aucun courrier n'est collecté ou supprimé.
- Mode démo enrichi de ventes fictives, isolées de l'historique réel.

## 0.1.2-beta

- Comparaison récursive entre l'achat d'un intermédiaire et sa fabrication à partir des recettes apprises du personnage.
- Prise en compte du rendement minimal, des arrondis de fabrication, des surplus du lot et des prix marchands ou manuels.
- Suivi partagé des paliers de prix et des stocks entre les différents composants d'un même plan.
- Nouveau panneau **Plan & achats** : matières premières, étapes puis fabrication finale.
- Bouton **Intermédiaires : auto / achat** pour comparer les hypothèses.
- Actualisation ciblée élargie aux matières premières des intermédiaires.
- Démonstration avec des recettes fictives de rouleaux, de sacs et deux niveaux de fabrication.
- Garde-fous contre les cycles et limite de recherche. Les combinaisons hybrides et l'optimum global entre branches ne sont pas encore recherchés.
- Conservation des icônes et infobulles natives ajoutées en 0.1.1.

## 0.1.1-beta

- Survol d'une ligne de craft ou de son icône : affichage de l'infobulle native WoW de l'objet fabriqué, au lieu du nom de la recette et d'un texte d'aide.
- Actualisation de l'infobulle lorsque les données d'objet arrivent ou que la ligne change après un filtre ou un défilement.
- Fermeture de l'infobulle à la sortie du survol et à la fermeture de la fenêtre.
- Les identifiants fictifs du mode démo ne sont jamais présentés comme des objets réels.
- Les icônes de la liste, déjà présentes dans la version 0.1.0, utilisent désormais l'icône de l'objet fabriqué en priorité sur celle du sort de recette.

Nouvelle archive construite depuis les sources locales vérifiées de la version 0.1.0. Le ZIP précédemment livré est conservé.
