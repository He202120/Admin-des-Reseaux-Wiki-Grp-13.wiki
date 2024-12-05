# Création d'un Active Directory
Labo réalisé par Charlier Martin et Zanmo Wilfried
## Avant propos
Active Directory (abrégé AD) est une base de données centralisée qui regroupe les informations relatives aux utilisateurs et aux ressources d'un réseau Windows, telles que les ordinateurs, les partages et les imprimantes. Élément central de l’infrastructure réseau Windows, il facilite la gestion des accès aux ressources (sécurité) et leur localisation.  

Dans le cadre de ce laboratoire, nous allons créer 2 VMs:
* Une VM qui nous servira de Windows Server
* Une VM qui nous servira de client (Windows)

La Machine Windows Server accueillera:
*  Active Directory
* Domain Service
* DNS
* DHCP
* File Sharing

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

Comme pour le ZFS de votre Datacenter, il faudra aussi le supprimer au niveau de vos hyperviseur. Vous pouvez donc refaire la même manipulation qu'au-dessus mais sur **hyp-stu-GID** voici un screenshot pour vous aider.
<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/dd3d3b10-e59e-495b-a3bb-64f1aaef0651)
</details>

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

## Etape 7
Revenons maintenant à notre menu de base qui se trouve sur le Server manager puis dans **local server** pour configurer les chose suivantes: 
* Changez le nom de votre serveur. 
* Configurez le bon fuseau horaire.

---
### Configurez le bon fuseau horaire

Voici la liste des instructions:
1. Cliquez sur la date en bleu à côté de Time zone.
2. Puis appuyez sur Change time zone.
3. Selectionnez votre fuseau horaire, ici Brussels
4. Confirmez ensuite avec OK

