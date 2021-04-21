
# Intitulé 

En tant que "client" je souhaite pourvoir envoyer "une alerte" par mail afin d'informer mes "étudiants" sur les des éventuels modifications liées au cours .

## Description client :
"Je souhaites, une fois sur la page de l'application, pouvoir contacter tous les étudiants via un e-mail. Pour les informer sur la bonne tenue ou annulation du cours ou sur une modification de la matière qui sera abordée. Je veux donc que lorsque je clique sur le "bouton contacté" dans la formation les mails des étudiants inscrits soient placés dans la sections destinataires. Je n'aurai plus qu'à écrire mon mail et l'envoyer à tous en un clique. "
## En résumé: 
* Le client doit avoir accès à la page de gestion de sa formation. 
* Il aura ensuite une "bouton-onglet" (contact) permet de modifier le component central de la page qui se "transforme alors en rédacteur de mail.. 
* La partie destinataire sera remplie avec les emails des tous les étudiants inscrits. 
* Le formateur n'aura plus qu'a envoyé le mail après l'avoir écrit.  
* Il voit un pop up d'alerte lui notifiant le succès ou l'échec de l'envoie du mail.  

## Les prérequis: 
Afin de réaliser au mieux cette fonctionnalité, il faudra s'assurer de la bonne compréhension de ces différents point: 
* Les components Angular
* Récupération de données dans la db et intégration au site en un clique (lorsqu'on clique sur contact import des mails de tout les étudiants dans la partie "destinataire" du mail) 
* Les fenêtres pop up et comment les placer sur la page
* Les messages d'alerte pour confirmer que la tache est bien réalisée ou qu'il y a eu une erreur (de type: message envoyé/erreur message non envoyé)  
 
## Localisation: 
Etant donné qu'on utilise une single page application, l'accès à cette "page" se fera dans la liste des fonctionnalités qui sera sur le bord gauche de l'écran. Ainsi lorsque le client clique sur "contact" une modification se fera au niveau du Component central et il lui restera plus que la rédaction de son email   

## Les tâches: 
* créer bouton contact dans le component de fonctionnalités
* Faire appelle a la liste des emails clients lorsqu'on appuie sur contact 
* créer un environnement "email" qui sera affiché dans le component principal avec la partie destinataire déjà rempli par l'appelle de la liste 
* un bouton envoyer qui enverra le mail a tous.
* une alerte qui informe l'utilisateur de la réussite ou l'échec