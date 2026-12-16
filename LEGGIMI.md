# Cassa calcetto

App web (PWA) per gestire la cassa comune del gruppo di calcetto.
Tutti i dati restano nel browser del dispositivo, niente cloud.

## Contenuto
- index.html: l'app (HTML, CSS e JavaScript in un unico file)
- manifest.json, sw.js, icons/: servono per installarla come app e farla funzionare offline

## Come metterla online (gratis) e installarla
1. Carica la cartella su un hosting statico HTTPS, ad esempio GitHub Pages, Netlify Drop (app.netlify.com/drop) o Cloudflare Pages.
2. Apri l'indirizzo da Chrome su Android.
3. Menu ⋮ > "Installa app" oppure "Aggiungi a schermata Home".

## Uso solo locale (senza hosting)
Copia index.html sul telefono e aprilo con Chrome. Funziona, ma non si installa come app
e il salvataggio dei dati puo' dipendere da come apri il file.

## Attenzione ai dati
- I dati sono legati all'indirizzo da cui apri l'app: se cambi indirizzo o hosting, la trovi vuota.
- Prima di spostare l'app, esporta "Backup completo" dalla scheda Dati e ripristinalo dopo sul nuovo indirizzo.
- Se cancelli i dati di Chrome, perdi tutto: fai backup periodici.
