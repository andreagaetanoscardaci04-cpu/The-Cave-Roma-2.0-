# The Cave Roma — Sito CrossFit & HYROX

Sito one-page per **The Cave**, box CrossFit® e HYROX a Roma (sedi Mandrione e Cinecittà).
L'obiettivo è replicare la **struttura del sito di riferimento Standout CrossFit**, in particolare
la **versione mobile** (la priorità assoluta: ~99% del traffico è da telefono), adattata al
brand The Cave (nero e giallo).

## Come aprire in Cursor
1. Apri questa cartella in Cursor (File > Open Folder).
2. Per vedere l'anteprima: apri `index.html` con un Live Server, oppure trascina il file nel browser.
   (Consigliato: estensione "Live Server" di VS Code/Cursor, così le immagini si caricano.)
3. Lavora con Claude nel terminale di Cursor (Claude Code) per modificare il sito.

## Struttura file
```
cave-project/
├── index.html                  # il sito (un unico file, CSS incluso in <style>)
├── README.md                   # questo file
├── reference/
│   ├── standout-desktop.png    # screenshot reference desktop
│   └── standout-mobile.jpeg    # screenshot reference mobile (LA PRIORITÀ)
└── src/assets/images/          # foto del box (webp)
    ├── group-photo.webp            # gruppo di persone (hero attuale)
    ├── box-empty-wide.webp         # box vuoto, righe gialle a terra
    ├── coaching-session.webp       # sessione con coach, molte persone
    ├── coach-deadlift.webp         # coach + ragazza allo stacco
    ├── rowers-yellow-wall.webp     # rower con parete gialla
    ├── hall-industrial.webp        # sala industriale vuota
    ├── backlift-oval-logo.webp     # schiena + logo oval THE CAVE
    └── entrance-blor-fisheye.webp  # ingresso BLOR (fisheye)
```

## Stato attuale
Il sito è una prima bozza che riprende le sezioni di Standout (hero, barra WOD, due griglie
icone, mosaico con pannello brand, split "Non è una palestra", programmi, orari, convenzione
forze, recensioni, CTA finale, sedi, footer). **Non è ancora fedele** alla reference mobile:
va rifinito sezione per sezione confrontando con `reference/standout-mobile.jpeg`.

## Cose da rifinire (priorità mobile)
- Allineare ogni sezione mobile alla `reference/standout-mobile.jpeg` (spaziature, proporzioni,
  ordine dei blocchi, dimensioni testi).
- La barra WOD su mobile è una striscia gialla con data statica; su Standout è un widget
  collegato al gestionale (non replicabile senza quel sistema).
- Sostituire/riposizionare le foto nei punti giusti.
- P.IVA nel footer è ancora `[da inserire]`.

## Dati brand (per riferimento)
- Sedi: Mandrione (Via del Mandrione 105, 00181 Roma — 300 m²) · Cinecittà (Via Silicella 103, 00169 Roma — 600 m²)
- Tel unico: 339 643 8066 · Email: thecavecfmandrione@gmail.com
- 900 m² totali · 12 coach · rating Google 4.85 · attrezzatura Rogue® e BLOR®
- Programmi: CrossFit®, HYROX, Open Gym, Personal Training
- Convenzione 10% Forze Armate e Forze dell'Ordine
- Palette: nero #070706, giallo #f4c400
- Font: Barlow Condensed (titoli), Oswald (label), Inter (testo)

## Note tecniche
- Tutto il CSS è dentro `<style>` in `index.html`. I breakpoint mobile sono in fondo:
  `@media(max-width:760px)` (mobile principale) e `@media(max-width:380px)` (telefoni piccoli).
- Le immagini ora sono file linkati (non più base64), quindi vanno servite da un web server
  locale (Live Server) per vedersi correttamente.
