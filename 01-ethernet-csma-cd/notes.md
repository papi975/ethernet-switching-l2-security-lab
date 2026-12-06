# 01 — Mise en place Ethernet, adressage IP, CSMA/CD et analyse de trames

Compte rendu technique et synthèse d'observation du **TP1** (*Mise en place et configuration d'un réseau Ethernet* — Debian en mode console, hubs 3Com SuperStack II, `ifconfig`, `ip`, `ethtool`, `ping`, `tshark`, `arp`)[cite: 1, 2, 3, 4, 5, 6, 7, 8, 9].

---

## Captures à réaliser et placer dans `captures/`

Pour documenter rigoureusement ce module sur GitHub, ajoutez les captures suivantes (ou sorties console enregistrées) dans `01-ethernet-csma-cd/captures/` :

1. `01-topologie-salle.png` : schéma de la topologie réelle (4 segments de 3 PCs reliés par câble RJ45 droit à un hub, puis hubs chaînés via port *uplink* ou câble croisé) avec nom d'hôte, adresse IP, adresse MAC et ports utilisés[cite: 1, 2].
2. `02-ifconfig-ethtool.png` : sortie de `ifconfig <iface>` (adresse IP, masque, broadcast, MAC `ether`, compteur `collisions`) et `ethtool <iface>` (modes supportés, vitesse, duplex)[cite: 4, 5].
3. `03-ping-intra-et-inter-segment.png` : tests `ping` vers une machine du même segment puis vers une machine d'un autre segment, ainsi que le contenu de `/etc/hosts` et `/etc/network/interfaces`[cite: 5, 6, 7].
4. `04-tshark-icmp-trames.png` : capture `tshark -x -Y 'icmp'` montrant l'envoi (*Echo request*) et la réponse (*Echo reply*).
5. `05-tshark-arp-requetes.png` : capture ARP (`tshark -Y arp`) après `arp -d` lors d'un `ping` inter-segments, montrant les requêtes ARP circulant sur l'ensemble de la salle.
6. `06-collisions-csma-cd.png` : statistiques `ifconfig <iface>` et `ethtool -S <iface>` avant et après trafic simultané sur un segment puis sur les 4 segments interconnectés[cite: 7, 8].

---

## Réponses et analyses techniques

### 1. Topologie réelle de la salle (Section 2)

* Schéma à fournir dans `captures/01-topologie-salle.png` représentant les **4 segments** de **3 machines** chacun raccordés à un hub (câble RJ45 droit), puis reliés en chaîne (`Segment 1 — Segment 2 — Segment 3 — Segment 4`) via port *uplink* (câble droit) ou câble croisé entre ports normaux[cite: 1, 2].
* Tableau récapitulatif à compléter avec vos valeurs relevées :

| Segment / Hub | Nom d'hôte (`/etc/hosts`) | Interface | Adresse IP | Adresse MAC (`ether`) | Port Hub / Lien inter-segments |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Segment 1 (Hub 1) | `[pc1-s1]` | `[enp...]` | `[192.168.1.11]` | `[xx:xx:xx:xx:xx:xx]` | Port normal `[1]` / Uplink vers Hub 2 |
| Segment 1 (Hub 1) | `[pc2-s1]` | `[enp...]` | `[192.168.1.12]` | `[xx:xx:xx:xx:xx:xx]` | Port normal `[2]` |
| Segment 1 (Hub 1) | `[pc3-s1]` | `[enp...]` | `[192.168.1.13]` | `[xx:xx:xx:xx:xx:xx]` | Port normal `[3]` |
| Segments 2 à 4 | `[...]` | `[...]` | `[192.168.1.21..43]` | `[...]` | Chaînage Hub 1–2–3–4 |

---

### 2. Rôle d'un hub vs switch et domaine de collision (Section 3)

* **Pourquoi un hub est un répéteur :** un hub opère en **couche 1 (physique)** ; il régénère le signal électrique reçu sur un port et le retransmet à l'identique sur tous les autres ports, sans lire l'en-tête Ethernet ni prendre de décision de routage/commutation[cite: 2, 13].
* **Un seul domaine de collision avec des hubs chaînés :** comme le signal est répété sur tous les ports de chaque hub interconnecté, toutes les machines reliées à cette chaîne partagent le même support physique : si deux émetteurs parlent en même temps, leurs signaux interfèrent sur l'ensemble de la chaîne[cite: 2, 13].
* **Rôle d'un switch :** un switch opère en **couche 2 (liaison de données)** ; il isole chaque port dans un domaine de collision distinct (lien point à point) et ne retransmet une trame *unicast* que vers le port associé à l'adresse MAC destination.

---

### 3. Plan d'adressage, configuration et interface (Section 4)

* **Plan d'adressage et masque :** sur une plage privée de type `192.168.x.0/24` (256 adresses, masque `255.255.255.0`), toutes les machines de la salle partagent le même préfixe réseau afin de communiquer au niveau IP sans routeur, par exemple `192.168.1.0/24` (avec adresses attribuées par segment, par ex. `.11–.13` sur le segment 1, `.21–.23` sur le segment 2, etc.)[cite: 3, 7].
* **Commandes de configuration manuelle :**
  ```bash
  ip a
  ifconfig [interface] [192.168.1.11] netmask 255.255.255.0 up
  ifconfig [interface]
