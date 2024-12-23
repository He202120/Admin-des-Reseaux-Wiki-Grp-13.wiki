# Installation de LibreNMS sur une VM Debian hébergée sur Proxmox

Réalisé par Zanmo Wilfried et Charlier Martin

## 1. Introduction
Ce guide détaille l'installation de LibreNMS sur une machine virtuelle Debian hébergée sur Proxmox. Nous allons suivre les étapes nécessaires pour déployer LibreNMS sans utiliser Docker, en utilisant Nginx, PHP et MariaDB.

---

## 2. Prérequis

- **Machine virtuelle Debian** : Debian 11 (ou plus récent) avec un utilisateur disposant de privilèges sudo.
- **Configuration minimale recommandée** : 2 CPU, 2 Go de RAM, 20 Go de disque.
- **Accès réseau** : La VM doit pouvoir accéder aux serveurs SNMP à surveiller.

---

## 3. Étapes d'installation

### 3.1. Préparer le système

#### 3.1.1. Mettre à jour le système

```
sudo apt update && sudo apt upgrade -y
```

#### 3.1.2. Installer les dépendances nécessaires

```
sudo apt install -y curl wget bash-completion gnupg apt-transport-https software-properties-common unzip lsb-release ca-certificates
```
![image](https://github.com/user-attachments/assets/089b6cff-d741-473c-8ac0-48a3ad1aeda8)

---

### 3.2. Ajouter l'utilisateur LibreNMS

Créez un utilisateur système dédié pour LibreNMS :

```
sudo useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
```
![image](https://github.com/user-attachments/assets/682416a2-5f98-4567-8d06-a734969b1f6a)

### 3.3. Télécharger LibreNMS

Clonez le dépôt officiel de LibreNMS dans le répertoire `/opt` :

```
cd /opt
sudo git clone https://github.com/librenms/librenms.git
```

---

### 3.4. Définir les permissions

Attribuez les bonnes permissions aux fichiers et répertoires de LibreNMS :

```
sudo chown -R librenms:librenms /opt/librenms
sudo chmod 771 /opt/librenms
sudo setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
sudo setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```

---

### 3.5. Installer les dépendances PHP

Passez en utilisateur `librenms` et installez les dépendances PHP via Composer :

```
su - librenms
./scripts/composer_wrapper.php install --no-dev
exit
```

#### 3.5.1. Si une erreur se produit à cause d'un proxy

Si le script Composer échoue à cause d'un proxy, vous pouvez installer Composer manuellement :

```
wget https://getcomposer.org/composer-stable.phar
sudo mv composer-stable.phar /usr/bin/composer
sudo chmod +x /usr/bin/composer
```

---

### 3.6. Configurer le fuseau horaire PHP

Assurez-vous de configurer le bon fuseau horaire dans les fichiers de configuration PHP :

1. Éditez le fichier `php.ini` pour PHP-FPM et PHP CLI avec votre fuseaux horaire:

```
sudo vi /etc/php/8.2/fpm/php.ini
sudo vi /etc/php/8.2/cli/php.ini
```
![image](https://github.com/user-attachments/assets/5160ca17-ddbc-4cd4-9725-f2a17bf7b774)


2. Modifiez la ligne `date.timezone` pour qu'elle corresponde à votre fuseau horaire, par exemple :

```
date.timezone = "Etc/UTC"
```

3. Configurez également le fuseau horaire du système :

```
sudo timedatectl set-timezone Etc/UTC
```

---

### 3.7. Configurer MariaDB

#### 3.7.1. Modifier la configuration de MariaDB

Éditez le fichier de configuration de MariaDB pour activer certains paramètres recommandés :

```
sudo vi /etc/mysql/mariadb.conf.d/50-server.cnf
```

Ajoutez les lignes suivantes sous la section `[mysqld]` :

```
innodb_file_per_table=1
lower_case_table_names=0
```

#### 3.7.2. Redémarrer MariaDB

Redémarrez MariaDB pour appliquer les changements :

```
sudo systemctl enable mariadb
sudo systemctl restart mariadb
```

#### 3.7.3. Créer la base de données et l'utilisateur LibreNMS

Connectez-vous à MariaDB et créez la base de données et l'utilisateur pour LibreNMS :

```
mysql -u root
```

Puis exécutez les commandes SQL suivantes :

```
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
EXIT;
```
![image](https://github.com/user-attachments/assets/b4e8c602-09b9-49fb-9cc8-a95ad2f1a464)

---

### 3.8. Configurer PHP-FPM

#### 3.8.1. Créer la configuration PHP-FPM pour LibreNMS

Copiez la configuration de pool PHP-FPM pour LibreNMS :

```
sudo cp /etc/php/8.2/fpm/pool.d/www.conf /etc/php/8.2/fpm/pool.d/librenms.conf
```

Éditez le fichier `librenms.conf` :

```
sudo vi /etc/php/8.2/fpm/pool.d/librenms.conf
```
![image](https://github.com/user-attachments/assets/604c98ad-9a41-4909-a673-059e9503ca03)

Dans ce fichier, modifiez les paramètres suivants :

1. Changez `[www]` en `[librenms]` :

```
[librenms]
```

2. Changez l'utilisateur et le groupe en `librenms` :

```
user = librenms
group = librenms
```

3. Modifiez le chemin d'écoute pour qu'il corresponde à celui utilisé par Nginx :

```
listen = /run/php-fpm-librenms.sock
```

#### 3.8.2. Redémarrer PHP-FPM

Redémarrez PHP-FPM pour appliquer les modifications :

```
sudo systemctl restart php8.2-fpm
```

---

### 3.9. Configurer le serveur web Nginx

#### 3.9.1. Créer la configuration Nginx pour LibreNMS

Éditez la configuration Nginx pour LibreNMS :

```
sudo vi /etc/nginx/sites-enabled/librenms.vhost
```

Ajoutez le bloc de configuration suivant, en ajustant le `server_name` :

```
server {
    listen      80;
    server_name librenms.example.com;
    root        /opt/librenms/html;
    index       index.php;

    charset utf-8;
    gzip on;
    gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ [^/]\.php(/|$) {
        fastcgi_pass unix:/run/php-fpm-librenms.sock;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        include fastcgi.conf;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

#### 3.9.2. Supprimer la configuration par défaut

Supprimez la configuration par défaut de Nginx :

```
sudo rm /etc/nginx/sites-enabled/default
```

#### 3.9.3. Redémarrer Nginx

Redémarrez Nginx pour appliquer les changements :

```
sudo systemctl reload nginx
sudo systemctl restart php8.2-fpm
```

---

### 3.10. Finaliser l'installation

1. Accédez à LibreNMS dans votre navigateur :

   ```
   http://<IP_VM_Debian>
   ```

2. Suivez l'assistant de configuration pour terminer l'installation.
3. Configurez le cron job pour LibreNMS :

```
sudo cp /opt/librenms/librenms.nonroot.cron /etc/cron.d/librenms
```

---
## 4. Confirmation de l'installation
Rendez-vous sur une machine qui est dans le même réseau que votre serveur de monitoring (exemple votre windows server) et connectez-vous avec l'ip de votre serveur de monitoring.
![image](https://github.com/user-attachments/assets/0f172ca0-012a-495e-aed3-e5dfdf08caf7)

---
## 5. Ajouter une device


![image](https://github.com/user-attachments/assets/f9226c1d-84a0-4212-b08a-0e79385497d6)  
![image](https://github.com/user-attachments/assets/fbb4a556-90e7-4151-a584-d79482237e1a)  
Voici comment cela se complète et vous pouvez renseigner votre ip de votre proxmox dans le carré rouge.  
![image](https://github.com/user-attachments/assets/e4bf680f-181b-4178-b21e-d804277ec361)

---

## 6. Installation et configuration de SNMP sur l'hyperviseur

1. **Connexion et installation de SNMP**  
   Nous nous connectons à notre hyperviseur et installons SNMP en exécutant la commande suivante :
   
   ```
   apt install snmpd
   ```

2. **Configuration du fichier SNMP**  
   Ensuite, nous configurons le fichier `/etc/snmp/snmpd.conf` pour ajouter les paramètres nécessaires, notamment l'accès SNMP depuis la machine de monitoring.

   Nous remplaçons les lignes concernant les propriétés `agentAddress` et `rocommunity` par les lignes suivantes :
   
   ```
   agentAddress udp:161
   rocommunity public default -V systemonly
   ```
![image](https://github.com/user-attachments/assets/5cf9fedb-5a4f-414f-8e1c-267aef02bcec)


3. **Redémarrage du service SNMPD**  
   Nous redémarrons ensuite le service SNMPD afin d'appliquer les changements :
   
   ```
   systemctl restart snmpd
   ```

4. **Ajout de l'hyperviseur à la page de monitoring**  
   Une fois SNMP installé sur l'hyperviseur, nous retournons sur la page d'ajout d'un node, remplissons les informations nécessaires, puis ajoutons l'hyperviseur en appuyant sur le bouton "Add device".


5. **Ajout du deuxième hyperviseur**  
   Nous répétons les mêmes étapes pour ajouter notre deuxième hyperviseur "hyp-stu-213".


---
## 7. Conclusion

Ce guide vous permet d'installer et de configurer LibreNMS sur une VM Debian et de surveiller vos hôtes via SNMP. Pour plus de détails, vous pouvez consulter la [documentation officielle de LibreNMS](https://docs.librenms.org/).
