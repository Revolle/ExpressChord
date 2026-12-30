# Spécifications fonctionnelles de l’application ExpressChord

1- Cible

L’application est multi-plateforme PC/Mac/Android/IOS.

JUCE (framework C++) est utilisé pour coder ; la compilation pour chaque plateforme cible se fait avec Visual Studio, Xcode ou Android Studio.

Licence : AGPLv3. L’application est un logiciel libre, gratuit et non commercial, dont les sources sont publiées sur GitHub. À revoir avant une éventuelle publication sur l’App Store d’Apple.

2- Description globale

L’application a 3 volets qui seront décrits en détail chacun dans un Tab du document  :

Chaque volet propose « Ouvrir » et « Enregistrer », qui lisent et écrivent le fichier JSON propre au volet : paramètres, bibliothèque d’accords ou chanson. Une barre en bas de l’écran permet de passer d’un volet à l’autre.

1. les paramètres. Ils sont propres aux besoin de l’utilisateur et de sa plateforme.
   - port MIDI/USB
   - Pour chacune des 5 cordes : canal MIDI et préréglage MIDI. Le préréglage suit la syntaxe de l’Expresseur ([manuel](https://www.expresseur.com/fr/manual/)), par exemple pour une guitare : `P5,C10/127,C7/80` (program 5, panoramique à droite par le contrôle 10, volume 80 par le contrôle 7). Les valeurs de contrôle sont transmises telles quelles : leur interprétation relève de l’expander
   - affectation des contrôleurs MIDI aux capteurs (Jack 1, Jack 2, Poignet 1, Poignet 2)
     - contrôle : numéro de Control Change MIDI, ou nom d’un effet sur la sortie son de l’expander (ex. « flanger »)
     - corde concernée : une corde au choix, ou toutes les cordes (le canal MIDI est alors celui de la corde)
     - pré-réglage midi
     - min/max
   - langue des accord
     - Anglais A B C ...,
     - Français Do Ré Mi ...
     - Analytique I II II IV ....
   - tonalité, utilisée par la notation analytique
   - Option : conserver la disposition d’origine du graphe, ou le réagencer à la volée sur le volet de jeu,  pour un affichage plus clair sur petit écran.
   - Option « utiliser les accords de ma bibliothèque » : après un avertissement, les accords embarqués dans le volet de jeu sont remplacés par ceux de la bibliothèque courante
   - Thème « mode clair » / « mode sombre » : change le fond de tous les écrans, pour jouer dans le noir sans être éclairé par l’écran
   - Langue de l’interface (français, anglais…) : la liste propose les langues présentes dans le fichier JSON des libellés. Ce fichier associe à chaque champ de l’application un identifiant explicite et le texte dans chaque langue ; un texte manquant s’affiche en français (proposition). Ce réglage est distinct de la langue des accords
   - Controleurs du volet de jeu (chacun agit sur une corde au choix, ou sur toutes les cordes)
     - axe X du joystick
     - axe Y du joystick
     - slider pitchbend
       - contrôle affecté : MIDI-Control, effet
       - &#32;min max
       - rapidité du retour en zone neutre
2. La Bibliothèque d’accords. C’est une liste générique, propre à style de jeu. Elle peut être assez longue. Il peut y avoir un assistant qui préremplit les champs si on donne un nom d’accord générique compréhensible ( Do, Cm, G7, .. ). Cette bibliothèque peut être importée/exportée, afin d’être réutilisable et échangeable entre utilisateurs. Quatre boutons permettent d’ajouter un accord, et de supprimer, monter ou descendre l’accord sélectionné dans la liste. La suppression demande une confirmation. Un double clic (ou double appui) sur un accord ouvre son écran de modification, avec « Annuler » et « Valider ». Les notes sont affichées avec le Do central noté Do3 (note MIDI 60). Un champ de recherche filtre la liste. L’écran de modification permet de changer le nom (unique et obligatoire), d’ajouter ou de retirer la variante 2 et de pré-remplir les notes d’après le nom ; la liste des notes à cocher va de Do1 à Do5 (proposition).\
Pour chaque accord, on spécifie :
   - son nom unique dans la bibliothèque
   - la traduction les langues
   - Une ou deux variantes de l’accord :
     - une ou plusieurs notes MIDI à jouer par corde, tiré ou poussé : l’ExpressString détecte le sens de grattage de la corde, et le microcontrôleur envoie les notes correspondant à ce sens. Les notes se choisissent dans une liste à cocher ; la case affiche la suite des notes cochées (ex. « Fa1 Fa2 »). Il en va de même pour l’accord frappé
     - les notes à jouer quand on demande l’accord frappé
   - la couleur de la police de caractères
   - pour plus tard : la gamme associée à l’accord
3. Le volet de jeu. La main gauche de l’instrumentiste interagit avec ce volet pour jouer sur l’ExpressString (équivalente à la main gauche d’un guitariste). Il y a deux parties dans ce volet :
   - Un graphe cyclique où chaque nœud contient un accord de la bibliothèque, quel qu’il soit ; deux nœuds peuvent contenir le même accord. L'accord est un nom qui est disponible dans la bibliothèque. Un accord est un nœud du graphe:
     - un carré à coins arrondis, coloré (couleur sélectionnable)
     - Le nom de l’accord avec sa couleur de police
     - un texte libre de 10 caractères au maximum, propre à chaque nœud (par exemple « couplet » ou « refrain » sur le premier accord de chacun) ; lorsqu’il existe, il est au moins aussi lisible que le nom de l’accord ; il est placé dans le carré, sous le nom, séparé par un trait
     - le carré est partagé en deux moitiés s’il y a deux variantes pour cet accord
     - relié à un autre accord par un arc coloré directionnel ( couleur sélectionnable )
     - le nœud courant est toujours au centre de l’écran (au premier tiers de la hauteur en affichage dynamique) et montre :
       - Les accords voisins amont , grisés, qui ont un arc vers cet accord.
       - Les voisins avals sélectionnables qui ont un arc vers eux
     - quand l’utilisateur clique sur un accord (ou sur une moitié du carré s’il y a deux variantes), les paramètres de l’accord sont envoyées par MIDI ( Control ou Sysex ?) sur l’ExpressString où il sera joué par l’instrumentiste.
     - Construction du graphe, par étapes :
       - Étape 1 : le graphe est lu à partir d’un fichier, qui peut être importé et exporté. Format : JSON
       - Le fichier contient la position graphique absolue de chaque nœud, qui décrit la forme du graphe ; l’affichage est mis à l’échelle pour voir l’accord courant et ses suivants potentiels
       - Le fichier JSON de jeu embarque les accords de la bibliothèque utilisés par le graphe
       - Les accords sont reconnus par leur nom. Un accord absent du fichier chanson est recherché dans la bibliothèque
       - Avec l’option « utiliser les accords de ma bibliothèque », les accords du fichier chanson sont ignorés et remplacés par ceux de la bibliothèque
       - Un accord inconnu (trouvé ni dans le fichier chanson ni dans la bibliothèque ; avec l’option, absent de la bibliothèque) : son nœud a un fond grisé, un contour en pointillés et un « ? » après le nom
       - Étape 2 : un assistant permet de créer un graphe simple de type chanson (couplet, refrain)
       - Modification du graphe (première version, basique). « Nouveau », à côté d’« Ouvrir » et « Enregistrer » : après confirmation, le graphe est réduit à un seul nœud et son nom est demandé ; si le fichier JSON existe déjà, on choisit de le remplacer ou d’annuler
       - Un double clic (ou double appui) sur un nœud ouvre son écran : accord, texte libre, couleur, arcs sortants et, pour chaque nœud suivant, sa position préférée (dessus, dessous, gauche, droite), facultative en affichage dynamique. On y ajoute un arc vers un nouveau nœud ou vers un nœud existant, et on peut supprimer un arc
       - Les arcs peuvent se croiser
       - Affichage dynamique : l’accord en cours est au premier tiers de la hauteur, dans un carré de taille moyenne ; les accords suivants sont sur la ligne en dessous, dans des carrés plus grands ; les accords précédents sont grisés sur la ligne au-dessus, dans des carrés plus petits. L’accord pointé par le premier arc sortant décrit dans le fichier JSON est placé sous l’accord en cours, aligné verticalement ; les autres suivants sont à côté, et au-delà de trois sur une deuxième ligne. Seuls les arcs qui partent de l’accord en cours ou y arrivent sont dessinés
       - Affichage « à l’identique » : positions lues dans le fichier JSON, mises à l’échelle pour que l’accord courant, et surtout les suivants, restent lisibles
   - deux contrôleurs
     - &#32;joystick X Y si les deux sont paramétrés, ou slider X si le Y n’est pas paramétré, ou rien si X et Y ne sont pas paramétrés
     - slider pitchbend
       - l’appui initial fixe la position neutre
       - glisser envoie les messages MIDI adhoc
       - arrêt d’interaction : retour au neutre avec la rapidité fixée

## Démonstration

Une page web de démonstration (`demo/index.html` dans le [dépôt GitHub](https://github.com/Revolle/ExpressChord)) permet de tester l’usage des trois volets, sans MIDI ni son. Elle est en mode sombre et en français.

## Points à décider

- Transmission des accords à l’ExpressString : SysEx (proposé) ou Control Change.
- Liste des noms d’effets reconnus et commandes MIDI correspondantes.
- Assistant de création d’une chanson (étape 2).
- Suppression d’un nœud du graphe, et choix de l’arc « en premier » depuis l’écran du nœud (proposés).
- Accord du nœud unique d’un nouveau graphe : le premier de la bibliothèque (proposé).
- Libellés des écrans récents à ajouter au fichier JSON des libellés.

# Exemples de fichiers JSON

Les deux fichiers décrivent les mêmes accords, sauf le Do (C), volontairement différent pour tester l’option « utiliser les accords de ma bibliothèque ».

## bibliotheque-accords.json

```json
{
  "format": "expresschord-library",
  "version": 1,
  "title": "Exemple de bibliothèque : accords de base en Do",
  "chords": [
    {"name": "C", "translations": {"fr": "Do"}, "fontColor": "#FFFFFF",
     "variants": [{"pull": [[48], [52], [55], [60], [64]], "push": [[48], [52], [55], [60], [64]], "strike": [[48], [52], [55], [60], [64]]}]},
    {"name": "F", "translations": {"fr": "Fa"}, "fontColor": "#FFFFFF",
     "variants": [{"pull": [[41, 53], [57], [60], [65], [69]], "push": [[41, 53], [57], [60], [65], [69]], "strike": [[41, 53], [57], [60], [65], [69]]}]},
    {"name": "G", "translations": {"fr": "Sol"}, "fontColor": "#FFFFFF",
     "variants": [{"pull": [[43], [50], [55], [59], [62]], "push": [[43], [50], [55], [59], [62]], "strike": [[43], [50], [55], [59], [62]]}]},
    {"name": "Am", "translations": {"fr": "La m"}, "fontColor": "#FFFFFF",
     "variants": [{"pull": [[45], [52], [57], [60], [64]], "push": [[45], [52], [57], [60], [64]], "strike": [[45], [52], [57], [60], [64]]}]}
  ]
}
```

## chanson-couplet-refrain.json

```json
{
  "format": "expresschord-song",
  "version": 1,
  "title": "Exemple couplet - refrain en Do",
  "key": "C",
  "startNode": "verse-1",
  "chords": [
    {"name": "C", "translations": {"fr": "Do"}, "fontColor": "#FFFFFF",
     "variants": [{"pull": [[48], [55], [60], [64], [67]], "push": [[48], [55], [60], [64], [67]], "strike": [[48], [55], [60], [64], [67]]}]},
    {"name": "F", "translations": {"fr": "Fa"}, "fontColor": "#FFFFFF",
     "variants": [{"pull": [[41, 53], [57], [60], [65], [69]], "push": [[41, 53], [57], [60], [65], [69]], "strike": [[41, 53], [57], [60], [65], [69]]}]},
    {"name": "G", "translations": {"fr": "Sol"}, "fontColor": "#FFFFFF",
     "variants": [{"pull": [[43], [50], [55], [59], [62]], "push": [[43], [50], [55], [59], [62]], "strike": [[43], [50], [55], [59], [62]]}]},
    {"name": "Am", "translations": {"fr": "La m"}, "fontColor": "#FFFFFF",
     "variants": [{"pull": [[45], [52], [57], [60], [64]], "push": [[45], [52], [57], [60], [64]], "strike": [[45], [52], [57], [60], [64]]}]}
  ],
  "nodes": [
    {"id": "verse-1", "label": "couplet", "chord": "C", "x": 0, "y": 0, "color": "#4A90D9"},
    {"id": "verse-2", "chord": "F", "x": 200, "y": -120, "color": "#4A90D9"},
    {"id": "verse-3", "chord": "G", "x": 200, "y": 120, "color": "#4A90D9"},
    {"id": "chorus-1", "label": "refrain", "chord": "Am", "x": 450, "y": 120, "color": "#E8923A"},
    {"id": "chorus-2", "chord": "F", "x": 450, "y": -120, "color": "#E8923A"}
  ],
  "arcs": [
    {"from": "verse-1", "to": "verse-2", "color": "#4A90D9"},
    {"from": "verse-2", "to": "verse-3", "color": "#4A90D9"},
    {"from": "verse-3", "to": "verse-1", "color": "#4A90D9"},
    {"from": "chorus-1", "to": "chorus-2", "color": "#E8923A"},
    {"from": "chorus-2", "to": "chorus-1", "color": "#E8923A"},
    {"from": "verse-3", "to": "chorus-1", "color": "#7B7B7B"},
    {"from": "chorus-2", "to": "verse-1", "color": "#7B7B7B"}
  ]
}
```

## settings-exemple.json

```json
{
  "format": "expresschord-settings",
  "version": 1,
  "midi": { "transport": "usb", "inputPort": "ExpressString", "outputPort": "ExpressString" },
  "strings": [
    { "string": 1, "channel": 1, "preset": "P5,C10/127,C7/80" },
    { "string": 2, "channel": 2, "preset": "P5,C10/127,C7/80" },
    { "string": 3, "channel": 3, "preset": "P5,C10/127,C7/80" },
    { "string": 4, "channel": 4, "preset": "P5,C10/127,C7/80" },
    { "string": 5, "channel": 5, "preset": "P5,C10/127,C7/80" }
  ],
  "sensors": [
    { "sensor": "jack-1", "control": "flanger", "string": "all", "program": 25, "min": 0, "max": 127 },
    { "sensor": "jack-2", "control": 2, "string": "all", "program": 25, "min": 0, "max": 127 },
    { "sensor": "wrist-1", "control": 80, "string": 1, "program": 25, "min": 0, "max": 127 },
    { "sensor": "wrist-2", "control": 81, "string": "all", "program": 25, "min": 0, "max": 127 }
  ],
  "chordNotation": "fr",
  "key": "C",
  "graphLayout": "original",
  "useMyLibrary": false,
  "theme": "dark",
  "language": "fr",
  "playControls": {
    "joystickX": { "control": 1, "string": "all", "min": 0, "max": 127 },
    "joystickY": { "control": 74, "string": "all", "min": 0, "max": 127 },
    "pitchBend": { "message": "pitchbend", "string": "all", "min": -8192, "max": 8191, "returnTimeMs": 150 }
  }
}
```

## libelles-interface.json

```json
{
  "format": "expresschord-labels",
  "version": 1,
  "languages": [
    {"code": "fr", "name": "Français"},
    {"code": "en", "name": "English"}
  ],
  "labels": {
    "app.tab.settings": {"fr": "Paramètres", "en": "Settings"},
    "app.tab.library": {"fr": "Bibliothèque", "en": "Library"},
    "app.tab.play": {"fr": "Jeu", "en": "Play"},
    "common.open": {"fr": "Ouvrir", "en": "Open"},
    "common.save": {"fr": "Enregistrer", "en": "Save"},
    "common.cancel": {"fr": "Annuler", "en": "Cancel"},
    "settings.midi.title": {"fr": "Connexion MIDI", "en": "MIDI connection"},
    "settings.midi.transport": {"fr": "Liaison", "en": "Link"},
    "settings.midi.ports": {"fr": "Entrée / sortie", "en": "Input / output"},
    "settings.sensors.title": {"fr": "Capteurs", "en": "Sensors"},
    "settings.sensors.jack": {"fr": "Jack {n}", "en": "Jack {n}"},
    "settings.sensors.wrist": {"fr": "Poignet {n}", "en": "Wrist {n}"},
    "settings.sensors.channel": {"fr": "canal", "en": "channel"},
    "settings.display.title": {"fr": "Affichage et accords", "en": "Display and chords"},
    "settings.display.language": {"fr": "Langue", "en": "Language"},
    "settings.display.theme": {"fr": "Thème", "en": "Theme"},
    "settings.display.theme.light": {"fr": "Clair", "en": "Light"},
    "settings.display.theme.dark": {"fr": "Sombre", "en": "Dark"},
    "settings.display.chordNotation": {"fr": "Notation des accords", "en": "Chord notation"},
    "settings.display.chordNotation.fr": {"fr": "Français", "en": "French"},
    "settings.display.chordNotation.en": {"fr": "Anglais", "en": "English"},
    "settings.display.chordNotation.degrees": {"fr": "Analytique", "en": "Roman numerals"},
    "settings.display.key": {"fr": "Tonalité", "en": "Key"},
    "settings.display.graphLayout": {"fr": "Disposition du graphe", "en": "Graph layout"},
    "settings.display.graphLayout.original": {"fr": "Originale", "en": "Original"},
    "settings.display.graphLayout.auto": {"fr": "Réorganisée", "en": "Rearranged"},
    "settings.display.useMyLibrary": {"fr": "Utiliser les accords de ma bibliothèque", "en": "Use the chords from my library"},
    "settings.display.useMyLibrary.warning": {"fr": "Les accords de la chanson seront remplacés par ceux de votre bibliothèque.", "en": "The song chords will be replaced by those from your library."},
    "settings.play.title": {"fr": "Contrôleurs du volet Jeu", "en": "Play screen controllers"},
    "settings.play.joystickX": {"fr": "Joystick X", "en": "Joystick X"},
    "settings.play.joystickY": {"fr": "Joystick Y", "en": "Joystick Y"},
    "settings.play.pitchBend": {"fr": "Pitch bend", "en": "Pitch bend"},
    "settings.play.returnTime": {"fr": "retour", "en": "return"},
    "library.search": {"fr": "Rechercher un accord", "en": "Search for a chord"},
    "library.add": {"fr": "Ajouter", "en": "Add"},
    "library.delete": {"fr": "Supprimer", "en": "Delete"},
    "library.delete.confirm": {"fr": "Supprimer l’accord {name} ?", "en": "Delete chord {name}?"},
    "library.moveUp": {"fr": "Monter", "en": "Move up"},
    "library.moveDown": {"fr": "Descendre", "en": "Move down"},
    "library.count": {"fr": "{n} accords", "en": "{n} chords"},
    "library.variants": {"fr": "{n} variante(s)", "en": "{n} variant(s)"},
    "library.pull": {"fr": "tiré", "en": "pull"},
    "library.push": {"fr": "poussé", "en": "push"},
    "library.strike": {"fr": "frappé", "en": "strike"},
    "play.key": {"fr": "Tonalité : {key}", "en": "Key: {key}"},
    "play.legend.previous": {"fr": "Gris : accord précédent", "en": "Grey: previous chord"},
    "play.legend.current": {"fr": "Cerclé : accord courant", "en": "Ringed: current chord"}
  }
}
```
