Comment ça des tests fonctionnels, des TNR, pas pour moi je fais du code divin ! En plus pendant trois jours ! Elle est où la corde ?

Dans le cycle d'une application avant toute release, normalement une série de tests de non-régression doit donc s'effectuer afin de fournir un produit stable et sans régressions.

Ces tests complètement différents des tests unitaires qui eux ont la chance d'être automatisé, s'effectue principalement à la main avec un immense fichier Excel contenant toutes les étapes.

`La page de connexion s’affiche ?`

Hop une petite croix dans la colonne « Valide », premier test validé ! Maintenant plus que trois cents tests à terminer.

Si vous avez de la chance, ces tests peuvent être réalisé par une équipe dédiée et donc vous sauver la vie mais généralement c'est à vous en bon développeur de les réaliser.

En bon informaticien, on m'a toujours expliqué que l'on devait être le plus feignant.

J'ai donc adopté cette philosophie tout au long de ma carrière, lorsqu’une tâche manuelle devait être réalisé plus de trois fois, ma première pensée était mais comment automatiser cela ?

Une idée a alors germé, comment serait-il possible d'automatiser ces tests, tout en gardant son but principal de non-régression et de ne pas tomber dans du test unitaire, voir même d'industrialiser ce système.

Quelle technologie utilisée ? Elle doit être accessible par l'ensemble de l'équipe et relativement simple puis comment visualiser les résultats pour que cela soit pertinent.

Tout en sachant que mes points d'entrées et sorties des applications à tester étaient :
* Helm / K8S
* Docker
* Gitlab
* IAM pour l’authentification

Après de moult recherche, voici la liste des technologies potentiellement utilisées :
* K3S
  * Gestion de l'hébergement sur un serveur privé permettant une meilleure gestion
* Nodered
  * Ordonnanceur permettant le lancement manuel ou distant des installations / tests
* Ansible
  * Gestion de l'installation automatisé des applications
* K6
  * Détournement de son utilisation première pour réaliser des tests des API 
* Selenium
  * Test de l'IHM des applications
* InfluxDb
  * Stockage des résultats des différents tests
* Grafana
  * Visualisation des résultats

Tout ça fonctionnant selon le principe suivant :
 
![tnr drawio](https://github.com/Cittjr/tnr/assets/91184090/a3166ad6-b01f-4f60-a0d9-f683b163fc05)

Comment organiser toutes ses petites briques pour quelles fonctionnes entre elles, première étape définir qui va ou, et finalement seul deux « namespaces » sont requis.

Le premier contenant l’intégralité des outils et leur exécution et un deuxième ne contenant que les applications à tester.
 
![tnr-namespace drawio](https://github.com/Cittjr/tnr/assets/91184090/cab193ff-1bf6-4484-bdf6-03c96fb904a3)

Mais pourquoi ?

Tout simplement afin d’éviter que les informations des outils polluent les résultats et les informations de la « kubelet » de mes applications.

Eh Oui ! autant profiter de se système pour vérifier que mes applications ne font pas des pics de CPU trop important lors de mes tests et aussi de connaitre si elle engendre des pertes mémoire, car en lançant les tests tous les jours cela permet de vérifier que leurs mémoires n’explosent pas dans le temps.

Une pierre deux coups !

Mais pourquoi Nodered ? Il est plus utilisé dans la domotique ou l’IOT !

Dans notre cas de figure, cet outil remplit surtout nos cas de déclenchement, que cela soit par « Webhook », manuellement et planifié.
 
![tnr-nodered drawio](https://github.com/Cittjr/tnr/assets/91184090/aaab9a02-c7b8-435c-8329-07929af0356a)

De même Nodered dispose d’une très grande communauté avec la mise a disposition de multiples palettes et aussi de créer ses propres palettes.
