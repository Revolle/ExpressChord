# Spécifications de l’ExpressString

30 déc. 2026 · @Franck

L’ExpressString est l’instrument du projet ExpressChord joué à la main droite : il capte le jeu sur 5 cordes et le convertit en ordres MIDI. L’application est décrite dans [ses propres spécifications](https://claude.ai/artifact/GS59hMozi6xSeACkq5bRbZ).

## Composition

- Boîtier imprimé en 3D
- Microcontrôleur Teensy 4
- Expander MIDI DreamBlaster (Serdashop), avec sortie audio jack
- 5 cordes silencieuses (élastiques), captées par des CNY70
- 2 prises jack pour des capteurs externes (pédale ou souffle)
- 2 CNY70 détectant la proximité du poignet, avec une languette imprimée en 3D pour affiner la position lue

## Détection du grattage des cordes

L’objet détecte le sens de grattage de chaque corde (tiré ou poussé), et le microcontrôleur envoie les notes correspondant à ce sens.

### Positionnement du CNY70

Le CNY70 est **décalé latéralement** par rapport à la corde au repos. Le signal devrait ainsi monter quand la corde est écartée dans un sens, et baisser dans l’autre. Avec un capteur centré, les deux sens pourraient donner presque le même signal.

**À valider :** essai avec une seule corde et le Teensy, en enregistrant le signal dans les deux sens. La valeur du décalage sera fixée à partir de cet essai, avant de dessiner la pièce imprimée.

## Communication MIDI

Le Teensy convertit les signaux des capteurs en ordres MIDI, selon les paramètres reçus en MIDI du smartphone ou de l’ordinateur. Ces ordres vont vers le smartphone ou l’ordinateur, et vers l’expander.

Paramètres reçus de l’application :

- pour chacune des 5 cordes : canal MIDI et préréglage MIDI ;
- pour chaque capteur : contrôle (numéro de Control Change ou nom d’effet), corde concernée ou toutes les cordes, valeurs min et max ;
- à chaque accord choisi : pour chaque corde et chaque sens (tiré, poussé), une ou plusieurs notes, ainsi que les notes de l’accord frappé.

## Points à décider

- Format des messages : un message SysEx par accord est proposé, avec un nombre variable de notes par corde.
- Détection du geste qui déclenche l’accord frappé.
- Liaison USB avec un téléphone : adaptateur et alimentation du Teensy et de l’expander.
- Liste des noms d’effets reconnus et commandes MIDI correspondantes sur le DreamBlaster.
