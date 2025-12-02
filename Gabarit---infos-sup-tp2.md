## Plan du Laboratoire de Réseautique et Sécurité

Ce laboratoire consiste à configurer un environnement réseau virtualisé (LAN, WAN, DMZ) et à appliquer des règles de sécurité (pare-feu) ainsi que des configurations avancées (VPN, surveillance).

---

### Étape 1 : Configuration Initiale des Machines Virtuelles

* **Machines Virtuelles (VMs) :**
    * **3 VMs Lubuntu** clonées en *linked clone*.
    * **Noms d'utilisateur :** Utiliser `[VOTRE NOM]-LAN`, `[VOTRE NOM]-DMZ`, `[VOTRE NOM]-WAN`.
* **Rôles des VMs :**
    1.  **LAN-client**
    2.  **WAN-client**
    3.  **DMZ-webserver**
* **Pré-requis sur DMZ-webserver :**
    * Installer **SSH** et **NGINX** (en NAT) avant la configuration réseau détaillée.
    * Le **Site Web** correspond à la page d'accueil par défaut de Nginx installée sur le serveur DMZ.

####  Configuration des Adresses IP Statiques (LAN/DMZ)

Pour les interfaces `ens33` des machines **LAN-client** et **DMZ-webserver** :

| Commande | Description |
| :--- | :--- |
| sudo nmcli connection modify "Wired connection 1" connection.id "ens33" | Changement du nom de la connection pour simplification |
| `sudo nmcli connection modify ens33 ipv4.addresses 172.16.x.x/24` | Assignation de l'adresse IP statique et du masque de sous-réseau. |
| `sudo nmcli connection modify ens33 ipv4.gateway 172.16.x.1` | Définition de la passerelle par défaut. |
| `sudo nmcli connection modify ens33 ipv4.dns "172.16.x.1, 8.8.8.8"` | Définition des serveurs DNS. |
| `sudo nmcli connection modify ens33 ipv4.method manual` | Passage en configuration manuelle (statique). |
| `sudo nmcli connection up ens33` | Activation de la nouvelle configuration. |

* **Vérification :**
    * `ip a show ens33` : Vérifier l'adresse IP.
    * `ip route` : Vérifier la passerelle.
* **Plan Complet :** La configuration finale doit utiliser **netplan**.

---

###  Grille de Correction

#### Partie 1 : Configuration et Connectivité du Pare-feu (/12 points)

| Critère | Description | Points |
| :--- | :--- | :--- |
| **Adresses Statiques** | Captures d'écran des fichiers de configuration **Netplan** des adresses statiques. | 2 |
| **Règles de Pare-feu** | Captures d'écran des règles de pare-feu pour **LAN**, **DMZ** et **WAN**. | 2 |
| **Connectivité LAN -> DMZ** | Captures d'écran montrant : **ping réussi**, **SSH réussi** du LAN vers le DMZ, et **site web Nginx accessible** depuis le LAN. | 3 |
| **Sécurité DMZ** | Captures d'écran montrant : **ping non-fonctionnel** (bloqué) du DMZ vers le LAN, et **Internet accessible** sur le DMZ (ex: ping vers 8.8.8.8 réussi). | 2 |
| **Accès WAN -> DMZ** | Capture d'écran montrant le **site web accessible** depuis le WAN (client externe). | 3 |

---

#### Partie 2 : Services Avancés (VPN/SSH) (/3 points)

| Critère | Description | Points |
| :--- | :--- | :--- |
| **OpenVPN CA** | Capture d'écran de l'autorité de certification (**CA**) avec l'utilisateur créé dans OpenVPN. | 1 |
| **Tunnel SSH** | Capture d'écran de la **connexion (tunnel) SSH** établie et fonctionnelle. | 2 |

---

#### Partie 3 : Surveillance et Filtrage de Contenu (/5 points)

| Critère | Description | Points |
| :--- | :--- | :--- |
| **Alerte Ping** | Capture d'écran d'une **alerte** déclenchée sur un événement de *ping* spécifique. | 2 |
| **Alertes Applicatives** | Capture d'écran des **alertes** pour les tentatives d'accès à **ChatGPT, Facebook, et Netflix**. | 1.5 |
| **Blocage Applicatif** | Capture d'écran montrant le **blocage effectif** des accès à **ChatGPT, Facebook, et Netflix**. | 1.5 |