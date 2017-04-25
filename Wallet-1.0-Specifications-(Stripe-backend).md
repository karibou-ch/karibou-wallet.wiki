# Objectif
L’objectif est de mettre en place un système pour gérer les trafics de paiement de karibou.ch. Il s’agit de sécuriser tout le trafic de paiement, ce qui implique les transactions de paiement du clients **(a)**, le paiement en 2 étapes (réservation, capture), les remboursements, les comptes commerciaux des boutiques **(b)**, le revenu des cyclistes **(c)**, le revenu des opérateurs d’un HUB **(d)** (AKA «smartcontract») et les transferts dans des comptes bancaires. 
En effet, au moment de la capture du paiement d’une commande, tous les acteurs concernés par le trafic de paiement doivent voir leur état financier automatiquement mis à jour. Ceci est également vrai si un produit de la commande payé doit être remboursé. Le processus doit être partiellement ou complètement réversible. La question de la sécurité n'est pour l'instant pas centrale, son niveau de protection doit être acceptable et proportionnelle à la taille du réseau karibou.ch.  

# Problems to solve 
Pour que le marketplace karibou.ch puisse se développer dans d’autre villes, il est fondamental que  l’automatisation du trafic de paiement tende vers le 100 %. Cela permet d’une part d’être conforme avec notre principe de «place de marché», mais surtout d’avoir une procédure réplicable et sécurisé. Aussi, chaque intervenant dans le réseau karibou.ch aura un «wallet» (porte monnaie électronique) propre qui indiquera le montant à disposition, l’ensemble des transactions et l’ensemble des transferts.  

> Aujourd'hui pour résoudre ce problème nous utilisons Stripe.com avec la contrainte que tout passe par une carte de crédit (pas de postfinance). 

# Solution - binding with Stripe Connect
`Stripe.com connect` offre une API complète pour gérer les paiements par carte de crédit et les transferts entre karibou.ch et les boutiques.



1. Un utilisateur peut avoir plusieurs cartes de paiements qu'il utilise dans un wallet, [Saving credit card details](https://stripe.com/docs/charges#saving-credit-card-details-for-later)
2. Un paiement est toujours effectué en 2 étapes, [`l'autorisation`, et `la capture`](https://stripe.com/docs/charges). Ceci permet de garantir que le client a bien le montant disponible sur son compte et ensuite d'effectuer le paiement effectif une fois que toute la commande a été préparée et livrée 1 jours plus tard. [Auth and capture](https://stripe.com/docs/charges#auth-and-capture)

1. Au moment de la capture d’un paiement, le montant total débité doit pouvoir être distribué à chacun des acteurs concernés à la réalisation de cette commande (les boutiques, les livreurs). Ceci implique une sorte de `smartcontract` pour le transfert sur les comptes de destination. [![charges-transfert](https://stripe.com/img/docs/connect/charges_transfers.png)](https://stripe.com/docs/connect/charges-transfers)

1. A la fin de ce processus, la transaction peut être fermée. En cas d’erreur, la transaction est annulée et les comptes retrouvent leur état d’avant la transaction `[le refund peut être complet ou partiel, ceci implique une information qui permet le rollback ]`  
1. Après plusieurs jours, un élément de la commande peut être annulé, dans ce cas, une partie de la transaction doit être inversée `[le refund partiel]`. Il faut cependant définir un nombre de jours maximum qui autorise ce remboursement, `en effet une fois le montant transféré de Stripe à notre compte bancaire il n'est plus possible d'effectué un refund.`
1. Chaque wallet doit pouvoir afficher la balance du compte, les transactions (paiements) et les transferts (in/out)
1. Est-il possible de changer la balance d'un compte stripe (créditer ou débiter) sans utiliser la carte de crédit?