![image](https://github.com/user-attachments/assets/ebae60ec-54ce-44b0-a1f5-ce1463d41e3b)

---
### Changez le nom de votre serveur

Voici la liste des instructions:
1. Cliquez sur le nom en bleu à côté de Computer name.
2. Puis appuyez sur Change.
3. Mettez le nom que vous souhaitez
4. Confirmez ensuite avec OK

![image](https://github.com/user-attachments/assets/b421981e-0026-4199-a518-fa6e36d97389)

Vous pouvez aussi ajouter un domain.

![image](https://github.com/user-attachments/assets/def4b056-61d1-49ba-b3fb-7f5d5bbd2e56)


## Etape 8 : Configuration des Roles et des Features  

Nous allons maintenant choisir les rôles et les features qui nous permettront le bon fonctionnement de nos différents services comme le DHCP, DNS et AD-DS (Active Directory Domain Services). Si nous ne les installons pas, ils n'apparaîtront pas sur notre Server Manager.

![image](https://github.com/user-attachments/assets/11bd6662-6970-401b-bb9d-0b8f4a04cce3)
![image](https://github.com/user-attachments/assets/cfe16685-9a99-40b0-b87c-319c1ead168b)
![image](https://github.com/user-attachments/assets/52973ed6-c819-4903-9347-35e2a4f6850e)
![image](https://github.com/user-attachments/assets/82280f81-4fac-4079-bbf5-cadaacab5276)
---
### Server roles
Nous allons maintenant choisir les roles que nous voulons pour notre serveur dans notre cas nous avons besoin de: 
* AD-DS (Active Directory Domain Services)
* DHCP
* DNS
* File and Storage Services
---
### Ajout AD-DS (Active Directory Domain Services)
![image](https://github.com/user-attachments/assets/78a91705-f57a-440a-8a6b-11f66362f8e6)
![image](https://github.com/user-attachments/assets/cb72dfcc-53b3-4fea-9808-367cced25fbd)
---
### Ajout DHCP Server
![image](https://github.com/user-attachments/assets/e03b2d74-93a3-49c9-b1a6-395c36f374fa)
![image](https://github.com/user-attachments/assets/d7fef3f8-c7df-4590-851d-a6c54bb4d4ec)
---
### Ajout DNS Server
![image](https://github.com/user-attachments/assets/ff53fec3-e42f-4b3e-97d7-99e33db54df6)
![image](https://github.com/user-attachments/assets/4db919da-0d7b-48dd-b6e1-563a81eaf0ea)
---
### Features
![image](https://github.com/user-attachments/assets/a479363d-66d5-432d-895e-4e8d07680422)
---
### AD-DS
![image](https://github.com/user-attachments/assets/8dd9e070-cad2-4886-9116-6218f7b63f64)
  
**appuyez sur next pour le reste, jusqu'à confirmation**
---
### Confirmation de la configuration
![image](https://github.com/user-attachments/assets/09975f53-2baa-4bbc-a986-8418ae1e0d5b)
---
### Progression d'installation
![image](https://github.com/user-attachments/assets/e8b43a27-14f6-4b5a-87ba-ad2690815155)


## Configuration du contrôleur de domain
Une notification est maintenant apparu dans notre boîte de notification. Cliquez sur le petit drapeau en haut à droite et cliquez sur `Promote this server to a domain controller`
![image](https://github.com/user-attachments/assets/5050c7d7-97ff-4610-a880-6c75b96780e5)
![image](https://github.com/user-attachments/assets/50a9996b-36e6-4f9c-89f7-2ea823f90e69)
![image](https://github.com/user-attachments/assets/1cfff88d-f663-4aca-b903-ee843ad08102)
Laissez les options par défault jusqu'à l'installation final
![image](https://github.com/user-attachments/assets/69a46e48-d5c2-4fde-9b43-bc6c4963eff3)
![image](https://github.com/user-attachments/assets/8b1b61f8-1425-4a7e-b57f-e350006a97f9)

Un fois l'installation terminer la VM va redemarrer et on peut voir ceci au lancement de notre Windows 
![image](https://github.com/user-attachments/assets/8fc5301d-7ebf-45ba-abc5-1df2a1407314)



## Création des différentes parties de Active Directory
Nous allons maintenant nous occuper de créer les différentes intervenants de notre Active Directory. Tout d'abord nous aurons les utilisateurs qui sont souvent associés aux employés. Ensuite, nous aurons les groupes qui vont nous permettre de regrouper nos utilisateurs. Pour finir, nous aurons les ordinateurs qui vont représenter les différentes machines de notre système. Petit récap, nous aurons donc:  
* utilisateurs
* groupes
* ordinateurs

### Création utilisateurs
Nous allons commencer par les utiliseurs, Pour ce faire rendez-vous dans sur la machine Server et suivez ces étapes:  
<details>
  <summary>➤ Cliquez ici pour afficher les étapes à suivre</summary>

  ![image](https://github.com/user-attachments/assets/20379ab9-7ebd-4094-aa2a-434e338ea15d)  

  Nous allons dans form13.lab, faites clique-gauche dessus, sélectionnez ensuite la création d'un nouvel objet (le carré rouge au-dessus sur la capture d'écran qui suit)  

  ![image](https://github.com/user-attachments/assets/35cbcf0e-25f8-4807-9a4b-23832c80cfab)  

  Vous allez vous diriger sur le nouveau dossier que nous venons de créer **utilisateurs**, ensuite vous pouvez sélectionner la création d'un nouvel utilisateur (rectangle rouge au-dessus de la capture d'écran qui suit)  

  ![image](https://github.com/user-attachments/assets/9cb34a3e-a4bc-4a05-8b65-a1ca1d4ce7a1)  

  Une fenêtre va alors apparaître, et vous devez rentrer les informations suivantes:  
  1. Votre Nom
  2. Votre Prénom
  3. Votre Nom et Prénom
  4. Le début de votre mail
  5. Votre ID de connexion windows  

  ![image](https://github.com/user-attachments/assets/384dff01-7979-4a1d-adb4-dc2d5b494014)  

  Vous allez ensuite devoir choisir un mot de passe pour le compte que vous venez de créer. Petit conseil, utilisez un mot de passe robuste et sélectionnez l'option 'User must change password at next logon' ce qui permettra à l'utilisateurs de modifier sont mot de passe à la première connexion.  

  ![image](https://github.com/user-attachments/assets/d5149e0e-7fa0-40c6-8c94-56bb6ed4ee95)

</details>

### Création d'un groupe
Nous allons ensuite créer un groupe pour nos utilisateurs, Pour ce faire rendez-vous dans sur la machine Server et suivez ces étapes:  
<details>
  <summary>➤ Cliquez ici pour afficher les étapes à suivre</summary>

  Vous devez alors faire comme pour les utilisateurs, dans le répertoire `form13.lab` nous allons ajouter un dossier **groupes**. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/dd10369c-d11c-429b-afb9-566e3b3a0b4d)  

  Appelez le **groupes**  

  ![image](https://github.com/user-attachments/assets/e35224e1-59e5-4d2a-bfbd-020aef1ddb19)  

  Nous allons ensuite créer notre groupe dans le répertoire, pour ce faire cliquez-gauche sur le nouveau dossier **groupes** et cliquez sur la petite icone dans le rectangle rouge au-dessus sur l'image ci-dessous. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/e44559ef-20f2-4d2a-a29b-5f47f5da4a12)  

  Une fenêtre va alors apparaître, vous devez renseigner un nom et le reste peut être laisser par défaut. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/bae0eaf5-58d4-446c-8d45-b8b81a604368)  

</details>



![image](https://github.com/user-attachments/assets/4e81a250-1315-4e8a-9a73-99863abee185)
![image](https://github.com/user-attachments/assets/aee3b0eb-e9a6-4687-800a-71105789b424)
![image](https://github.com/user-attachments/assets/dd779b77-9c0f-46df-9c41-889da7123207)
![image](https://github.com/user-attachments/assets/75fbca4c-431a-42fc-a337-eb1dc1956534)
![image](https://github.com/user-attachments/assets/d2ad7087-b3e7-44cb-bba8-1af7eaac6081)
![image](https://github.com/user-attachments/assets/25901062-b863-4bad-8d54-91941c5684cd)
![image](https://github.com/user-attachments/assets/3284206c-e8ef-4b12-887c-1d2b2117a9ad)  
coucou  
![image](https://github.com/user-attachments/assets/d82eb92c-c751-4fbf-a526-bcb9f4425399)
![image](https://github.com/user-attachments/assets/91f92d8c-7634-47e7-a0c6-97ce33c94ffc)
![image](https://github.com/user-attachments/assets/75e49310-0e0b-46cc-8697-319d21bebc8a)
![image](https://github.com/user-attachments/assets/eb2a9cbb-6474-401c-b6db-d3c6c4c325d7)
![image](https://github.com/user-attachments/assets/d461d973-d9e0-4dd2-b50d-3f30e3c256a5)
![image](https://github.com/user-attachments/assets/236a72c6-2cf7-47bc-9c95-ec37fb2ca938)

## Configuration de la machine client
Nous allons maintenant configurer la machine qui va nous servir de client. Pour cela nous allons réutiliser notre ISO windows server pour avoir une machine windows mais nous n'exploiterons pas les fonctionnalités Server Controller. Une fois notre machine installée (Vous pouvez refaire à l'identique les premières Etapes pour creer votre VM), nous devons lui attribuer une ip tout comme la machine server mais cette fois elle doit être dans le sous-réseaux `10.13.2.0` et on doit **ABSOLUMENT** lui donner l'ip de la machine server (`10.13.1.1`) comme DNS. Voir ci-dessous.  

![image](https://github.com/user-attachments/assets/0fa95eb0-4b39-4c23-aeab-4db601629a3a)

Une fois votre machine redemarrée, vous pouvez comme pour la machine server aller lui donner un nom et un domaine, qui dans notre cas sera celui de notre windows server `formation-13.lab`. Voir les étapes ci-dessous 
<details>
  <summary>➤ Cliquez ici pour afficher les étapes à suivre</summary>

  Vous pouvez double-cliquer sur le nom en bleu.  

  ![image](https://github.com/user-attachments/assets/599c5107-c85c-4707-8c70-e353eef16549)  

  N'oubliez pas d'appliquer sur OK.  

  ![image](https://github.com/user-attachments/assets/58efedd7-5019-46a0-b116-1e170df2e2ae)  

   Après cela une fenêtre vous demandant un mot de passe et votre nom d'utilisateur va s'ouvrir, il s'agit du mot de passe et du nom d'utilisateur que vous avez assigné à votre utilisateur du côté du Server.  

  ![image](https://github.com/user-attachments/assets/412d4c08-b64b-447d-9a94-63e1fb1da489)  

  Vous devez alors recevoir un message de confirmation comme ceci:  

  ![image](https://github.com/user-attachments/assets/06df2c9f-d1fa-4943-8811-5503efedf69c)

</details>

## Déplacement de la machine dans l'Organizational Unit
Nous allons maintenant déplacer l'ordinateur que nous venons de connecter à notre domaine (notre machine client) vers l'Organizational Unit. Pour ce faire rendez-vous dans sur la machine Server et suivez ces étapes: 

<details>
  <summary>➤ Cliquez ici pour afficher les étapes à suivre</summary>

  ![image](https://github.com/user-attachments/assets/12d34229-08f3-418b-9349-484579b1f1bc)  

  Une fenêtre comme celle-ci va alors s'ouvrir, vous pouvez vous diriger dans **Computers** pour voir que votre machine client à bien été détecté  

  ![image](https://github.com/user-attachments/assets/10da7207-c775-42b4-9af7-ea5a8b44df06)  

  Vous pouvez maintenant faire glisser notre machine **WIN-CLIENT** en maintenant votre click-droit souris et le faire glisser dans **ordinateurs**. Une fois cela fait vous devriez recevoir un message d'alert comme ceci qui vous pouvez accepter en cliquant sur "Yes"  

  ![image](https://github.com/user-attachments/assets/6f437b94-b4ac-4bb8-a97c-47547cf14d3a)  

</details>

## Implémentation du GPO (Group Policy Object)
C'est un outil qui va nous servir à contrôler les paramètres des utilisateurs et ordinateurs dans notre réseau. Pour ce faire rendez-vous dans sur la machine Server et suivez ces étapes:  

<details>
  <summary>➤ Cliquez ici pour afficher les étapes à suivre</summary>

  ![image](https://github.com/user-attachments/assets/1b797268-8295-4d5a-8b18-a73f21b62e3d)  

  Une fenêtre comme celle-ci devrait s'ouvrir, où vous pouvez déjà vous diriger dans Domains > formation-13.lab > Group Policy Objects. Vous pouvez ensuite double cliquer sur Group Policy Objects.  

  ![image](https://github.com/user-attachments/assets/632146af-ee17-4309-b383-977444e06076)  

  Une fois dedans, vous pouvez voir à votre droite qu'il existe déjà 2 fichiers de Policy, nous allons en creer un nouveau. Pour ce faire, cliquez droit et selectionnez "New". Comme ceci:  

  ![image](https://github.com/user-attachments/assets/6896e3b1-7151-44de-8f58-ec9fe1b5da82)  

  Vous pouvez la nommer comme vous le souhaitez, ici nous l'appelons "Groupe 13 Policy".  

  ![image](https://github.com/user-attachments/assets/6f5d5a5e-ba82-4124-8622-10128ff09d4f)

</details>

## Implémentation du NTP (Network Time Protocol)
Il va nous servir ici à synchroniser l'heure entre nos différents appareils (client), ce qui est indispensable au bon fonctionnement de certaines applications. Pour ce faire rendez-vous dans sur la machine Server et suivez ces étapes:  

<details>
  <summary>➤ Cliquez ici pour afficher les étapes à suivre</summary>

  ![image](https://github.com/user-attachments/assets/e20b6dc0-5057-4f82-a3fa-ada166688050)  

  Toujours au niveau de nos "Group Policy Objects" comme pour la configuration de notre GPO. Nous allons maintenant faire clique-droit sur la Policy que nous venons de creer qui devrais s'appeller "Group13 Policy" et selectionner **Edit**. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/8c864c4d-3580-4919-a075-61c49b8382d8)  

  Vous allez apparaître sur une fenêtre comme cela et vous pouvez alors vous diriger dans `Computer Configuration > Policies > Administrative Templates... > System > Windows Time Service > Time Providers`. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/2a47e58a-72e7-437e-8643-d4fad80b1ff7)  

  Vous pouvez alors cliquer-gauche sur 'Time Providers'  

  ![image](https://github.com/user-attachments/assets/4461b7fa-1db8-43d9-9cf3-c36be46c184e)  

  Vous allez alors votre à votre droite qu'il y a 3 fichiers dans le dossier 'Time Providers'. Voici ce qu'il faut faire sur chaque de ces fichiers:  
  1. Faites un double click dessus et activez l'option Enable qui se trouve à droite.
  2. Faites un double click dessus et activez l'option Enable qui se trouve à droite.
  3. Ne faites rien dessus.  

  ![image](https://github.com/user-attachments/assets/21aa9302-3fe7-4863-9138-92c4baf264af)  
  ![image](https://github.com/user-attachments/assets/acfdeb33-550f-4ec8-bb75-c3b186b1b2ce)  

  Vous pouvez alors vérifier que vos 2 fichiers sont bien passé en 'Enabled'  

  ![image](https://github.com/user-attachments/assets/8655104c-6e5c-4b94-8c5f-85a632886808)

</details>

## Configuration de la Password Policy (politique de mot de passe)
C'est un ensemble de règles pour renforcer la sécurité des mots de passe pour nos comptes utilisateurs (client). Pour ce faire, restez dans le menu où nous étions précédemment et suivez ces étapes:  

<details>
  <summary>➤ Cliquez ici pour afficher les étapes à suivre</summary>

  vous pouvez alors vous diriger dans `Computer Configuration > Policies > Windows Settings > Security Settings > Password Policy` et cliquer gauche sur Password Policy. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/ebcf2906-f993-447d-80a3-878e032a68b3)  

  Vous allez alors voir sur votre droite, qu'il y a plusieurs fichier dans le dossier 'Password Policy', celui qui nous intéresse s'appelle **Password must meet complexity requirements**. Vous pouvez double-cliquer dessus. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/e1da462b-5892-42bf-8d7c-fcb486ffadc8)  

  Vous devez maintenant 'Enabled' cette fonctionnalité. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/5ef055d9-a126-4237-8e00-25c1fa67f17f)  

</details>

## Configuration du RDP
Nous allons utiliser ce protocole qui permet de se connecter et de contrôler un ordinnateur à distance via une interface graphique. Il va surtout servir à l'administation. Pour ce faire, restez toujours dans le menu où nous étions précédemment et suivez ces étapes:  

<details>
  <summary>➤ Cliquez ici pour afficher les étapes à suivre</summary>

  vous pouvez alors vous diriger dans `Computer Configuration > Policies > Administrative Templates:... > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections` et cliquer gauche sur Connections. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/b7f69e8c-73fc-4c08-b1a3-242447bf9fa9)  
  ![image](https://github.com/user-attachments/assets/805f5114-f636-4b08-afaf-0bc087a5ebfe)  

  Vous allez alors voir sur votre droite, qu'il y a plusieurs fichier dans le dossier 'Connections', celui qui nous intéresse s'appelle **Allow users to connect remotely by using Remote Desktop Service**. Vous pouvez double-cliquer dessus. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/e53c0151-2f66-4251-bdec-28305f2e3dc0)  

  Vous devez 'Enabled' cette fonctionnalité. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/23499ac3-ca87-4ff3-abcc-6c77a0648868)  

</details>

## Application d'un GPO à un groupe
Maintenant que nous avons modifié les paramètres de notre GPO, nous allons le lier au groupe "groupe13" afin que les politique configurées s'appliquent à tous les membres de ce groupe. Pour ce faire rendez-vous dans sur la machine Server et suivez ces étapes:  

<details>
  <summary>➤ Cliquez ici pour afficher les étapes à suivre</summary>

  ![image](https://github.com/user-attachments/assets/e20b6dc0-5057-4f82-a3fa-ada166688050)  

  Dirigez-vous alors dans `Domains > formation-13.lab > groupes`. Faites un clique-droit sur 'groupes' et cliquez sur **Link an Existing GPO**. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/13649e04-2706-4eb1-9283-733c599d8b93)  

  Une fenêtre va alors apparaître, et vous devez selectionner notre groupe de politique c'est-à-dire 'Group13 Policy' et appuyer sur 'OK'. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/3f1c95c7-76ce-4a90-aa34-d679fec83529)  

  Dirigez-vous alors dans `Domains > formation-13.lab > Group Policy Objects > [votre policy]`. Faites un clique-gauche sur '[votre policy]'. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/968b5418-e69d-4799-b60e-6a274b7b556b)  

  Vous pouvez alors regarder dans la fenêtre à droite le menu s'ouvrir. Nous allons devoir ajouter notre groupe au 'Policy Group' que nous avons créé en cliquant sur **Add...**. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/e9ee654a-92c9-415a-bb6c-41dae506e81a)  

  Une fenêtre va alors s'ouvrir, et nous allons devoir selectionner notre groupe et vérifier s'il existe en appuyant sur 'Check Names'. Une fois votre groupe vérifié, vous pouvez cliquer sur 'OK'. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/e7b72743-5687-4bc1-8881-021b000213ed)  

  Nous allons enlever 'Authenticated Users' pour que seuls les utilisateurs connectés qui font parties du groupe "groupe13" puissent utiliser ce GPO. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/7e195e81-5835-45c7-9ca9-e64b23b04fbb)  

  Deux message de confirmation vont alors apparaîtres, vous pouvez appuyer sur 'Yes' pour les deux. Comme ceci:  

  ![image](https://github.com/user-attachments/assets/a5050bd0-71fb-42ef-b1f0-6178a7dc01d3)  
  ![image](https://github.com/user-attachments/assets/75ec41ac-e5e7-4cfb-b3a6-bd09f9242fa1)

</details>


## Aide Supplémentaire
### Problème avec `io-error`
Durant le lancement de ma VMs server j'ai eu une erreur `io-error` qui bloquait complètement ma machine. Je voulais donc essayer de la réparé j'ai donc d'abord recherché sur internet et je suis tombé sur ce lien ([ici](https://forum.proxmox.com/threads/getting-io-error-on-vm.123348/)) où j'ai découvert 2 commande que l'on peut faire sur l'hyperviseur où se trouve notre VM. La première est `pveversion -v` qui nous permet de voir la version de notre proxmox et des outils utilisés, la seconde commande est `qm config <VMid>` qui permet d'avoir tout les informations sur la configuration d'une VM en fonction de son id.  

Voici un aperçu de l'affichage des commande: 
<details>
  <summary>pour la commande pveversion -v </summary>

![image](https://github.com/user-attachments/assets/13f18119-4ee2-46ba-9cbb-6d8e9957896d)
</details>
<details>
  <summary>pour la commande qm config <VMid> </summary>

![image](https://github.com/user-attachments/assets/aaf2b0a3-262d-45a1-9666-c707d8631b5c)
</details>

Je cherchais ensuite pour afficher les logs sur mon proxmox pour ma VM, je me suis souvenu que les logs sont souvent stockés dans `/var/log/syslog` mais ce n'était pas le cas pour ici. Je me suis alors rendu dans le dossier log avec `cd /var/log` et là j'ai pu voir un fichier **README** dont vous pouvez voir le contenu juste en-dessous, apparemment proxmox utilise une commande appelée `journalctl` qui va vous affiché tout les logs de votre hyperviseur. Il existe des raccourcis comme `journalctl -b -1` où l'option -b signifie boot et -1 signifie le dernier boot qu'il y eu (vous pouvez rajouter l'option 
-e qui permet d'aller directement à la fin. On peut aussi utilisé `journalctl --since "date"` qui permet d'aller voir les logs à la date renseigné.

<details>
  <summary>Fichier README dans le dossier log </summary>

![image](https://github.com/user-attachments/assets/1ae05d1f-d319-4b2e-9384-c5538a6eae6c)
</details>  

Dans mon journal de log, au moment où l'erreur se produit j'ai pu remarquer cette erreur `VM 100 qmp command failed - VM 100 qmp command 'guest-ping' failed - got timeout`. Après quelque recherche j'ai pu lire que cette erreur arrivait lorsque l'hyperviseur ne parvenait pas à communiquer avec la VM via QMP (QEMU), souvent lié à une surcharge du stockage. Et en effet, j'ai fait l'erreur de créer un deuxième stockage 'Directory'. Après l'avoir supprimé la VM n'a plus jamais eu de problème.

![image](https://github.com/user-attachments/assets/2f3c78dd-79a2-4a27-b783-9fc1fa29d828)

### Probleme avec Activite Directory Users and computer
SI vous souhaitez supprimer un dossier que vous avez malencontreusement créé. comme ici le groupes dans utilisateurs il faut
![image](https://github.com/user-attachments/assets/108aaa80-3490-4f3b-9495-b6063dc6af1f)
![image](https://github.com/user-attachments/assets/3036387c-a357-4c9a-b136-fc0fa5ed2e53)

<details>
  <summary>Méthode à suivre pour activer la suppression</summary>

![image](https://github.com/user-attachments/assets/e620b0b1-c51b-4b60-8f9e-659e04e3d50f)
click droit sur le dossier a supprimer
![image](https://github.com/user-attachments/assets/d29b4b34-d364-4987-b601-39d674e4104b)
aller dans Objet, puis decocher la case et appliquez
![image](https://github.com/user-attachments/assets/014b7b55-efde-4d05-8abf-88786b446b32)
Cliquez sur Ok, vous pouvez maintenant supprimer le dossier groupes
</details>  

---
## Réponses aux questions

### À quoi correspond l’acronyme “FSMO” dans le cadre de ce cours ?  
**FSMO** signifie **Flexible Single Master Operation**. C’est un concept dans Active Directory qui définit des rôles spécifiques pour s’assurer que le domaine fonctionne correctement, notamment pour gérer l’authentification et les autorisations des utilisateurs sans interruption.  

Il existe plusieurs rôles FSMO, chacun avec une fonction spécifique :  
- **RID Master** : Gère l’attribution des identifiants uniques pour les objets.  
- **PDC Emulator** : Sert de point de synchronisation pour l'heure et assure la compatibilité avec les anciens systèmes.  
- **Domain Naming Master** : Gère les noms des domaines dans la forêt.  
- **Infrastructure Master** : Met à jour les références d’objet entre domaines.  

---

### Qu’est-ce qu’une GPO et à quoi ça sert ?  
Une **GPO (Group Policy Object)** est un ensemble de règles ou de paramètres qu’on applique à un groupe d’utilisateurs ou d’ordinateurs dans un réseau Active Directory.  

En gros, ça permet de configurer et de contrôler certains comportements ou paramètres automatiquement. Par exemple :  
- Forcer les utilisateurs à choisir des mots de passe complexes.  
- Configurer l’accès au bureau à distance (RDP).  
- Synchroniser l’heure avec un serveur NTP.  

C’est super pratique pour appliquer des réglages uniformes à plusieurs utilisateurs ou machines sans devoir le faire à la main.

---

### Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group ?  

- **Security Group** : Sert à donner des permissions d’accès à des ressources (par exemple, un dossier partagé ou une imprimante).  
- **Distribution Group** : Sert uniquement à envoyer des emails à un groupe d’utilisateurs (comme une liste de diffusion).  

#### Les différents scopes d’un Security Group :  
Il y a trois niveaux d’utilisation (ou *scopes*) pour un Security Group :  
1. **Domain Local** : Utilisable uniquement dans le domaine où il a été créé.  
2. **Global** : Fonctionne dans tout l’Active Directory où il a été créé, mais limité à ce domaine.  
3. **Universal** : Fonctionne partout dans la forêt Active Directory.  

---

## Références
Site qui parle de io-error
https://forum.proxmox.com/threads/getting-io-error-on-vm.123348/
Site qui parle du systeme de log journalctl
https://forum.proxmox.com/threads/how-to-see-logs-of-vim-in-proxmox-console.139427/

