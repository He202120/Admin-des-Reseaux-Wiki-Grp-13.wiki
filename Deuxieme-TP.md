## Assemblage du tableau des interfaces réseaux.
Pour cette partie il nous faut faire un tableau reprennant les différentes interfaces réseaux des deux hyperviseur reprennant : l'adresse MAC (trouvable en faisant la commande `ip link show` depuis la console de votre hyperviseur, son nom sous linux (au même endroit que l'addresse MAC) et son Linux bridge qye l'on peut trouver depuis l'interface proxmox en se connectant a cette [url](https://hyp-02.lssystem.be/#v1:0:=qemu%2F4132:4:::::8::).

### Comment trouver l'adresse MAC et son nom Linux ?
Pour ce faire il faut tout simple se rendre dans l'interface console de votre hyperviseur et entrer la commande `ip link show` ce qui vous donne ceci:
<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/56687549-fbc3-4417-89f1-d5fe391b4bcb)
</details>

### Comment savoir à quelle Linux bridge l'adresse max est-elle associée ?
Pour ce qui est du nom du Linux bridge vous allez le trouver dans l'interface Hardware de votre menu Proxmox juste ici:
<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/54dcb8e4-14cb-41e7-9c8d-77f07d81b2bc)
</details>

## Tableau de l'hyperviseur 4131 
Voici le tableau de l'hyperviseur du premier tp reprennant : son adresse MAC, sa dénomination sous Linux (depuis la CLI), et le Bridge Linux auquel il est associé (depuis Proxmox)
<!--StartFragment-->
Numéro d'interface | Interface Linux (Nom) | Adresse MAC | Bridge associé | Type
-- | -- | -- | -- | --
2 | enp6s18 | bc:24:11:65:52:d0 | mgmt | Physique
3 | enp6s19 | bc:24:11:9e:ef:c9 | mig | Physique
11 | enp6s21 | bc:24:11:1f:81:70 | lan | Physique
12 | enp6s20 | bc:24:11:a9:8d:f3 | san | Physique
5 | vmbr0 | bc:24:11:65:52:d0 | mgmt | Bridge virtuel
6 | vmbr1 | ee:7c:d0:c2:f2:2f | / | Bridge virtuel
13 | vmbr2 | 16:e6:44:33:3f:6d | / | Bridge virtuel

## Tableau de l'hyperviseur 4132 
Voici le tableau de l'hyperviseur 2 créé à l'instant reprennant : son adresse MAC, sa dénomination sous Linux (depuis la CLI), et le Bridge Linux auquel il est associé (depuis Proxmox)
<!--StartFragment-->
Numéro d'interface | Interface Linux (Nom) | Adresse MAC | Bridge associé | Type
-- | -- | -- | -- | --
2 | enp6s18 | bc:24:11:c1:40:6d | mgmt | Physique
3 | enp6s19 | bc:24:11:e3:49:f0 | mig | Physique
4 | enp6s20 | bc:24:11:06:ed:4d | san | Physique
5 | enp6s21 | bc:24:11:d3:e4:c0 | lan | Physique
6 | vmbr0 | bc:24:11:c1:40:6d | mgmt | Bridge virtuel

<!--EndFragment-->    

## Création de trois nouveaux Linux bridges sur chacun de nos Proxmox. 
### 1.1- création premier linux bridges    
Nous avons p créer le premier pont Linux, appelé **san**, comme vous l'avez demandé,  
Le schéma ci-dessous en dit plus.
   
### 1.2- création premier linux bridges    
Nous avons créé le deuxième linux bridges, que nous avons appelé **migration** 
Le schéma ci-dessous en dit plus.    

### 1.3- création premier linux bridges  
Nous avons créé le deuxième linux bridges, que nous avons appelé migration **lan**  
Auquel nous n'avons pas attribué d'adresse IP, et nous avons activé les VLANs, comme le montre le schéma ci-dessous.   

## Création du cluster  

### 1.1- cluster
Nous sommes allés dans notre premier hyperviseur pour créer un ´cluster´, puis nous avons suivi le chemin suivant pour accéder à l'onglet Créer un cluster : `Datacenter > Cluster > Créer Cluster`.  

### 1.2- Récupération des informations 
Nous avons dû récupérer les différentes informations pour pouvoir rejoindre le cluster en suivant ce chemin : `Datacenter > Cluster > Join Information´.  

### 1.3 - Joindre le second hyperviseur  
Nous avons utilisé les différentes informations que nous avons récupérées au point précédent pour rejoindre le cluster depuis le second hyperviseur en suivant ce chemin : `Datacenter > Cluster > Join Cluster`.   

### 1.4- Configuration du réseau de migration   
Puis, nous avons configuré le cluster pour utiliser le réseau de migration une fois qu'il migre des machines. En suivant ce chemin : `Datacenter > Options > Migration Settings`.

## Configuration du SAN   

### 1.1 - Nouvel espace de stockage  
Nous avons créé un nouvel espace de stockage iSCSI en suivant ce chemin : `Datacenter > Storage > Add > iSCSI`. Plus de détails sur l'image ci-dessous.     

### 1.2 - Création d'un nouveau LVM   
Nous avons créé un nouveau LVM au niveau du datacenter en suivant ce chemin : `Datacenter > Storage > Add > LVM`, puis nous avons suivi les différentes options suivantes.    
**Option 1** : disque iSCSI comme stockage de base.  
**Option 2** : volume de base `CH 00 ID 0 LUN 13`.   
**Option 3** : volume du groupe 13.   
**Option 4** : nous avons laissé All (No restrictions)  

## Validation   

### 1.1 - Vérification du ping entre les machines  

### 1.2 - Déplacer l'interface vers le nouveau pont Linux LAN  

### 1.3 -   

### 1.4 - Vérification du ping entre les différentes machines