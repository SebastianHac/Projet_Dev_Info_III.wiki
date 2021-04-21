# Intitulé
En tant que formateur je souhaite avoir accès à une liste des participants afin de suivre leur progression.

## Description du client
« Je souhaite pouvoir voir en un coup d’œil l’avancement des étudiants dans leur formation en cours. Pouvoir voir s’ils ont été suffisamment présent dans le cas où je compte leur délivrer une attestation de suivi. J’aimerais aussi pouvoir répondre individuellement à des questions éventuelles sur ce qui a été vu / sera à voir. Ce qui serait sympa c’est éventuellement une sorte de "task list" pour me tenir au courant des éléments qu’ils ont revus/ qu’ils ont correctement compris. Dans la mesure du possible une fonctionnalité de tris pour pouvoir afficher les participants par formation. La plupart de ses points ne sont pas seulement là pour voir leur progression mais plutôt pour savoir, pour moi, s’il y a certains blocages dans ma formation, si cette dernière n’a pas besoin d’évoluer pour la rendre le plus accessible possible ».

NB : Le client souhaite donc une liste de tickets qui regroupe certaines informations tel que : un compteur de présence, une task list, une section commentaire (individuelle), le nom et prénom de la personne, afin de gérer ses participants.

## En résumé
Le formateur doit avoir accès à une liste de tickets sur lesquels seront présent (de gauche à droite) :
- Nom, prénom, formation suivie
- Une section commentaire
- Une "task list" où le participant devra lui-même cocher ce qu'il a travaillé avant la prochaine séance
- Un bouton qui incrémente un petit "compteur" auquel le formateur seulement aura accès (ce compteur affichera le nombre de séance auquel le participant a assisté)

## Les Prérequis
Avant de pouvoir réaliser cette fonctionnalité, il faudra s’assurer d’une bonne compréhension de la manière dont une liste Angular fonctionne.
(Le lien suivant renseigne sur le sujet : https://v5.material.angular.io/components/list/overview)

D'autres points sont également intéressants à revoir avant de se mettre au travail, comme :
* Les checkbox (lien : https://v7.material.angular.io/components/checkbox/overview)
* Les "comment sections" (lien : https://www.oreilly.com/library/view/mastering-angular-components/9781788293532/866fec62-5d7d-4500-be77-2644d8cd803c.xhtml)
* Les "cards" (lien : https://v5.material.angular.io/components/grid-list/overview)
* Les badges (pour notifier le formateur d'un nouveau commentaire, lien : https://www.freakyjolly.com/angular-material-notification-badge-numbers-with-customization-tutorial/#.YGQbYD86-Uk)

### Ressources API
Il est aussi nécessaire de bien comprendre l'API mise en place et savoir quelle ressource est nécessaire pour afficher ce que l'on veut.
Il est nécessaires de pouvoir accéder à l'ensemble des documents de la collection client pour en récupérer les informations : Nom, Prénom, Formation, nombre de présence...
Il faut également pouvoir modifier le nombre de présence en faisant une "update" (PATCH) des documents à chaque fois que le formateur utilisera le bouton pour incrémenter.

## Localisation
Comme nous utilisons la technologie Angular et que nous développons donc une « single page application », notre liste sera une section de la page. 
Après s’être enregistré, le client a accès à un menu (sur la gauche) des différentes sections (outils) qu’il va pouvoir utiliser.  Dans ce menu notre 3ème section se trouve être la section « Liste des Participants » qui sera utilisé pour cette liste de tickets. 

## Les tâches
Afin de réaliser au mieux cette fonctionnalité, je vais la subdiviser en taches chronologiquement pour avoir un fil conducteur (du développement):
1. Création d'une liste Angular qui récupère les données : Nom, Prénom, Formation ; et ce pour chaque client dans la collection "clients" de la base de donnée.
2. Création d'une carte (card) par client qui contient les informations vues précédemment
3. Ajout d'une checklist avec comme intitulé : "à venir".
4. Ajout d'un bouton avec compteur (côte à côte) qui incrémentera ce compteur de "présence" pour s'assurer de l'assiduité du participant
5. Ajout d'une section commentaire (avec zone de texte visible)

## Les critères d'acceptation
* la fonctionnalité sera admise comme étant complète dès lors que :
* le formateur a bien une liste de TOUS ses étudiants (récupéré depuis la DB)
* le formateur peut visualiser ses "apprentis" (Nom, Prénom, Formation) ainsi que le nombre de fois où ils ont été présent
* le formateur peut filtrer les participants
* le formateur peut accéder à la tasklist de chaque étudiant et peut visualiser facilement qui est à jour 
* l'utilisateur a accès à la section commentaire et peut l'afficher sur le site à l'aide d'un bouton
* le formateur arrive à répondre aux commentaires et à utiliser cette section facilement

***
Pour plus d'informations concernant la mise en page, consultez le fichier :"US-2 : Maquette".