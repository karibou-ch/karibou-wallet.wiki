# Les différents modèles

Il existe 3 modèles de paiement Stripe actuellement:
- Direct-Charge
- Destination-Charge
- Charge & Split transfers (USA seulement)

Les deux premiers nous intéressent et voici leur fonctionnement:

### Direct-Charge
L'acheteur remplit son panier de produit de revendeur différent, puis passe à la caisse. Une charge pour chaque revendeur différent,dont la source est le moyen de paiement du client, est créée **sur le compte du revendeur**. Sur cette charge, Stripe récupère les fees qui lui sont dus. En plus de cela, la plateforme (karibou.ch) récupère elle aussi des fees sur la transaction.
A la fin de la transaction, **le revendeur est responsable de tout refund** (partiel ou complet).

[![](https://stripe.com/img/docs/connect/direct_charges.png)](https://stripe.com/docs/connect/direct-charges)

### Destination-Charge
L'acheteur remplit son de panier de produit de revendeur différent, puis passe à la caisse. Une charge pour chaque revendeur différent, dont la source est le moyen de paiement du client, est créée **sur la plateforme (karibou.ch)**. Sur cette charge, Stripe récupère les fees qui lui sont dus. Puis, Stripe transfert automatiquement la valeur de la charge moins la valeur récupérée par la plateforme au compte Stripe du revendeur.
A la fin de la transaction, **la plateforme est responsable de tout refund** (partiel ou complet).

[![](https://stripe.com/img/docs/connect/platform_charges.png)](https://stripe.com/docs/connect/destination-charges)

# Fees
Les fees de Stripe sont récupérés uniquement sur les charges capturées et se montent à 2.9% du montant de la charge + 0.30CHF dans le cas où une carte de crédit est utilisée. Dans le cas d'utilisation de SEPA, les fees se montent à 1.4% du montant de la charge + 0.25€. Cependant, dans le cas où un paiement SEPA devait ne pas réussir, Stripe chargerait tout de même pour 7€.  Enfin, dans le cas d'un paiement en Bitcoin, les fees se montent à 0.8% de la valeur de la charge pour un maximum de 5$ (charge > 625$ = 5$ de fees).

[Fees CH](https://stripe.com/ch/pricing)

[Fees US](https://stripe.com/us/pricing)

# Contraintes
La source de paiement peut être de n'importe quel type: Carte de crédit, Bitcoin, SEPA, etc...
La destination du paiement doit être  un compte Stripe, soit Standalone (le revendeur se crée un compte Stripe de son coté et se connecte à la plateforme) ou Custom (la plateforme crée les comptes Stripe des revendeurs et ceux-ci fournissent uniquement les informations de base: nom, prénom, adresse, compte bancaire, etc...)

# Informations de compte
Une charge non capturée est normalement considérée comme une réservation par les banques, mais peut, dans certains cas, être considérée comme un débit direct.
Après 7 jours une charge non-capturée est automatiquement annulée.

[Capture de charges](https://stripe.com/blog/auth-capture)

# Problème de réservation d'argent

Avec les modèles de paiements Direct/Destination-Charge, un problème se pose. Il faut pourvoir être certain que toutes les charges de la commande pourront arriver à terme avant de les capturer. Sans cela, seule une partie de la commande serait facturée au client.
Pour éviter ce soucis, la solution est la suivante:
1) Créer toutes les charges de la commande sans les capturer
2) Vérifier que toutes les charges ont pu être réservées
3) Capturer les charges

De cette façon, on est certain que la commande complète sera soit payée soit annulée.

# Fonctions de l'API