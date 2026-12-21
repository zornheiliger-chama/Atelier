# Atelier 0.3.0-beta · Vérifications

Environnement cible repéré : WoW Forever 1.60.1.71542 sur macOS, manifeste interface 16001.

## Résultats

| Vérification | Résultat |
| --- | --- |
| Chargement et exécution des onze modules sous Lua 5.1.5 | OK |
| Moteur de prix, intermédiaires, ventes, thèmes, tris, scans et interface avec widgets simulés | 249 assertions réussies |
| JavaScript de l'aperçu autonome : calcul, saisie, thèmes et tris | 34 assertions réussies |
| Détection de build, absence de client et conflit de versions | 3 tests Python réussis |
| Lecture de la version locale avec l'utilitaire de manifeste | Forever 1.60.1.71542 → 16001 |

Cas vérifiés : achat à plusieurs prix, manque de stock, prix absent, zéro volontaire, composant marchand en lot, comparaison HV/marchand, commission, seuil de rentabilité, rendement minimal, produit lié, saisies prioritaires, scan complet indexé à partir de zéro, suppression des cotations disparues, exclusion des enchères sans achat immédiat et de ses propres annonces identifiées, délai entre scans, interruption, fermeture de l'HV, absence de réponse, recherches ciblées et isolation de la démo.

Les API et événements WoW ont été simulés pour les tests. Le scan réel, le rendu des widgets dans le client et les interactions avec les autres add-ons restent à valider **en jeu**. L'aperçu HTML présente l'intention graphique et les interactions avec des données synthétiques ; il ne constitue pas une capture de l'add-on dans WoW.

La version 0.1.1 vérifie également la priorité donnée à l'icône de l'objet fabriqué, son identifiant utilisé par l'infobulle native, le repli sur un lien d'objet, la fermeture à la sortie du survol ou de la fenêtre et l'absence de requêtes natives pour les objets fictifs de la démo.

La version 0.1.2 ajoute la comparaison tissu → rouleau → produit fini, le repli sur l'achat si le craft n'est pas connu ou ses matières manquent, la fabrication d'un intermédiaire absent de l'HV, plusieurs niveaux ou métiers, les arrondis au rendement minimal, la réutilisation des surplus dans le lot, les paliers de prix partagés entre les branches et l'arrêt des cycles. Le panneau Plan & achats et l'extension des recherches ciblées aux matières premières sont également testés.

La version 0.2.0 couvre aussi les dates valides et invalides, les bornes inclusives de période, les gains négatifs, l'exclusion des coûts inconnus, les totaux déclarés et estimés, la commission déjà déduite, l'exclusion des cautions, les factures identiques simultanées, les relectures du courrier et la stabilité de dates face aux données d'expiration en cache. Les coûts historiques restent figés après un changement des prix et les listes de courrier partielles n'effacent pas l'historique. Les onglets, filtres de période, éditeurs et données de démo passent les essais avec des widgets simulés.

La version 0.3.0 vérifie les trois options du menu, la fermeture à la sélection, la restauration du style initial, les textures et polices sélectionnées, les blasons, les changements de thème à chaud, la persistance du choix et l'alignement géométrique des contrôles du haut. Le changement de thème ne modifie ni les données économiques, ni les filtres de période. Les tris couvrent les valeurs positives, négatives, nulles et inconnues, les noms accentués, les égalités, l'inversion par clic et la mémorisation séparée par tableau. Les contrôles de rendu restent simulés ; les images, polices et positions finales doivent être vérifiées dans le client WoW.

## Parcours de validation en jeu

1. Activer Atelier puis `/atelier diag` : vérifier que les API de recettes et d'HV sont présentes.
2. Ouvrir couture puis alchimie et vérifier les recettes connues et les composants d'une recette de chaque métier.
3. Ouvrir un marchand de fournitures : comparer un prix mémorisé au prix réellement payé par unité.
4. Scanner l'HV et comparer le prix d'un composant empilable et d'un produit fini aux annonces affichées.
5. Modifier un prix manuellement, effectuer une actualisation, vérifier que la correction reste prioritaire puis rétablir Automatique.
6. Passer de 1 à plusieurs crafts : contrôler le coût du lot et un cas de quantité insuffisante.
7. Interrompre un scan puis fermer l'HV : vérifier que l'interface reste utilisable et conserve les derniers prix enregistrés.
8. Survoler l'icône puis la ligne d'un objet connu, comparer ses propriétés à l'infobulle du même objet dans l'inventaire et vérifier sa disparition en quittant la ligne.
9. Pour un sac et son rouleau appris, comparer **Intermédiaires : auto** et **Intermédiaires : achat**. Ouvrir Plan & achats et vérifier le nombre d'étoffes nécessaire, l'ordre rouleaux puis sacs et le coût complet.
10. Ouvrir la boîte aux lettres et relever une facture d'HV : comparer quantité, commission, caution et net au courrier. Répéter le relevé pour vérifier l'absence de doublon.
11. Dans Ventes & bénéfices, changer de période, déclarer un coût puis modifier les prix du marché : vérifier que le coût de la vente reste inchangé. Relancer le jeu pour vérifier la conservation de l'historique.
12. Choisir Atelier Look, Horde puis Alliance dans le menu : vérifier les polices, textures, blasons et bordures, y compris dans une fenêtre de prix ouverte. Relancer le jeu pour vérifier le choix mémorisé.
13. Cliquer deux fois sur chaque en-tête dans les deux tableaux, vérifier la direction de la flèche et l'ordre des valeurs. Les cases inconnues doivent rester en fin de liste.

En cas d'erreur Lua, conserver le message exact, la sortie de `/atelier diag` et l'étape concernée pour la prochaine correction.
