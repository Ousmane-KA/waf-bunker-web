# **Projet complet : déploiement d’un WAF ModSecurity + OWASP CRS sur Debian 12**

---
<img width="842" height="473" alt="image" src="https://github.com/user-attachments/assets/19d3694d-11e0-4531-86be-2ba1034bcb51" />
---

Je te propose un projet structuré comme un déploiement professionnel, depuis l'installation des deux serveurs jusqu'à la mise en production, aux tests de sécurité et à la supervision.

L'objectif est de protéger une application web hébergée sur Tomcat avec **Apache HTTP Server + ModSecurity v2 + OWASP Core Rule Set (CRS)**.

Je pars sur les hypothèses suivantes :

- Deux machines virtuelles Debian 12.
- Pas de Docker.
- Un réseau privé entre les deux serveurs.
- Apache joue le rôle de reverse proxy et de WAF.
- Tomcat héberge l'application.
- Une phase de préproduction avant l'activation du blocage en production.

Les adresses IP ci-dessous sont des exemples à remplacer par celles de ton infrastructure.

## **1. Architecture cible**

Zone publique

**Internet / Utilisateurs**

HTTPS – port 443

**SERVEUR 1 – WAF**

DMZ

# **192.168.10.10**

Debian 12

- Apache HTTP Server
- ModSecurity v2
- OWASP CRS
- Certificat TLS
- Reverse proxy
- Logs et supervision

  Ports publics : 80 et 443

Réseau privé – port 8080

**SERVEUR 2 – APPLICATION**

Réseau interne

# **192.168.10.20**

Debian 12

- Java
- Apache Tomcat
- Application web
- Base de données si nécessaire

  Port 8080 accessible uniquement depuis le WAF

**Flux attendu :** navigateur → HTTPS → Apache/ModSecurity/CRS → HTTP privé → Tomcat.

Pour une production à haute disponibilité, nous ajouterons ensuite un deuxième WAF et un deuxième serveur applicatif. On commence par construire et valider ce socle à deux serveurs.

## **2. Préparer les deux serveurs**

### **Plan d'adressage**

| Paramètre  | Serveur WAF     | Serveur application |
| ---------- | --------------- | ------------------- |
| Nom        | `waf01`         | `app01`             |
| OS         | Debian 12       | Debian 12           |
| IP privée  | `192.168.10.10` | `192.168.10.20`     |
| Passerelle | Selon réseau    | Selon réseau        |
| Service    | Apache          | Tomcat              |
| Ports      | 80, 443         | 8080 privé          |

