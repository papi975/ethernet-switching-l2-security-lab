# TP3 — Hiérarchie de switchs, Scapy et sécurité de couche 2

* **Date :** 25 novembre 2026[cite: 16]
* **Lieu :** Université du Littoral Côte d'Opale[cite: 16]
* **Environnement :** Debian GNU/Linux 13 (`tp-reseau-l3info`), interface `eno1`, Python 3 + `Scapy`[cite: 16, 19, 37]

---

## 1. Topologie hiérarchique et plan d'adressage (`/27`)

* **Réseau :** `192.168.1.192/27` (32 adresses au total : `.192` à `.223`, dont `.192` réseau, `.223` broadcast et 1 adresse réservée à la passerelle, soit 29 hôtes utilisables maximum — suffisant pour 16 machines)[cite: 17].
* **Domaine de diffusion :** un seul domaine de diffusion sur l'ensemble de la hiérarchie de switchs en l'absence de VLAN ou de routeur[cite: 17].
* **Configuration manuelle de l'hôte :**
  * `ip addr flush dev eno1`
  * `ip addr add 192.168.1.207/27 dev eno1`
  * `ip link set eno1 up`
  * MAC : `f8:b1:56:a4:60:34`, MTU : `1500`[cite: 37]

<img width="1087" height="641" alt="image" src="https://github.com/user-attachments/assets/9599ab77-0d8f-4679-bdeb-a7a6a9755fc5" />




---

## 2. Tests de connectivité et table ARP

* **Ping vers `192.168.1.202` (`IMG_1467.jpg`) :** 12 paquets transmis, 12 reçus, `0%` de perte, `rtt min/avg/max/mdev = 0.782/1.167/4.968/1.145 ms`[cite: 43].
* **Table ARP (`arp -n`) après ping (`IMG_1467.jpg`) :** entrées complètes pour `192.168.1.201` (`b8:ca:3a:bd:79:3c`), `192.168.1.202` (`b8:ca:3a:bd:7d:28`), `192.168.1.208` (`f8:b1:56:9f:1d:14`), `192.168.1.200` (`1c:bd:b9:d3:29:8f`), `192.168.1.198` (`f8:b1:56:c2:de:78`) et une entrée `(incomplete)` pour `192.168.1.206`[cite: 43].
* **Table ARP (`arp -n`) après scan ARP (`IMG_1472.jpg`) :** 13 hôtes résolus dans le cache ARP (`192.168.1.194`, `.196`, `.197`, `.198`, `.200`, `.201`, `.202`, `.203`, `.204`, `.205`, `.206`, `.208`, `.209`)[cite: 39].

<img width="1123" height="389" alt="image" src="https://github.com/user-attachments/assets/7cd1edb4-6a28-497a-bb76-2ca48b598214" />

<img width="1015" height="550" alt="image" src="https://github.com/user-attachments/assets/afe94e61-ff1c-4414-af0a-95244c43d79c" />
---

## 3. Manipulation de paquets avec Scapy

* **Fonctions clés (`tp3_2026.pdf`) :** `srp` pour envoyer/recevoir en couche 2 (ex. ARP), `sendp` pour envoyer une trame sans attendre de réponse, `sr` / `sr1` pour la couche 3[cite: 19, 25, 26].
* **Envoi d'une trame personnalisée (`monscript.py` — `IMG_1470.jpg`, `IMG_1469.jpg`) :** empilement `Ether(dst="f8:b1:56:a4:59:69") / IP(dst="192.168.1.206") / ICMP() / Raw(load="Bonjour, ceci est le message de Fall !")` envoyé via `sendp(paquet)` (`src = 192.168.1.207`, `dst = 192.168.1.206`, `type = echo-request`, `Sent 1 packets.`)[cite: 41, 42].

<img width="1017" height="765" alt="image" src="https://github.com/user-attachments/assets/ee88ada7-f133-43c3-9e62-2f2c88aba532" />

<img width="1092" height="667" alt="image" src="https://github.com/user-attachments/assets/46d36248-4c5f-42bf-a0c2-0fcf69ee0a8d" />

---

## 4. Scripts de découverte : ARP et scan de ports TCP

* **Découverte ARP (`scan_arp.py` — `IMG_1471.jpg`, `IMG_1472.jpg`) :** utilisation de `srp(..., timeout=2, verbose=0)` sur `192.168.1.192/27` ; dans la capture d'exécution, `dst` était ciblé sur `f8:b1:56:a4:59:69` (unicast au lieu de broadcast `ff:ff:ff:ff:ff:ff`), ce qui n'a retourné qu'une machine active (`192.168.1.206`)[cite: 25, 39, 40].
* **Scan de ports (`scan_ports.py` — `IMG_1474.jpg`, `IMG_1473.jpg`) :** test des ports `22`, `80` et `443` sur `192.168.1.206` ; résultat affiché : `ferme` sur les 3 ports[cite: 26, 36, 38].
* **Point d'attention technique relevé sur `scan_ports.py` :** le script envoie `flags = "SA"` (SYN-ACK) au lieu de `"S"` (SYN) pour le scan furtif, et traite `reponse is None` comme `ouvert` alors qu'une absence de réponse correspond plutôt à un port filtré ou une machine absente[cite: 26, 36].

> *[Coller ici `IMG_1471.jpg`, `IMG_1474.jpg` et `IMG_1473.jpg`]*[cite: 36, 38, 40]

<img width="1048" height="651" alt="image" src="https://github.com/user-attachments/assets/4d15bc5a-1dd6-47c8-938a-171d0b2170a3" />

<img width="1067" height="297" alt="image" src="https://github.com/user-attachments/assets/250208ee-8ef8-4acd-87f1-ef52ba7d23f1" />

<img width="1134" height="655" alt="image" src="https://github.com/user-attachments/assets/b79b5d7d-80a5-4f10-8117-17e3a6d24b3b" />

---

## 5. Sécurité de couche 2 (ARP spoofing — synthèse défensive)

Le protocole ARP n'authentifiant pas les réponses (`op=2`), une usurpation d'identité peut empoisonner les caches ARP des hôtes locaux et rediriger le trafic[cite: 27]. Côté défense / SOC, on surveille les changements d'association IP ↔ MAC dans les tables ARP, on limite les rafales de réponses ARP non sollicitées et on active **Dynamic ARP Inspection (DAI)** / **DHCP Snooping** sur les commutateurs managés[cite: 27].

---

## 6. Preuves disponibles

- [x] Configuration IP `/27` 
- [x] Tests `ping` et `arp -n` 
- [x] Script et sortie Scapy 
- [x] Scripts et sorties ARP / ports 
