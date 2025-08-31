# 🏠 Home Lab - przykładowa topologia

Ten projekt przedstawia przykładową architekturę **home labu**
przygotowaną w formacie [draw.io](https://app.diagrams.net/).\
Schemat można edytować i rozwijać w zależności od potrzeb.

## 📂 Zawartość repozytorium

-   `home_lab.drawio` -- główny diagram topologii sieci i maszyn
    wirtualnych
-   `README.md` -- opis projektu

## 🔹 Struktura Home Lab

    🌐 Internet
       │
       ▼
    Router / pfSense
       │
       ▼
    Switch ──► Laptop / Desktop
       │
       ├──► Host fizyczny (Proxmox / ESXi)
       │       ├── VM1: pfSense (firewall)
       │       ├── VM2: Windows Server (AD, DNS, DHCP)
       │       ├── VM3: Linux Server (Docker, usługi)
       │       └── VM4: Kali Linux (testy bezpieczeństwa)
       │
       └──► NAS / Storage

## 🚀 Możliwe rozszerzenia

-   VLAN-y (segmentacja ruchu sieciowego)
-   Monitoring (Grafana + Prometheus)
-   Pi-hole jako DNS adblocker
-   Kubernetes / Docker Compose
-   CI/CD do nauki DevOps

## 📖 Instrukcja użycia

1.  Pobierz plik `home_lab.drawio`
2.  Otwórz go w [draw.io](https://app.diagrams.net/)
3.  Dostosuj układ i dodaj własne elementy
4.  Buduj i testuj swoje środowisko! 🚀
