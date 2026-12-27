# 🧼 Nexus Électroménager

[![Rejoindre le Discord Nexus](https://img.shields.io/badge/Discord-Rejoindre-5865F2?logo=discord&logoColor=white)](https://discord.gg/KV7V337FuM)

> 💬 **Une question, une idée, un bug ?** Rejoignez le Discord Nexus : https://discord.gg/KV7V337FuM
>
> ⭐ **Ce projet vous est utile ?** Mettez-lui une étoile, en haut à droite de cette page : cela aide les autres à le trouver.

*Anciennement « Ultra Appliance Card ».*

<img src="img/apercu.jpg" alt="Trois états d’un lave-linge : remplissage, lavage et fin de cycle" width="100%" />

*Le dessin change avec le cycle : remplissage, lavage, fin.*

Une carte élégante et animée pour vos appareils électroménagers, installable via HACS.

## Installation
1. Ajoutez ce dépôt dans HACS en tant que **Dépôt Personnalisé** (Custom Repository).
2. Recherchez "Nexus Électroménager" et installez-la.
3. Redémarrez votre interface Lovelace.

## Utilisation
```yaml
type: custom:appliance-card
appliance_type: dishwasher
entities:
  washing_machine: sensor.lave_linge_etat
  dishwasher: sensor.lave_vaisselle_etat
  fridge: binary_sensor.refrigerateur_porte
sensors:
  dishwasher:
    - entity: sensor.lave_vaisselle_puissance
      name: Puissance
    - entity: sensor.lave_vaisselle_temps_restant
      name: Temps restant
```