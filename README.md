# Proxmox VE: Enterprise Virtualization & Lifecycle Management

Dieses Projekt dokumentiert die Architektur-Optimierung, das Ressourcenmanagement und die Absicherung eines Proxmox Virtual Environments (VE). Die Implementierung fokussiert sich auf Storage-Effizienz, schnelles Provisioning und hostbasierte Sicherheit (Micro-Segmentation).

---------------------------------------

Phase 1: Disaster-Recovery- und Rollback-Strategie (Air-Gapped Backups & Snapshots)
Situation:
In der aktuellen IT-Infrastruktur laufen geschäftskritische virtuelle Maschinen (u.a. pfSense-Firewall, Wazuh-SIEM und ein ressourcenintensiver Trading-Bot) auf einem einzelnen Proxmox-Virtual-Environment-Host (Single-Node). Es fehlte ein sicheres, isoliertes Backup-System gegen Ransomware oder Hardwareausfälle sowie eine sichere Methode, um Systemaktualisierungen ohne Risiko eines Systembruchs durchzuführen.

Task:
Das Ziel war die Etablierung eines zweistufigen Sicherheitskonzepts:

Eine speichereffiziente Offline-Backup-Lösung (Air-Gapped) auf einem stark begrenzten externen USB-Speichermedium (60 GB).

Ein Standardverfahren (SOP) für gefahrlose System-Updates und Konfigurationsänderungen der VMs.

Action:

Offline-Backups: Das externe Speichermedium wurde mit dem Linux-Dateisystem ext4 formatiert und als Directory-Storage in Proxmox eingebunden. Die Backups wurden im "Snapshot"-Modus (Zero-Downtime Live-Backup) mit extrem effizienter ZSTD-Kompression konfiguriert. Um ein Überlaufen des Speichers zu verhindern, wurde eine strikte Retention-Policy (Keep Last = 1) implementiert, die alte Backups erst nach erfolgreicher Erstellung eines neuen löscht.

Rollback-Strategie (VM-Snapshots): Für den täglichen Betrieb wurde eine Richtlinie eingeführt: Vor jedem kritischen Eingriff (z.B. OS-Updates) wird ein Proxmox-Snapshot (inklusive RAM-State) erstellt. Dies ermöglicht bei Fehlern ein sofortiges Rollback. Um I/O-Engpässe und Speicherfragmentierung zu vermeiden, werden diese Snapshots unmittelbar nach erfolgreicher Validierung der Änderungen gelöscht.

Result:
Ein vollständiger und automatisierter Schutz der Infrastruktur wurde erreicht. Durch die ZSTD-Kompression werden beispielsweise 50 GB VM-Speicher auf weniger als 5 GB Archivgröße reduziert, wodurch der begrenzte USB-Speicher optimal genutzt wird. System-Updates können nun risikofrei durchgeführt werden, und im Falle eines Totalausfalls steht eine sofort einsatzbereite Offline-Kopie zur Verfügung.

** Proxmox Snapshot & Rollback-Strategie:**
![VM Snapshots](proxmox-snapshot.png)

---------------------------------------

Phase 2: Architektur-Optimierung und Lifecycle-Management
Situation:
Nach der Absicherung der Single-Node-Umgebung musste die Ressourcennutzung der virtuellen Maschinen (pfSense, Windows Server AD, Wazuh) optimiert werden. Zudem fehlte eine automatisierte Startsequenz nach einem Stromausfall. Gleichzeitig war es notwendig, ein fundiertes Verständnis für Enterprise-Features (AD-Integration, Clustering) für zukünftige Skalierungen aufzubauen.

Task:
Das Ziel war die Implementierung von Best Practices im Ressourcenmanagement (VirtIO, RAM-Ballooning) und die Einrichtung einer strikten, abhängigkeitsbasierten Boot-Reihenfolge (SOP). Darüber hinaus sollten theoretische Konzepte für High Availability (HA) und zentralisiertes Identity Management (Active Directory Realms) erarbeitet werden.

Action:

Ressourcen-Optimierung: Für alle Windows-basierten VMs wurden paravirtualisierte VirtIO-Treiber implementiert, um den I/O-Overhead zu minimieren und die Festplatten- sowie Netzwerkleistung zu maximieren. Zur dynamischen Arbeitsspeicherverwaltung wurde RAM-Ballooning aktiviert.

LXC-Strategie: Für leichtgewichtige Linux-Dienste wurde der Einsatz von Linux Containern (LXC) als ressourcenschonende Alternative zu vollwertigen KVM-VMs evaluiert.

Lifecycle-Management (Boot Order): Eine strikte Start-/Shutdown-Reihenfolge wurde konfiguriert:

pfSense-Firewall (Prio 1) mit 30 Sekunden Startup Delay für die Netzwerkinitialisierung.

Windows Server AD (Prio 2) mit 40 Sekunden Delay für die Bereitstellung von DHCP/DNS.

Restliche Dienste und Clients (Prio 3).

Enterprise-Konzepte: Die theoretische Integration von Proxmox in das Windows Active Directory (Realms) für Role-Based Access Control (RBAC) sowie die Mechanismen von Quorum, Clustering und Live-Migration wurden als Grundlage für Multi-Node-Umgebungen analysiert.

