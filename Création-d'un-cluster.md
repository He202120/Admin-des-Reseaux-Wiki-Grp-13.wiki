# Comment creer un cluster entre 2 hyperviseur
## Etape 1
Dirigez-vous dans **Datacenter** puis dans **Cluster** pour finir cliquez sur **Create Cluster** comme ceci:

![image](https://github.com/user-attachments/assets/4b55fa71-fea4-4fad-b938-0edce8d10594)

Vous arrivez sur cette interface, vous devez:
- Nommez le cluster-GID 
- Choisissez le bridge migration pour le cluster network 

![image](https://github.com/user-attachments/assets/3ec365b8-0415-425b-a05d-cec7fa906034)

Vous pouvez ensuite cliquer sur **Join Information** comme ceci:

![image](https://github.com/user-attachments/assets/57cfebe5-0614-4941-80d4-b31c736179b3)

Ce qui vous donne l'image ci-dessous, vous pouvez cliquer sur **Copy Information** et vous dirigez vers l'Etape 2.

![image](https://github.com/user-attachments/assets/8872539b-d2f1-4dd6-a4be-c955df3e363f)


## Etape 2

Maintenant dans une nouvelle fenêtre de votre navigateur, connectez-vous à votre second viseur. Une fois dessus dirigez-vous à nouveau dans **Datacenter** puis dans **Cluster** enfin dans **Join Cluster** comme ceci:

![image](https://github.com/user-attachments/assets/9820eaa0-d936-436d-9b9b-2d7e683b92c7)

Vous allez arriver sur cette fenêtre ci-jointe, vous devez alors copier le code que vous aviez copier à l'étape précédente et ajouter votre mot de passe qui vous permet de vous connecter à votre proxmox. Vous pouvez ensuite cliquer sur **Join 'cluster-GID'**

![image](https://github.com/user-attachments/assets/b5d01e1a-6a40-4014-8732-33415ceece0a)

## Etape Supplémentaire en cas de problème

Il peut parfois arriver parfois qu'après avoir appuis sur **Join** vous allez recevoir un message d'erreur pour corriger cela il vous faudra redemarrer vos deux hyperviseur. Cela devrai à présent fonctionner si vous essayez de joindre le cluster.
