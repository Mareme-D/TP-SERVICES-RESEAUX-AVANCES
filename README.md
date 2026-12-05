```markdown
<div align="center">

  <h1>SERVICES RÉSEAUX AVANCÉS</h1>

  <p><strong>Travaux pratiques et comptes rendus</strong></p>

  <p>
    <strong>Yaye Mareme DIOP</strong><br>
    Licence 3 — Génie Logiciel et Systèmes d'Information (GLSI)
  </p>

  <p>
    École Supérieure Polytechnique (ESP)<br>
    Université Cheikh Anta Diop de Dakar (UCAD)<br>
    Année universitaire 2026–2027
  </p>

  <img src="https://img.shields.io/badge/Module-Services%20Réseaux%20Avancés-800020?style=flat-square" alt="Module">
  <img src="https://img.shields.io/badge/Niveau-Licence%203-800020?style=flat-square" alt="Niveau">
  <img src="https://img.shields.io/badge/Debian-12-800020?style=flat-square&logo=debian&logoColor=white" alt="Debian 12">
  <img src="https://img.shields.io/badge/Windows-11%20Pro-800020?style=flat-square&logo=windows&logoColor=white" alt="Windows 11 Pro">

  <br><br>
  <em>✿ Documentation, configuration et expérimentation des services réseau.</em>

</div>

---

## Sommaire

- [Présentation](#présentation)
- [Travaux pratiques](#travaux-pratiques)
- [Environnement technique](#environnement-technique)
- [Contenu du dépôt](#contenu-du-dépôt)
- [Objectifs pédagogiques](#objectifs-pédagogiques)
- [Utilisation](#utilisation)

---

## Présentation

Ce dépôt regroupe trois travaux pratiques réalisés dans le cadre du module **Services Réseaux Avancés**, en Licence 3 Génie Logiciel et Systèmes d'Information à l'École Supérieure Polytechnique de Dakar.

Les travaux ont été réalisés sous l'encadrement de **M. Keba GUEYE**.

Chaque TP présente les manipulations effectuées, les configurations mises en place, les tests réalisés ainsi que les résultats obtenus, accompagnés d'un compte rendu au format PDF.

---

## Travaux pratiques

| N° | Thème | Technologies | Compte rendu |
|:--:|-------|--------------|:------------:|
| 01 | Accès distant à un bureau Linux | TigerVNC, noVNC, Websockify, SSH | [Consulter le PDF](./Rapport_TP_VNC_et_noVNC.pdf) |
| 02 | Accès distant Windows et Linux | RDP, Remmina, FreeRDP, VRDP | [Consulter le PDF](./Rapport_TP_RDP.pdf) |
| 03 | Accès distant sécurisé avec SSH | OpenSSH, clés RSA, tunnels SSH | [Consulter le PDF](./Rapport_TP_SSH.pdf) |

### TP 01 — Configuration et utilisation de VNC et noVNC

Mise en place d'un accès distant à un environnement graphique Linux (XFCE) avec TigerVNC, puis depuis un navigateur Web grâce à noVNC. Le travail aborde également la sécurisation des connexions par tunnel SSH.

### TP 02 — Configuration et utilisation de RDP

Configuration du protocole Remote Desktop Protocol (RDP) pour accéder à distance à des environnements Windows et Linux : Bureau à distance Windows, clients Remmina et FreeRDP, ainsi que le serveur VRDP de VirtualBox.

### TP 03 — Configuration et utilisation de SSH

Mise en place et utilisation du protocole SSH pour l'administration à distance sécurisée des systèmes, l'authentification par clés RSA et la création de tunnels SSH.

**Travail réalisé en binôme avec Marie GUEYE.**

---

## Environnement technique

| Catégorie | Technologies |
|-----------|--------------|
| Systèmes d'exploitation | Debian 12, Windows 11 Pro |
| Virtualisation | Oracle VirtualBox |
| Accès distant | VNC, noVNC, RDP |
| Administration réseau | SSH, OpenSSH |
| Clients et outils | Remmina, FreeRDP, TigerVNC Viewer, Websockify |

---

## Contenu du dépôt

```text
.
├── README.md
├── Rapport_TP_VNC_et_noVNC.pdf
├── Rapport_TP_RDP.pdf
└── Rapport_TP_SSH.pdf
```

---

## Objectifs pédagogiques

- Installer et configurer des services d'accès distant.
- Mettre en place des connexions entre différents systèmes d'exploitation.
- Comprendre le fonctionnement des protocoles d'accès distant.
- Effectuer des tests de connectivité et de fonctionnement.
- Identifier les difficultés rencontrées et proposer des solutions.
- Appliquer les bonnes pratiques relatives à la sécurité des connexions.

---

## Utilisation

Ce dépôt est partagé à des fins pédagogiques.

Toute réutilisation ou reproduction de son contenu doit mentionner son auteure et la source originale.

---

<div align="center">

  <p>✿ ───────────────────────────── ✿</p>

  <strong>© 2026–2027 — Yaye Mareme DIOP</strong>

  <p>
    Travaux réalisés dans le cadre du module<br>
    <strong>Services Réseaux Avancés</strong><br>
    sous l'encadrement de <strong>M. Keba GUEYE</strong>.
  </p>

  <em>École Supérieure Polytechnique — UCAD</em>

</div>
```

