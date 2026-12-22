# LOC CHANGER — avis de licence et attributions

**LOC CHANGER** — Created by Asko.

Copyright (C) 2026 Asko.

Ce programme est un logiciel libre : vous pouvez le redistribuer et/ou le modifier selon les
termes de la **GNU General Public License version 3**, telle que publiée par la Free Software
Foundation (voir le fichier `LICENSE`). Il est distribué dans l'espoir qu'il sera utile, mais
**sans aucune garantie**, sans même la garantie implicite de qualité marchande ou d'adéquation
à un usage particulier.

## Œuvre d'origine

LOC CHANGER est une œuvre dérivée de **GeoPort Desktop 2.3.3**
(<https://github.com/GeoPortApp/geoport-desktop>), par **davesc63 / GeoPortApp**, publiée sous
licence GPL-3.0. Le code source d'origine est conservé sans modification dans le dossier
`legacy/` de ce dépôt, avec sa licence et ses documents.

Principales modifications (détail dans `CHANGELOG.md`) : nouveau moteur de connexion pour
pymobiledevice3 11.x, serveur local sécurisé, interface entièrement refaite, identité visuelle
LOC CHANGER, suppression de la télémétrie, fenêtre native, empaquetage multiplateforme.

## Composants tiers

| Composant | Licence | Usage |
| --- | --- | --- |
| pymobiledevice3 | GPL-3.0 | communication avec iPhone / iPad |
| Flask, Werkzeug, Jinja2 | BSD-3-Clause | serveur local |
| pywebview | BSD-3-Clause | fenêtre native |
| requests | Apache-2.0 | requêtes réseau |
| pycountry | LGPL-2.1 | noms de pays |
| psutil | BSD-3-Clause | informations système |
| Leaflet 1.9.4 | BSD-2-Clause | carte |
| @tmcw/togeojson | BSD-2-Clause | lecture GPX / KML |
| Lucide | ISC | icônes |
| Inter, JetBrains Mono | SIL OFL 1.1 | polices |
| isideload (nab138), idevice (jkcoxson) | MIT | rubrique iPhone : `lc-ios-install.exe` (Apple ID, signature, installation USB) |

Les textes de licence des bibliothèques d'interface sont dans `locchanger/static/vendor/LICENSES/`.

## Données et services

- Fonds de carte : © contributeurs OpenStreetMap, Stadia Maps, Stamen Design, OpenMapTiles,
  Esri, CARTO, memomaps.de, OSM France / HOT (attributions affichées sur la carte).
- Recherche d'adresses : Nominatim (OpenStreetMap).
- Itinéraires : OSRM, serveurs de la FOSSGIS (routing.openstreetmap.de).
- Prix des carburants (Australie, désactivé par défaut) : projectzerothree.info.
- Localisation du pays au premier lancement (désactivable) : ip-api.com.

## Marques

« LOC CHANGER » et son logo sont propres à ce projet. iPhone, iPad et iOS sont des marques
d'Apple Inc. ; LOC CHANGER n'est ni affilié à Apple ni approuvé par Apple.