Configure les adresses IP statiques avec ton outil réseau habituel (NetworkManager, systemd-networkd ou `/etc/network/interfaces`, selon l'installation).

### **Étape 2.1 – Mettre à jour les deux serveurs**

À exécuter sur chaque machine :

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y curl wget vim sudo ca-certificates gnupg
sudo reboot
```

Après redémarrage, vérifie :

```bash
cat /etc/os-release
ip -br addr
hostnamectl
```

Configure les noms d'hôtes :

Sur le WAF :

```bash
sudo hostnamectl set-hostname waf01
```

Sur le serveur applicatif :

```bash
sudo hostnamectl set-hostname app01
```

### **Étape 2.2 – Vérifier la communication réseau**

Depuis le WAF :

```bash
ping -c 4 192.168.10.20
```

Depuis le serveur applicatif :

```bash
ping -c 4 192.168.10.10
```

Les deux machines doivent communiquer sur le réseau privé.

## **3. Installer l'application sur le serveur 2**

Pour le laboratoire, nous utiliserons OWASP Security Shepherd, une application volontairement vulnérable destinée à la formation et aux tests de sécurité. Sa documentation actuelle prévoit une installation manuelle avec Tomcat 11, Java 17 et MariaDB, sans Docker.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://owasp.github.io\&sz=32)

OWASP Security Shepherd+2



Laboratoire isolé uniquement

Ne déploie pas cette application vulnérable sur un serveur de production accessible au public. Pour une vraie application de production, remplace cette étape par le déploiement de ton application métier.

### **Étape 3.1 – Installer Java et MariaDB**

Sur `app01` :

```bash
sudo apt update
sudo apt install -y openjdk-17-jdk-headless mariadb-server libargon2-1
```

Vérifier Java :

```bash
java -version
```

Vérifier MariaDB :

```bash
sudo systemctl enable --now mariadb
sudo systemctl status mariadb
```

### **Étape 3.2 – Installer Tomcat 11**

La documentation Security Shepherd demande Tomcat 11 ; elle précise que Tomcat 10 et les versions antérieures ne sont pas compatibles avec cette version de l'application. Tomcat 11 requiert Java 17 ou plus.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://owasp.github.io\&sz=32)

OWASP Security Shepherd



Créer un utilisateur dédié :

```bash
sudo useradd \
  --system \
  --home-dir /opt/tomcat \
  --create-home \
  --shell /usr/sbin/nologin \
  tomcat
```

Télécharge Tomcat depuis le site officiel :

[Téléchargement officiel Apache Tomcat 11](https://tomcat.apache.org/download-11.cgi?utm_source=chatgpt.com)

Choisis une version stable 11.x, puis télécharge son archive depuis la page officielle. Vérifie le SHA-512 publié par Apache avant extraction.

Après avoir placé l'archive dans `/tmp`, adapte son nom :

```bash
cd /tmp
sha512sum apache-tomcat-11*.tar.gz
```

Compare la somme avec celle publiée par Apache, puis :

```bash
sudo mkdir -p /opt/tomcat
sudo tar -xzf apache-tomcat-11*.tar.gz \
  --strip-components=1 -C /opt/tomcat

sudo chown -R tomcat:tomcat /opt/tomcat
sudo chmod +x /opt/tomcat/bin/*.sh
```

### **Étape 3.3 – Créer le service systemd Tomcat**

```bash
sudo vim /etc/systemd/system/tomcat.service
```

Insère :

```ini
[Unit]
Description=Apache Tomcat 11
After=network.target mariadb.service
Requires=mariadb.service

[Service]
Type=forking
User=tomcat
Group=tomcat
Environment="JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_BASE=/opt/tomcat"
Environment="CATALINA_PID=/opt/tomcat/temp/tomcat.pid"
ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Vérifie le chemin de Java :

```bash
readlink -f "$(which java)"
```

Si le chemin diffère, adapte `JAVA_HOME`.

Démarre Tomcat :

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now tomcat
sudo systemctl status tomcat
```

### **Étape 3.4 – Restreindre Tomcat au réseau privé**

Tomcat ne doit pas être accessible directement depuis Internet.

Dans `/opt/tomcat/conf/server.xml`, configure le connecteur HTTP pour écouter sur l'IP privée du serveur :

```xml
<Connector
    address="192.168.10.20"
    port="8080"
    protocol="HTTP/1.1"
    connectionTimeout="20000"
    redirectPort="8443" />
```

Vérifie qu'il n'existe pas un second connecteur HTTP non restreint.

Redémarre :

```bash
sudo systemctl restart tomcat
```

Vérifie :

```bash
sudo ss -lntp | grep 8080
```

Tu dois voir le port 8080 lié à `192.168.10.20`, et non à toutes les interfaces.

### **Étape 3.5 – Installer Security Shepherd**

La procédure officielle sans Docker est disponible ici :

[OWASP Security Shepherd – Manual Setup](https://owasp.github.io/SecurityShepherd/manual-setup/?utm_source=chatgpt.com)

Elle prévoit notamment :

- Le téléchargement du fichier WAR et de son fichier SHA-256.
- La vérification de son empreinte.
- Le déploiement dans Tomcat.
- La configuration de MariaDB depuis l'assistant d'installation.

Télécharge une release officielle, puis vérifie son intégrité :

```bash
sha256sum --check SecurityShepherd-4.0.0.war.sha256
```

Adapte le nom au fichier réellement téléchargé.

Déploie-la :

```bash
sudo cp SecurityShepherd-4.0.0.war \
  /opt/tomcat/webapps/ROOT.war

sudo chown tomcat:tomcat /opt/tomcat/webapps/ROOT.war
sudo systemctl restart tomcat
```

Consulte les journaux :

```bash
sudo journalctl -u tomcat -f
```

La documentation Security Shepherd décrit ensuite la configuration de la base `core`, le jeton d'authentification et l'initialisation des bases de données. Effectue cette initialisation uniquement dans le laboratoire isolé.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://owasp.github.io\&sz=32)

OWASP Security Shepherd



## **4. Installer Apache et ModSecurity sur le serveur 1**

### **Étape 4.1 – Installer Apache et le WAF**

Sur `waf01` :

```bash
sudo apt update

sudo apt install -y \
  apache2 \
  libapache2-mod-security2 \
  modsecurity-crs
```

Active les modules :

```bash
sudo a2enmod security2
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod headers
sudo a2enmod ssl
sudo a2enmod rewrite
sudo a2enmod remoteip
```

Active Apache :

```bash
sudo systemctl enable apache2
```

Vérifie les modules :

```bash
sudo apachectl -M | grep -E 'security|proxy|ssl|headers'
```

Le paquet ModSecurity Debian fournit le module Apache, un fichier de configuration et un fichier de règles chargé depuis `/etc/modsecurity/`.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://modsecurity.org\&sz=32)

ModSecurity+1



### **Étape 4.2 – Activer la configuration ModSecurity**

Copie le fichier recommandé :

```bash
sudo cp \
  /etc/modsecurity/modsecurity.conf-recommended \
  /etc/modsecurity/modsecurity.conf
```

Édite-le :

```bash
sudo vim /etc/modsecurity/modsecurity.conf
```

Pour la première phase, conserve :

```apache
SecRuleEngine DetectionOnly
```

Configure également :

```apache
SecRequestBodyAccess On
SecResponseBodyAccess Off
SecAuditEngine RelevantOnly
SecAuditLogParts ABIJDEFHZ
SecAuditLogType Serial
SecAuditLog /var/log/apache2/modsec_audit.log
```

La désactivation de l'inspection des réponses ici limite la charge et évite d'inspecter inutilement les contenus retournés ; elle devra être réévaluée selon tes besoins et les capacités de l'application.

Ne passe pas encore en mode blocage.

## **5. Activer OWASP CRS correctement**

Sur Debian 12, le paquet `modsecurity-crs` fournit notamment :

- `/etc/modsecurity/crs/crs-setup.conf`
- `/etc/modsecurity/crs/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf`
- `/etc/modsecurity/crs/RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf`
- `/usr/share/modsecurity-crs/owasp-crs.load`
- `/usr/share/modsecurity-crs/rules/`

La version du paquet Bookworm est basée sur CRS 3.3.4.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://packages.debian.org\&sz=32)

packages.debian.org+1



### **Étape 5.1 – Vérifier les fichiers réellement installés**

```bash
dpkg -L modsecurity-crs
```

Puis :

```bash
cat /usr/share/modsecurity-crs/owasp-crs.load
```

Vérifie également que le fichier suivant existe :

```bash
ls -l /etc/modsecurity/crs/crs-setup.conf
```

### **Étape 5.2 – Vérifier l'inclusion dans Apache**

```bash
sudo cat /etc/apache2/mods-available/security2.conf
```

Le fichier doit notamment inclure le chargeur CRS, généralement avec :

```apache
IncludeOptional /usr/share/modsecurity-crs/*.load
```

Sur la configuration Debian habituelle, ce chargeur inclut lui-même le fichier de configuration CRS, les exclusions et les règles. **Ne rajoute pas une deuxième inclusion manuelle des règles**, car cela pourrait charger les mêmes règles deux fois.

Si la ligne d'inclusion CRS est absente, ajoute-la dans le bloc `<IfModule security2_module>` de `security2.conf`.

### **Étape 5.3 – Régler CRS**

Édite :

```bash
sudo vim /etc/modsecurity/crs/crs-setup.conf
```

Pour commencer :

- Conserve le niveau de paranoïa 1.
- Conserve les seuils de détection par défaut.
- Ne crée pas d'exclusions globales.
- Garde les fichiers d'exclusion personnalisés pour les besoins propres à l'application.

Le CRS utilise un système de score d'anomalie : les seuils et les exclusions doivent être adaptés à l'application et testés avant le blocage en production.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://coreruleset.org\&sz=32)

CRS Project+1



## **6. Configurer le chiffrement entre le WAF et Tomcat**

Petite correction importante par rapport à l'étape précédente : Security Shepherd attend HTTPS. Nous allons donc utiliser le port 8443 de Tomcat et non exposer son port HTTP 8080 au WAF.

### **Étape 6.1 – Créer un certificat de laboratoire pour Tomcat**

Sur `app01` :

```bash
sudo -u tomcat keytool -genkeypair \
  -alias tomcat \
  -keyalg RSA \
  -keysize 3072 \
  -validity 825 \
  -dname "CN=app01.internal" \
  -ext "SAN=DNS:app01.internal,IP:192.168.10.20" \
  -storetype PKCS12 \
  -keystore /opt/tomcat/conf/app01.p12
```

Le certificat est ici destiné à un environnement de test. En production, utilise un certificat délivré par ton autorité de certification interne et fais vérifier ce certificat par Apache.

### **Étape 6.2 – Configurer le connecteur HTTPS Tomcat**

Dans `/opt/tomcat/conf/server.xml`, ajoute ce connecteur dans le service Catalina :

```xml
<Connector
    address="192.168.10.20"
    port="8443"
    protocol="org.apache.coyote.http11.Http11NioProtocol"
    SSLEnabled="true"
    scheme="https"
    secure="true"
    maxThreads="150">
    <SSLHostConfig>
        <Certificate
            certificateKeystoreFile="/opt/tomcat/conf/app01.p12"
            certificateKeystorePassword="REMPLACER_PAR_UN_SECRET"
            certificateKeystoreType="PKCS12" />
    </SSLHostConfig>
</Connector>
```

Remplace le secret par un vrai mot de passe, protège le fichier et garde-le accessible uniquement à l'utilisateur Tomcat.

Si le connecteur HTTP 8080 n'est plus nécessaire, désactive-le pour éviter un accès non chiffré.

Redémarre Tomcat :

```bash
sudo systemctl restart tomcat
sudo ss -lntp | grep 8443
```

### **Étape 6.3 – Tester le backend depuis le WAF**

Sur `waf01` :

```bash
curl -vk https://192.168.10.20:8443/
```

Le `-k` désactive la vérification du certificat uniquement pour ce test avec le certificat autosigné. Il ne faut pas conserver cette pratique en production.

## **7. Configurer Apache comme reverse proxy WAF**

### **Étape 7.1 – Créer un VirtualHost**

Sur `waf01` :

```bash
sudo vim /etc/apache2/sites-available/application.conf
```

Configuration de laboratoire :

```apache
<VirtualHost *:80>
    ServerName waf.lab.example

    Redirect permanent / https://waf.lab.example/
</VirtualHost>

<VirtualHost *:443>
    ServerName waf.lab.example

    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/waf-lab.crt
    SSLCertificateKeyFile /etc/ssl/private/waf-lab.key

    ProxyRequests Off
    ProxyPreserveHost On
    SSLProxyEngine On

    # LABORATOIRE UNIQUEMENT :
    # ne pas utiliser cette désactivation de vérification en production.
    SSLProxyVerify none
    SSLProxyCheckPeerName off
    SSLProxyCheckPeerExpire off

    RequestHeader set X-Forwarded-Proto "https"

    ProxyPass / https://192.168.10.20:8443/ connectiontimeout=5 timeout=60
    ProxyPassReverse / https://192.168.10.20:8443/

    ErrorLog ${APACHE_LOG_DIR}/application_error.log
    CustomLog ${APACHE_LOG_DIR}/application_access.log combined
</VirtualHost>
```

**Important :** les directives `SSLProxyVerify none` et `SSLProxyCheckPeerName off` ne sont acceptables que pour le test avec le certificat autosigné du laboratoire. En production, installe la CA qui a signé le certificat de Tomcat, configure `SSLProxyCACertificateFile`, active la vérification du certificat et du nom du serveur, puis valide la connexion.

### **Étape 7.2 – Certificat TLS du frontal**

Pour un vrai nom de domaine public, utilise un certificat valide délivré par une autorité reconnue.

Pour un laboratoire, tu peux générer un certificat autosigné :

```bash
sudo openssl req -x509 -nodes -days 365 \
  -newkey rsa:3072 \
  -keyout /etc/ssl/private/waf-lab.key \
  -out /etc/ssl/certs/waf-lab.crt \
  -subj "/CN=waf.lab.example" \
  -addext "subjectAltName=DNS:waf.lab.example"
```

```bash
sudo chmod 600 /etc/ssl/private/waf-lab.key
```

### **Étape 7.3 – Activer le site**

```bash
sudo a2ensite application.conf
sudo a2dissite 000-default.conf
```

Teste la configuration :

```bash
sudo apachectl configtest
```

Tu dois obtenir :

```plaintext
Syntax OK
```

Puis :

```bash
sudo systemctl restart apache2
sudo systemctl status apache2
```

La configuration utilise `ProxyPass` et `ProxyPassReverse`, mécanismes documentés par Apache pour le reverse proxy.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://httpd.apache.org\&sz=32)

Apache HTTP Server Version 2.4+1



## **8. Sécuriser le réseau et les accès**

Le pare-feu doit empêcher tout accès direct à Tomcat depuis Internet.

### **Étape 8.1 – Pare-feu du WAF**

Sur `waf01`, installe UFW :

```bash
sudo apt install -y ufw
```

Avant de l'activer, autorise ton adresse IP ou ton sous-réseau d'administration SSH. Exemple :

```bash
sudo ufw allow from 192.168.10.0/24 to any port 22 proto tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

En production, remplace le sous-réseau d'exemple par le réseau d'administration réellement autorisé.

### **Étape 8.2 – Pare-feu du serveur applicatif**

Sur `app01` :

```bash
sudo apt install -y ufw

sudo ufw allow from 192.168.10.10 to any port 8443 proto tcp
sudo ufw allow from 192.168.10.0/24 to any port 22 proto tcp

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

Adapte la règle SSH à ton réseau d'administration. Si MariaDB est uniquement utilisé localement par Tomcat, ne publie pas le port 3306.

Résultat attendu

- Internet peut joindre Apache sur 80/443.
- Le WAF peut joindre Tomcat sur 8443.
- Un poste Internet ne peut pas joindre directement Tomcat.
- MariaDB n'est pas exposé.

### **Étape 8.3 – Faire confiance uniquement au WAF pour les en-têtes proxy**

Apache transmet les informations de proxy à Tomcat. Dans le bloc `Host` de `/opt/tomcat/conf/server.xml`, tu peux ajouter :

```xml
<Valve
    className="org.apache.catalina.valves.RemoteIpValve"
    internalProxies="192\\.168\\.10\\.10"
    remoteIpHeader="x-forwarded-for"
    protocolHeader="x-forwarded-proto" />
```

Cela permet à Tomcat de prendre en compte l'adresse cliente et le protocole transmis par le proxy de confiance. Ne fais jamais confiance à tous les réseaux internes ou à des en-têtes fournis directement par Internet.

Redémarre Tomcat :

```bash
sudo systemctl restart tomcat
```

## **9. Tester le fonctionnement du WAF**

On effectue les tests uniquement depuis le laboratoire et sur l'application que tu contrôles.

### **Étape 9.1 – Vérifier le reverse proxy**

Depuis un poste de test :

```bash
curl -k -I https://waf.lab.example/
```

Tu dois recevoir une réponse HTTP de l'application ou une réponse cohérente avec son état de configuration.

Vérifie aussi le backend :

```bash
curl -vk https://192.168.10.20:8443/
```

### **Étape 9.2 – Vérifier que ModSecurity est chargé**

Sur `waf01` :

```bash
sudo apachectl -M | grep security2
```

Puis :

```bash
sudo grep -i modsecurity /var/log/apache2/error.log
```

### **Étape 9.3 – Vérifier les journaux**

```bash
sudo tail -f /var/log/apache2/modsec_audit.log
```

Dans une autre session :

```bash
sudo tail -f /var/log/apache2/application_error.log
```

### **Étape 9.4 – Tester une détection SQLi**

En mode `DetectionOnly`, envoie une requête de test :

```bash
curl -k -G \
  --data-urlencode "q=1' OR '1'='1" \
  https://waf.lab.example/
```

### **Étape 9.5 – Tester une détection XSS**

```bash
curl -k -G \
  --data-urlencode 'q=<script>alert(1)</script>' \
  https://waf.lab.example/
```

Ces requêtes servent à vérifier la détection. En `DetectionOnly`, une réponse HTTP 200 ne signifie pas que le WAF a ignoré l'attaque : consulte les journaux pour voir si une règle CRS a déclenché une alerte.

Tu peux également tester avec OWASP ZAP dans le périmètre autorisé de ton laboratoire.

## **10. Passer progressivement en mode blocage**

Ne fais cette étape qu'après avoir testé les parcours fonctionnels de l'application et analysé les alertes.

Sur `waf01` :

```bash
sudo vim /etc/modsecurity/modsecurity.conf
```

Remplace :

```apache
SecRuleEngine DetectionOnly
```

par :

```apache
SecRuleEngine On
```

Teste et redémarre :

```bash
sudo apachectl configtest
sudo systemctl restart apache2
```

Refais les tests SQLi et XSS.

Résultat attendu

Les requêtes détectées comme malveillantes par les règles CRS doivent être bloquées, généralement avec une réponse HTTP 403, selon la règle et le seuil d'anomalie atteint.

**Ne cherche pas à faire bloquer toutes les requêtes suspectes au prix de faux positifs.** Si une requête métier légitime est bloquée, identifie précisément la règle et son paramètre déclencheur, puis crée une exclusion limitée à cette route ou à ce paramètre. Le guide CRS détaille cette méthode.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://coreruleset.org\&sz=32)

CRS Project+1



## **11. Terminer l'installation de Security Shepherd**

Cette partie est nécessaire pour que l'application de laboratoire fonctionne réellement.

### **Étape 11.1 – Configurer MariaDB**

Sur `app01` :

```bash
sudo mariadb
```

Dans MariaDB :

```sql
ALTER USER 'root'@'localhost'
IDENTIFIED BY 'REMPLACER_PAR_UN_MOT_DE_PASSE_LONG_ET_UNIQUE';

FLUSH PRIVILEGES;
EXIT;
```

Vérifie la connexion :

```bash
mariadb -u root -p
```

Ne désactive pas la résolution des noms d'hôtes dans MariaDB : la documentation de Security Shepherd précise que ses comptes de base de données utilisent `localhost`.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://owasp.github.io\&sz=32)

OWASP Security Shepherd



### **Étape 11.2 – Préparer les paramètres de connexion**

Crée le fichier :

```bash
sudo -u tomcat nano /opt/tomcat/conf/database.properties
```

Contenu :

```properties
databaseConnectionURL=jdbc:mariadb://localhost:3306/
DriverType=org.mariadb.jdbc.Driver
databaseSchema=core
databaseUsername=root
databasePassword=REMPLACER_PAR_LE_MOT_DE_PASSE_MARIADB
databaseOptions=useUnicode=true&character_set_server=utf8mb4
```

Protège le fichier :

```bash
sudo chown tomcat:tomcat /opt/tomcat/conf/database.properties
sudo chmod 600 /opt/tomcat/conf/database.properties
```

Pour une application métier en production, utilise un compte de base de données dédié avec des privilèges minimaux, plutôt que le compte administrateur MariaDB. Ce compte `root` est ici utilisé pour suivre la procédure d'installation de Security Shepherd.

### **Étape 11.3 – Initialiser Security Shepherd**

Après le déploiement du WAR et le démarrage de Tomcat, récupère le jeton d'authentification :

```bash
sudo cat /opt/tomcat/conf/SecurityShepherd.auth
```

Ouvre l'application via le WAF, puis utilise l'assistant d'initialisation avec :

- Hôte MariaDB : `localhost`
- Port : `3306`
- Utilisateur : `root`
- Mot de passe : celui défini précédemment
- Mode : `Fresh Database`
- NoSQL : désactivé si MongoDB n'est pas installé
- Unsafe Challenges : désactivé sauf environnement isolé

La documentation officielle détaille ces étapes et indique également les paramètres de première connexion.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://owasp.github.io\&sz=32)

OWASP Security Shepherd



## **12. Mettre en place les journaux et la supervision**

### **Étape 12.1 – Contrôler les journaux Apache et ModSecurity**

Sur le WAF :

```bash
sudo tail -f /var/log/apache2/application_access.log
```

```bash
sudo tail -f /var/log/apache2/application_error.log
```

```bash
sudo tail -f /var/log/apache2/modsec_audit.log
```

### **Étape 12.2 – Contrôler les journaux Tomcat**

Sur le serveur applicatif :

```bash
sudo journalctl -u tomcat -f
```

```bash
sudo tail -f /opt/tomcat/logs/catalina.out
```

### **Étape 12.3 – Surveiller les services**

Sur le WAF :

```bash
systemctl is-active apache2
systemctl is-active ssh
df -h
free -h
```

Sur le serveur applicatif :

```bash
systemctl is-active tomcat
systemctl is-active mariadb
df -h
free -h
```

Pour une production, ajoute une supervision centralisée, avec alertes en cas de :

- Arrêt d'Apache ou de Tomcat.
- Augmentation des erreurs HTTP 5xx.
- Hausse anormale des réponses 403.
- Saturation CPU, mémoire ou disque.
- Augmentation du nombre d'alertes WAF.
- Échec des sauvegardes.

Évite de conserver les journaux d'audit indéfiniment : configure une rotation, une durée de rétention adaptée et des droits d'accès stricts. Les logs peuvent contenir des données personnelles ou des secrets transmis dans les requêtes.

## **13. Préparer les sauvegardes et la reprise**

Sur le serveur applicatif, sauvegarde :

- `/opt/tomcat/conf/`
- Le fichier WAR déployé.
- Les bases MariaDB.
- Les fichiers de configuration et les certificats.

Exemple de sauvegarde MariaDB :

```bash
sudo mariadb-dump \
  --single-transaction \
  --all-databases \
  > /root/mariadb-backup.sql
```

Sur le WAF, sauvegarde :

- `/etc/apache2/`
- `/etc/modsecurity/`
- Les règles personnalisées.
- Les certificats et leurs clés privées, stockés de façon chiffrée.

Ne conserve pas les seules sauvegardes sur les machines sauvegardées. Copie-les vers un emplacement distinct, protégé et contrôlé.

Teste périodiquement une restauration sur un environnement séparé.

## **14. Passage en production : architecture haute disponibilité**

Le déploiement à deux machines est un socle fonctionnel, mais il ne constitue pas une architecture hautement disponible.

Pour un service critique, vise cette évolution :

**Internet**

**Load Balancer redondé**

**WAF 01**

Apache + ModSecurity + CRS

**WAF 02**

Apache + ModSecurity + CRS

**APP 01**

Tomcat

**APP 02**

Tomcat

**Base de données redondée**

Les points à ajouter :

1. Deux WAF configurés de manière identique.
2. Un répartiteur de charge lui-même redondé.
3. Deux serveurs applicatifs.
4. Une stratégie de réplication et de sauvegarde de la base de données.
5. Une synchronisation contrôlée des règles CRS et des exclusions.
6. Des tests de bascule et de restauration.

Le WAF ne doit jamais être le seul point de panne de ton architecture.

## **15. Vérifications avant la mise en service**

Voici la checklist que je te recommande de faire valider avant toute exposition publique.

**Checklist de validation**

0/13

Apache démarre sans erreur de configuration.

ModSecurity est chargé dans Apache.

Le chargeur OWASP CRS est inclus une seule fois.

Les requêtes normales de l'application fonctionnent.

Les tests SQLi et XSS génèrent des alertes.

Les requêtes malveillantes sont bloquées après activation de SecRuleEngine On.

Tomcat est inaccessible directement depuis Internet.

La connexion WAF → Tomcat utilise HTTPS avec validation du certificat.

Les accès SSH sont restreints.

Les certificats sont renouvelables et leurs clés protégées.

Les journaux sont centralisés ou sauvegardés et leur rotation est configurée.

Les sauvegardes ont été restaurées avec succès sur un environnement de test.

Les procédures de retour arrière et de reprise sont documentées.

## **16. Documentation officielle à conserver**

- [ModSecurity v2 – installation Apache](https://modsecurity.org/docs/2-installation/2-5-modsecurity-v2-apache/?utm_source=chatgpt.com)
- [OWASP CRS – guide d'installation complet](https://coreruleset.org/docs/1-getting-started/1-2-extended_install/?utm_source=chatgpt.com)
- [Apache – reverse proxy](https://httpd.apache.org/docs/current/howto/reverse_proxy.html?utm_source=chatgpt.com)
- [Security Shepherd – installation manuelle](https://owasp.github.io/SecurityShepherd/manual-setup/?utm_source=chatgpt.com)
- [Apache Tomcat 11 – documentation](https://tomcat.apache.org/tomcat-11.0-doc/?utm_source=chatgpt.com)

**Attention à la version des règles :** le paquet CRS disponible dans Debian 12 est ancien par rapport aux releases récentes du projet. Pour une production, il faut définir une stratégie de suivi des versions, de mise à jour et de tests de compatibilité, plutôt que considérer l'installation initiale comme définitive.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://packages.debian.org\&sz=32)

packages.debian.org+1



## **17. Ce que nous allons obtenir**

Objectif du projet

| Composant         | Résultat                       |
| ----------------- | ------------------------------ |
| Debian 12 WAF     | Serveur frontal                |
| Apache 2.4        | Reverse proxy HTTPS            |
| ModSecurity v2    | Moteur de filtrage             |
| OWASP CRS         | Détection des attaques web     |
| Debian 12 APP     | Serveur applicatif privé       |
| Tomcat 11         | Serveur Java                   |
| MariaDB           | Base de données du laboratoire |
| Security Shepherd | Application vulnérable de test |
| UFW               | Filtrage réseau                |
| Logs              | Traçabilité des événements     |

**Une distinction essentielle :** Security Shepherd sert à tester et à entraîner ton WAF, pas à héberger une application de production exposée aux clients. En production, tu garderas le même frontal WAF et tu remplaceras Security Shepherd par ton application métier.

### **Pour adapter les commandes à ton infrastructure**

J'ai besoin d'une seule précision : **tu comptes installer ce projet sur deux machines virtuelles VMware/VirtualBox, sur Proxmox, ou sur deux serveurs physiques ?**

Cela me permettra de t'indiquer précisément le paramétrage réseau, les interfaces, les adresses IP et les règles de filtrage adaptées à ton installation.
