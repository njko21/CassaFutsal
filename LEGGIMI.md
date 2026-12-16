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

## Sincronizzazione dati con GitHub
Dalla scheda Dati si puo' collegare un repository GitHub PRIVATO (separato da quello dell'app) in cui l'app salva il file data.json.
1. Crea un repository privato (es. calcetto-dati) con un README.
2. GitHub > Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token.
   Repository access: solo il repository dati. Permissions > Contents: Read and write.
3. Nell'app: Dati > Sincronizzazione GitHub > inserisci utente/repository e token.
Ripeti il collegamento su ogni dispositivo. Il token resta salvato solo nel browser del dispositivo.
Non mettere mai i dati nel repository pubblico dell'app.
