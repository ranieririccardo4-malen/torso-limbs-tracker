# Torso / Limbs Tracker — App iPhone Offline (PWA Zero-Cloud)

Pacchetto pronto per installare **Torso / Limbs Tracker** come app autonoma sulla schermata Home del tuo iPhone, con salvataggio locale persistente (IndexedDB + doppio localStorage + snapshot automatici) e zero cloud per i tuoi dati personali.

## Contenuto del pacchetto
- `index.html` — L'intera app offline (zero dipendenze esterne, zero timer, zero cloud)
- `manifest.json` — Configurazione PWA per schermata Home iOS
- `sw.js` — Service Worker offline-first (funziona anche in modalità aereo)
- `icon-180.png`, `icon-192.png`, `icon-512.png` — Icone native ad alta risoluzione per iPhone

## Perché serve un link HTTPS statico (e perché i tuoi dati restano 100% sul telefono)
Su iPhone, aprire un file `.html` direttamente dall'app **File** usa una sandbox temporanea che iOS cancella alla chiusura e non permette "Aggiungi alla schermata Home".
Caricando questa cartella su un hosting statico gratuito (es. **Netlify Drop**, **Cloudflare Pages** o **GitHub Pages**):
- Il server ospita **solo** la pagina vuota dell'app.
- **Nessun dato di allenamento viene mai inviato online**: tutto resta salvato nella memoria locale dell'iPhone.
- Una volta installata in Home, l'app si apre a schermo intero anche **senza internet** e mantiene tutti i dati salvati anche dopo chiusura forzata e riavvio del telefono.

## Installazione rapida su iPhone (2 minuti)
1. Carica la cartella `torso-limbs-pwa` (o lo `.zip`) su uno di questi servizi gratuiti:
   - **Netlify Drop**: vai su https://app.netlify.com/drop e trascina la cartella.
   - **Cloudflare Pages**: crea un progetto Pages → *Direct Upload* → carica lo `.zip`.
   - **GitHub Pages**: carica i file in un repository e attiva *Settings → Pages*.
2. Apri il link `https://...` ottenuto su **Safari** del tuo iPhone (non Chrome).
3. Tocca il pulsante **Condividi** (icona quadrato con freccia in alto) → **Aggiungi alla schermata Home** → **Aggiungi**.
4. Apri l'app dalla nuova icona **Torso/Limbs** sulla schermata Home.
5. Per sicurezza periodica, usa **Scheda & Dati → Esporta JSON / CSV** per salvare una copia di backup nell'app File di iPhone.
