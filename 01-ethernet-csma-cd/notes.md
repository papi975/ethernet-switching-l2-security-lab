# I — Mise en place et configuration d'un réseau Ethernet

* **Date :** 25 novembre 2026[cite: 1]
* **Lieu :** Université du Littoral Côte d'Opale[cite: 1]
* **Environnement :** Debian / Linux en mode console (`eno1`), concentrateurs 3Com SuperStack II[cite: 1, 2]

---

## 1. Topologie physique

* **Nombre de machines :** 16 machines au total dans la salle (dont 3 machines par segment dans la topologie type du TP)[cite: 1, 2]
* **Nombre de hubs :** 4 hubs[cite: 1, 2]
* **Ports utilisés :** 5 (dont ports d'accès PC et port *uplink* / interconnexion selon le câblage)[cite: 2]
* **Type de câbles :** câbles RJ45 droits (et/ou croisés selon interconnexion des hubs)[cite: 2]
* **Interconnexion :** raccordement des machines au hub du segment, puis chaînage des hubs entre segments[cite: 2]

**Photo / Schéma :**

<img width="494" height="371" alt="image" src="https://github.com/user-attachments/assets/5ed0bf1b-16af-4165-9bf3-252790d6df3e" />


---

## 2. Plan d'adressage

| Machine | Interface | IPv4 | Masque | MAC | Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- |
| PC15 | `eno1` | `192.168.1.15` | `/27` (`255.255.255.224`) | `f8:b1:56:a4:60:34` | `[192.168.1.31]` |
| PC14 | `eno1` | `192.168.1.14` | `/27` (`255.255.255.224`) | `[f8:b1:56:a4:60:59]`  | `[192.168.1.31]` |
| PC16 | `eno1` | `192.168.1.10` | `/27` (`255.255.255.224`) | `f8:b1:56:a4:62:5c` | `[192.168.1.31]` |


<img width="451" height="323" alt="image" src="https://github.com/user-attachments/assets/e2e2e8c8-d4bf-44a0-beef-6f36980952db" />


---

## 3. Configuration Ethernet

* **Speed :** `10Mb/s`
* **Duplex :** `Half`
* **Auto-negotiation :** `on`
* **Link detected :** `yes`
* **Modes supportés :** `10baseT/Half`, `10baseT/Full`, `100baseT/Half`, `100baseT/Full`, `1000baseT/Full`[cite: 4]

<img width="347" height="143" alt="image" src="https://github.com/user-attachments/assets/5260a9b7-c32f-4da8-9399-bfd24ddfb23f" />

<img width="306" height="267" alt="image" src="https://github.com/user-attachments/assets/677b218c-17bd-4f30-9940-f97c41958bdd" />



**Commandes exécutées :**

```bash
ethtool eno1
ifconfig eno1
