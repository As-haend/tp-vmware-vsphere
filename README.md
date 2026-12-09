# TP VMware vSphere : de l'ESXi au cluster

TP du module **Infrastructure VMware** (ESEO Angers, 5ᵉ année Cloud, Systèmes & Sécurité, septembre-octobre 2026).

[![Démo interactive](https://img.shields.io/badge/D%C3%A9mo_interactive-ouvrir-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://as-haend.github.io/tp-vmware-vsphere/)

Clique sur les composants et lance les scénarios animés.

## Architecture

![Architecture](docs/architecture.png)

## Objectif

Prendre en main la virtualisation VMware, de l'installation d'un hyperviseur jusqu'à un cluster partagé qui offre des niveaux de service à des clients.

## Ce que j'ai fait

- **ESXi** : installation et prise en main d'un nœud.
- **Réseau virtuel** : vSwitchs, groupes de ports (portgroups) en VLAN, NIC Teaming, trunk, puis automatisation de la configuration par SSH et Ansible.
- **vCenter** : notions de datacenter et de cluster.
- **vMotion** : migration à chaud d'une VM. Blocage corrigé : un lecteur CD encore connecté.
- **Sur un cluster de 4 ESXi** (projet de groupe), ma partie :
  - les **niveaux de service** : 4 resource pools ;
  - un **client simulé (SDIS)** : 4 portgroups VLAN et 4 VM, une par niveau.

## Les niveaux de service (mémoire)

| Pool | Réservation | Limite | Parts |
|---|---|---|---|
| Titanium | 1024 Mo | illimitée | personnalisées (au-dessus de Gold) |
| Gold | 512 Mo | illimitée | hautes |
| Silver | 256 Mo | 1126 Mo | normales |
| Bronze | 0 Mo | 563 Mo | basses |

## Les réseaux du client SDIS

| Portgroup | VLAN | Usage |
|---|---|---|
| AdminDMZ | 110 | administration |
| FrontEnd | 210 | accès utilisateurs (les 4 VM de test) |
| BackEnd | 310 | back-end |
| Backup | 410 | sauvegarde |

## Ce que j'ai appris

- Réservation, limite et parts : comment un hyperviseur partage la mémoire quand elle manque.
- Isoler les usages d'un client avec des VLAN.
- Préparer une VM pour vMotion (aucun périphérique local connecté).
