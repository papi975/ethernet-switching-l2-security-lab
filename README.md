# ethernet-switching-l2-security-lab
Projet Réseau &amp; Sécurité Couche 2 — Analyse Ethernet, Commutation et Détection ARP (Linux Debian, tshark, Scapy)
# Analyse Réseau Ethernet, Commutation et Sécurité de Couche 2

Projet pratique réalisé sous **Linux (Debian)** à partir d'expérimentations réseaux couvrant la couche physique (couche 1) et la couche liaison de données (couche 2), l'analyse de trafic (`tshark`, `Scapy`), l'évaluation de performances (`udpmt`/`udptarget`, `ethtool`, `netstat`) et l'étude des mécanismes d'usurpation ARP ainsi que de leur détection.

> **Cadre et éthique :** Toutes les manipulations réseau, captures et tests de protocoles ont été réalisés exclusivement sur un réseau local isolé dédié aux travaux pratiques, à des fins pédagogiques et d'analyse défensive.

---

## Objectifs du projet

* **Comprendre le fonctionnement bas niveau d'Ethernet :** configuration des interfaces réseau sous Linux, structure des trames, domaines de collision, domaines de diffusion (*broadcast*) et mécanisme d'accès partagé **CSMA/CD** (*Binary Exponential Backoff*).
* **Comparer concentrateurs (hubs) et commutateurs (switchs) :** observer l'impact matériel et topologique sur les collisions, le mode *full-duplex*, le *MAC learning* / *flooding*, la latence et le débit (incluant l'effet de la taille des paquets et de la MTU)[cite: 10, 13, 15].
* **Analyser les protocoles et les risques de couche 2 :** inspecter les échanges ARP, ICMP et TCP, comprendre la logique de découverte d'hôtes/ports et étudier l'ARP spoofing sous l'angle de la **détection d'anomalies** et de la **protection réseau**[cite: 16, 25, 26, 27].

---

## Architecture du dépôt

```text
.
├── README.md
├── 01-ethernet-csma-cd/
│   ├── notes.md
│   └── captures/
├── 02-hub-vs-switch-performance/
│   ├── notes.md
│   ├── mesures-debit.csv
│   └── graphiques/
├── 03-l2-packet-analysis-and-defense/
│   ├── notes.md
│   └── detection-et-remediation.md
└── schemas/
