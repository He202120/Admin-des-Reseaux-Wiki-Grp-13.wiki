# Création d'un cluster de deux nœuds proxmox
Labo réalisé par Charlier Martin, Zanmo Wilfried.
## Avant propos
Dans ce laboratoire, nous explorerons notamment le clustering et la gestion des SAN. Le clustering au niveau des serveurs consiste à diviser les machines d'une même entité en plusieurs groupes distincts. Chaque groupe peut ainsi être administré séparément, avec des autorisations et des accès propres. Pour cela, nous installerons un nouvel hyperviseur Proxmox. Afin de valider son bon fonctionnement, nous procéderons à la migration d'une machine virtuelle (VM1) utilisée lors du laboratoire précédent vers ce nouvel hyperviseur. Ensuite, nous établirons un réseau local entre les deux hyperviseurs pour permettre un accès mutuel aux ressources disponibles sur chacun d’eux.

Un réseau de stockage SAN (Storage Area Network) est un réseau dédié conçu pour centraliser et partager les ressources de stockage. Une fois le nouvel hyperviseur configuré, nous mettrons en place un SAN entre les deux hyperviseurs, ce qui permettra d'optimiser la gestion des ressources tout en réalisant des économies.
## Etape 1
Pour commencer, on va se diriger sur l'interface proxmox via ce lien ([ici](https://hyp-01.lssystem.be/#v1:0:=qemu%2F4131:4:::::8::)). Une fois connecté sur l'interface dirigez-vous sur la nouvelle machine qui vous a été ajoutée (cela doit être:`hyp-stu-GID2`). Maintenant, il vous faut installer un proxmox comme durant le tp1 (voici le lien vers cette étape: [ici](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Premier-TP#%C3%A9tape-1))

## Etape 2
Une fois dessus cliqué sur l'interface console, par la suite vous devez supprimer le contenu du dossier `/etc/apt/sources.list.d/*` à l'aide de la commande `rm /etc/apt/sources.list.d/*`. Dirigez-vous ensuite vers le fichier `/etc/apt/sources.list` et éditez-le avec la commande `nano  /etc/apt/sources.list`. Une fois dedans, il vous faut modifier le fichier par ceci:  
```
deb http://ftp.debian.org/debian bookworm main contrib  
deb http://ftp.debian.org/debian bookworm-updates main contrib  
  
# Proxmox VE pve-no-subscription repository provided by proxmox.com,  
# NOT recommended for production use  
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription  
  
# security updates  
deb http://security.debian.org/debian-security bookworm-security main contrib
```
  
**Vous pouvez maintenant répéter cela pour l'autre machine hyperviseur**.

## Etape 3
Nous allons nous connecter à un bureau distant (via `193.190.65.82:33891` si vous êtes dans un groupe **1X**) et ensuite accéder à l'interface GUI de Proxmox via un navigateur. ou autre option. 
* `193.190.65.82:33892` si vous êtes dans un groupe **2X** 
* `193.190.65.82:33893` si vous êtes dans un groupe **3X** 
* `193.190.65.82:33894` si vous êtes dans un groupe **4X** 

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/b54a69c0-385e-4421-ae50-538c4d305a5e)
</details>

Une fois sur l'interface, Il suffit de mettre l'URL suivante dans le navigateur : `http://[IP que nous avons renseignée lors de notre inscription à proxmox]`.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/d1e594f9-0b4a-4d50-aef8-3ca6e0eba305)
</details>

