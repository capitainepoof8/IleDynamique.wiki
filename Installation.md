# Installation

1. Téléchargez `IleDynamique-x.y.dmg` depuis la [page des versions](https://github.com/capitainepoof8/IleDynamique/releases/latest).
2. Ouvrez le DMG et glissez **IleDynamique** sur le raccourci **Applications**.
3. Au premier lancement, macOS bloque l'app, car elle n'est pas signée par un développeur Apple identifié. Deux solutions :
   - ouvrez-la une fois, puis allez dans *Réglages Système → Confidentialité et sécurité* et cliquez sur **Ouvrir quand même** ;
   - ou, dans le Terminal : `xattr -dr com.apple.quarantine /Applications/IleDynamique.app`

## Autorisations

| Autorisation | Quand | À quoi elle sert |
|---|---|---|
| Calendrier | Au premier lancement, si le module est activé | Afficher le prochain événement |
| Automatisation | Si macOS la demande | Piloter Musique et Spotify lorsque le repli AppleScript est utilisé |
| Accessibilité (facultative) | À ajouter dans *Réglages Système → Confidentialité et sécurité* | Détecter les touches de luminosité |

Le lancement au démarrage s'active dans les Préférences (icône capsule dans la barre des menus).

## Dépannage

**Une autorisation reste bloquée.** Avec une signature ad hoc, chaque nouvelle compilation peut faire redemander les autorisations. Pour les réinitialiser :

```sh
tccutil reset All fr.iledynamique.app
```

**Seules Musique et Spotify apparaissent dans le lecteur.** La lecture système ne répond peut-être pas. Lancez la commande `xattr` ci-dessus, puis relancez l'app. Si rien ne change, une mise à jour de macOS a pu la bloquer : [signalez-le](https://github.com/capitainepoof8/IleDynamique/issues) en indiquant votre version de macOS.

**Une app n'apparaît pas dans le lecteur.** L'app doit publier sa lecture dans « À l'écoute » de macOS. Si son média n'apparaît pas non plus dans le Centre de contrôle, l'île ne peut pas le voir.
