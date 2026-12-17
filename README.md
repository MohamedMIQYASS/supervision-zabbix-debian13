# Déploiement d'une supervision Zabbix 7.4 sur Debian 13

> Documentation de TP BTS SIO – option SISR. Installation de Zabbix Server, configuration de Zabbix Agent 2 sur un serveur Web et test d'une alerte Apache2.

## Sommaire

- [1. Présentation](#1-présentation)
- [2. Architecture](#2-architecture)
- [3. Installation du serveur Zabbix](#3-installation-du-serveur-zabbix)
- [4. Base de données](#4-base-de-données)
- [5. Configuration de Zabbix Server](#5-configuration-de-zabbix-server)
- [6. Interface Web](#6-interface-web)
- [7. Préparation du serveur Web](#7-préparation-du-serveur-web)
- [8. Installation de Zabbix Agent 2](#8-installation-de-zabbix-agent-2)
- [9. Ajout de l'hôte](#9-ajout-de-lhôte)
- [10. Vérification et graphiques](#10-vérification-et-graphiques)
- [11. Supervision d'Apache2](#11-supervision-dapache2)
- [12. Simulation d'une alerte](#12-simulation-dune-alerte)
- [13. Dépannage](#13-dépannage)
- [14. Sécurité](#14-sécurité)
- [15. Ressources](#15-ressources)

## 1. Présentation

**Zabbix** est une solution open source de supervision permettant de suivre l'état et les performances de serveurs, équipements réseau, applications et services.

Objectifs du TP :
- installer Zabbix 7.4 sur Debian 13 ;
- configurer MariaDB ;
- superviser un serveur Web avec Zabbix Agent 2 ;
- suivre les ressources système ;
- détecter l'arrêt du service Apache2 grâce à un déclencheur (*trigger*).

## 2. Architecture

Le laboratoire comporte deux machines Debian 13 :

| Machine | Rôle | Adresse IP |
|---|---|---|
| `SRV-ZABBIX` | Serveur Zabbix et MariaDB | `192.168.10.40` |
| `SRV-WEB` | Apache2 et Zabbix Agent 2 | `192.168.10.20` |

Masque : `255.255.255.0` (`/24`). Les deux machines doivent communiquer sur le réseau.

### Vérifier la communication

Depuis `SRV-ZABBIX` :

```bash
ping 192.168.10.20
```

Depuis `SRV-WEB` :

```bash
ping 192.168.10.40
```

Dans le TP, l'interface réseau est `ens18`. Vérifier le nom réel avant toute modification :

```bash
ip -br address
```

Exemple de configuration statique avec `/etc/network/interfaces` (à adapter à la méthode réseau réellement utilisée) :

```ini
auto ens18
iface ens18 inet static
    address 192.168.10.40/24
```

Sur le serveur Web, utiliser `192.168.10.20/24` à la place. Une modification réseau incorrecte peut interrompre l'accès distant : vérifier la configuration existante avant de l'appliquer.

## 3. Installation du serveur Zabbix

Toutes les commandes de cette partie sont exécutées sur `SRV-ZABBIX` (`192.168.10.40`).

### 3.1 Mettre Debian à jour

```bash
apt update
apt upgrade -y
```

### 3.2 Ajouter le dépôt Zabbix 7.4 pour Debian 13

```bash
wget https://repo.zabbix.com/zabbix/7.4/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.4+debian13_all.deb
dpkg -i zabbix-release_latest_7.4+debian13_all.deb
apt update
```

### 3.3 Installer les composants

```bash
apt install zabbix-server-mysql zabbix-frontend-php \
zabbix-apache-conf zabbix-sql-scripts zabbix-agent \
mariadb-server -y
```

## 4. Base de données

### 4.1 Ouvrir MariaDB

```bash
mariadb
```

### 4.2 Créer la base et l'utilisateur

Dans MariaDB :

```sql
CREATE DATABASE zabbix
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_bin;

CREATE USER 'zabbix'@'localhost'
  IDENTIFIED BY 'MOT_DE_PASSE_FORT';

GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Remplacer `MOT_DE_PASSE_FORT` par un mot de passe unique et robuste.

### 4.3 Importer le schéma initial

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz \
| mariadb --default-character-set=utf8mb4 -uzabbix -p zabbix
```

Saisir le mot de passe SQL de l'utilisateur `zabbix` lorsque cela est demandé. L'import peut prendre quelques instants.

## 5. Configuration de Zabbix Server

Modifier le fichier :

```bash
nano /etc/zabbix/zabbix_server.conf
```

Renseigner les paramètres de connexion :

```ini
DBName=zabbix
DBUser=zabbix
DBPassword=MOT_DE_PASSE_FORT
```

Le mot de passe doit être identique à celui défini dans MariaDB.

Activer et démarrer les services :

```bash
systemctl enable zabbix-server zabbix-agent apache2 mariadb
systemctl restart mariadb
systemctl restart zabbix-server
systemctl restart zabbix-agent
systemctl restart apache2
```

Vérifier le serveur :

```bash
systemctl status zabbix-server
```

Le service doit être `active (running)`. En cas de problème :

```bash
journalctl -u zabbix-server -n 50 --no-pager
```

## 6. Interface Web

Depuis un poste client, ouvrir :

```text
http://192.168.10.40/zabbix
```

Suivre l'assistant d'installation :

1. Choisir la langue.
2. Vérifier les prérequis PHP.
3. Configurer la base :
   - type : MySQL ;
   - hôte : `localhost` ;
   - port : valeur par défaut ;
   - base : `zabbix` ;
   - utilisateur : `zabbix` ;
   - mot de passe : celui défini précédemment.
4. Vérifier le résumé et terminer l'installation.
5. Se connecter avec les identifiants initiaux indiqués par la documentation de la version installée.
6. Modifier immédiatement le mot de passe par défaut.

## 7. Préparation du serveur Web

Les étapes suivantes sont réalisées sur `SRV-WEB` (`192.168.10.20`).

### 7.1 Définir le nom de la machine

```bash
hostnamectl set-hostname SRV-WEB
hostnamectl
```

### 7.2 Vérifier l'adresse IP

```bash
ip -br address
```

Le serveur doit utiliser `192.168.10.20/24`.

### 7.3 Installer Apache2

```bash
apt update
apt install apache2 -y
systemctl enable --now apache2
systemctl status apache2
```

Tester depuis un navigateur :

```text
http://192.168.10.20
```

La page par défaut d'Apache doit être accessible.

## 8. Installation de Zabbix Agent 2

### 8.1 Ajouter le dépôt Zabbix

Sur `SRV-WEB`, ajouter le dépôt Zabbix 7.4 pour Debian 13 :

```bash
wget https://repo.zabbix.com/zabbix/7.4/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.4+debian13_all.deb
dpkg -i zabbix-release_latest_7.4+debian13_all.deb
apt update
```

### 8.2 Installer l'agent

```bash
apt install zabbix-agent2 -y
zabbix_agent2 -V
```

### 8.3 Configurer l'agent

Modifier :

```bash
nano /etc/zabbix/zabbix_agent2.conf
```

Renseigner :

```ini
Server=192.168.10.40
ServerActive=192.168.10.40
Hostname=SRV-WEB
```

| Paramètre | Rôle |
|---|---|
| `Server` | Serveur autorisé à interroger l'agent |
| `ServerActive` | Serveur utilisé pour les contrôles actifs |
| `Hostname` | Nom de l'hôte déclaré dans Zabbix |

Le nom `SRV-WEB` doit correspondre exactement à celui utilisé dans l'interface Zabbix.

Activer et redémarrer l'agent :

```bash
systemctl enable --now zabbix-agent2
systemctl restart zabbix-agent2
systemctl status zabbix-agent2
```

## 9. Ajout de l'hôte dans Zabbix

Dans l'interface Web du serveur Zabbix, ajouter un hôte avec les paramètres suivants :

| Champ | Valeur |
|---|---|
| Nom de l'hôte | `SRV-WEB` |
| Nom visible | `SRV-WEB` |
| Groupe | `Linux servers` |
| Interface | Agent |
| Adresse IP | `192.168.10.20` |
| Port | `10050` |

Associer le modèle **Linux by Zabbix agent**, puis enregistrer.

Les intitulés des menus peuvent varier selon la langue et la version de l'interface.

## 10. Vérification et graphiques

### 10.1 Tester l'agent depuis le serveur Zabbix

Installer l'outil si nécessaire :

```bash
apt install zabbix-get -y
```

Tester la communication :

```bash
zabbix_get -s 192.168.10.20 -p 10050 -k agent.ping
```

Résultat attendu :

```text
1
```

### 10.2 Consulter les données

Dans l'interface Zabbix, vérifier que l'hôte `SRV-WEB` est disponible et que les dernières données sont collectées.

Le modèle Linux permet notamment de suivre :
- l'utilisation du processeur ;
- la mémoire ;
- l'espace disque ;
- le trafic réseau.

Les graphiques permettent d'observer l'évolution des ressources et de repérer des comportements inhabituels.

## 11. Supervision d'Apache2

### 11.1 Vérifier la clé de supervision

Depuis `SRV-ZABBIX`, interroger le nombre de processus Apache :

```bash
zabbix_get -s 192.168.10.20 -p 10050 -k proc.num[apache2]
```

Cette clé renvoie le nombre de processus correspondant à Apache2.

### 11.2 Créer un élément (item)

Dans l'interface Zabbix, créer un élément sur l'hôte `SRV-WEB` :

| Paramètre | Valeur |
|---|---|
| Nom | État du service Apache2 |
| Type | Zabbix agent |
| Clé | `proc.num[apache2]` |
| Type d'information | Numérique non signé |
| Intervalle de mise à jour | `1m` |

### 11.3 Créer un déclencheur (trigger)

Créer un déclencheur associé à `SRV-WEB` :

| Paramètre | Valeur |
|---|---|
| Nom | Apache2 n'est plus disponible |
| Sévérité | Haute |
| Expression | `last(/SRV-WEB/proc.num[apache2])=0` |

Lorsque la dernière valeur collectée est égale à zéro, Zabbix signale un problème.

> Cette méthode vérifie la présence de processus Apache2. Elle ne constitue pas un test HTTP complet : un serveur peut avoir des processus actifs tout en servant une page inaccessible.

## 12. Simulation d'une alerte

### 12.1 Arrêter Apache2

Sur `SRV-WEB` :

```bash
systemctl stop apache2
systemctl status apache2
```

### 12.2 Observer l'événement

Attendre le prochain cycle de collecte, puis consulter la rubrique des problèmes dans Zabbix. Si la clé `proc.num[apache2]` renvoie zéro, le déclencheur doit passer à l'état problème.

### 12.3 Rétablir le service

```bash
systemctl start apache2
systemctl status apache2
```

Après la prochaine collecte, Zabbix doit constater le retour des processus Apache2 et résoudre l'événement si la configuration de récupération le permet.

## 13. Dépannage

### Zabbix Server ne démarre pas

```bash
journalctl -u zabbix-server -n 100 --no-pager
```

Vérifier les paramètres `DBName`, `DBUser`, `DBPassword` et l'état de MariaDB.

### L'interface Web ne s'affiche pas

```bash
systemctl status apache2
tail -n 50 /var/log/apache2/error.log
```

Vérifier l'adresse utilisée et la connectivité réseau.

### L'agent est indisponible

Sur le serveur Web :

```bash
systemctl status zabbix-agent2
journalctl -u zabbix-agent2 -n 50 --no-pager
```

Vérifier `Server`, `ServerActive`, `Hostname`, ainsi que l'accès au port TCP `10050` depuis le serveur Zabbix.

### Le test `zabbix_get` échoue

Contrôler que :
- l'agent est démarré ;
- l'adresse du serveur Zabbix figure dans `Server` ;
- le port TCP `10050` est accessible ;
- le nom de l'hôte correspond à la configuration ;
- les deux machines communiquent.

### L'alerte Apache2 ne se déclenche pas

Vérifier que l'élément collecte des valeurs, que la clé et le nom d'hôte du déclencheur sont corrects, et que le délai de collecte est écoulé.

## 14. Sécurité

- Ne jamais publier les mots de passe SQL ou les identifiants d'administration.
- Utiliser des mots de passe uniques et robustes.
- Restreindre les ports de supervision aux machines autorisées.
- Ne pas exposer l'interface Zabbix directement sur Internet sans protections adaptées.
- Utiliser HTTPS pour l'interface Web.
- Mettre à jour Debian, Zabbix, Apache et MariaDB.
- Sauvegarder la base de données et tester les restaurations.
- Utiliser des données fictives dans les captures publiées sur GitHub.

## 15. Ressources

- [Site officiel Zabbix](https://www.zabbix.com/)
- [Documentation Zabbix 7.4](https://www.zabbix.com/documentation/7.4/)
- [Téléchargements Zabbix](https://www.zabbix.com/download)
- [Dépôt GitHub Zabbix](https://github.com/zabbix/zabbix)
- [Documentation Debian](https://www.debian.org/doc/)
- [Documentation Apache](https://httpd.apache.org/docs/)
- [Documentation MariaDB](https://mariadb.com/kb/en/documentation/)

---

## Informations sur le TP

- **Formation :** BTS SIO – option SISR
- **Sujet :** Déploiement d'une solution de supervision avec Zabbix
- **Système :** Debian 13
- **Version Zabbix :** 7.4
- **Base de données :** MariaDB
- **Serveur supervisé :** Debian 13 / Apache2
- **Auteurs du TP d'origine :** Mohamed MIQYASS / Aymen AMALAL
- **Date :** À compléter

## Captures d'écran

Ajouter les captures dans un dossier `images/`, par exemple :

```text
images/
├── 01-installation-zabbix.png
├── 02-creation-base-donnees.png
├── 03-configuration-zabbix.png
├── 04-interface-web.png
├── 05-configuration-agent.png
├── 06-ajout-hote.png
├── 07-graphiques-supervision.png
└── 08-alerte-arret-apache.png
```

Pour afficher une capture :

```markdown
![Graphiques de supervision Zabbix](images/07-graphiques-supervision.png)
```
