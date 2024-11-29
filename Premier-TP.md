# Manuel pour réaliser le premier TP sans encombre
Labo réalisé par Charlier Martin, Zanmo Wilfried.

## Avant propos
Dans le cadre de ce laboratoir, nous allons voir l'outil Proxmox Virtual Environment qui est une plateforme de virtualisation qui permet de créer, gérer et superviser facilement des machines virtuelles et des conteneurs. Elle offre une interface conviviale pour simplifier la gestion des ressources et des tâches liées à la virtualisation.

Ce laboratoire a pour objectif de créer une infrastructure virtuelle complète en utilisant une série d'hyperviseurs partagés entre plusieurs groupes

## Étape 1  
Dans le menu de navigation à gauche, appelé **Server View**, on peut voir le centre de données principal nommé **Datacenter**, qui regroupe plusieurs nœuds, aussi appelés serveurs physiques ou hyperviseurs. Parmi eux, on trouve les hyperviseurs **hyp-01**, **hyp-02**, **hyp-03**, et **hyp-04**. Actuellement, la machine virtuelle **4131**, déployée sur le nœud **hyp-stu-131** et associée à un étudiant, est sélectionnée. Cela signifie que l'étudiant travaille spécifiquement sur cette VM, hébergée sur l'hyperviseur **hyp-01**. Pour accéder à cette interface de gestion, l'étudiant s'est connecté via l'URL de Proxmox, visible dans la barre d'adresse en haut du navigateur.

Pour se connecter, il faut entrer un identifiant de type **stu[id group]** (par exemple, **stu13**) et le mot de passe par défaut **Test1234**. Une fois connecté, l'étudiant peut accéder à son environnement virtuel dédié.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/bf885b20-e6df-4fdd-859b-783ae2b205d1)
</details>

### Détails de l'installation:

1. Lors de la configuration IP, utilisez l’IP `172.16.0.GID/24` (ex. `172.16.0.39/24`)
2. La passerelle est `172.16.0.1`
3. Le DNS est `1.1.1.1`
4. Le FQDN est `hyp-stu-GID1.ephec.lab`

### Attention particulière
Il faut choisir l’interface connectée au bridge **lan**. Vous pouvez trouver la MAC adresse de l’interface dans l’onglet **Hardware** de votre machine virtuelle.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/d2decf81-6062-4de3-bb07-436ca7ed3654)
</details>

## Étape 2  
Nous allons nous connecter à un bureau distant (via `193.190.65.82:33891` si vous êtes dans un groupe **1X**) et ensuite accéder à l'interface GUI de Proxmox via un navigateur.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/b54a69c0-385e-4421-ae50-538c4d305a5e)
</details>

## Étape 3  
Il suffit de mettre l'URL suivante dans le navigateur : `http://[IP que nous avons renseignée lors de notre inscription]`.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/d1e594f9-0b4a-4d50-aef8-3ca6e0eba305)
</details>

## Étape 4  
Dans l'interface **Network** de notre hyperviseur, nous allons créer deux bridges sous Linux avec les paramètres par défaut. N'oubliez pas d'appliquer les configurations.

