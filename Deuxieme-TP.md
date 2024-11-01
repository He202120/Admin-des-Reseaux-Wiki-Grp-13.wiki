## Assemblage du tableau des interfaces réseaux.
Pour cette partie il nous faut faire un tableau reprennant les différentes interfaces réseaux des deux hyperviseur reprennant : l'adresse MAC (trouvable en faisant la commande `ip link show` depuis la console de votre hyperviseur, son nom sous linux (au même endroit que l'addresse MAC) et son Linux bridge qye l'on peut trouver depuis l'interface proxmox en se connectant a cette [url](https://hyp-02.lssystem.be/#v1:0:=qemu%2F4132:4:::::8::).

### Comment trouver l'adresse MAC et son nom Linux ?
Pour ce faire il faut tout simple se rendre dans l'interface console de votre hyperviseur et entrer la commande `ip link show` ce qui vous donne ceci:
<details>
  <summary>➤ Cliquez ici pour afficher l'image</summary>
  
  ![image](https://github.com/user-attachments/assets/af70efb8-603f-4e8a-83e0-3bde3b3ffb7c)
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
2 | enps6s18 | bc:24:11:65:52:d0 | mgmt | Physique
3 | enps6s19 | bc:24:11:9e:ef:c9 | mig | Physique
11 | enps6s21 | bc:24:11:1f:81:70 | lan | Physique
12 | enp6s20 | bc:24:11:a9:8d:f3 | san | Physique
5 | vmbr0 | bc:24:11:65:52:d0 | mgmt | Bridge virtuel
6 | vmbr1 | ee:7c:d0:c2:f2:2f | / | Bridge virtuel
13 | vmbr2 | 16:e6:44:33:3f:6d | / | Bridge virtuel

## Tableau de l'hyperviseur 4132 
Voici le tableau de l'hyperviseur 2 créé à l'instant reprennant : son adresse MAC, sa dénomination sous Linux (depuis la CLI), et le Bridge Linux auquel il est associé (depuis Proxmox)
<!--StartFragment-->
Numéro d'interface | Interface Linux (Nom) | Adresse MAC | Bridge associé | Type
-- | -- | -- | -- | --
2 | enps6s18 | bc:24:11:65:52:d0 | mgmt | Physique
3 | enps6s19 | bc:24:11:9e:ef:c9 | mig | Physique
11 | enps6s21 | bc:24:11:1f:81:70 | lan | Physique
12 | enp6s20 | bc:24:11:a9:8d:f3 | san | Physique
5 | vmbr0 | bc:24:11:65:52:d0 | mgmt | Bridge virtuel
6 | vmbr1 | ee:7c:d0:c2:f2:2f | / | Bridge virtuel
13 | vmbr2 | 16:e6:44:33:3f:6d | / | Bridge virtuel



<!--EndFragment-->
