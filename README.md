<p>
  ☕ <strong>Si cette carte vous est utile, vous pouvez soutenir le projet :</strong>
</p>

<div style="white-space: nowrap; line-height: 0;">
  <a
    href="https://www.buymeacoffee.com/Marlboro62"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://img.buymeacoffee.com/button-api/?text=Offrir%20un%20caf%C3%A9&emoji=%E2%98%95&slug=Marlboro62&button_colour=FF5F5F&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00"
    alt="Offrir un café sur Buy Me a Coffee"
    height="45"
    style="display: block; border: 0;"
  ></a>&nbsp;&nbsp;<a
    href="https://ko-fi.com/M4M2QL45X"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://storage.ko-fi.com/cdn/kofi6.png?v=6"
    alt="Soutenir le projet sur Ko-fi"
    height="45"
    style="display: block; border: 0;"
  ></a>
</div>

# Carte Linky Solaire

[![Release](https://img.shields.io/github/v/release/Marlboro62/linky-solaire-card)](https://github.com/Marlboro62/linky-solaire-card/releases)
[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz/)
[![Marketplace Default](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg)](https://www.home-assistant.io/integrations/marketplace/)
[![Licence](https://img.shields.io/github/license/Marlboro62/linky-solaire-card)](LICENSE)
[![Home Assistant 2024.1+](https://img.shields.io/badge/Home%20Assistant-2024.1%2B-41BDF5.svg)](https://www.home-assistant.io/)

[![CI](https://img.shields.io/github/actions/workflow/status/Marlboro62/linky-solaire-card/release.yml?branch=main&label=CI)](https://github.com/Marlboro62/linky-solaire-card/actions/workflows/release.yml)
[![Activité des commits](https://img.shields.io/github/commit-activity/y/Marlboro62/linky-solaire-card)](https://github.com/Marlboro62/linky-solaire-card/commits/main)
[![Forum HACF](https://img.shields.io/badge/forum-HACF-green.svg)](https://forum.hacf.fr/t/84944)

Carte Lovelace pour Home Assistant qui montre, **jour par jour**, l'énergie **produite** par vos panneaux, **utilisée** sur place, **importée** du réseau et **exportée** vers le réseau, avec l'**autoconsommation** et l'**autonomie** calculées. Pas besoin d'ouvrir le tableau de bord Énergie.

Elle a le même style que la [Carte Enedis Linky New](https://github.com/Marlboro62/content-card-linky-new), mais elle est **indépendante** : elle s'installe à part, avec son propre type `custom:linky-solaire-card`, et ne remplace aucune autre carte.

🎮 **[Essayer la démo en ligne](https://marlboro62.github.io/linky-solaire-card/docs/demo.html)** : la vraie carte avec des données simulées, sans installer Home Assistant.

| Style MyElectricalData (sombre) | Clair |
| --- | --- |
| <img src="https://raw.githubusercontent.com/Marlboro62/linky-solaire-card/main/images/apercu-sombre.png" alt="Aperçu sombre" width="300"> | <img src="https://raw.githubusercontent.com/Marlboro62/linky-solaire-card/main/images/apercu-clair.png" alt="Aperçu clair" width="300"> |

*Aperçus réalisés avec des données fictives. Carte validée avec une installation Enphase réelle (production remise à zéro chaque jour, import et export cumulés).*

## Ce que la carte affiche

- **Tuiles** : total produit, utilisé, importé et exporté sur la période, avec la valeur d'aujourd'hui. Un clic ouvre le capteur.
- **Utilisé** : l'énergie produite consommée sur place, chaque jour. Elle vient de votre capteur (`used`) ou, sans lui, elle est calculée : produit − exporté.
- **Autoconsommé** : le total utilisé sur place (capteur `used`, sinon produit − exporté), et la part de la production consommée sur place.
- **Autonomie** : part de vos besoins couverte par le solaire, autoconsommé ÷ (autoconsommé + importé).
- **Graphique en barres** : les valeurs de chaque jour, aujourd'hui compris (journée en cours), sur 5, 7 ou 14 jours.
- **Tableau jour par jour**, du plus récent au plus ancien (désactivable).

Chaque série est facultative : avec seulement un capteur de production, la carte affiche la production seule. L'autoconsommation demande la production et l'export, l'autonomie demande les trois.

## Installation

### Avec HACS (recommandé)

1. Dans HACS, cherchez **Carte Linky Solaire** et installez-la.
2. Rechargez la page (Ctrl+F5).

Si la carte n'apparaît pas encore dans la recherche de HACS, ajoutez le dépôt à la main : menu **⋮** → **Dépôts personnalisés**, adresse `https://github.com/Marlboro62/linky-solaire-card`, type **Tableau de bord** (Dashboard), puis cherchez **Carte Linky Solaire**.

### Manuellement

1. Téléchargez [`linky-solaire-card.js`](https://raw.githubusercontent.com/Marlboro62/linky-solaire-card/main/linky-solaire-card.js) (clic droit → Enregistrer sous) et copiez-le dans `/config/www/`.
2. **Paramètres → Tableaux de bord → ⋮ → Ressources → Ajouter une ressource** :
   - URL : `/local/linky-solaire-card.js`
   - Type : **Module JavaScript**
3. Rechargez la page (Ctrl+F5).

## Capteurs nécessaires

La carte lit les **statistiques longue durée** de Home Assistant, les mêmes que le tableau de bord Énergie. Elle fonctionne donc avec **n'importe quel compteur d'énergie** : onduleur, prise ou pince de mesure, module TIC (Lixee, etc.), capteurs Linky, capteurs template ou `utility_meter`.

Chaque capteur doit :

- être en **kWh** ou en **Wh** (`device_class: energy`) ;
- avoir un `state_class` **`total_increasing`** ou **`total`** : sans lui, Home Assistant n'enregistre pas de statistiques.

Un compteur qui se remet à zéro chaque jour convient aussi s'il est en `total_increasing`. Pour vérifier un capteur : **Outils de développement → Statistiques**. S'il y apparaît, la carte peut le lire.

Si un capteur n'a pas de statistiques, la carte le signale sous le tableau. Pour un capteur tout neuf, les premières valeurs arrivent après la première heure complète.

## Configuration

```yaml
type: custom:linky-solaire-card
production: sensor.onduleur_energie_produite
import: sensor.energie_importee
export: sensor.energie_exportee
days: 7
```

| Option | Rôle | Défaut |
| --- | --- | --- |
| `production` | Énergie produite par les panneaux (onduleur) | détectée si possible |
| `import` | Énergie importée du réseau (soutirée) | détectée si possible |
| `export` | Énergie exportée vers le réseau (injectée) | détectée si possible |
| `used` | Énergie produite utilisée sur place (autoconsommée), si vous avez un capteur | calculée : produit − exporté |
| `show_used` | Afficher la série « Utilisé » | `true` |
| `days` | Nombre de jours affichés, aujourd'hui compris (de 1 à 31) | `7` |
| `title` | Titre de la carte | `Solaire` |
| `show_table` | Afficher le tableau jour par jour | `true` |
| `theme` | `v2` (bleu nuit MyElectricalData), `auto` (clair ou sombre selon HA), `ha` (thème Home Assistant) | `v2` |

Toutes les options sont disponibles dans l'**éditeur visuel**, où l'historique se choisit entre 5, 7 et 14 jours. En YAML, toute valeur de 1 à 31 est acceptée.

Les statistiques sont relues toutes les 5 minutes, et au plus une fois par minute quand un capteur change.

> Le capteur `sensor.linky_<pdl>_production` de MyElectricalData compte ce que le Linky voit **partir sur le réseau** : c'est donc de l'énergie **exportée**, pas la production totale des panneaux.

## Support

Questions et problèmes : uniquement via les [issues GitHub](https://github.com/Marlboro62/linky-solaire-card/issues).

## Voir aussi

- [Carte Enedis Linky New](https://github.com/Marlboro62/content-card-linky-new) : consommation, production et bilan réseau Linky via MyElectricalData.
- [Carte Linky Appareils](https://github.com/Marlboro62/linky-appareils-card) : coûts par circuit et par appareil.

## Licence

AGPL-3.0 ([LICENSE](LICENSE)). Les versions publiées avant le 12/12/2026 restent sous licence MIT.

## Nom du projet et forks

Ce dépôt est la seule source officielle de **Carte Linky Solaire** (releases, HACS, support),
maintenu par [Marlboro62](https://github.com/Marlboro62).

La licence AGPL-3.0 autorise à copier, modifier et redistribuer le code, à condition de rester sous AGPL-3.0, de publier le code source de la version modifiée (y compris pour un service accessible par le réseau) et de conserver les mentions de copyright. Si vous publiez une version modifiée :

- gardez les mentions de copyright du fichier [`LICENSE`](https://github.com/Marlboro62/linky-solaire-card/blob/main/LICENSE) (© Marlboro62) ;
- **donnez-lui un autre nom** et d'autres types de carte (`custom:linky-solaire-card` sont ceux de ce dépôt) :
  Home Assistant ne peut pas charger deux cartes du même type, et personne ne doit confondre les deux versions dans HACS ;
- ne la présentez pas comme la version officielle et n'orientez pas vers ce dépôt les demandes
  de support qui concernent votre version.

Une correction ou une idée ? Les **pull requests** et les **issues** sont les bienvenues ici :
elles profitent à tous les utilisateurs.
