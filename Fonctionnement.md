# Fonctionnement

## Organisation du code

```
Sources/
├── AideLecture/      aide-lecture.m : « À l'écoute » du système, chargée dans /usr/bin/perl
└── IleDynamique/
    ├── App/          point d'entrée, barre des menus
    ├── Fenetre/      panneau, contrôleur de fenêtre, géométrie de l'encoche
    ├── ViewModel/    état unique : étendu, activité, survol
    ├── Modules/      musique, aide de lecture, batterie, calendrier, volume et luminosité, étagère
    ├── Preferences/  réglages, vue des préférences, lancement au démarrage
    └── Vues/         île, vue compacte, vue étendue, lecteur, calendrier, étagère
```

## Lecture de toutes les apps

macOS ne propose aucune API publique pour lire « À l'écoute ». Cette information vient du framework privé MediaRemote, qui ne répond plus qu'aux processus Apple depuis macOS 15.4.

1. L'app lance `/usr/bin/perl`, qui charge une petite bibliothèque, `aide-lecture.dylib`, livrée dans le bundle.
2. L'aide écoute les notifications de MediaRemote et envoie chaque changement à l'app, en une ligne JSON sur stdout.
3. L'app envoie les commandes (`playpause`, `next`, `prev`, `refresh`) sur stdin.
4. Quand l'app quitte, stdin se ferme et l'aide s'arrête.

**Repli.** Si l'aide ne répond pas ou s'arrête à répétition, le lecteur revient à Musique et Spotify, via leurs notifications distribuées et AppleScript.

**Limites.** Cette méthode dépend d'un comportement non documenté : une mise à jour de macOS peut la bloquer, et elle exclut le Mac App Store.

## Autres choix techniques

- **Aucun minuteur en arrière-plan** : tout repose sur des événements (`NSEvent` pour le survol, MediaRemote pour la lecture, `IOPSNotificationCreateRunLoopSource` pour la batterie, CoreAudio pour le volume, `EKEventStoreChanged` pour le calendrier). Les `TimelineView` ne tournent que lorsque l'île est ouverte.
- **Clics** : le panneau est grand et transparent, mais `ignoresMouseEvents` reste à `true` tant que la souris n'est pas sur l'île. La barre des menus en dessous reste donc cliquable.
- **Luminosité** : aucune API publique ne permet de la lire sur Apple Silicon. Le module charge `DisplayServicesGetBrightness` dynamiquement et se désactive s'il est absent. Seules les touches de luminosité sont détectées, pas le curseur du Centre de contrôle.
- **Pas d'App Sandbox** : les moniteurs d'événements globaux et les Apple Events vers d'autres apps demanderaient des exceptions. Le runtime renforcé suffit pour une distribution hors App Store.
