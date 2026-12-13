# Gestion LS — démo

Démonstration d’un site de gestion des clients LS (liaisons spécialisées P/P et Internet), raccordés à des centres de distribution (ONU) équipés de switchs 48 ports.

**Toutes les données sont fictives.** Les commandes envoyées aux switchs (SSH, SNMP) sont simulées dans le navigateur.

## Se connecter

| Compte | Mot de passe | Droits |
|---|---|---|
| `admin` | `admin` | Tous les droits |
| `tech` | `tech` | Lecture seule |

Les boutons « Entrer en admin » et « Entrer en technicien » de la page de connexion permettent aussi d’entrer directement.

## Fonctions

- **Tableau de bord :** clients actifs, débits, occupation des switchs, alertes et file d’attente.
- **Clients :** ajout, modification, déplacement, résiliation qui éteint le port du switch, réactivation, import et export CSV.
- **Topologie :** schéma Serveur → ONU → Switchs → ports.
- **Switchs :** façade 48 ports, détail et historique de chaque port.
- **Équipements :** gestion des ONU et des switchs (Cisco, Huawei, Aruba), tests de connexion, sauvegardes de configuration.
- **Pannes :** historique, disponibilité, diagnostic (ping, SSH, SNMP) et clients touchés.
- **Journal :** toutes les actions, avec le nom de l’utilisateur.
- **Administration :** utilisateurs et paramètres, dont la simulation d’une panne de switch.
- **Recherche globale** (Ctrl+K) et **thème clair ou sombre**.

## Lancer la démo

Ouvrez simplement `index.html` dans un navigateur. Il n’y a rien à installer.

Les données modifiées sont gardées dans le navigateur de chaque visiteur. Le bouton « Réinitialiser la démo », dans Administration, remet les données de départ.
