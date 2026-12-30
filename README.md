# **Guide de déploiement — Coraza WAF + Apache Tomcat + application vulnérable**

Nous allons réaliser un laboratoire de test sur deux serveurs Debian 12, sans Docker.

Je te propose d'utiliser **OWASP Security Shepherd** comme application vulnérable : contrairement à une application Java classique, elle est conçue pour apprendre les tests d'intrusion web et dispose d'une procédure officielle d'installation manuelle sur Tomcat, sans Docker. Sa documentation indique que cette installation nécessite **Tomcat 11 et Java 17 ou supérieur**.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://owasp.github.io\&sz=32)

OWASP Security Shepherd+1



## **1. Architecture et adresses IP**

Nous allons utiliser ces adresses d'exemple. Remplace-les par celles de tes machines si elles sont différentes.

**Machine de test**

OWASP ZAP / navigateur / curl

SERVEUR 1 — Debian 12

**192.168.10.10**\
**HAProxy + Coraza SPOA + OWASP CRS**

Entrée HTTP/HTTPS : 80 / 443

Service Coraza SPOA : localhost:9000

Réseau privé — port 8080

SERVEUR 2 — Debian 12

**192.168.10.20**\
**Java 17 + Tomcat 11 + Security Shepherd**

Application vulnérable : port 8080

Accès direct depuis Internet interdit

Le principe est que le navigateur ne communique jamais directement avec Tomcat. Toutes les requêtes passent d'abord par HAProxy et Coraza.

**Important :** Security Shepherd est volontairement vulnérable. Il faut isoler le laboratoire du réseau de production et ne jamais exposer directement l'application à Internet.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://owasp.github.io\&sz=32)

OWASP Security Shepherd+1



## **2. Préparer les deux serveurs**

Sur les deux serveurs, commence par mettre Debian à jour :

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y curl wget git vim unzip ca-certificates
```

Vérifie la version et les interfaces réseau :

```bash
cat /etc/debian_version
hostname -I
ip -br addr
```

Sur le serveur WAF, installe HAProxy et les outils de compilation :

```bash
sudo apt install -y \
  haproxy rsyslog \
  build-essential make git
```

Sur le serveur applicatif, installe Java 17 et les dépendances de base :

```bash
sudo apt install -y \
  openjdk-17-jdk \
  mariadb-server \
  libargon2-1 \
  curl wget git unzip
```

Vérifie Java :

```bash
java -version
```

Tu dois obtenir une version Java 17.

## **3. Installer Tomcat 11 sur le serveur applicatif**

La documentation Security Shepherd demande Tomcat 11 pour sa version actuelle. Le paquet Debian 12 ne fournit pas nécessairement cette version ; nous allons donc installer Tomcat manuellement dans `/opt/tomcat`.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://owasp.github.io\&sz=32)

OWASP Security Shepherd



Créer un utilisateur dédié :

```bash
sudo useradd \
  --system \
  --home-dir /opt/tomcat \
  --shell /usr/sbin/nologin \
  tomcat
```

Télécharge une version stable de Tomcat 11 depuis le site officiel :

[Téléchargement officiel Apache Tomcat 11](https://tomcat.apache.org/download-11.cgi?utm_source=chatgpt.com)

Télécharge l'archive `tar.gz` de la version choisie et vérifie son SHA-512 avec le fichier de sommes publié par Apache.

Exemple, après téléchargement de l'archive dans `/tmp` :

```bash
cd /tmp
sudo mkdir -p /opt/tomcat

sudo tar -xzf apache-tomcat-11.*.tar.gz \
  --strip-components=1 \
  -C /opt/tomcat

