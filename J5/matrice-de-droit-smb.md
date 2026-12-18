# Matrice des droits SMB et NTFS — Sonagri

## Règle d'architecture appliquée
Conformément aux bonnes pratiques d'administration Windows Server, nous appliquons le principe **« Partage large, NTFS fin »** :
* **Permissions de partage (SMB)** : `Tout le monde` dispose du **Contrôle total** sur l'ensemble des partages cachés (`$`). Le filtrage réseau ne bloque aucun utilisateur autorisé.
* **Permissions système de fichiers (NTFS)** : L'héritage est rompu sur chaque répertoire sensible (`Qualite`, `Direction`, `Compta`, `Scripts`) et les autorisations sont attribuées uniquement aux groupes de sécurité Active Directory (`GS_*`). Le droit effectif retenu par Windows étant toujours le plus restrictif des deux, la sécurité repose entièrement sur les ACL NTFS.

---

## Tableau de synthèse et résultats des tests

| Partage SMB | Chemin local | Groupe AD autorisé | Droit NTFS appliqué | Permission SMB | Héritage NTFS | Testé le / Résultat |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Public$`** | `C:\Partages\Public` | `SONAGRI\Utilisateurs du domaine` | Lecture et exécution | Contrôle total (`Tout le monde`) | Rompu (Administrateurs + Système maintenus) | **[17/12/2026]** — Lecture OK pour tous les utilisateurs du domaine ; écriture bloquée. |
| **`Compta$`** | `C:\Partages\Compta` | `SONAGRI\GS_Comptabilite` | Modifier | Contrôle total (`Tout le monde`) | Rompu (Administrateurs + Système maintenus) | **[17/12/2026]** — Accès et écriture OK pour `m.ahouandjinou` ; accès refusé aux autres services. |
| **`Qualite$`** | `C:\Partages\Qualite` | `SONAGRI\GS_Qualite` | Modifier | Contrôle total (`Tout le monde`) | Rompu (Administrateurs + Système maintenus) | **[17/12/2026]** — Montage `Q:` et écriture OK pour `c.lawson` ; **Accès refusé** prouvé pour `m.ahouandjinou`. |
| **`Direction$`** | `C:\Partages\Direction` | `SONAGRI\GS_Direction` | Modifier | Contrôle total (`Tout le monde`) | Rompu (Administrateurs + Système maintenus) | **[17/12/2026]** — Accès et écriture OK pour `f.bio` ; accès refusé aux autres services. |
| **`Scripts$`** | `C:\Partages\Scripts` | `SONAGRI\GS_Informatique` + `Utilisateurs du domaine` | `GS_Informatique` : Modifier / Autres : Lecture | Contrôle total (`Tout le monde`) | Rompu (Administrateurs + Système maintenus) | **[17/12/2026]** — Modification OK pour `k.salifou` ; lecture seule pour les utilisateurs standards. |
