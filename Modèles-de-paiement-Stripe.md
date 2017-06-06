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
### Charges
Les fees de Stripe sont récupérés uniquement sur les charges capturées et se montent à 2.9% du montant de la charge + 0.30CHF dans le cas où une carte de crédit est utilisée. Dans le cas d'utilisation de SEPA, les fees se montent à 1.4% du montant de la charge + 0.25€. Cependant, dans le cas où un paiement SEPA devait ne pas réussir, Stripe chargerait tout de même pour 7€.  Enfin, dans le cas d'un paiement en Bitcoin, les fees se montent à 0.8% de la valeur de la charge pour un maximum de 5$ (charge > 625$ = 5$ de fees).

[Fees CH](https://stripe.com/ch/pricing)

[Fees US (Bitcoin, ACH)](https://stripe.com/us/pricing)

### Conversion
Stripe convertit automatiquement les devises si il n'existe pas de compte bancaire dans celle-ci. Cependant, la conversion se fait avec un taux habituellement 2% plus bas que le taux standard.

Par exemple, le client paie 25 EUR avec sa carte VISA, alors que la plateforme ne possède qu'un compte en CHF. Dans ce cas, il y a besoin d'effectuer une conversion EUR -> CHF. Le taux de change moyen étant de 1.10, Stripe prend environ 2% dessus ce qui fait un taux à 1.07 . Au final, 25 EUR font 26.75 CHF.

[Fees de conversion](https://support.stripe.com/questions/how-does-stripe-handle-currency-conversion)

# Contraintes
La source de paiement peut être de n'importe quel type: Carte de crédit, Bitcoin, SEPA, etc...
La destination du paiement doit être  un compte Stripe, soit Standalone (le revendeur se crée un compte Stripe de son coté et se connecte à la plateforme) ou Custom (la plateforme crée les comptes Stripe des revendeurs et ceux-ci fournissent uniquement les informations de base: nom, prénom, adresse, compte bancaire, etc...)

Les paiements par Bitcoin nécessitent la création d'un compte bancaire en USD, sans cela, impossible des les utiliser.

Les paiements par SEPA sont encore en beta fermée. (En attente d'un accès pour effectuer les tests)

# Informations de compte
### Coté client
Une charge non capturée est normalement considérée comme une réservation par les banques, mais peut, dans certains cas, être affichée comme un débit direct.
Après 7 jours une charge non-capturée est automatiquement annulée.

[Capture de charges](https://stripe.com/blog/auth-capture)

Un refund effectué peu de temps après la capture de la charge est considéré comme une annulation de charge, mais si il est effectué après un certain temps, il sera considéré comme un crédit sur le compte. 

[Refund](https://stripe.com/docs/refunds)

### Coté plateforme

Dans le cas de Charge-Direct, seul les fees récupérées par la plateforme sont listées, il n'y a aucune information sur les charges en elles-même ou sur les refund effectués.

Dans le cas de Charge-Destination, toutes les charges sont listées, avec des informations sur la source et la destination.
![](https://img15.hostingpics.net/pics/588264Capturedu20170529153834.png)

Les refund peuvent être effectués directement depuis l'interface de Stripe. La balance est aussi disponible et permet de se rendre compte facilement de l'état de celle-ci.
![](https://img15.hostingpics.net/pics/686880Capturedu20170529153743.png)

# Types de compte Stripe
Stripe offre la possibilité de gérer les comptes connectés à la plateforme de plusieurs façon différentes, voici un petit tableau explicatif:
![](https://img4.hostingpics.net/pics/835599Capturedu20170530155750.png)

### Standalone
Le compte est créé/géré par l'utilisateur uniquement.
Celui-ci a la possibilité de connecter son compte à la plateforme et d'accéder à son dashboard Stripe.
C'est la solution la plus simple pour la plateforme, car elle a juste à autoriser la connexion du compte Stripe, cependant créer un compte Stripe n'est peut-être pas le plus simple pour tout le monde.

### Express (USA seulement)
Solution permettant un paiement presque immédiat. En effet, l'utilisateur a juste besoin de renseigner un nombre minimale d'information lors du paiement afin de créer son compte et effectuer des opérations.
L'utilisateur a accès à une version express du dashboard Stripe.

### Custom (anciennement managed)
Le compte est créé/géré par la plateforme pour chaque utilisateur ayant besoin d'être connecté.
L'utilisateur en lui-même n'est pas forcément au courant de l'existence de son compte et n'a pas accès au dashboard Stripe, car il fournit ses coordonnées bancaire qui seront enregistrées dans le compte Stripe custom par la plateforme.
C'est la solution la plus simple pour l'utilisateur, mais la plus complexe pour la plateforme étant donné qu'elle doit créer un compte pour chaque utilisateur.

[Source comptes](https://stripe.com/docs/connect/accounts)

# Problème de réservation d'argent

Avec les modèles de paiements Direct/Destination-Charge, un problème se pose. Il faut pouvoir être certain que toutes les charges de la commande pourront arriver à terme avant de les capturer. Sans cela, seule une partie de la commande serait facturée au client.
Pour éviter ce soucis, la solution est la suivante:
1) Créer toutes les charges de la commande sans les capturer
2) Vérifier que toutes les charges ont pu être réservées
3) Capturer les charges

De cette façon, on est certain que la commande complète sera soit payée soit annulée.

# Fonctions de l'API
### Charges  
**stripe.charges.create()**  
params: amount,source,currency,capture,destination{amount, account}  
return: charge_object  

**stripe.charges.capture()**  
params: charge_id  
return: null  

**stripe.charges.retrieve()**  
params: charge_id  
return: charge_object  

### Refunds  
**stripe.refunds.create()**  
params: charge_id, amount, reverse_transfer  
return: refund_object  

**stripe.refunds.retrieve()**  
params: refund_id  
return: refund_object  

### Accounts  
**stripe.accounts.create()**  
params: type, country, email  
return: account_object   

**stripe.accounts.retrieve()**  
params: accounts_id  
return: account_object  

### Customers  
**stripe.customers.create()**  
params: email, source  
return: customer_object  

**stripe.customers.retrieve()**  
params: customer_id  
return: customer_object