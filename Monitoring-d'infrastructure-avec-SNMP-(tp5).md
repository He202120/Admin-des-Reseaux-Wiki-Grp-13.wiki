# Déploiement de LibreNMS sur une VM Debian sous Proxmox

Réalisé par Zanmo Wilfried et Charlier Martin

## 1. Introduction
Ce guide décrit l'installation de LibreNMS sur une machine virtuelle Debian, hébergée sur Proxmox, en suivant les recommandations officielles de la documentation LibreNMS disponible [ici](https://docs.librenms.org/Installation/Install-LibreNMS/). Le processus inclut les étapes nécessaires pour un déploiement fonctionnel sans Docker, en utilisant Nginx, PHP et MariaDB.

---

## 2. Prérequis

- **Machine virtuelle Debian** : Debian 11 (ou version plus récente) avec un utilisateur disposant de privilèges sudo.
- **Configuration minimale recommandée** : 2 CPU, 2 Go de RAM, 20 Go de disque.
- **Accès réseau** : La VM doit avoir accès aux serveurs SNMP à surveiller.

---

## 3. Étapes d'installation

### 3.1. Préparer le système

#### 3.1.1 Mettre à jour le système

```bash
sudo apt update && sudo apt upgrade -y
```

#### 3.1.2 Installer les dépendances nécessaires

```bash
apt install apt-transport-https lsb-release ca-certificates wget acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-dotenv python3-pymysql python3-redis python3-setuptools python3-systemd python3-pip rrdtool snmp snmpd unzip whois
```

![image](https://github.com/user-attachments/assets/f27c6e3c-5245-4977-b6ee-89b0c7088fc2)

---

### 3.2. Installer PHP

LibreNMS nécessite PHP 8.1 ou une version plus récente.

1. Ajoutez le dépôt pour PHP :
   ```bash
   sudo apt install -y lsb-release apt-transport-https ca-certificates
   sudo sh -c 'echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/php.list'
   wget -qO - https://packages.sury.org/php/apt.gpg | sudo apt-key add -
   sudo apt update
   ```

2. Installez PHP et les extensions nécessaires :
   ```bash
   sudo apt install -y php-cli php-fpm php-mysql php-mbstring php-json php-curl php-xml php-common php-zip php-snmp php-bcmath php-gd
   ```

3. Vérifiez la version de PHP :
   ```bash
   php -v
   ```

---

### 3.3. Installer et configurer MariaDB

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
   sudo su - librenms
   ./scripts/composer_wrapper.php install --no-dev
   exit
   ```

   **Note** : Si un proxy est utilisé pour accéder à Internet, le script ci-dessus peut échouer. Dans ce cas, vous pouvez installer Composer manuellement avec les commandes suivantes :
   ```bash
   wget https://getcomposer.org/composer-stable.phar
   mv composer-stable.phar /usr/bin/composer
   chmod +x /usr/bin/composer
   ```

4. Configurez les permissions des répertoires :
   ```bash
   sudo chown -R librenms:librenms /opt/librenms
   sudo chmod 771 /opt/librenms
   sudo setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
   sudo setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
   ```
