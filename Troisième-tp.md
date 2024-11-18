# Création d'un Active Directory
## Explication
Active Directory (abrégé AD) est une base de données centralisée qui regroupe les informations relatives aux utilisateurs et aux ressources d'un réseau Windows, telles que les ordinateurs, les partages et les imprimantes. Élément central de l’infrastructure réseau Windows, il facilite la gestion des accès aux ressources (sécurité) et leur localisation.

## Etape 1
Nous allons commencer par supprimer l'espace de stockage ZFS précédemment créé sur les disques locaux de nos deux hyperviseurs. Celui-ci sera remplacé par un nouvel espace de stockage de type Directory, conçu pour accueillir les fichiers ISO des machines virtuelles Windows Server 2022, qui sont particulièrement volumineux.  

Nous devons aller sur l'un de nos hyperviseur, et selectionner ZFS puis cliquez sur notre disque et appuyez sur "More" en haut à droite. Appuyez sur "Destroy" pour supprimer ce disque.  

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/1614107a-48ad-4148-922b-b6d705647481)
</details>

---

Une fenêtre va alors s'ouvrir pour vous demander de confirmer la suppression, pour se faire insérez le nom de votre volume et appuyez sur le bouton "Remove".  

![image](https://github.com/user-attachments/assets/58d6a9c8-dc11-4e85-8794-1549ca2cc493)

## Etape 2
Nous allons remplacer le ZFS en créant deux espaces de stockage de type Directory.

Le premier sera créé sur notre hyperviseur "hyp-stu-131". Pour cela, nous accédons à l'onglet "Disks", puis au sous-onglet "Directory". Nous cliquons sur le bouton "Create: Directory", puis sélectionnez le premier disque disponible comme emplacement de stockage et n'oubliez pas de le nommer.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/2cdd0017-ebb9-4060-ae83-27b6629685fa)
</details>

---

Le deuxième cluster va être directement créé sur le "Datacenter" puis dirigez-vous dans "Storage et cliquez sur le bouton "Add", selectionnez ensuite "Directory".  

Nous allons dans un premier temps, selectionner dans "Node" l'hyperviseur où nous allons installer notre windows server afin qu'il puisse accéder à cet espace de stockage et choisissez "ISO image" pour le "Content" car cet espace servira à stocker les images ISO des machines virtuelles. N'oubliez pas de le nommer. Vous pouvez ensuite appuyer sur "Add"

![image](https://github.com/user-attachments/assets/a3b704a0-f76a-4b6a-a087-42ac09d4bb90)

### Remarque 
Vous pouvez selectionner nos 2 hyperviseur lors du choix du "Node" pour que les deux hyp aient accès à l'espace de stockage.