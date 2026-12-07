# HA Thermostat Split (Home Assistant)

<p align="center">
  <img src="icon.png" alt="HA Thermostat Split Logo" width="160" height="160" style="border-radius: 24px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=maximeblanchard&repository=ha-thermostat-split&category=integration">
    <img src="https://my.home-assistant.io/badges/hacs_repository.svg" alt="Ouvrir dans Home Assistant" />
  </a>
</p>

Thermostat **virtuel par pièce** qui pilote un split réel (entité `climate`) avec régulation continue Inverter, apprentissage anti-yoyo et protection compresseur :

- **Moyenne des capteurs de température de la pièce** (corrige le biais de la sonde intégrée au split).
- **Modulation continue Inverter stabilisée** : ajuste dynamiquement la consigne envoyée au split pour maintenir le compresseur à basse puissance (~450 W), avec filtrage asymétrique de la sonde interne (insensible aux sauts de 1 °C et aux dégivrages) et **démarrage doux anti-pic** (ignore l'air chaud piégé sous le capot à l'arrêt).
- **Apprentissage statistique anti-yoyo** : anticipe l'inertie thermique de la pièce en mesurant la vitesse de montée en température ($dT/dt$) et apprend le biais réel de la sonde du split en régime établi.
- **Anti-spam double niveau** : 90 secondes pour les démarrages/arrêts et 5 minutes (zone morte de 1,0 °C) entre deux modulations de consigne pour préserver l'électronique et les API cloud/IR.
- **Garantie d'appel unique** : mode et consigne envoyés en un seul appel de service pour ne jamais saturer ou bloquer le split.
- **Suivi de la puissance électrique totale de la PAC** : compresseur considéré en marche si puissance > seuil (100 W par défaut, ignore la résistance de carter ~60 W par temps froid).
- **Coordination multi-split intelligente** : partage le compresseur entre plusieurs pièces (démarrage libre si le compresseur tourne déjà, arrêt libre si une autre pièce chauffe).
- **Planning hebdomadaire 7 jours & Carte Lovelace intégrée** : package complet clé-en-main inspiré de *Netatmo* et *Panasonic Comfort Cloud* (créneaux par jour `OFF` / `Confort` / `Éco` / `Boost` / `Absent` / température libre, copie rapide *Lun–Ven* / *Week-end*, dérogation manuelle temporaire jusqu'au prochain créneau, zéro installation séparée).

---

## Installation

### Méthode 1 : Via HACS (Recommandé)

1. Cliquez sur le bouton My Home Assistant ci-dessous :

   [![Ouvrir dans Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=maximeblanchard&repository=ha-thermostat-split&category=integration)

   *Ou manuellement dans HACS :*
   * Ouvrez **HACS** → **Intégrations** → Menu (trois points en haut à droite) → **Dépôts personnalisés**.
   * URL : `https://github.com/maximeblanchard/ha-thermostat-split`
   * Type : **Intégration**
2. Cliquez sur **Télécharger**.
3. Redémarrez Home Assistant.
4. Allez dans **Paramètres** → **Appareils et services** → **Ajouter une intégration** → **HA Thermostat Split**.

### Méthode 2 : Installation manuelle

1. Téléchargez la dernière version du dépôt.
2. Copiez le dossier `custom_components/ha_thermostat_split` dans votre répertoire `<config>/custom_components/`.
3. Redémarrez Home Assistant (2024.12 ou plus récent).
4. Allez dans **Paramètres** → **Appareils et services** → **Ajouter une intégration** → **HA Thermostat Split**.

---

## Configuration

Configurez une entrée par pièce (crée une entité `climate` virtuelle par pièce). Tous les réglages se modifient ensuite à tout moment via le bouton **Configurer** de l'appareil.

Pour activer les journaux détaillés si besoin :
```yaml
logger:
  logs:
    custom_components.ha_thermostat_split: debug
```

---

## Carte Lovelace & Planning hebdomadaire intégré

L'intégration embarque et enregistre **automatiquement** sa propre carte visuelle dans Home Assistant (aucune ressource JavaScript ni intégration tierce à installer).

### Ajouter la carte sur votre tableau de bord
1. Ouvrez votre tableau de bord → **Modifier** → **Ajouter une carte**.
2. Recherchez **« HA Thermostat Split — Planning & Régulation »** et sélectionnez votre pièce (un éditeur visuel intégré permet de choisir le mode d'affichage : *Complet*, *Compact* ou *Planning uniquement*).

*Ou en YAML :*
```yaml
type: custom:ha-thermostat-split-card
entity: climate.salon
layout_mode: full  # full | compact | schedule_only
```

### Fonctionnalités inspirées de Netatmo & Comfort Cloud
- **Frise visuelle 7 jours (Lun–Dim)** : barres colorées sur 24h avec curseur temps réel.
- **Éditeur par jour au pas de 15 minutes** : chaque créneau peut **couper le split (`OFF`)**, appliquer un **mode préréglé** (`Confort`, `Éco`, `Boost`, `Absent`) ou imposer une **température libre** (ex. `20,5 °C`).
- **Températures des presets modifiables en un clic** : ajustez la température de *Confort* (ex. `20,0 °C` → `20,5 °C`) et tous vos créneaux *Confort* de la semaine suivent instantanément.
- **Copie rapide** : dupliquez une journée type vers *Lun–Ven*, *Sam–Dim*, *Toute la semaine* ou vers les jours de votre choix.
- **Dérogation temporaire automatique** : si le mode **Planning** est actif et que vous modifiez manuellement la température (ou coupez le split, y compris à la télécommande infrarouge), la consigne manuelle est maintenue jusqu'au prochain changement de créneau (sans coupure parasite à minuit) avec un bouton **« Reprendre »** en 1 clic.

---

## Principe de fonctionnement

### 1. Régulation Inverter modulante & anti-pic au démarrage
Au lieu d'imposer un 24 °C fixe qui force la PAC à souffler à pleine puissance, l'intégration calcule dynamiquement :
$$\text{Consigne envoyée au split} = T_{split,\text{filtrée}} + \text{Offset}$$

- **Démarrage doux (5 premières minutes)** : ignore la chaleur stagnante sous le capot du split à l'arrêt (souvent 24–28 °C) en s'ancrant sur $T_{piece} + \text{biais appris}$ et démarre avec l'offset minimal pour éviter les pointes électriques à 2,5 kW+.
- **Chauffe rapide** (pièce froide, écart important) : $\text{Offset} \approx +3.0 \text{ °C}$ $\rightarrow$ la PAC monte en puissance.
- **Approche de la cible** : l'offset diminue proportionnellement.
- **Maintien à la cible** : $\text{Offset} \approx +1.5 \text{ °C}$ $\rightarrow$ la PAC module à sa **puissance minimale technique** sans couper son compresseur, même lorsque la sonde interne du split évolue par pas de 1 °C entier.
- **Arrêt complet** : uniquement si, malgré la modulation minimale, la pièce dépasse `cible + tolérance haute`.

### 2. Apprentissage anti-yoyo
Pour éliminer les dépassements intempestifs (*overshoots*) :
- L'algorithme calcule la pente de montée en température ($dT/dt$ en °C/h).
- Il applique une **avance d'inertie** ($K_{anticipation} \times \frac{dT}{dt}$) pour basculer en puissance minimale **avant** que la pièce ne dépasse la cible.
- Après la coupure de chauffe, il observe l'effet d'inertie jusqu'à franchissement du pic réel pour recalibrer l'anticipation du cycle suivant.
- Les données apprises sont sauvegardées de façon permanente dans le stockage interne de Home Assistant.

### 3. Protection du compresseur (cycle minimal)
| Situation | Règle |
|---|---|
| Pièce sous `cible - tolérance basse` | Démarrage, si la pause minimale est écoulée (ou compresseur déjà actif, ou autre pièce en chauffe) |
| Pièce au-dessus de `cible + tolérance haute` | Arrêt, si la durée de marche minimale est écoulée |
| Cycle minimal non terminé | Maintien en chauffe jusqu'au **dépassement maximal** (`cible + dépassement maxi`) |
| Pause minimale non écoulée | Attente, sauf en cas de **sous-chauffe maximale** (`cible - sous-chauffe maxi`) |
| Perte des capteurs depuis `failsafe` min | Arrêt de sécurité automatique |

---

## Attributs exposés par l'entité

- `temperature_split` : Température mesurée par la sonde interne du split.
- `biais_capteur_split` : Écart instantané ($T_{split} - T_{piece}$).
- `consigne_envoyee_au_split` : Consigne courante transmise au split réel.
- `statut_inverter` : Mode inverter en cours (chauffe rapide, modulation intermédiaire, modulation minimale).
- `offset_inverter` : Offset en °C appliqué sur la sonde du split.
- `vitesse_chauffe_deg_h` : Vitesse de montée en température observée (°C/h).
- `inertie_anticipee_min` : Durée d'anticipation apprise par le système (en minutes).
- `biais_appris` : Biais split/pièce mémorisé en régime de maintien.
- `compresseur_actif` / `compresseur_depuis_min` : État et durée du cycle du compresseur.
- `cycles_aujourdhui` / `cycles_courts_aujourdhui` : Statistiques de la journée.
- `planning_actif` / `creneau_actuel` / `prochain_changement` : État en direct du planning hebdomadaire.
- `derogation_planning` : Indique si une dérogation manuelle temporaire est active jusqu'au prochain créneau.
- `presets_temperatures` : Dictionnaire des températures associées aux modes `comfort`, `eco`, `boost` et `away`.
- `decision` : Explication en clair du comportement actuel.

---

## Tests

Pour exécuter les tests unitaires (logique pure, inverter, apprentissage et simulation thermique 2 nœuds) :
```bash
python -m unittest discover tests -v
```
