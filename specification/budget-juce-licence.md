# ExpressChord : budget, JUCE et licence

*Préparé avec Claude, 30 décembre 2026*

## Budget

Claude Code est inclus dans les abonnements payants, et partage avec le chat les mêmes limites par tranche de cinq heures et par semaine ([source](https://www.aieatingtheworld.com/articles/claude-code-pricing)). Sur le web, hors taxes, Pro est à 18 € par mois et Max à 90 €, selon des tarifs relevés pour un compte belge ([source](https://maccus.fr/en/claude-subscription-plans/)), soit environ 22 € et 108 € avec 20 % de TVA.

Estimation très approximative pour une application de 3 volets avec des spécifications claires :

| Scénario | Durée | Budget |
|---|---|---|
| Pro seul, à un rythme tranquille | 3 à 4 mois | 65 à 90 € |
| Pro, puis Max pendant le développement intensif | 2 à 3 mois | 130 à 240 € |

Commencer avec Pro et ne passer à Max que si les limites bloquent. La durée dépendra surtout des retours de test et des problèmes propres à chaque plateforme (Bluetooth, USB, signature sur Mac).

## Pourquoi JUCE

C’est une bibliothèque C++ conçue pour les applications audio et musicales. Elle fournit l’interface graphique, le tactile, le MIDI et les fichiers.

- **Un seul code** : la quasi-totalité est commune à Windows, Mac, Android et iPhone. Il faut cependant compiler pour chaque système, avec quelques réglages propres à chacun (permissions, signature).
- **Par rapport à wxWidgets** : JUCE est bien plus adapté au mobile et au MIDI.
- **Limite** : l’aspect n’est pas celui des applications natives. Pour un instrument avec un graphe d’accords et un joystick dessinés sur mesure, ce n’est pas gênant.

## Licence : 0 € pour ce projet gratuit

Deux voies gratuites sont possibles :

- **AGPLv3** : l’application est publiée en logiciel libre, avec ses sources. C’est cohérent avec un dépôt GitHub.
- **Licence JUCE Starter** : gratuite jusqu’à 20 000 $ de revenus ou financements annuels. Les dons et le sponsoring comptent, et pour une entité juridique la limite porte sur tous ses revenus ([source](https://forum.juce.com/t/amendments-to-the-juce-end-user-licence-agreement-for-juce-8/61265)). Cela compte si une association publie l’application.

Choix proposé : l’AGPLv3. À revoir avant une éventuelle publication sur l’App Store d’Apple, dont les conditions s’accordent mal avec ce type de licence.

## Spécifications à rédiger

Pour chaque volet, décrire ce qu’on voit, ce que fait chaque geste et ce qui est sauvegardé. Ajouter ce que l’application envoie à l’instrument et ce qu’elle en reçoit. Un croquis photographié suffit pour les écrans.
