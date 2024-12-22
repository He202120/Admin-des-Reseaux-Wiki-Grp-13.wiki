# Déploiement simplifié de LibreNMS pour surveiller Proxmox

Réalisé par Zanmo Wilfried et Charlier Martin

# Déploiement de LibreNMS sur une VM Linux Proxmox

## 1. Introduction
Ce guide détaille l'installation de LibreNMS sur une machine virtuelle Ubuntu hébergée sur Proxmox en suivant les recommandations officielles disponibles sur [la documentation LibreNMS](https://docs.librenms.org/Installation/Install-LibreNMS/). Le processus inclut les étapes nécessaires pour un déploiement fonctionnel sans Docker, en utilisant Nginx, PHP et MariaDB.

---

## 2. Prérequis

- **Machine virtuelle Ubuntu** : Ubuntu 22.04 (ou plus récent) avec un utilisateur disposant de privilèges sudo.
- **Configuration minimale recommandée** : 2 CPU, 2 Go de RAM, 20 Go de disque.
- **Accès réseau** : La VM doit pouvoir accéder aux serveurs SNMP à surveiller.

---

## 3. Étapes d'installation

### 3.1. Préparer le système

#### 3.1.1 Mettre à jour le système

```bash
sudo apt update && sudo apt upgrade -y
```

#### 3.1.2 Installer les dépendances nécessaires

```bash
sudo apt install -y curl wget bash-completion gnupg apt-transport-https software-properties-common unzip
```
![image](https://github.com/user-attachments/assets/87502a2c-ca7a-4735-a230-3e912e0832ed)

---

### 3.2. Installer PHP

LibreNMS nécessite PHP 8.1 ou plus récent.

1. Ajoutez le PPA pour PHP :
   ```bash
   sudo add-apt-repository -y ppa:ondrej/php
   sudo apt update
   ```

2. Installez PHP et les extensions requises :
   ```bash
   sudo apt install -y php-cli php-fpm php-mysql php-mbstring php-json php-curl php-xml php-common php-zip php-snmp php-bcmath php-gd
   ```

3. Vérifiez la version de PHP :
   ```bash
   php -v
   ```

---

### 3.3. Installer et configurer la base de données MariaDB

#### 3.3.1 Installer MariaDB

```bash
sudo apt install -y mariadb-server
```

#### 3.3.2 Sécuriser MariaDB

Exécutez l’assistant de configuration :

```bash
sudo mysql_secure_installation
```

#### 3.3.3 Configurer la base de données pour LibreNMS

1. Connectez-vous à MariaDB :
   ```bash
   sudo mysql -u root -p
   ```

2. Créez une base de données et un utilisateur pour LibreNMS :
   ```sql
   CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
   GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
   FLUSH PRIVILEGES;
   EXIT;
   ```

---

### 3.4. Installer Nginx

1. Installez Nginx :
   ```bash
   sudo apt install -y nginx
   ```

2. Créez une configuration pour LibreNMS :
   ```bash
   sudo nano /etc/nginx/conf.d/librenms.conf
   ```

   Collez-y le contenu suivant :
   ```nginx
   server {
       listen 80;
       server_name _;
       root /opt/librenms/html;
       index index.php;

       location / {
           try_files $uri $uri/ /index.php?$query_string;
       }

       location ~ \.(php|phar)(/|$) {
           fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
           fastcgi_split_path_info ^(.+\.php)(/.+)$;
           include fastcgi_params;
           fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
           fastcgi_param PATH_INFO $fastcgi_path_info;
           fastcgi_param HTTP_PROXY "";
       }

       location ~ /\.ht {
           deny all;
       }
   }
   ```

3. Redémarrez Nginx :
   ```bash
   sudo systemctl restart nginx
   ```

---

### 3.5. Installer LibreNMS

1. Clonez le dépôt de LibreNMS :
   ```bash
   sudo git clone https://github.com/librenms/librenms.git /opt/librenms
   ```

2. Ajoutez un utilisateur système pour LibreNMS :
   ```bash
   sudo useradd librenms -d /opt/librenms -M -r
   sudo chown -R librenms:librenms /opt/librenms
   ```

3. Installez les dépendances PHP via Composer :
   ```bash
   cd /opt/librenms
   sudo -u librenms ./scripts/composer_wrapper.php install --no-dev
   ```

4. Configurez les permissions :
   ```bash
   sudo chmod -R 775 /opt/librenms
   sudo setfacl -d -m g::rwx /opt/librenms/logs /opt/librenms/rrd /opt/librenms/storage
   ```

---

### 3.6. Configurer SNMP

1. Installez le démon SNMP :
   ```bash
   sudo apt install -y snmpd
   ```

2. Configurez SNMP :
   ```bash
   sudo nano /etc/snmp/snmpd.conf
   ```

   Remplacez le contenu par :
   ```conf
   agentAddress udp:161
   rocommunity public
   sysLocation "LibreNMS Server"
   sysContact admin@domain.tld
   ```

3. Redémarrez le service SNMP :
   ```bash
   sudo systemctl restart snmpd
   ```

---

### 3.7. Finaliser l’installation via l’interface web

1. Accédez à LibreNMS dans votre navigateur :
   ```
   http://<IP_VM_Linux>
   ```
2. Suivez l’assistant de configuration pour compléter l’installation.
3. Une fois terminé, configurez le cron job pour LibreNMS :
   ```bash
   sudo cp /opt/librenms/librenms.nonroot.cron /etc/cron.d/librenms
   ```

---

## 4. Configuration SNMP pour les serveurs Proxmox

1. Installez et configurez SNMP sur chaque serveur Proxmox :
   ```bash
   sudo apt update && sudo apt install snmpd -y
   sudo nano /etc/snmp/snmpd.conf
   ```
   Ajoutez la configuration suivante :
   ```conf
   agentAddress udp:161
   rocommunity public
   sysLocation "Proxmox Server"
   sysContact admin@domain.tld
   ```
   Redémarrez SNMP :
   ```bash
   sudo systemctl restart snmpd
   ```

2. Ajoutez les serveurs dans LibreNMS via l’interface web (**Settings > Add Device**).

---

## 5. Conclusion
Ce guide vous permet d’installer LibreNMS sur une VM Ubuntu et de configurer la surveillance de vos hôtes Proxmox. La documentation officielle fournit également des informations pour approfondir l’usage de LibreNMS et SNMP.
