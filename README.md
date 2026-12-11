# Spesa Facile — v2

Nuova versione, riscritta da zero, della lista della spesa italiana **Spesa Facile**
(repository originale: `VeloLaserArt/SpesaFacile`, un unico `index.html` PWA con
localStorage, liste per supermercato, categorie, preferiti, ricorrenti, budget,
storico, export/import e tessere fedeltà con codice a barre).

Questa v2 **non copia il codice originale**: è un'implementazione nuova e più
pulita, in un unico file autocontenuto.

## Aprire l'app

Apri `index.html` in un browser (anche da file locale) oppure pubblicalo come
pagina statica, ad esempio con GitHub Pages. Non serve nessun server né
installazione.

## Cosa migliora rispetto alla v1

- **Grafica moderna:** tema chiaro/scuro, tipografia pulita, pulsanti grandi
  (min. 48 px) pensati per il telefono, chip dei supermercati con iniziali
  colorate (Aldi, Bennet, Carrefour, Conad, Coop, Esselunga, Eurospin, Iperal,
  Lidl, Sigma, MD, Penny, Altro) e categorie con icona e colore.
- **Usabilità:** aggiunta rapida con suggerimenti intelligenti (preferiti e
  ricorrenti prima, ricerca per nome), ricerca/filtro per categoria e per
  stato, stepper per le quantità, prezzo per prodotto con totale corrente e
  barra del budget, spunta grande per segnare i prodotti presi, trascina per
  riordinare, swipe a sinistra per eliminare, annulla (undo), duplica lista,
  cancella i prodotti presi, preferiti, prodotti ricorrenti e storico delle
  spese passate con “Ripeti”.
- **Condivisione senza server:** il pulsante “Condividi” crea un link che
  contiene la lista nell'hash dell'URL (`#s=…`): chi lo apre può importarla.
  In più: copia del link, Web Share API dove disponibile, copia della lista
  in testo semplice, export/import di tutte le liste in JSON.
- **PWA di base:** manifest inline, salvataggio in `localStorage`, funziona
  offline dopo il primo caricamento per quanto riguarda i dati. La
  registrazione di un service worker (`sw.js`) è tentata in modo protetto:
  in un singolo file HTML non è possibile registrarne uno inline, quindi
  l'app funziona anche senza; per l'offline completo della pagina basta
  aggiungere un `sw.js` accanto a `index.html` (facoltativo, non incluso).

## Privacy

Nessuna dipendenza esterna (solo caratteri di sistema), nessun tracciamento,
nessun server: i dati restano nel browser del dispositivo. La condivisione
avviene solo quando l'utente copia o invia il link.

## Limiti noti

- La condivisione via link ha un limite pratico di lunghezza dell'URL: liste
  molto lunghe (centinaia di prodotti) potrebbero superare il limite di alcuni
  browser/app di messaggistica; in quel caso usare l'export JSON.
- I loghi dei supermercati sono resi come iniziali colorate, non come immagini
  dei marchi, per restare in un unico file senza asset esterni.
- Il service worker non è incluso (vedi sopra): per installare l'app come PWA
  completa serve un `sw.js` separato.
- I prezzi sono stime inserite dall'utente, non prezzi reali dei negozi.
