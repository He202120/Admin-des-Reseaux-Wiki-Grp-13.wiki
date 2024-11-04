# Comment configurer le san pour nos deux hyperviseur
Nous allons maintenant configurer le réseau SAN (l'équivalent d'un réseau LAN, mais dédié au stockage de fichiers) pour le partage et le stockage de données.

Notre objectif est de rendre ce réseau accessible à nos deux hyperviseurs. Pour cela, nous ajoutons un espace de stockage accessible via le protocole iSCSI.

Le protocole iSCSI (Internet Small Computer Systems Interface) permet le transfert de données entre dispositifs de stockage sur un réseau IP. En encapsulant les commandes SCSI dans des paquets TCP/IP, iSCSI nous permet d'accéder à des disques distants comme s'ils étaient connectés localement. Cette configuration est particulièrement utile dans notre environnement de virtualisation Proxmox VE, où elle s'associe bien avec LVM pour offrir flexibilité et gestion dynamique des disques logiques.

## Etape 1
Dirigez-vous dans **Datacenter** puis dans **Storage**, une fois là vous pouvez appuyer sur Add.

![image](https://github.com/user-attachments/assets/6c4d47b0-8b7a-4974-b01f-bc80355c9879)

Vous allez alors selectionner **iSCSI**.

![image](https://github.com/user-attachments/assets/29633b43-14ea-435c-a887-c11a5c0dadec)

Une fenêtre va alors s'ouvrir et vous devez alors faire ces étapes (Attention à la dernière):
- Le portail est 10.250.HYPID.1 
- Vérifiez que Nodes est bien mis à All (No restrictions) 
- ! Choisissez la target correspondant à votre groupe ! 

![image](https://github.com/user-attachments/assets/04d25d11-b2eb-4b15-b8d5-192ef6cfc1b1)

Vous pouvez alors cliquer sur Add et passer à l'étape suivant.

## Etape 2
Dirigez-vous dans **Datacenter** puis dans **Storage**, une fois là vous pouvez appuyer sur Add (la même chose qu'à l'étape précédente).

![image](https://github.com/user-attachments/assets/6c4d47b0-8b7a-4974-b01f-bc80355c9879)

Vous allez alors selectionner **LVM**.

![image](https://github.com/user-attachments/assets/f8e7250b-5331-4c89-b1fe-780cf25c4ef0)

Une fenêtre va alors s'ouvrir et vous devez alors faire ces étapes:
- Nommez la VM[GID]
- Choisissez votre disque iSCSI comme stockage de base 
- Choisissez votre le volume de base portant le numéro de votre groupe 
- Cochez ‘Shared’ 
- Vérifiez que Nodes est bien mis à All (No restrictions)

![image](https://github.com/user-attachments/assets/b422e577-7158-49e4-b1bd-bbf0d536c531)

Vous pouvez alors cliquer sur Add et vous voila avec un SAN configuré !!!