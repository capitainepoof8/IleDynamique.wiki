# Développement

Il faut **Xcode** installé et sélectionné. Les Command Line Tools seules ne suffisent pas, car le plugin `SwiftUIMacros` n'est fourni qu'avec Xcode.

```sh
sudo xcode-select -s /Applications/Xcode.app
```

## Compiler et lancer

```sh
git clone https://github.com/capitainepoof8/IleDynamique.git
cd IleDynamique
git checkout v1.1                # dernière version publiée
./scripts/construire-app.sh      # produit build/IleDynamique.app
open build/IleDynamique.app
```

Le script compile un binaire universel et l'aide de lecture, puis signe le bundle en ad hoc.

## Avec un projet Xcode

```sh
brew install xcodegen && xcodegen generate && open IleDynamique.xcodeproj
```

Choisissez ensuite votre équipe dans *Signing & Capabilities*, puis faites ⌘R.

## Produire une version

1. Mettez à jour la version dans `Resources/Info.plist` et `project.yml`.
2. Lancez `./scripts/creer-dmg.sh`, qui produit le DMG et le zip dans `build/`.
3. Testez le DMG après l'avoir **téléchargé** : le chargement de l'aide de lecture peut différer une fois le fichier mis en quarantaine par macOS.
4. Publiez :

```sh
gh release create vX.Y build/IleDynamique-X.Y.dmg build/IleDynamique-X.Y.zip --title "Île Dynamique X.Y"
```
