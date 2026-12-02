# HB_board — demi-pont OWNVERTER V1.1.1

Cette carte porte un bras de demi-pont à deux MOSFET, sa commande de grille isolée, deux capteurs de température et une EEPROM dédiée. Le [schéma KiCad](KiCAD_files/InverterLeg.kicad_sch) et le [PCB](KiCAD_files/InverterLeg.kicad_pcb) définissent les connexions électriques et mécaniques. Les dessins ci-dessous sont des vues de compréhension ; ils ne remplacent pas le schéma pour le câblage.

## Fonctionnement

![Vue fonctionnelle du demi-pont](docs/diagrams/operation.svg)

[Modifier ce dessin dans Draw.io](docs/diagrams/operation.drawio)

Les entrées `PWMH` et `PWML` du connecteur J831 commandent les deux voies du pilote de grille isolé U603 (`UCC21520DWR`). L'entrée `DIS` permet d'inhiber le pilote. R609, de 20 kΩ, règle son temps mort interne ; la [fiche UCC21520 de TI](https://www.ti.com/lit/ds/symlink/ucc21520.pdf) donne environ 200 ns typiques pour cette résistance. Le temps mort et la forme des impulsions aux grilles restent à vérifier sur la carte assemblée.

Le MOSFET haut Q802 relie l'entrée de puissance J811 (`Vhigh`) au nœud commuté J817 (`SWN`). Le MOSFET bas Q801 relie `SWN` au retour de puissance J814 (`GND_LS`). **Les deux transistors ne doivent jamais conduire simultanément.** Le contrôle PWM doit gérer l'interverrouillage, l'état au démarrage et les défauts avant d'activer la puissance.

J825 apporte le `+12V_PGND` et le signal `EN` à l'alimentation isolée U704/T802. La chaîne U704/T802 puis U802 fournit l'alimentation de grille côté bas ; U707/T801 puis U801 fournit celle du côté haut. `EN` agit sur U704 et, par cette chaîne, sur la disponibilité des deux alimentations de grille. Le schéma indique que le VPS8701B est désactivé quand `EN` est relié à la masse. J804 raccorde le ventilateur, sa commande `FAN_ON` et son retour `SPEED`.

J827 apporte une alimentation et un bus I²C **référencés à PGND** pour les capteurs U815 (haut) et U811 (bas), ainsi que pour l'EEPROM U803. `PGND`, `PGND2`, `DGND`, `GND_LS`, `K_GNDLS` et `K_SWN` désignent des références différentes dans le schéma. Ne les ponter qu'après vérification du schéma et de l'installation complète.

## Connecteurs et points de mesure

| Connecteur | Fonction selon le schéma |
| --- | --- |
| J811 | Entrée de puissance `Vhigh` |
| J817 | Nœud commuté `SWN` |
| J814 | Retour de puissance bas `GND_LS` |
| J831 | Logique `+5V_DGND`, `DGND`, `PWMH` (broche 6, TP801), `PWML` (broche 7, TP802), `DIS` (broche 4, TP803) |
| J825 | `+12V_PGND` (broches 1–2), `FAN_ON` (3), `SPEED` (4), `PGND2` (5–7), `EN` (8, TP805) |
| J804 | Ventilateur : `+12V_PGND` (1), `FAN_ON` (2), `SPEED` (3) |
| J827 | Alimentation, adressage, alertes et I²C des capteurs et de l'EEPROM ; détail ci-dessous |

TP815 = `SDA_PWR`, TP816 = `SCL_PWR`, TP819 = `PGND`. TP819 **n'est pas** le retour de puissance `GND_LS`.

## Températures et EEPROM

![Bus I²C et brochage de J827](docs/diagrams/i2c.svg)

[Modifier le dessin I²C dans Draw.io](docs/diagrams/i2c.drawio)

| J827 | Signal | Élément associé |
| ---: | --- | --- |
| 1 | `+5V_PGND` | Alimentation U803, U811, U815 |
| 2 | `PGND` | Référence I²C, TP819 |
| 3 | `ADDR_LS` | Strap d'adresse U811, TP821 |
| 4 | `ADDR_HS` | Strap d'adresse U815, TP822 |
| 5 | `ALERT_HS` | Alerte U815, TP818 |
| 6 | `ALERT_LS` | Alerte U811, TP817 |
| 7 | `SCL_PWR` | Horloge I²C, TP816 |
| 8 | `SDA_PWR` | Données I²C, TP815 |

Sur la PEBB actuelle, `ADDR_HS = 0` et `ADDR_LS = 1` donnent les adresses I²C **0x40** pour U815 et **0x41** pour U811 ; U803 répond à **0x50**. Les trois cartes HB de la PEBB utilisent les mêmes adresses sur des branches distinctes du multiplexeur : MCU I²C1 → U805 `0x70` canal 4 → U804 (isolateur) → U814 `0x71` canaux 2, 3 ou 4. La commande de diagnostic du banc est `hbdiag`. Les mémoires internes des T117B ne portent aucune donnée applicative.

### Carte mémoire de l'EEPROM U803

![Carte mémoire de l'EEPROM HB](docs/diagrams/eeprom-map.svg)

[Modifier la carte mémoire dans Draw.io](docs/diagrams/eeprom-map.drawio)

La 24C02S possède 256 octets et des pages d'écriture de 16 octets. L'octet `0x00` vaut **1** pour cette version du format ; `0xFF` indique une EEPROM vierge.

| Offset | Longueur | Contenu |
| --- | ---: | --- |
| `0x00` | 1 | Version du format (`1`) |
| `0x01`–`0x03` | 3 | Heures de fonctionnement, entier non signé 24 bits, little-endian |
| `0x04`–`0x06` | 3 | Tension maximale et courant maximal, deux codes bruts de 12 bits |
| `0x07` | 1 | Drapeaux : bit 0 défaut, bit 1 avertissement |
| `0x08`–`0x0F` | 8 | Non alloué |
| `0x10`–`0x1C` | 13 | Numéro de série, ASCII imprimable, sans caractère NUL |
| `0x1D`–`0x1F` | 3 | Non alloué |
| `0x20`–`0x29` | 10 | Clé d'accès au panel, ASCII imprimable, sans caractère NUL |
| `0x2A`–`0xFF` | 214 | Non alloué |

Pour les trois octets `b4`, `b5`, `b6` : `Vmax = b4 | ((b5 & 0x0F) << 8)` et `Imax = (b5 >> 4) | (b6 << 4)`. Chaque code est compris entre 0 et 4095. La conversion en volts ou ampères dépend de la chaîne de mesure et n'est pas stockée dans l'EEPROM. La clé est stockée en clair : ne pas l'imprimer dans les journaux. Les octets non alloués doivent être conservés lors d'une mise à jour.

## Spécifications identifiables dans cette révision

| Élément | Valeur ou composant | Portée |
| --- | --- | --- |
| Révision du dessin | OWNVERTER V1.1.1 | Schéma et PCB du dépôt |
| Étage de puissance | 2 × AGM15T05LL, Q801/Q802 | Demi-pont à sortie `SWN` |
| Pilote de grille | UCC21520DWR, U603 | Deux voies isolées, entrée logique 5 V sur J831 |
| Résistance de temps mort | R609 = 20 kΩ | Environ 200 ns typiques selon la fiche du pilote |
| Alimentation primaire des grilles | `+12V_PGND` sur J825 | Chaînes isolées haut et bas |
| Température | 2 × T117B, U815/U811 | I²C, adresses 0x40/0x41 avec les straps PEBB |
| EEPROM | 24C02S, U803 | 256 octets, I²C 0x50, pages de 16 octets |
| PCB | 4 couches cuivre | Contour nominal d'environ 29 × 73 mm dans Edge.Cuts |

Ces valeurs décrivent les composants et les connexions présents dans le projet KiCad. **La tension, le courant, la fréquence PWM et la température maximaux admissibles de la carte assemblée ne sont pas qualifiés ici.** Leur détermination demande notamment la vérification des composants, connecteurs, pistes, échauffements et formes d'onde réelles. Les plages d'une application de test ne constituent pas une spécification matérielle de la carte.

## Modifier les dessins

Les fichiers `docs/diagrams/*.drawio` sont les sources éditables, ouvrables dans [diagrams.net](https://app.diagrams.net/) ou l'application Draw.io. Les SVG du même dossier sont les rendus affichés dans ce README. Après une modification, exporter de nouveau chaque dessin en SVG, par exemple :

```sh
draw.io --export --format svg --output docs/diagrams/operation.svg docs/diagrams/operation.drawio
```

Vérifier ensuite que les libellés, adresses et connexions correspondent toujours au schéma KiCad. Les dessins I²C et EEPROM ont été repris des diagrammes éditables du wiki interne PEBB pour que ce dépôt dispose aussi de ses propres sources.
