# TP2 — Observation du protocole CSMA/CD et comparaison Hub vs Switch

* **Date :** 25 novembre 2026
* **Lieu :** Université du Littoral Côte d'Opale
* **Environnement :** Debian GNU/Linux 13 (`tp-reseau-l3info`, noyau `6.12.118+deb13-amd64`), interface `eno1`, switch **Extreme Networks Summit 200** (ports 1–24 RJ45), outils `netstat`, `ethtool`, `tshark`, `arp`, `udpmt`, `udptarget`

---

## 1. Théorie CSMA/CD, taille de trame et full-duplex

En Ethernet partagé (CSMA/CD), la taille minimale de trame (64 octets en-tête compris pour 1500 octets de données max) est liée au débit et au diamètre maximal du réseau : une station émettrice doit encore être en train d'émettre lorsqu'une collision provoquée à l'autre extrémité du segment revient jusqu'à elle afin de la détecter. En *full-duplex* sur un lien dédié, il n'y a plus de collisions possibles sur la liaison, cette contrainte de détection pendant l'émission disparaît donc.

---

## 2. Observation pratique de CSMA/CD et mesures `udpmt` / `udptarget`

### Commandes observées sur les captures
* `netstat -i eno1 -c` (affichage continu de la table d'interfaces noyau, `MTU = 1500` sur `eno1` et `65536` sur `lo`, `RX-ERR = 0`, `TX-ERR = 0`).
* `ethtool -S eno1` (statistiques NIC détaillées : `rx_packets: 2466`, `tx_packets: 76`, `rx_bytes: 161168`, `tx_bytes: 7218`, `rx_broadcast: 2370`, `tx_broadcast: 2`, `tx_multicast: 13`, `collisions: 0`, `rx_errors: 0`, `tx_errors: 0`, `tx_aborted_errors: 0`, `tx_carrier_errors: 0`, `tx_fifo_errors: 0`).
* `udptarget -p 5000` : réception de `10 received packets`, `0 duplicated packets`, `0 lost packets`, `0 lost sequences`, `0 sequence errors`.
* `udpmt -V -s 128 -p 6000 -d 10 -n 10 192.168.1.14` : `Packet size = 128 bytes`, `burst size = 128 bytes`, `10 blocks of 128 bytes to (or from) 192.168.1.14 in 0.00099 seconds`, `Avg throughput = 10364 kbit/s` (`Nobufs = 0`).

### Relevés de trafic et tests

| Test / Outil | Paramètres / Cible | Résultat observé |
| :--- | :--- | :--- |
| `netstat -i eno1 -c` | Interface `eno1` | `MTU 1500`, `RX-OK` incrémentant (`2820` -> `2856`), `TX-OK` `13`, `0` erreurs (`RX-ERR`, `TX-ERR`, `RX-DRP`, `TX-DRP`) |
| `ethtool -S eno1` | Interface `eno1` | `collisions: 0`, `rx_errors: 0`, `tx_errors: 0`, `rx_broadcast: 2370` |
| `udptarget` | Port `5000` | `10` paquets reçus, `0` perdus, `0` dupliqués, `0` erreurs de séquence |
| `udpmt` | `-V -s 128 -p 6000 -d 10 -n 10 192.168.1.14` | `10` blocs de `128` octets en `0.00099 s`, débit moyen `10364 kbit/s`[cite: 12, 29] |


<img width="452" height="361" alt="image" src="https://github.com/user-attachments/assets/492495fe-615d-4e29-b5da-8e45b5cf28a3" />


<img width="401" height="286" alt="image" src="https://github.com/user-attachments/assets/1f3a1dd7-c7c0-4cfc-a59b-c0b9472efc8f" />


<img width="501" height="301" alt="image" src="https://github.com/user-attachments/assets/555a9064-ae27-4c3f-bbb9-d64b72765975" />

<img width="336" height="364" alt="image" src="https://github.com/user-attachments/assets/52f2e395-71eb-40c6-8320-6ab91ee3c616" />

---

## 3. Passage au commutateur (switch) et captures réseau

### Matériel et topologie
* Commutateur **Extreme Networks Summit 200** (ports 1–24 RJ45 avec indicateurs d'activité et 2 ports fibre à droite), avec 4 câbles raccordés sur la face avant (gris, vert, violet, vert)[cite: 13, 28].
* Un **domaine de collision** est isolé par port sur un switch (lien point à point), alors que le **domaine de diffusion (*broadcast*)** reste unique en l'absence de segmentation de niveau 3 / VLAN[cite: 7, 13, 17]. La commutation opère en couche 2 (MAC) de manière transparente pour l'adressage IP[cite: 13, 14].

### Observations `ping`, table ARP et `tshark -i eno1 -Y arp`
* **Vers `pc6` (`192.168.1.6`) :** `37` paquets transmis, `37` reçus, `0%` de perte, `rtt min/avg/max/mdev = 1.013/1.135/2.075/0.159 ms`[cite: 34].
* **Table ARP (`arp -n`) avant purge :** `192.168.1.6` (`f8:b1:56:c2:de:78`, `eno1`) et `192.168.1.13` (`f8:b1:56:a4:62:5c`, `eno1`), suivie de `arp -d 192.168.1.6`[cite: 34].
* **Vers `pc14` (`192.168.1.14`) :** `8` paquets transmis, `8` reçus, `0%` de perte, `rtt min/avg/max/mdev = 1.064/1.207/2.006/0.302 ms`[cite: 35].
* **Captures `tshark -i eno1 -Y arp` :** présence de nombreuses requêtes ARP en diffusion (`Broadcast`, `Who has 192.168.1.1? Tell ...` depuis `192.168.1.12`, `192.168.1.13`, `192.168.1.14`, `192.168.1.16`) ainsi que des échanges ARP `Who has 192.168.1.3? Tell 192.168.1.2` / `192.168.1.3 is at f8:b1:56:c2:74:f6` et `Who has 192.168.1.2? Tell 192.168.1.9` / `192.168.1.2 is at f8:b1:56:c2:74:a6`[cite: 34, 35].
* **Capture `tshark -x -Y 'icmp'` :** trames Ethernet IPv4 (`EtherType 0x0800`) échangées entre `192.168.1.8` (`b8:ca:3a:bd:79:3c`) et `192.168.1.9` (`1c:bd:b9:d3:29:8f`), incluant des requêtes (`type 0x08`, `code 0x00`) et réponses (`type 0x00`, `code 0x00`) ICMP[cite: 8, 9, 32].



<img width="478" height="344" alt="image" src="https://github.com/user-attachments/assets/13591781-2ec5-4bdf-b38f-c0b7acd30578" />


<img width="292" height="338" alt="image" src="https://github.com/user-attachments/assets/cc60b330-d6f2-4c69-93b5-3d76b76667c4" />

<img width="491" height="332" alt="image" src="https://github.com/user-attachments/assets/e2999488-78bb-41dc-a9bf-764a0c8a249c" />

<img width="402" height="353" alt="image" src="https://github.com/user-attachments/assets/a4d30fb1-b2f2-4ef5-ab8e-28a51542cd67" />

---

## 4. Analyse des performances (Hub vs Switch)

* **Seuil `1472` / `1473` octets :** `1472` octets correspond à la taille maximale de données UDP entrant dans un datagramme IPv4 de `1500` octets (MTU Ethernet standard moins `20` octets d'en-tête IP et `8` octets d'en-tête UDP) ; au-delà (`1473` octets et plus), la fragmentation IP intervient et modifie le comportement du flux[cite: 12, 15].

<svg viewBox="0 0 720 340" xmlns="http://www.w3.org/2000/svg" style="background:#0f172a;font-family:Arial,sans-serif">
  <text x="24" y="30" fill="#f8fafc" font-size="15" font-weight="bold">Débit estimé selon la taille UDP (Switch vs Hub — illustration)</text>
  <line x1="70" y1="280" x2="680" y2="280" stroke="#64748b" stroke-width="1.5" />
  <line x1="70" y1="60" x2="70" y2="280" stroke="#64748b" stroke-width="1.5" />
  <line x1="455" y1="60" x2="455" y2="280" stroke="#f59e0b" stroke-dasharray="5,4" stroke-width="1.2" />
  <text x="460" y="76" fill="#fbbf24" font-size="11">Seuil MTU 1472 -&gt; 1473</text>
  
  <polyline fill="none" stroke="#38bdf8" stroke-width="3" points="85,274 125,268 195,232 340,126 450,82 465,148 615,112 665,126" />
  
  <polyline fill="none" stroke="#f97316" stroke-width="3" points="85,276 125,272 195,252 340,196 450,186 465,216 615,222 665,232" />
  <text x="80" y="302" fill="#cbd5e1" font-size="11">10</text>
  <text x="120" y="302" fill="#cbd5e1" font-size="11">20</text>
  <text x="188" y="302" fill="#cbd5e1" font-size="11">100</text>
  <text x="330" y="302" fill="#cbd5e1" font-size="11">1000</text>
  <text x="425" y="302" fill="#fbbf24" font-size="11">1472</text>
  <text x="462" y="316" fill="#fbbf24" font-size="11">1473</text>
  <text x="605" y="302" fill="#cbd5e1" font-size="11">2800</text>
  <text x="655" y="302" fill="#cbd5e1" font-size="11">3000 (octets)</text>
  <text x="520" y="48" fill="#38bdf8" font-size="12">— Switch (est.)</text>
  <text x="612" y="48" fill="#f97316" font-size="12">— Hub (est.)</text>
</svg>

---

## 5. Synthèse Hub vs Switch

| Critère | Hub | Switch |
| :--- | :--- | :--- |
| **Couche OSI** | Couche 1 (répéteur multiport) | Couche 2 (commutateur) |
| **Domaine de collision** | Unique sur les segments reliés | Un par port |
| **Domaine de diffusion** | Unique | Unique (sans VLAN) |
| **Mode de transmission** | *Half-duplex* sur support partagé | *Full-duplex* possible par lien |
| **CSMA/CD** | Indispensable | Inutile sur liens *full-duplex* dédiés |
| **Débit & concurrence** | Partage du support, collisions et *backoff* | Commutation dédiée, meilleur débit agrégé[cite: 13, 15] |

Les commutateurs ont remplacé les hubs car ils segmentent les domaines de collision port par port, permettent le *full-duplex* sans collisions et offrent de meilleures performances et une meilleure fiabilité sur les réseaux locaux[cite: 13, 15].
