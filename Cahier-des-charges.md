Cahier des charges à la demande de l'inspecteur Scott Détective

## Présentation du client 
L’inspecteur Scott Détective est à la tête des enquêtes criminelles du commissariat de Cyberville. Il enquête sur le terrain depuis plusieurs années déjà, traque des indices, interroge les suspects et fait éclater la vérité au grand jour. Avec son équipe, ils sont chargés de résoudre des affaires complexes en organisant beaucoup de preuves, de gérer des suspects et d’assurer un suivi continu des affaires.  


## Présentation du projet 
L’inspecteur Scott Détective trouve que la gestion des preuves, des victimes, des suspects et des affaires en cours sur une scène de crime est compliquée du fait que tout n’est pas centralisé. L’inspecteur Scott Détective trouve qu’il y a beaucoup de rapports à produire pour son chef et il n’a pas confiance en Internet.  

L’inspecteur Scott Détective souhaiterait un outil local qui pourrait lui permettre de centraliser toute la gestion d’une enquête criminelle ainsi que la rédaction automatique de rapports.  

## Objectif du client
L’objectif de ce projet est de centraliser les informations et d’automatiser la rédaction de rapports afin de faciliter les enquêtes mais aussi de réduire le temps de celle-ci. 

## Intervenant
Le client est l’inspecteur Scott Détective 

Le prestataire, EPHEC-TI, représenté par Khasan Aktamirov et Guillaume Delferiere, élèves de deuxième année. 

## Cibles / Utilisateurs
Le produit est destiné à l’usage de l’inspecteur Scott Détective ainsi qu’à son équipe d’enquêteur comprenant les enquêteurs, les superviseurs et les experts scientifique.  

## Demandes fonctionnelles 
#### Gestion des affaires criminelles 
Concernant la gestion des affaires criminelles, le programme doit être capable de créer, modifier et suivre une affaire (type de crime, localisation, statut, etc..) et d’associer des suspects, témoins et victimes à chaque affaire.  

#### Gestion des preuves 
Le programme doit pouvoir enregistrer les preuves qui ont été recueillie sur la scène de crime avec une description détaillée. L’inspecteur Scott Détective aimerait pouvoir classer les preuves par types (biologique, électronique, armes, etc..) et pouvoir archiver les preuves après analyse. 

#### Gestion des suspects et témoins 
L’inspecteur Scott Détective souhaiterait pouvoir suivre les informations des suspects (nom, physique, historique criminel) et pouvoir associer des suspects à plusieurs affaires avec une traçabilité de leurs relations avec les victimes ou autres suspects. Le programme doit être capable de gérer les témoignages et les alibis.  

#### Rapports de l'enquête
Le programme doit être capable de générer automatiquement des rapports d’avancement de l’enquête (statistiques, preuves traitées, etc..) et pouvoir les exporter en format PDF ou Excel. 

#### Accès sécurisé et journalisation
Le programme doit pouvoir gérer les utilisateurs avec différents niveaux d’accès et assurer la journalisation des actions pour assurer une traçabilité des modifications.

#### Recherches et filtres
Le programme comporte des fonctionnalités avancées de recherche par noms, type de preuve, affaire, etc... 
Le programme intègre aussi des filtres pour trouver des informations spécifiques rapidement. 

## Contraintes
#### Environnement de travail
L’inspecteur Scott Détective voudrait que le système puisse fonctionner sans internet de façon locale pour des raisons sécurité. Le programme doit aussi être compatible sur Windows 10 ou une version ultérieure. 

#### Architecture système 
Le système doit suivre une architecture client-serveur installé localement sur un serveur du commissariat. Le programme utilise une base de données relationnelle (PostgreSQL ou MySQL) pour stocker les données des affaires. Le programme doit être capable de supporter un accès multi-utilisateur avec une gestion des conflits en temps réel.  

#### Sécurité
L’inspecteur Scott Détective souhaiterait le chiffrement des données sensible (preuves, informations sur les suspects) ainsi qu’une authentification forte avec potentiellement une double vérification. Le programme devrait effectuer des sauvegardes automatiques et régulières des données sur un serveur interne. 

