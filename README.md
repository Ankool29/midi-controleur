# Contrôleur MIDI

Contrôleur MIDI modulaire pour smartphone (Web MIDI, Chrome Android) : faders, potards, boutons, pads et pads XY ajoutés à la volée. Pensé pour piloter le Bluebox 1010music en USB-C (port EXT, firmware 1.5.1+).

Page : https://ankool29.github.io/midi-controleur/

## Mode E16

Reproduction tactile de l'OXI E16 d'après son manuel (v1.0.1a). Menu ☰ → « Nouvelle page E16 ».

- **Vues** : accueil = 16 scènes · Shift = menu Alt (P.1–P.12, Capt, Play, Prst, Exit) · maintenir Shift ou ⚙ = réglages du looper et du MIDI entrant.
- **Encodeur** : glisser = tourner, appui = push. Chaque encodeur a 2 destinations (CC Abs, CC Rel1/2, CC14, PC, PB, AT, Note, NRPN), un push (Note, CC, PC, ancre, AT, Store), un mode d'encodeur (Acc, Div, LSp), un affichage (standard, 0–100, bipolaire) et une fonction spéciale.
- **Spéciaux** : Snapshot Morph (maintenir + toucher = membres, maintenir + glisser ↓ = A, ↑ = B), Random (tourner = quantité, appui = tirage, maintenir + toucher = inclure/exclure, maintenir + glisser = fondu), Looper Capture, Looper Playback, Swap Destination.
- **Groupes** (4 par page) : maintenir un encodeur + toucher les autres (1er tap follower, 2e lead & follow, 3e retiré) ; maintenir un follower + glisser = quantité.
- **Looper** : No Sync, Free Sync, Fixed Sync, lissage Wrap/Tail, tempo interne ou horloge MIDI externe ; tourner un encodeur qui boucle efface sa boucle ; les boucles s'effacent au changement de scène.
- **Presets** : 16 par scène (Shift → Prst), avec fondu optionnel.
- **MIDI entrant** : retour des valeurs CC, PC pour changer de scène/page, MIDI Learn dans les destinations.
