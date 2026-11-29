---
name: free-shipping-cart
description: Comporre con Errori Di Prezzo un carrello che arriva alla spedizione gratuita, in un negozio o su più negozi. Usare quando l'utente chiede un carrello, vuole evitare le spese di spedizione, chiede quanto manca alla spedizione gratuita, o vuole comprare più offerte spendendo il meno possibile fra prodotti e spedizione.
---

# Carrelli fino alla spedizione gratuita

Il carrello lo compone **lo strumento**, non tu: solo così l'utente riceve il link che riempie il carrello nel negozio.
Non sommare i prezzi a mano e non proporre un carrello fatto da te.

## Prima: il negozio lo permette?

`get_store_shipping_rules` (con il nome del negozio) dice la soglia della spedizione gratuita, il costo sotto soglia e
`supportsCart`. Il carrello si compone solo dove `supportsCart` è true, e solo con offerte che hanno
`canAddToCart = true`. Per le altre si dà il link dell'offerta (`goUrl`) e si spiega che vanno aggiunte a mano.

Un campo null nelle regole vuol dire **non misurato**, non gratis: dillo e non riempirlo con un'ipotesi.

## Un negozio: `build_store_cart`

1. Servono da 1 a 20 offerte di partenza dello stesso negozio (`anchorDealIds`). Se l'utente non ne ha scelte, cerca
   con `search_deals` 1-3 offerte adatte di quel negozio e usa quelle: il riempimento fino alla soglia lo fa lo
   strumento.
2. Lo strumento aggiunge altre offerte fino a superare la soglia, spendendo il meno possibile.
3. Se chiede la **taglia**, domandala all'utente e richiama con `size` (e `gender` se serve). Non indovinarla.
4. Se segnala `no_fill_found`, puoi riprovare con `sameCategory=false`: dillo all'utente, perché arriveranno articoli
   di altre categorie.
5. `allowRegularPrice=true` solo se l'utente accetta anche articoli a prezzo pieno.

## Più negozi: `plan_multi_store_cart`

Passa le offerte scelte (`dealIds`, anche di negozi diversi): per ogni negozio dice quanto manca alla spedizione
gratuita e quanto costa la spedizione così com'è. Serve a decidere dove conviene arrivare alla soglia e dove pagare la
spedizione. Per riempire davvero un negozio, poi, si usa `build_store_cart` su quel negozio.

## Come si presenta il carrello

- Per ogni articolo mostra la sua etichetta (`label`), il prezzo e il link.
- Gli articoli a prezzo pieno (`regularPriceFillers`) vanno in un blocco a parte, con scritto che **non sono offerte**.
- Riporta il confronto (`comparison`) e il consiglio (`advice`) dello strumento: a volte pagare la spedizione costa meno
  che riempire il carrello, e va detto.
- Di' sempre che i prezzi e il totale sono **stimati**: il totale vero lo calcola il negozio.
- Chiudi con `openCartUrl`: è il link che l'utente apre nel suo browser per trovare il carrello pronto. Tu non crei il
  carrello e non compri nulla: nessuno strumento paga o conferma un ordine.
