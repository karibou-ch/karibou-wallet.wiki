# Les différents modèles

Il existe 3 modèles de paiement Stripe actuellement:
- Direct-Charge
- Destination-Charge
- Charge & Split transfers (USA seulement)

Les deux premiers nous intéressent et voici leur fonctionnement:

### Direct-Charge
L'acheteur remplit son panier de produit de revendeur différent, puis passe à la caisse. Une charge pour chaque revendeur différent,dont la source est le moyen de paiement du client, est créée **sur le compte du revendeur**. Sur cette charge, Stripe récupère les fees qui lui sont dus. En plus de cela, la plateforme (karibou.ch) récupère elle aussi des fees sur la transaction.
A la fin de la transaction, **le revendeur est responsable de tout refund** (partial ou complet).

![](https://stripe.com/img/docs/connect/direct_charges.png)

### Destination-Charge
L'acheteur remplit son de panier de produit de revendeur différent, puis passe à la caisse. Une charge pour chaque revendeur différent, dont la source est le moyen de paiement du client, est créée **sur la plateforme (karibou.ch)**. Sur cette charge, Stripe récupère les fees qui lui sont dus. Puis, Stripe transfert automatiquement la valeur de la charge moins la valeur récupérée par la plateforme au compte Stripe du revendeur.
A la fin de la transaction, **la plateforme est responsable de tout refund** (partial ou complet).

![](https://stripe.com/img/docs/connect/platform_charges.png)

# Fees
Les fees de Stripe sont récupérés uniquement sur les charges et se montent à 2.9% du montant de la charge + 0.30 CHF dans le cas où une carte de crédit est utilisée. Dans le cas d'utilisation de SEPA, les fees se montent à 1.4% du montant de la charge + 0.25€. Cependant, dans le cas où un paiement SEPA devait ne pas réussir, Stripe chargerait tout de même pour 7€. pour un maximum de 5$ dans le pire des cas.

[Fees CH](https://stripe.com/ch/pricing)

[Fees US](https://stripe.com/us/pricing)

# Problème de la réservation d'argent