sudo chown -R tomcat:tomcat /opt/tomcat
sudo chmod +x /opt/tomcat/bin/*.sh
```

Créer le service systemd :

```bash
sudo nano /etc/systemd/system/tomcat.service
```

Contenu :

```ini
[Unit]
Description=Apache Tomcat 11
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat
Environment="JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_BASE=/opt/tomcat"
ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Active le service :

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now tomcat
sudo systemctl status tomcat
```

Vérifie que Tomcat écoute :

```bash
sudo ss -lntp | grep 8080
```

À ce stade, Tomcat doit démarrer. Nous limiterons ensuite son écoute à l'interface privée ou à localhost selon la configuration retenue.

## **4. Configurer MariaDB pour Security Shepherd**

Sur le serveur applicatif :

```bash
sudo systemctl enable --now mariadb
sudo systemctl status mariadb
```

Définis un mot de passe administrateur MariaDB fort :

```bash
sudo mariadb
```

Dans MariaDB :

```sql
ALTER USER 'root'@'localhost'
IDENTIFIED BY 'REMPLACE_PAR_UN_MOT_DE_PASSE_LONG_ET_UNIQUE';

FLUSH PRIVILEGES;
EXIT;
```

Conserve ce mot de passe : il sera utilisé lors de la configuration de Security Shepherd.

La documentation du projet précise que MariaDB doit être installée sur le même serveur que Tomcat et que la connexion applicative doit utiliser `localhost`. Ne désactive pas la résolution des noms d'hôtes MariaDB.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://owasp.github.io\&sz=32)

OWASP Security Shepherd+1



## **5. Activer HTTPS sur Tomcat**

Security Shepherd attend une connexion HTTPS. Nous allons créer un certificat de laboratoire sur le serveur applicatif.

```bash
sudo -u tomcat keytool -genkeypair \
  -alias tomcat \
  -keyalg RSA \
  -keysize 3072 \
  -validity 825 \
  -dname "CN=192.168.10.20" \
  -ext "SAN=IP:192.168.10.20" \
  -storetype PKCS12 \
  -keystore /opt/tomcat/conf/shepherd.p12
```

Choisis un mot de passe pour le keystore et conserve-le.

Édite le fichier :

```bash
sudo nano /opt/tomcat/conf/server.xml
```

Dans la section `Service name="Catalina"`, ajoute un connecteur HTTPS :

```xml
<Connector
    address="192.168.10.20"
    port="8443"
    protocol="org.apache.coyote.http11.Http11NioProtocol"
    SSLEnabled="true"
    scheme="https"
    secure="true"
    proxyName="192.168.10.10"
    proxyPort="443">
    <SSLHostConfig>
        <Certificate
            certificateKeystoreFile="/opt/tomcat/conf/shepherd.p12"
            certificateKeystorePassword="MOT_DE_PASSE_KEYSTORE"
            certificateKeystoreType="PKCS12"
            certificateKeyAlias="tomcat" />
    </SSLHostConfig>
</Connector>
```

Remplace `MOT_DE_PASSE_KEYSTORE` par le mot de passe choisi.

Vérifie que le connecteur HTTP 8080 ne sera pas accessible directement depuis le réseau. Pour ce laboratoire, nous utiliserons le connecteur HTTPS 8443 entre HAProxy et Tomcat.

Redémarre Tomcat :

```bash
sudo systemctl restart tomcat
sudo systemctl status tomcat
sudo ss -lntp | grep 8443
```

## **6. Déployer l'application vulnérable OWASP Security Shepherd**

[OWASP Security Shepherd download | SourceForge.net](https://images.openai.com/static-rsc-4/GxtpLha6OI62XerWYu4pDUieLVKS5N0bsBCAjMZWn_cu-AFXBKYx5CTLYZSlcx6SNxcjx7crftSKWWzXvXCnKMwuM3FRKIN_1hJzPZ73xrWfIRW1H3_9rcLPB4T50tgxQ7u95CDeiKQ8h_128FRE8Y07hImdIlnM58hgXozp0oM?purpose=inline)

**OWASP Security Shepherd**

Application de formation aux vulnérabilités web, conçue pour être testée.

[Guide officiel d'installation manuelle](https://owasp.github.io/SecurityShepherd/manual-setup/?utm_source=chatgpt.com)

### **6.1 Télécharger la version publiée**

Sur le serveur applicatif :

```bash
sudo apt install -y jq
mkdir -p ~/security-shepherd
cd ~/security-shepherd
```

Récupère l'adresse de la dernière version publiée :

```bash
API="https://api.github.com/repos/OWASP/SecurityShepherd/releases/latest"

WAR_URL=$(curl -fsSL "$API" |
  jq -r '.assets[] | select(.name | endswith(".war")) | .browser_download_url' |
  head -n 1)

SHA_URL=$(curl -fsSL "$API" |
  jq -r '.assets[] | select(.name | endswith(".war.sha256")) | .browser_download_url' |
  head -n 1)

echo "$WAR_URL"
echo "$SHA_URL"
```

Si les deux variables sont renseignées, télécharge les fichiers :

```bash
test -n "$WAR_URL" && test -n "$SHA_URL" || {
  echo "Archive WAR ou checksum introuvable dans la dernière release."
  exit 1
}

curl -fL "$WAR_URL" -o SecurityShepherd.war
curl -fL "$SHA_URL" -o SecurityShepherd.war.sha256
```

Vérifie le checksum selon le format du fichier `.sha256` fourni par la release :

```bash
sha256sum SecurityShepherd.war
cat SecurityShepherd.war.sha256
```

Compare les deux valeurs avant de déployer le fichier.

### **6.2 Préparer le mot de passe MariaDB dans Tomcat**

Crée le fichier de configuration :

```bash
sudo nano /opt/tomcat/conf/database.properties
```

Contenu :

```properties
databaseConnectionURL=jdbc:mariadb://localhost:3306/
DriverType=org.mariadb.jdbc.Driver
databaseSchema=core
databaseUsername=root
databasePassword=REMPLACE_PAR_LE_MOT_DE_PASSE_MARIADB
databaseOptions=useUnicode=true&character_set_server=utf8mb4
```

Protège ce fichier :

```bash
sudo chown tomcat:tomcat /opt/tomcat/conf/database.properties
sudo chmod 600 /opt/tomcat/conf/database.properties
```

### **6.3 Déployer le WAR**

```bash
sudo systemctl stop tomcat

sudo rm -rf /opt/tomcat/webapps/ROOT
sudo cp ~/security-shepherd/SecurityShepherd.war \
  /opt/tomcat/webapps/ROOT.war

sudo chown tomcat:tomcat /opt/tomcat/webapps/ROOT.war

sudo systemctl start tomcat
```

Contrôle les journaux :

```bash
sudo tail -f /opt/tomcat/logs/catalina.out
```

### **6.4 Initialiser l'application**

La documentation officielle indique que l'application affiche une page de configuration de base de données lors du premier lancement.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://owasp.github.io\&sz=32)

OWASP Security Shepherd



Depuis un navigateur accessible au serveur applicatif, utilise temporairement :

```plaintext
https://192.168.10.20:8443
```

Le certificat est autosigné : l'avertissement du navigateur est attendu dans ce laboratoire.

Sur la page de configuration :

1. Récupère le jeton d'authentification dans `/opt/tomcat/conf/SecurityShepherd.auth`.
2. Indique `localhost` comme hôte MariaDB.
3. Indique le port `3306`.
4. Utilise le compte `root` et son mot de passe.
5. Sélectionne `Fresh Database`.
6. Laisse les défis NoSQL désactivés.
7. Laisse les défis dangereux désactivés, sauf si tu as isolé complètement le serveur.
8. Valide la configuration.

Le compte initial documenté est `admin` avec le mot de passe `password` : change-le dès la première connexion. Ferme également le module NoSQL Injection One, qui n'est pas fonctionnel dans l'installation manuelle décrite par le projet.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://owasp.github.io\&sz=32)

OWASP Security Shepherd



## **7. Installer Coraza SPOA sur le serveur WAF**

Sur le serveur Debian 12 `192.168.10.10`, nous allons installer le connecteur officiel Coraza SPOA pour HAProxy.

**À connaître avant l'installation :** Coraza SPOA utilise l'interface SPOE de HAProxy. Le projet fournit un exemple de compilation, un fichier YAML de configuration et un fichier de configuration SPOE. L'intégration HAProxy est encore classée expérimentale par le projet Coraza : ce laboratoire servira aussi à en vérifier le bon fonctionnement.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



### **7.1 Installer Go**

Le paquet Go fourni par Debian 12 peut être trop ancien pour la version actuelle du projet. Utilise une version récente de Go disponible sur le site officiel.

[Téléchargements officiels Go](https://go.dev/dl/?utm_source=chatgpt.com)

Pour une machine `amd64`, exemple avec Go 1.24.6 :

```bash
cd /tmp

wget https://go.dev/dl/go1.24.6.linux-amd64.tar.gz

sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.24.6.linux-amd64.tar.gz

echo 'export PATH=$PATH:/usr/local/go/bin' \
  | sudo tee /etc/profile.d/go.sh

source /etc/profile.d/go.sh

go version
```

Si le fichier `go.mod` du dépôt exige une version plus récente, installe la version indiquée par ce fichier plutôt que de conserver cet exemple.

### **7.2 Télécharger et compiler Coraza SPOA**

```bash
cd /opt

sudo git clone https://github.com/corazawaf/coraza-spoa.git

sudo chown -R "$USER":"$USER" /opt/coraza-spoa

cd /opt/coraza-spoa

cat go.mod | head
```

Compile le projet :

```bash
go run mage.go build
```

Le binaire doit être généré dans :

```plaintext
/opt/coraza-spoa/build/coraza-spoa
```

Vérifie :

```bash
ls -lh build/coraza-spoa
```

Installe-le :

```bash
sudo install -m 0755 \
  build/coraza-spoa \
  /usr/local/bin/coraza-spoa
```

### **7.3 Créer l'utilisateur de service**

```bash
sudo useradd \
  --system \
  --no-create-home \
  --shell /usr/sbin/nologin \
  coraza-spoa
```

Prépare les répertoires :

```bash
sudo mkdir -p /etc/coraza-spoa

sudo chown root:coraza-spoa /etc/coraza-spoa
sudo chmod 750 /etc/coraza-spoa
```

### **7.4 Configurer Coraza et OWASP CRS**

Le dépôt fournit un fichier d'exemple dans `example/coraza-spoa.yaml`. Celui-ci utilise les règles OWASP CRS intégrées au projet : tu n'as donc pas besoin de télécharger séparément CRS pour cette configuration de départ.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



Copie le fichier :

```bash
sudo cp \
  /opt/coraza-spoa/example/coraza-spoa.yaml \
  /etc/coraza-spoa/coraza-spoa.yaml
```

Édite-le :

```bash
sudo nano /etc/coraza-spoa/coraza-spoa.yaml
```

Configure les paramètres suivants :

```yaml
bind: 127.0.0.1:9000

log_level: info
log_file: /dev/stdout
log_format: console

default_application: sample_app

applications:
  - name: sample_app
    directives: |
      Include @coraza.conf-recommended
      Include @crs-setup.conf.example
      Include @owasp_crs/*.conf

      SecRuleEngine DetectionOnly

    response_check: false
    transaction_ttl_ms: 60000

    log_level: info
    log_file: /dev/stdout
    log_format: console
```

**Pourquoi&#x20;**`DetectionOnly`**&#x20;?**

Cela permet de vérifier les détections avant d'activer le blocage. Nous passerons à `SecRuleEngine On` une fois les premiers tests et les faux positifs analysés.

Vérifie que le fichier est lisible par le service :

```bash
sudo chown root:coraza-spoa \
  /etc/coraza-spoa/coraza-spoa.yaml

sudo chmod 640 \
  /etc/coraza-spoa/coraza-spoa.yaml
```

### **7.5 Créer le service systemd**

```bash
sudo nano /etc/systemd/system/coraza-spoa.service
```

Contenu :

```ini
[Unit]
Description=Coraza WAF SPOA
After=network.target

[Service]
Type=simple
User=coraza-spoa
Group=coraza-spoa

ExecStart=/usr/local/bin/coraza-spoa \
  -config=/etc/coraza-spoa/coraza-spoa.yaml

Restart=on-failure
RestartSec=5

NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full
ProtectHome=true

[Install]
WantedBy=multi-user.target
```

Active le service :

```bash
sudo systemctl daemon-reload

sudo systemctl enable --now coraza-spoa

sudo systemctl status coraza-spoa
```

Contrôle le port :

```bash
sudo ss -lntp | grep 9000
```

Tu dois voir Coraza écouter sur `127.0.0.1:9000`, pas sur toutes les interfaces réseau.

Consulte les logs :

```bash
sudo journalctl -u coraza-spoa -f
```

## **8. Configurer HAProxy pour utiliser Coraza**

### **8.1 Créer le certificat TLS du reverse proxy**

Sur le serveur WAF :

```bash
sudo mkdir -p /etc/haproxy/certs
cd /etc/haproxy/certs
```

Génère un certificat de laboratoire :

```bash
sudo openssl req -x509 -nodes \
  -newkey rsa:3072 \
  -keyout lab.key \
  -out lab.crt \
  -days 365 \
  -subj "/CN=192.168.10.10" \
  -addext "subjectAltName=IP:192.168.10.10"
```

HAProxy utilise un fichier contenant le certificat et la clé privée :

```bash
sudo sh -c 'cat lab.crt lab.key > lab.pem'

sudo chmod 600 lab.pem
```

### **8.2 Configurer le fichier SPOE**

Crée :

```bash
sudo nano /etc/haproxy/coraza.cfg
```

Ajoute :

```ini
[coraza]

spoe-agent coraza-agent
    groups coraza-req
    option var-prefix coraza
    option set-on-error error
    timeout hello 2s
    timeout idle 2m
    timeout processing 500ms
    use-backend coraza-spoa
    log global

spoe-message coraza-req
    args app=var(txn.coraza.app) src-ip=src src-port=src_port dst-ip=dst dst-port=dst_port method=method path=path query=query version=req.ver headers=req.hdrs body=req.body exportRuleIDs=bool(false)

spoe-group coraza-req
    messages coraza-req
```

Ces paramètres reprennent la structure de l'exemple officiel Coraza SPOA.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



### **8.3 Configurer HAProxy**

Sauvegarde l'ancien fichier :

```bash
sudo cp /etc/haproxy/haproxy.cfg \
  /etc/haproxy/haproxy.cfg.backup
```

Édite :

```bash
sudo nano /etc/haproxy/haproxy.cfg
```

Configuration de départ :

```haproxy
global
    log /dev/log local0
    log /dev/log local1 notice
    maxconn 2048

defaults
    log global
    mode http
    option httplog
    option dontlognull

    timeout connect 10s
    timeout client 60s
    timeout server 60s

frontend https_front
    bind *:443 ssl crt /etc/haproxy/certs/lab.pem

    # Nom de l'application déclaré dans Coraza
    http-request set-var(txn.coraza.app) str(sample_app)

    # Transmission à Coraza
    filter spoe engine coraza config /etc/haproxy/coraza.cfg
    http-request send-spoe-group coraza coraza-req

    # Blocage des requêtes détectées
    http-request deny deny_status 403 hdr waf-block "request" \
        if { var(txn.coraza.action) -m str deny }

    # En cas d'erreur du connecteur
    http-request deny deny_status 500 \
        if { var(txn.coraza.error) -m int gt 0 }

    # En-têtes transmis à Tomcat
    http-request set-header X-Forwarded-Proto https
    http-request set-header X-Forwarded-Host 192.168.10.10

    default_backend tomcat_backend

backend tomcat_backend
    mode http
    option forwardfor

    # Certificat autosigné du serveur Tomcat :
    # verify none est uniquement destiné à ce laboratoire.
    server tomcat1 192.168.10.20:8443 ssl verify none

backend coraza-spoa
    mode tcp
    option spop-check
    server coraza1 127.0.0.1:9000 check
```

La chaîne de traitement reprend le mécanisme officiel : HAProxy transmet les requêtes à Coraza, puis applique la décision renvoyée par le WAF.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



### **8.4 Vérifier et redémarrer HAProxy**

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

Si le résultat indique que la configuration est valide :

```bash
sudo systemctl enable haproxy

sudo systemctl restart haproxy

sudo systemctl status haproxy
```

Contrôle les ports :

```bash
sudo ss -lntp | grep -E ':443|:9000'
```

## **9. Sécuriser le réseau entre les deux serveurs**

Nous devons empêcher les machines autres que le WAF d'accéder directement à Tomcat.

### **9.1 Sur le serveur applicatif**

Installe UFW :

```bash
sudo apt install -y ufw
```

Autorise SSH depuis ton réseau d'administration. Exemple :

```bash
sudo ufw allow from 192.168.10.0/24 to any port 22 proto tcp
```

Autorise le WAF à accéder au Tomcat HTTPS :

```bash
sudo ufw allow from 192.168.10.10 \
  to any port 8443 proto tcp
```

Active le pare-feu :

```bash
sudo ufw enable
sudo ufw status numbered
```

Ne crée aucune règle autorisant tout le réseau à accéder à 8443.

### **9.2 Sur le serveur WAF**

```bash
sudo apt install -y ufw

sudo ufw allow from 192.168.10.0/24 \
  to any port 22 proto tcp

sudo ufw allow from 192.168.10.0/24 \
  to any port 443 proto tcp

sudo ufw enable
sudo ufw status numbered
```

Adapte la règle SSH si ton poste d'administration se trouve sur un autre réseau.

### **9.3 Vérifier la communication**

Depuis le serveur WAF :

```bash
ping -c 4 192.168.10.20
```

Puis :

```bash
curl -k -I https://192.168.10.20:8443/
```

Tu dois obtenir une réponse HTTP de Tomcat ou de l'application.

Ensuite, depuis ton poste de test, ouvre :

```plaintext
https://192.168.10.10
```

Tu dois arriver sur Security Shepherd à travers HAProxy et Coraza.

Si tu n'arrives pas à accéder à l'application, vérifie les trois journaux :

```bash
# Serveur WAF
sudo journalctl -u haproxy -f

# Serveur WAF
sudo journalctl -u coraza-spoa -f

# Serveur applicatif
sudo tail -f /opt/tomcat/logs/catalina.out
```

## **10. Vérifier le fonctionnement de Coraza en mode détection**

À cette étape, Coraza est configuré en `DetectionOnly`.

Cela signifie que le WAF analyse les requêtes et journalise les détections, mais ne bloque pas encore les requêtes malveillantes.

Depuis ta machine de test, vérifie d'abord le fonctionnement normal :

```bash
curl -k -I https://192.168.10.10/
```

Tu dois obtenir une réponse HTTP de l'application ou une redirection vers sa page de connexion.

### **Tests SQL Injection**

```bash
curl -k -i \
'https://192.168.10.10/?id=1%27%20OR%20%271%27%3D%271'
```

### **Tests XSS**

```bash
curl -k -i \
'https://192.168.10.10/?q=%3Cscript%3Ealert(1)%3C%2Fscript%3E'
```

### **Tests Path Traversal**

```bash
curl -k -i \
'https://192.168.10.10/%2e%2e/%2e%2e/etc/passwd'
```

Ces requêtes servent à vérifier les mécanismes de détection. Elles ne doivent être envoyées qu'à ton laboratoire.

### **Observer les événements Coraza**

Sur le serveur WAF :

```bash
sudo journalctl -u coraza-spoa -f
```

Tu dois rechercher notamment :

- les requêtes détectées ;
- les identifiants des règles déclenchées ;
- les scores d'anomalie ;
- les éventuelles erreurs de traitement.

Le dépôt Coraza SPOA documente les variables de transaction disponibles dans HAProxy, notamment le statut WAF, le score d'anomalie et le nombre de règles déclenchées.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



## **11. Activer le blocage des attaques**

Une fois les premières observations réalisées, modifie le fichier :

```bash
sudo nano /etc/coraza-spoa/coraza-spoa.yaml
```

Remplace :

```plaintext
SecRuleEngine DetectionOnly
```

par :

```plaintext
SecRuleEngine On
```

Redémarre Coraza :

```bash
sudo systemctl restart coraza-spoa
sudo systemctl status coraza-spoa
```

Vérifie HAProxy :

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo systemctl status haproxy
```

Refais les trois tests précédents.

Résultat attendu

Si une requête déclenche une règle bloquante et atteint le seuil de détection CRS, HAProxy doit retourner :

```http
HTTP/1.1 403 Forbidden
```

Toutes les requêtes contenant un caractère suspect ne seront pas forcément bloquées : la décision dépend des règles CRS, du score d'anomalie et de la configuration.

## **12. Réaliser les tests avec OWASP ZAP**

[Zed Attack Proxy (Formerly OWASP ZAP): 7 Key Features & Tutorial | Radware](https://images.openai.com/static-rsc-4/stQy0yJma1Kh2rpllJ4L27owOBycfgYejMkrAd5eH1faA01WnbprROPp5g6OaON8giHmr1FbiY8ty8z_iFTLjUv-k5ZLLS2MQ5TXm-nHG27m6dI9hNSu4XhPMTrqkYsuWOQkqRp-dpgB4Z6q3kzt8nNyYNRyrmrcSN7TMgHscmk?purpose=inline)

**OWASP ZAP**

Scanner de sécurité web pour tester les vulnérabilités de l'application.

[Télécharger OWASP ZAP](https://www.zaproxy.org/download/?utm_source=chatgpt.com)

Sur ta machine de test :

1. Installe OWASP ZAP.
2. Ouvre ZAP.
3. Configure le navigateur pour passer par le proxy ZAP.
4. Accède à `https://192.168.10.10`.
5. Explore les pages de Security Shepherd.
6. Lance d'abord un scan passif.
7. Lance ensuite un scan actif uniquement sur cette application de laboratoire isolée.
8. Observe les alertes dans ZAP et les événements dans Coraza.

Attention à ne pas scanner le serveur de production, le réseau d'une entreprise ou des machines qui ne font pas partie de ton laboratoire.

## **13. Tableau de validation final**

Voici les résultats que tu devras mesurer pendant ton projet :

| Test                           | Mode détection          | Mode blocage                      |
| ------------------------------ | ----------------------- | --------------------------------- |
| Navigation normale             | Autorisée               | Autorisée                         |
| SQL Injection                  | Détection dans les logs | Blocage si seuil atteint          |
| XSS                            | Détection dans les logs | Blocage si seuil atteint          |
| Path Traversal                 | Détection dans les logs | Blocage si seuil atteint          |
| Requête HTTP normale           | Autorisée               | Autorisée                         |
| Faux positif sur l'application | À identifier            | À corriger avec une règle adaptée |

Pour ton rapport, conserve les résultats des deux modes. Cela te permettra de démontrer la différence entre la détection et la prévention.

## **14. Documentation officielle à conserver**

| Projet               | Documentation                                                                                                                 |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Coraza SPOA          | [Dépôt officiel et compilation](https://github.com/corazawaf/coraza-spoa/blob/main/README.md?utm_source=chatgpt.com)          |
| Coraza configuration | [Exemple YAML officiel](https://github.com/corazawaf/coraza-spoa/blob/main/example/coraza-spoa.yaml?utm_source=chatgpt.com)   |
| HAProxy SPOE         | [Exemple SPOE officiel](https://github.com/corazawaf/coraza-spoa/blob/main/example/haproxy/coraza.cfg?utm_source=chatgpt.com) |
| OWASP CRS            | [OWASP Core Rule Set](https://coreruleset.org/?utm_source=chatgpt.com)                                                        |
| Security Shepherd    | [Installation manuelle sur Tomcat](https://owasp.github.io/SecurityShepherd/manual-setup/?utm_source=chatgpt.com)             |
| Tomcat 11            | [Documentation Apache Tomcat](https://tomcat.apache.org/tomcat-11.0-doc/?utm_source=chatgpt.com)                              |

## **15. Les points à ne pas négliger**

- L'intégration Coraza SPOA/HAProxy est expérimentale : vérifie notamment que le WAF reçoit bien les requêtes, que les décisions sont appliquées et que les erreurs SPOA ne provoquent pas de comportement inattendu.
- La configuration proposée utilise un certificat autosigné et `verify none` entre HAProxy et Tomcat : c'est réservé au laboratoire.
- Ne laisse pas l'application vulnérable accessible depuis Internet.
- Conserve une copie des configurations avant chaque modification.
- Ne passe en mode blocage qu'après avoir analysé les faux positifs.
- Pour une mise en production, il faudra notamment mettre en place une validation TLS stricte, une gestion des mises à jour et une supervision.

**Mon conseil pour ton projet :** réalise d'abord l'installation et vérifie le parcours d'une requête normale. Ensuite, valide Coraza en mode détection, puis active le blocage. Cela donnera une démonstration claire de la valeur ajoutée du WAF.

## **16. Vérification avant de continuer**

Il y a un point important : je souhaite éviter que tu installes tous les composants avant de découvrir un problème de réseau ou de compatibilité.

Après les étapes 1 à 9, envoie-moi ces trois résultats :

**Sur le serveur WAF :**

```bash
go version
haproxy -vv
sudo systemctl status coraza-spoa --no-pager
```

**Sur le serveur applicatif :**

```bash
java -version
sudo systemctl status tomcat --no-pager
sudo ss -lntp | grep 8443
```

Avec ces résultats, je pourrai vérifier le socle technique et t'aider à corriger les éventuelles erreurs avant de passer aux campagnes de tests de sécurité.