Result:
Die Proxmox-Infrastruktur startet nun vollautomatisiert und in der exakt richtigen Reihenfolge, wodurch ein manuelles Eingreifen nach Systemneustarts entfällt. Die Hardware-Ressourcen werden durch VirtIO und Ballooning hochgradig effizient genutzt. Das System ist konzeptionell vollständig auf Enterprise-Standards (HA, AD-SSO) vorbereitet.

---------------------------------------

Phase 3: Optimierung des VM-Provisionings durch Golden Images & Linked Clones
Situation:
Die manuelle Bereitstellung neuer virtueller Maschinen (Betriebssysteminstallation, Updates, Basiskonfiguration) ist extrem zeit- und ressourcenintensiv. Zudem führt jeder "Full Clone" oder jede Neuinstallation zu einer massiven Belegung des teuren local-lvm Speichers, was bei begrenzten Hardware-Ressourcen ineffizient ist.

Task:
Es musste ein standardisierter Bereitstellungsprozess (Provisioning-Workflow) implementiert werden, um neue Windows- und Linux-Systeme in Sekundenschnelle und mit minimalem Speicherbedarf (Storage Overhead) hochzufahren.

Action:

Erstellung von Golden Images: Für wiederkehrende Systeme (z.B. Windows 11, Ubuntu Server) wurden Basis-VMs erstellt, vollständig gepatcht und konfiguriert.

Template-Konvertierung: Diese sauberen Basis-Systeme wurden in unveränderliche Proxmox-Templates ("In Template umwandeln") umgewandelt.

Implementierung von Linked Clones: Anstelle von vollständigen Kopien (Full Clones) wird für die Bereitstellung neuer VMs der Modus "Verlinkter Klon" genutzt. Dies greift auf die Copy-on-Write (CoW) Technologie des zugrunde liegenden LVM-Thin Storages zurück.

Result:
Das Deployment einer neuen, voll funktionsfähigen virtuellen Maschine dauert nun weniger als 2 Sekunden. Da sich alle Linked Clones die Festplatten-Blöcke des Basis-Templates teilen und nur die Änderungen (Delta-Daten) auf den Datenträger geschrieben werden, wurde der Speicherbedarf für neue VMs von mehreren Gigabyte auf nahezu 0 Byte reduziert. Die Skalierbarkeit der Infrastruktur wurde dadurch drastisch erhöht.

---------------------------------------

Phase 4: Storage-Evaluierung (ZFS vs. LVM) & Micro-Segmentation (Zero Trust)
Situation:
Für den stabilen und sicheren Betrieb der Proxmox-Infrastruktur mussten zwei fundamentale Entscheidungen getroffen werden: Erstens die Auswahl des optimalen Dateisystems (Storage-Backend) für einen Single-Node-Server mit begrenzten RAM-Ressourcen. Zweitens die Absicherung der internen Netzwerkkommunikation, da eine klassische Perimeter-Firewall (pfSense) den Traffic zwischen VMs im selben VLAN (Lateral Movement) nicht kontrollieren kann.

Task:
Das Ziel war es, die Vor- und Nachteile von ZFS und LVM-Thin theoretisch und praktisch zu bewerten, um Speicherengpässe zu vermeiden. Gleichzeitig sollte eine Host-basierte Firewall-Strategie (Micro-Segmentation) auf Hypervisor-Ebene entventworfen werden, um das Management-Interface und isolierte Workloads nach dem "Default Deny"-Prinzip abzusichern.

Action:

Storage-Architektur: Nach detaillierter Evaluierung wurde LVM-Thin anstelle von ZFS als primärer lokaler Speicher gewählt. Während ZFS überlegene Features wie Self-Healing bietet, erfordert es erheblichen RAM-Overhead (ca. 1 GB RAM pro 1 TB Storage). LVM-Thin bietet hingegen die notwendige Copy-on-Write (CoW)-Funktionalität für schnelle Snapshots und Linked Clones, ohne den Arbeitsspeicher zu belasten, was es ideal für diese Hardware-Konstellation macht.

Sicherheitskonzept (Micro-Segmentation): Die integrierte Proxmox VE Firewall wurde auf Datacenter- und Node-Ebene aktiviert. Es wurde eine strikte "Default Deny"-Regel implementiert. Spezifische Inbound-Regeln (z.B. ACCEPT TCP Port 8006) wurden exklusiv für autorisierte Management-IPs konfiguriert. Diese dreistufige Architektur (Datacenter, Node, VM) verhindert effektiv, dass kompromittierte VMs andere Systeme im selben virtuellen Switch infizieren.

Result:
Die Infrastruktur verfügt nun über eine hochperformante, ressourcenschonende Storage-Basis, die perfekt auf die Hardware abgestimmt ist. Durch die Implementierung der Proxmox-Firewall wurde eine tiefgreifende "Defense-in-Depth"-Sicherheitsarchitektur etabliert, die Bedrohungen direkt am virtuellen Netzwerkadapter der jeweiligen VM blockiert und den Hypervisor vor unbefugtem Zugriff schützt.

** Server Performance & Ressourcenauslastung:**
![Proxmox Dashboard](proxmox-dashboard.png)
