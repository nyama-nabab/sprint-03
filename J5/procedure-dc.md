# Procédure d'installation et de promotion du Contrôleur de Domaine — Sonagri

## 1. Prérequis système et réseau
* **Serveur cible** : Machine virtuelle Windows Server 2022 (`SRV-DC-COT`), 4 Go de RAM minimum.
* **Nom de domaine Active Directory** : `sonagri.local` (Nom NetBIOS : `SONAGRI`).
* **Configuration IPv4 statique** :
  * Adresse IP : `192.168.10.10`
  * Masque de sous-réseau : `255.255.255.0` (`/24`)
  * Passerelle par défaut : `192.168.10.1`
  * Serveur DNS préféré : `127.0.0.1` (bouclage local — aucun DNS externe sur la carte réseau)

---

## 2. Étapes de déploiement

### Étape 1 : Configuration réseau et renommage
```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress "192.168.10.10" -PrefixLength 24 -DefaultGateway "192.168.10.1"
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "127.0.0.1"
Rename-Computer -NewName "SRV-DC-COT" -Restart
```
* **Point de contrôle** : Après redémarrage, arrêt de la VM et prise du snapshot VirtualBox **`avant-promotion`**.

### Étape 2 : Installation des rôles AD DS et DNS
```powershell
Install-WindowsFeature -Name AD-Domain-Services, DNS -IncludeManagementTools
```

### Étape 3 : Promotion en contrôleur de domaine (nouvelle forêt)
```powershell
Install-ADDSForest `
    -DomainName "sonagri.local" `
    -DomainNetbiosName "SONAGRI" `
    -InstallDns:$true `
    -Force
```
* Le serveur redémarre automatiquement après l'opération (durée : 10 à 15 minutes).

---

## 3. Vérifications post-promotion et point de sauvegarde
Après ouverture de session, exécution des contrôles d'intégrité :
```powershell
Get-ADDomain | Select-Object Name, DNSRoot, NetBIOSName
Get-Service NTDS, DNS, Netlogon | Format-Table Name, Status
dcdiag /q
```
* *Note : En cas d'alerte initiale `DFSREvent` au premier démarrage, purge du journal `DFS Replication` (`wevtutil cl "DFS Replication"`) et re-vérification avec `dcdiag /q` jusqu'à obtenir une sortie totalement vierge.*
* **Point de contrôle** : Prise de la capture `01-promotion-dc.png` et création du snapshot VirtualBox **`dc-fonctionnel`**.