<details>
  <summary>➤ Cliquez ici pour afficher les images</summary>
  
  ![image](https://github.com/user-attachments/assets/12c6021f-ba29-48c2-b81a-65e7450dcfa7)
  
  ![image](https://github.com/user-attachments/assets/2de3494e-fc03-4103-a9f5-c1a78034151d)
  
  ![image](https://github.com/user-attachments/assets/241980be-d6fa-4ee7-bedc-8b177fd72d5a)
</details>

## Étape 5  
Nous allons ensuite dans l'interface **Disk/ZFS** pour créer un nouveau volume avec les deux disques disponibles.

<details>
  <summary>➤ Cliquez ici pour afficher les images</summary>
  
  ![image](https://github.com/user-attachments/assets/1d8fa17d-354e-4e48-befd-64b9f1c0c13a)
  
  ![image](https://github.com/user-attachments/assets/3a9d2726-c9b8-482f-bc0e-cb6f9de8101c)
</details>

## Étape 6  
Nous allons ensuite télécharger une image ISO de Debian (Linux) qui nous servira pour nos VMs plus tard. Pour cela, nous allons dans le stockage local, puis dans **ISO Images** pour y insérer l'URL d'installation de notre ISO.  
Voir lien suivant : [Documentation d'installation d'un ISO](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Cr%C3%A9ation-et-param%C3%A8trage-d'un-ISO-(debian))

## Étape 7  
Nous allons ensuite créer les 3 VMs qui nous serviront pour le TP, sachant que l'objectif est que la VM100 communique avec la VM101 via la VM102. Voici la configuration de notre première VM : [Documentation création et paramètre d'une VM](https://github.com/He202120/Admin-des-Reseaux-Wiki-Grp-13/wiki/Cr%C3%A9ation-d'un-VM-(Debian)-dans-proxmox)

## Étape 8  
Pour les **Linux bridges** qui nous serviront de ponts de communication entre les VMs, la VM102 doit être connectée aux deux bridges pour pouvoir servir de routeur entre la VM100 et la VM101. Pour ajouter un réseau une fois la VM créée, allez dans la partie **Hardware** et ajoutez un **Network Device**.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/166b4496-911f-4da6-9fd9-d3a838eb4f1c)
</details>

## Étape 9  
Nous allons devoir attribuer des ips fixe a nos VMs pour qu'elles puissent se pinger par la suite. Pour cela il faut aller modifier le fichier `/etc/network/interfaces` à l'aide de la commande `nano /etc/network/interfaces`et y ajouter ceci pour:

### La VM 1
Voici la configuration a mettre pour la VM 1

```
#The loopback network interface
auto lo
iface lo inet loopback

#Primary network interface for VM1
allow-hotplug ens18
iface ens18 inet static
    address 172.16.1.2/24
    gateway 172.16.1.3   # Pointage vers VM3 pour le routage
    dns-nameservers 172.16.1.3   # DNS aussi sur VM3
```

### La VM 2
Voici la configuration a mettre pour la VM 2

```
# The loopback network interface
auto lo
iface lo inet loopback

# Primary network interface for VM2
allow-hotplug ens18
iface ens18 inet static
    address 172.16.2.2/24
    gateway 172.16.2.3   # Pointage vers VM3 pour le routage
    dns-nameservers 172.16.2.3   # DNS aussi sur VM3
```

### La VM 3
Voici la configuration a mettre pour la VM 3

```
# The loopback network interface
auto lo
iface lo inet loopback

# Interface réseau pour vmbr1
allow-hotplug ens18
iface ens18 inet static
    address 172.16.1.3/24
    # Pas de gateway ici pour éviter les conflits, car VM3 agit comme routeur

# Interface réseau pour vmbr2
allow-hotplug ens19
iface ens19 inet static
    address 172.16.2.3/24
    # Pas de gateway ici non plus

# DNS configuration (optionnel, peut être personnalisé si nécessaire)
dns-nameservers 172.16.2.3  # Réglé sur lui-même pour gérer le DNS
```
### Verification de la configuration
Après avoir relancé vos machine, vous pouvez vérifier sur chaque machine si vous avez une ip attribué à l'aide de la commande `ip address` ou `ip a`

<details>
  <summary>➤ Cliquez ici pour afficher la configuration de la machine 1</summary>
  
  ![image](https://github.com/user-attachments/assets/45e3c765-5fab-4644-9378-8ce401648425)
</details>
<details>
  <summary>➤ Cliquez ici pour afficher la configuration de la machine 2</summary>
  
  ![image](https://github.com/user-attachments/assets/9c2aedd1-8c15-40ad-b990-a042fee0c78e)
</details>
<details>
  <summary>➤ Cliquez ici pour afficher la configuration de la machine 3</summary>
  
  ![image](https://github.com/user-attachments/assets/ce6b2d12-0ca5-4ed7-86ac-1e8b748b030c)
</details> 

## Etape 10 
Vérification de la connexion entre la VM 1 et la VM 2 en passant par la VM 3 (routeur). Pour ce faire, nous allons utiliser la commande `ping [ip de destination]`, effectuons cela en nous connectant sur la machine 1 et essayons de ping la machine 2 avec la commande `ping 172.16.2.2` et observons si les packets arrivent à destination comme ceci:

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/a44b82ef-e9cb-407b-9226-9578beda09b6)
</details> 

Et nous pouvons aussi vérifier la connection dans l'autre sens c'est-à-dire depuis la machine 2 ping la machine 1 à l'aide de la commande `ping 172.16.1.2` et voici ce que ça donne:

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/5f1c7f00-6c4a-4eeb-bce7-98eda8124ce7)
</details> 

Il faut aussi vérifier si la connexion à internet est possible aussi avec la commande `ping 8.8.8.8` normalement la connexion doit être reçu par la machine 1 via la machine 3 qui est connectée à vmbr0.

<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/9ae1bd01-629d-4a87-8f30-cd23086f3dd2)
</details> 
