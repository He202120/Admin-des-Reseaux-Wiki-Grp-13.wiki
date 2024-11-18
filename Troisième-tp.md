# Création d'un Active Directory
## Explication
Active Directory (abrégé AD) est une base de données centralisée qui regroupe les informations relatives aux utilisateurs et aux ressources d'un réseau Windows, telles que les ordinateurs, les partages et les imprimantes. Élément central de l’infrastructure réseau Windows, il facilite la gestion des accès aux ressources (sécurité) et leur localisation.

## Etape 1
Nous allons commencer par supprimer l'espace de stockage ZFS précédemment créé sur les disques locaux de nos deux hyperviseurs. Celui-ci sera remplacé par un nouvel espace de stockage de type Directory, conçu pour accueillir les fichiers ISO des machines virtuelles Windows Server 2022, qui sont particulièrement volumineux.  

Nous devons aller sur l'un de nos hyperviseur, et selectionner ZFS puis cliquez sur notre disque et appuyez sur "More" en haut à droite. Appuyez sur "Destroy" pour supprimer ce disque.  

![image](https://github.com/user-attachments/assets/1614107a-48ad-4148-922b-b6d705647481)
