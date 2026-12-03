# Carte de trame

## But et place
Noyau collaboratif : OT sur arbres de nœuds et flux de texte, hub Go (salles, pairs, sauvegarde) et session
Dart alignée sur le hub, éditions hors ligne comprises. Go et Dart publiés ensemble en tags git `vX.Y.Z`.
Dépendants : **bref** et **fresque** (`go.mod`, ref de `dart/pubspec.yaml`), puis **server** et **app** par eux.
Paquets et protocole : `README.md`.

## Où est X ?
- Hub, une salle par document : `hub.go`, `room.go` ; un pair par connexion : `peer.go`
- Trames sur le fil : `frames.go` (présence : `presenceFrame`)
- Formats de fichiers : `format.go`, `text.go` ; jeu de caractères : `internal/charset/`
- OT : `ot/delta.go`, `ot/tree.go` ; en Dart `dart/lib/src/ot/`
- Vecteurs communs Go/Dart : `testdata/ot`
- Session Dart (liaison, resynchro, hors ligne, brouillon `DocDrafts`) : `dart/lib/src/session.dart`
- Faux pour les dépendants : `trametest/` (Go), `dart/lib/testing.dart`

## Construire et tester vite
Go, toujours avec `GOWORK=off` (le go.work de la racine ne liste pas trame) :
- `GOWORK=off go vet ./...`
- `GOWORK=off go test -run Vectors ./ot`
- `GOWORK=off go test -run '^$' -bench Relay .`

Dart : flutter n'est pas dans le PATH ; on passe par `../../app/shell.nix`, et `dart test` ne convient pas (`flutter_test`).
- `cd dart && TMPDIR=/data/tmp nix-shell ../../app/shell.nix --run 'flutter analyze'`
- `cd dart && TMPDIR=/data/tmp nix-shell ../../app/shell.nix --run 'flutter test -r failures-only test/delta_test.dart'`
- Voie rapide (environnement sourcé, 4 à 5 s par fichier) : app/docs/carte.md, « Construire et tester vite ».

## Publier
Rien n'est poussé sans l'humain.
1. Entrée en tête de `CHANGELOG.md` et de `dart/CHANGELOG.md`.
2. `version:` de `dart/pubspec.yaml`.
3. Commit puis `git tag vX.Y.Z`.
4. Les dépendants montent ensuite leur ref : bref et fresque (`go.mod`, `dart/pubspec.yaml`), puis server et app.