#### Performance 
Le programme doit être capable de gérer au minimum 5.000 affaires et 10.000 preuves sans ralentissement et le temps de réponses d’une opération doit être inférieur à 2 secondes. 

#### Stockage 
Le stockage doit se faire en local avec des sauvegardes régulières.
Les mises à jour doivent se faire uniquement via un support physique (clé usb, disque externe) et sans connexion internet.

## Chartes graphique / ergonomie
L’inspecteur Scott Détective désire une charte graphique simple et intuitive pour faciliter la prise en main du programme par des enquêteurs non techniques.  

Pour la simplicité, l’inspecteur Scott Détective désire une interface claire, facile à naviguer avec des menus simple et une prise en main rapide pour les utilisateurs.  

Concernant la navigation intuitive, l’inspecteur Scott Détective désirerait un menu vertical avec un accès rapide aux fonctionnalités principales (Affaires, Preuves, Suspects, Témoins, Rapports). 

Concernant l’affichage à l’écran, l’inspecteur Scott Détective souhaiterait une page d’accueil avec un tableau de bord affichant les affaires en cours, leur statut et la priorité. Les formulaires doivent être simples et bien organisés pour ajouter ou modifier des informations comme les preuves et les suspects. 

L’inspecteur Scott Détective aimerait l’option d’un mode sombre pour améliorer le confort visuel dans les environnements à faible luminosité. 

Concernant l’ergonomie, l’inspecteur Scott Détective souhaiterait pouvoir consulter plusieurs affaires ou suspects simultanément (multi-fenêtres). Il souhaiterait aussi pouvoir personnaliser certains écrans en fonction des besoins des utilisateurs. 

## Budget 
Le budget total pour le projet de gestion des enquêtes criminelles est d’environ 80.000€. Voici la répartition de ce budget :  

- Développement logiciel : 50.000€ 
- Infrastructure matérielle : 10.000€ 
- Licences et logiciels tiers : 5.000€ 
- Test et validation : 10.000€ 
- Maintenance annuelle : 5.000€ 

## Planification 
Le projet est prévu sur une période de 7 mois avec le travail répartit comme suit :  

Phase de conception : 1 mois 
- Elaboration des spécifications détaillées, design de l’interface et définition des besoins techniques 

Phase de développement : 4 mois 
- Création du système, incluant les modules de gestion des affaires, des preuves, des suspects et des rapports  

Phase de test et de validation : 2 mois 
- Vérification de toutes les fonctionnalités, tests de sécurité et performance, correction des bugs
 
Cette planification implique des itérations dont chacune donnera lieu à une livraison partielle du produit afin de permettre des tests progressifs et des ajustements en fonction des retours 

## Prototype 
Pour l'instant, aucun prototype n'a été mis en place .

## MVP (Minimum Viable Product)
#### Gestion des affaires criminelles 
- Création et modification de chaque dossier d'affaires avec des informations de bases (type de crime, lieu, statut, date d'ouverture)
#### Enregistrement des preuves
- Manière simple de documenter chaque preuve collectée sur le terrain, avec une description et la possibilité de les classer selon leurs types (échantillons biologiques, électroniques, armes,...) 
#### Suivi des suspects et témoins
- Moyen d'enregistrer les suspects et témoins associés aux affaires, avec leurs descriptions et liens potentiels avec d'autres affaires ou victimes
#### Rapport de suivi
- Générer des rapports d'avancement, en format PDF ou Excel pour voir d'un coup les actions réalisées et les preuves traitées
#### Recherche rapide 
- Option pour effectuer une recherche par nom, type de preuve ou affaire

## Lien avec le chatBot 
https://chatgpt.com/g/g-OZOQnFjiS-dev-2-scott-detective/c/671612a1-6658-800f-a454-2cd62afc72fd 
https://chatgpt.com/share/67161b1b-0cc4-8003-b18b-eb37e4e03afe 