# Création d'un Active Directory
## Avant propos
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

## Etape 2
Nous allons ensuite télécharger une ISO **Windows Server** ainsi que son **virtio**. Pour cela, dirigez-vous dans le disque que nous venons de creer sous notre hyperviseur. Dans l'onglet "ISO Images", nous cliquons sur le bouton "Download from URL".

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/7ca07b05-2903-44a6-a26d-1bc5a6c9d632)
</details>

Pour créer les machines virtuelles Windows Server 2022, nous aurons besoin de télécharger deux ISO :
1. L'image de Windows Server 2022 : https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US.
2. L'image virtio contenant les drivers nécessaires pour Windows : https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso.  

---
Une fenêtre va s'ouvrir où vous pouvez renseigner l'url d'installation de votre ISO, vous pouvez ensuite appuyer sur "Query Url" ce qui va compléter automatiquement les autres informations. Appuyez ensuite sur "Download".

![image](https://github.com/user-attachments/assets/99ac443a-c9e4-4ba7-9d60-ec329323c0c4)

Faites cela pour les deux liens ci-dessus.

## Etape 3
Nous devons maintenant créer notre VM (machine virtuel) qui va nous servir de Windows server. Dirigez-vous vers cette procédure pour réaliser cela : [Création d'un Windows Server](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Cr%C3%A9ation-d'une-VM-(Windows-Server)-dans-proxmox)

## Etape 4
Maintenant que notre VM est installe, Lancez-la et suivez cette procédure pour réaliser la configuration de votre "Windows Server" : [Procédure d'installation de notre Windows Server](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Installation-de-Windows-Server)

## Etape 5
Une fois que vous vous êtes log in à votre machine, patientez un petit peu et une fenêtre va s'ouvrir avec le logiciel Server Manager. Vous pouvez ensuite vous diriger vers le menu à droite dans "Local Server". Cela doit ressembler à quelque chose comme ça : 

![image](https://github.com/user-attachments/assets/5fea0fb9-847d-46b0-ab75-1098e69f8c56)

Nous reviendrons vers le menu local plus tard car d'abord nous devons paramètrer notre connexion à internet. Pour ce faire dirigez-vous dans l'explorateur de fichier et dans disque `D:/` et lancer le programme `virtio-win-gt-x64` Voici un tuto rapide pour initialisation du programme.

![image](https://github.com/user-attachments/assets/dc8c85b6-0098-4f8c-b080-9d4c95756a11)

<details>
  <summary>➤ Cliquez ici pour afficher le tuto d'installation</summary>
  
  
![image](https://github.com/user-attachments/assets/a25c7012-e065-4f0f-91c2-fa11b1d2278f)
![image](https://github.com/user-attachments/assets/1aaf3495-4fc0-4fe9-96e9-0c9ffefd146c)
![image](https://github.com/user-attachments/assets/98a7d208-6678-423b-8868-db7a89d52967)
![image](https://github.com/user-attachments/assets/2905d34f-effd-4298-b82f-ce49ca9b80c9)
![image](https://github.com/user-attachments/assets/b5e8fed5-c0dc-4d1d-989d-65a1e75f2eae)

</details>

## Etape 6
Nous devons maintenant attribuer une adresse ip à notre machine, pour ce faire dirigez-vous dans le **Controle Panel** > **Network et Internet** > **Network and sharing center** et cliquez sur **Change adapter settings** ici :  
![image](https://github.com/user-attachments/assets/871d67c4-e509-4634-b1e3-71fafe270c0a)

Appuyez ensuite avec un click droit sur **Ethernet** et selectionnez **Status** comme ceci :  
![image](https://github.com/user-attachments/assets/bb06d29c-e2ec-4f77-b943-d2acd1ef8f33)
  
Cliquez ensuite sur **Properties** comme ceci :  

![image](https://github.com/user-attachments/assets/9637288e-7a66-4c0a-b85a-0fc4096a2d50)  

Selectionnez ensuite **Internet Protocole Version 4** et cliquez sur **properties**

![image](https://github.com/user-attachments/assets/43c98a7a-42f7-4e44-a986-7cee7a1000a9)

Remplissez ensuite avec vos adresse ip  

![image](https://github.com/user-attachments/assets/775e728a-e6a0-4178-95ee-07126bab2fea)

---

Revenons maintenant à notre menu de base pour configurer les chose suivantes:  

![image](https://github.com/user-attachments/assets/a6ed6f94-c95d-4f25-9975-0e5b0b4d64c1)
![image](https://github.com/user-attachments/assets/8c2d4de1-bd97-4356-b91b-783f1c58ccaf)

## Références


