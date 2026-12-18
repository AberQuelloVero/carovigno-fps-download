# Carovigno FPS - download

Spara in Carovigno(BR).

Le versioni giocabili sono nella sezione **Releases**: scarica lo zip, scompattalo e apri `Gioca.exe`.
Il codice del gioco non e' in questo repository.

## C'è una versione web di prova

Il gioco esportato per il browser e' nel file [`web-prova/carovigno-fps-web-prova.zip`](web-prova/carovigno-fps-web-prova.zip) (30 MB).

Come provarla:

1. Scarica lo zip e scompattalo.
2. Dalla cartella `carovigno-fps-web` avvia un server HTTP locale, per esempio con Python:

       python -m http.server 8080

3. Apri `http://localhost:8080/index.html` in Chrome o Edge (serve WebGL 2).

Non apre bene da doppio clic su `index.html` (`file://`): serve il server. Problema noto: dopo qualche decina di secondi puo' comparire un errore sulla texture `tetto_lastre.png` e il gioco si blocca.

Mappa (c) OpenStreetMap contributors (ODbL). Foto: Mapillary contributors, CC BY-SA 4.0.