Ouvrez ensuite un nouvel onglet et connectez-vous à votre autre proxmox via : `http://[IP que nous avons renseignée lors de notre 2ème inscription à proxmox]`

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
![image](https://github.com/user-attachments/assets/119e9992-b08a-45ba-9f6a-63d20da0871d)

</details>

## Configuration des bridges de l'hyperviseur 1 (hyp-stu-GID)

Nous allons d'abord commencer par l'hyperviseur de votre tp1 (celui qui possèdait déjà des VMs). Mais avant cela je vous conseille de faire un tableau,  contenant pour chaque interface réseau : son adresse MAC, sa dénomination sous Linux (depuis la CLI), et le Bridge Linux auquel il est associé (depuis Proxmox) pour ce faire vous pouvez suivre ce lien ([ici](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Infrastructure)). Maintenant que votre tableau est fait vous pouvez vous diriger dans l'interface Network.

***

### Bridge san

Vous devez maintenant trouver le Network qui va accueillir votre linux bridge san, double-cliquez dessus pour l'éditer. Vous devez vous retrouver sur une interface comme l'image qui suit et vous devez maintenant augmenter le MTU à 9000 (Explication en fin de document):

![image](https://github.com/user-attachments/assets/a6e754b8-66a3-4d56-a363-3241d62779b1)

Une fois cela fait vous pouvez confirmer la modification et créez un nouveau Linux Bridge en cliquant sur Create. Nous allons commencer par créer le Bridge **san** en suivant ces étapes:
* Donnez-lui l’IP 10.250.HYPID.GID 
* Liez-le avec l’interface physique connectée au réseau ‘san’ 
* Mettez le MTU à 9000 

![image](https://github.com/user-attachments/assets/b8b48084-1ca2-44d9-ac7b-5c2e354cea90)

***

### Bridge migration

Créez un nouveau Linux Bridge en cliquant sur Create. Nous allons maintenant créer le Bridge **migration** en suivant ces étapes:
* Donnez-lui l’IP 10.250.GID.GID
* Liez-le avec l’interface physique connectée au réseau ‘mig’

![image](https://github.com/user-attachments/assets/333bcaa5-ddb8-42e0-90d9-c9ff78461cbd)

***

### Bridge lan
Créez un nouveau Linux Bridge en cliquant sur Create. Nous allons maintenant créer le Bridge **lan** en suivant ces étapes:
* Ne lui donnez pas d’IP 
* Activez les VLANs dessus 
* Liez-le avec l’interface physique connectée au réseau ‘lan’ 

![image](https://github.com/user-attachments/assets/f33cee58-906c-45e3-a234-065e993ea2a1)

### Attention
NE pas oublier d'appliquer votre configuration en cliquant sur Apply Configuration:

![image](https://github.com/user-attachments/assets/03b0fbf4-3c5c-4681-9f7a-42827acca536)

## Configuration des bridges de l'hyperviseur 2 (hyp-stu-1GID)

Nous allons maintenant faire l'hyperviseur 2 (celui qui vient d'être créé). Mais avant cela je vous conseille de faire un tableau  contenant, pour chaque interface réseau : son adresse MAC, sa dénomination sous Linux (depuis la CLI), et le Bridge Linux auquel il est associé (depuis Proxmox) pour ce faire vous pouvez suivre ce lien ([ici](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Infrastructure)). Maintenant que vous tableau est fait vous pouvez vous diriger dans l'interface Network:

***

### Bridge san

Vous devez maintenant comme pour l'hyp 1 trouver le Network qui va accueillir votre Linux Bridge san, double cliquez dessus pour l'éditer. Vous devez vous retrouver sur une interface comme l'image qui suit et vous devez maintenant augmenter le MTU à 9000:

![image](https://github.com/user-attachments/assets/a6e754b8-66a3-4d56-a363-3241d62779b1)


Une fois cela fait vous pouvez confirmer la modification et créez un nouveau Linux Bridge en cliquant sur Create. Nous allons commencer par créer le Bridge **san** en suivant ces étapes:
* Donnez-lui l’IP 10.250.HYPID.2GID 
* Liez-le avec l’interface physique connectée au réseau ‘san’ 
* Mettez le MTU à 9000 

![image](https://github.com/user-attachments/assets/26f30a48-8172-4117-9c3c-0ec33a72c925)

***

### Bridge migration

Créez un nouveau Linux Bridge en cliquant sur Create. Nous allons maintenant créer le Bridge **migration** en suivant ces étapes:
* Donnez-lui l’IP 10.250.GID.2GID
* Liez-le avec l’interface physique connectée au réseau ‘mig’

![image](https://github.com/user-attachments/assets/3ab11256-4592-4f4a-825d-d88a1be4b8ab)

***

### Bridge lan
Créez un nouveau Linux Bridge en cliquant sur Create. Nous allons maintenant créer le Bridge **lan** en suivant ces étapes:
* Ne lui donnez pas d’IP 
* Activez les VLANs dessus 
* Liez-le avec l’interface physique connectée au réseau ‘lan’ 

![image](https://github.com/user-attachments/assets/2f1c7748-828f-468a-b5ea-e3e5f89116f3)

### Attention
NE pas oublier d'appliquer votre configuration en cliquant sur Apply Configuration:

![image](https://github.com/user-attachments/assets/15202c83-1045-4591-a7a1-fa2b89fcfc79)

## Etape 4

Vous allez devoir créer un cluster pour cela je vous conseille de suivre ce tutoriel : [ici](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Cr%C3%A9ation-d'un-cluster)

## Etape 5

Il nous faut configurez le cluster pour utiliser le réseau migration lorsqu’il migre des machines. Pour cela dirigez-vous dans **Datacenter** puis dans **Options** et enfin double-cliquez sur **Migration Settings**. Une fenêtre va alors s'ouvrir et vous devez sélectionner le réseau **migration**

![image](https://github.com/user-attachments/assets/dd4012b3-1451-41fc-8b34-c710285863b4)

## Etape 6
Vous allez devoir configurer le SAN pour centraliser et sécuriser le stockage des données tout en garantissant des performances élevées. Ce réseau dédié permettra à vos serveurs de partager des ressources de stockage de manière efficace, assurant une meilleure continuité de service et une grande flexibilité dans votre environnement virtualisé Proxmox VE. Voici un tutoriel vous permettant de faire cela [ici](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Configuration-du-SAN)

## Etape 7
Nous allons maintenant migrer une VM vers l'autre hyperviseur dans notre cas nous allons déplacer la machine. Pour ce faire, cliquez sur la machine 1 puis dirigez-vous  dans **Hardware**.

![image](https://github.com/user-attachments/assets/57cb6c6a-9aae-47c1-aadf-3f56a8e91d64)

Nous allons maintenant supprimer le réseau qui est connecté au vmbr1, il devrait ressembler à l'image ci-dessous. Pour ce faire selectionné le et cliqué sur **Remove** juste au-dessus.

![image](https://github.com/user-attachments/assets/90764395-a0c9-4efd-b78c-280c869fcf01)

Tant que nous sommes dans le menu Hardware, nous devons modifier **CD/DVD Drive** et selectionné **Do not use any media** comme ceci:

![image](https://github.com/user-attachments/assets/c911bd5b-41eb-4882-a9c6-db4e824c5de9)

Vous pouvez maintenant cliquer droit sur la machine 1 et cliquer sur **Migrate**, vous allez avoir une fenêtre qui va apparaitre normalement les paramètres de bases seront correct mais vérifiez toujours si le **Target node** correspond à l'hyperviseur sur lequel vous voulez envoyer la VM. Comme ceci:

![image](https://github.com/user-attachments/assets/ca79a359-0d60-4968-a787-e47b786e9499)

Et vous devriez avoir une confirmation avec un **TASK OK** comme cela:

![image](https://github.com/user-attachments/assets/8280c02d-e9e4-4618-b034-b5a397ca4250)

Vous pouvez maintenant ajouter sur un nouveau réseau à la machine 1 dans l'interface **Network** et y associer le **lan** comme ceci:

![image](https://github.com/user-attachments/assets/9f2f9769-3c8b-4a99-b77d-5a1ec24283f2)

## Etape 8
Maintenant que votre machine 1 se trouve sur l'autre hyperviseur, vous allez devoir faire des modification sur le machine 3 qui je vous rappelle servait de routeur entre notre machine 1 et 2. Nous allons faire exactement comme pour la machine 1 c'est-à-dire supprimer le network **vmbr 1** pour le remplacer par le network **lan** vous devriez avoir un résultat comme cela:

![image](https://github.com/user-attachments/assets/0124d597-cb7f-43d6-871b-aa73febee76d)

## Etape 9
Validation de notre connexion entre nos machines.
 
### Validation machine 1
Nous allons maintenant depuis la machine 1 essayer de ping **Internet** via `8.8.8.8` et la machine 2 via `172.16.2.2`. Vous devriez avoir quelque chose comme cela : 
![image](https://github.com/user-attachments/assets/72bfbd60-9719-4079-9496-57d071406f1d)

### Validation machine 2
Nous allons maintenant depuis la machine 1 essayer de ping **Internet** via `8.8.8.8` et la machine 1 via `172.16.1.1`. Vous devriez avoir quelque chose
![image](https://github.com/user-attachments/assets/3316aa28-c8d3-422f-9c35-4983bc8446b0)

## Possible solution en cas de problème

Nous devons maintenant faire une autre modification pour la machine 3, pour cela connectez-vous dessus via la console (en mode SPICE) et modifier le fichier `/etc/nftables.conf` grâce à la commande `nano /etc/nftables.conf` et y ajouter cela : 

![image](https://github.com/user-attachments/assets/6d134188-f95b-4924-a09a-88caa25483f2)

## Pourquoi le MTU à 9000 ?

1. Amélioration des performances : En augmentant la taille du MTU, chaque paquet peut transporter plus de données, ce qui réduit le nombre total de paquets nécessaires pour un transfert. Cela diminue la charge de traitement sur les équipements réseau, comme les switches et les serveurs, et améliore les performances, notamment lors de gros transferts de données.

2. Réduction de la latence : Avec moins de paquets à gérer, les équipements réseau passent moins de temps à les traiter, ce qui réduit la latence globale. Cela est particulièrement crucial dans les environnements SAN, où des temps de réponse rapides sont essentiels pour des lectures et écritures efficaces.

3. Meilleure utilisation de la bande passante : Les Jumbo Frames (paquets plus grands) permettent d’envoyer plus de données à chaque transfert, optimisant ainsi la bande passante disponible. Cela est particulièrement utile dans un SAN, où le volume de données échangé est souvent élevé.

Conclusion, passer à un MTU de 9000 contribue à améliorer la rapidité et l’efficacité des échanges dans un environnement de stockage.
