
<img width="1078" alt="Diagramme UML Final" src="https://github.com/user-attachments/assets/7072e9de-c667-487f-bca4-e3cbee59a889">




#### Informations générales sur le diagramme 
- Une enquête peut contenir plusieurs preuves et une preuve ne peut pas apparaitre plusieurs fois dans une enquête 
- Une enquête peut contenir plusieurs suspects et un suspect ne peut pas apparaitre plusieurs fois dans une enquête
- Une enquête peut contenir plusieurs témoins et un témoin ne peut pas apparaitre plusieurs fois dans une enquête
- Un Superviseur hérite des données d'un utilisateur
- Un expert scientifique hérite des données d'un utilisateur
- Un enquêteur hérite des données d'un utilisateur
- Un administrateur gère les différents utilisateurs présents 
- La journalisation des actions va permettre d'enregistrer, en temps et en heure, les différentes actions qu'un utilisateur peut entreprendre 

###### La classe "Enquete"
Dans cette classe, nous avons 4 variables privées de string et 2 variables privées de type date. Nous avons aussi 3 méthodes pour créer une enquête, la modifier et la clôturer.

###### La classe "Preuve"
Dans notre classe, nous avons 3 variables publiques de types string.
Nous avons aussi 4 méthodes privées pour cette classe qui vont nous permettre d'ajouter, de trier, d'analyser et d'archiver les preuves

###### La classe "Témoin" 
Dans cette classe, nous avons 3 variables publiques de type string. Nous avons aussi 2 méthodes privées qui nous servirons d'ajouter un témoin et de modifier son témoignage.

###### La classe "Suspects"
Dans cette classe, nous avons 6 variables publiques toute de type string. Nous avons aussi 2 méthodes privées qui nous servirons d'ajouter un suspect ou de le modifier. 

###### La classe "Rapport"
Dans cette classe, nous avons 3 variables publiques de type string et une variable publique de type date. Nous avons aussi une méthode privé qui nous servira à générer un rapport. 



###### La classe "Administrateur"
La classe administrateur contient 2 variables publiques de type string et une variable de type string. Nous avons aussi dans cette classe, 2 méthodes qui nous permettrons de gérer les utilisateurs et gérer leurs accès.

###### La classe "Utilisateurs"
Dans cette classe, nous avons 3 variables publiques de type string et une variable de type int. Nous avons aussi 2 méthodes privées pour pouvoir consulter l'enquête et pouvoir suivre l'enquête. Cette classe a accès à la classe Enquete pour 

###### La classe "Superviseur"
Cette classe hérite des variables de la classe "Utilisateurs". Cette classe a aussi 2 méthodes privées qui vont permettre de valider et clôturer l'enquête. 

###### La classe "Expert scientifique"
Cette classe hérite des variables de la classe "Utilisateurs". Cette classe a aussi 2 méthodes privées qui vont permettre d'analyser les preuves et de les archiver. 

###### La classe "Enquêteur" 
Cette classe hérite des variables de la classe "Utilisateurs". Cette classe a aussi 3 méthodes privées qui vont permettre d'ajouter des enquêtes, d'ajouter des preuves et de générer un rapport. 

###### La classe "Journalisation Actions"
Cette classe contient 3 variables publiques de type string et une variable publique de type date. Cette classe a aussi une méthode privée qui va nous permettre d'enregistrer les actions faites par les utilisateurs sur l'enquête. 