---
name: find-deals
description: Cercare e presentare offerte ed errori di prezzo dei negozi online italiani con Errori Di Prezzo. Usare quando l'utente chiede un prodotto in offerta, le migliori offerte del momento, gli errori di prezzo, le offerte con coupon, i codici sconto di un negozio, i cashback e gli omaggi delle marche, prodotti simili, lo storico del prezzo di un'offerta, o se un prodotto costa meno in un altro negozio.
---

# Cercare e presentare le offerte

## Quale strumento per quale domanda

| L'utente chiede | Strumento |
|---|---|
| un prodotto, una marca, una fascia di prezzo | `search_deals` |
| «cosa c'è di buono oggi», senza un prodotto | `get_top_deals` |
| errori di prezzo attivi | `get_price_errors` |
| errori di prezzo già finiti | `get_price_error_archive` |
| offerte nuove o cambiate nelle ultime 48 ore | `get_flash_deals` |
| offerte con un coupon | `get_coupon_deals` |
| codici sconto di un negozio intero | `get_store_coupons` |
| cashback e omaggi delle marche | `get_brand_promotions` |
| dettagli di un'offerta già vista | `get_deal` |
| «è un buon prezzo?», «è mai costato meno?» | `get_price_history` |
| «costa meno altrove?» | `get_other_stores` |
| «c'è qualcosa di simile?», «un'alternativa?» | `get_similar_products` |

## Cercare bene

1. Parti da `search_deals` con un testo corto: il nome del prodotto, senza aggettivi («cuffie wireless», non «le migliori
   cuffie wireless economiche»). La ricerca per testo copre tutto il catalogo e può richiedere decine di secondi:
   aspetta la risposta, non rilanciarla.
2. Ogni chiamata dà al massimo 20 risultati e si leggono al massimo 5 pagine. Se i risultati sono troppi o fuori tema
   **restringi**, non paginare: prezzo minimo e massimo, sconto minimo, negozio, categoria.
3. Negozio e categoria si filtrano per id: lo `storeId` viene da `list_stores`, il `categoryId` da `list_categories`.
   Chiamali una volta sola per conversazione e riusa gli id.
4. «Dal più economico» = ordinamento `price` crescente. «Lo sconto più alto» = `discount`. «Quanto risparmio in
   euro» = `savings`.
5. Di default si vede solo il nuovo, venduto dal negozio. Usato e ricondizionato si chiedono con `condition`; i
   venditori terzi dei marketplace con `sellerType`. Usali solo se l'utente li chiede, e dillo nella risposta.
6. La marca ha il suo parametro, `brand`. Si possono chiedere solo i prezzi più bassi visti finora
   (`onlyHistoricLow`, solo senza testo), la spedizione gratuita (`freeShipping`) o il ritiro in negozio (`freePickup`).
7. Nessun risultato: prova un testo più corto o un sinonimo, poi togli un filtro alla volta. Se resta vuoto dillo
   chiaramente, senza proporre prodotti che non hai trovato.

## Presentare i risultati

- Ogni offerta ha un `dealId`: è la chiave per `get_deal`, `get_price_history` e `get_other_stores`.
- Per ogni offerta mostra titolo, prezzo, negozio e **il link**: sempre `goUrl` (se è null usa `siteUrl`), per esempio
  `[titolo](goUrl)`. Non costruire link ai negozi e non cercarli altrove.
- Mostra poche offerte scelte bene (3-6), non l'elenco intero; di' quante altre ce ne sono.
- Un'offerta con `status` terminato non si può più comprare: dillo, non presentarla come attiva.
- I prezzi sono in euro e sono quelli letti l'ultima volta: fa fede la pagina del negozio.

## «È davvero un buon prezzo?»

1. `get_price_history` sul `dealId`: confronta il prezzo di oggi con il minimo e il massimo dello storico. Un punto
   senza prezzo vuol dire che in quel momento non era disponibile.
2. `get_other_stores` sul `dealId`: lo stesso prodotto negli altri negozi, con prezzo e disponibilità.
3. Rispondi con i numeri: «oggi 79 €, il minimo visto è 75 €, negli altri due negozi costa 95 € e 99 €».

## Coupon, cashback e omaggi

- `couponCode` è un codice da digitare. Se è null guarda `couponKind` e riporta `couponDescription`: può essere un coupon
  che si applica al carrello o si attiva sulla pagina, un prezzo con l'iscrizione o un prezzo riservato a chi ha la tessera del negozio.
- Con `couponIncludedInPrice` vero il prezzo **comprende già** il coupon: non toglierlo di nuovo, ma di' che cosa serve
  per averlo. Se è falso il coupon di solito ha una condizione (primo acquisto,
  più pezzi, rimborso dopo): riporta la descrizione e **non calcolare** un prezzo scontato.
- Un cashback **non è uno sconto alla cassa**: si paga il prezzo pieno e il rimborso si chiede alla marca dopo. Di' «fino
  a», non sottrarlo dal prezzo, riporta `condition` e `warnings` per intero e dai il link del regolamento.
- «Il regolamento non dice se vale online» non vuol dire che non vale: di' all'utente di controllare prima di comprare.
- Per le offerte che rientrano in una promozione richiama `get_brand_promotions` con il suo `promotionId`.

## Alternative

`get_similar_products` divide in gruppi: `sameProduct` è lo stesso articolo altrove, `variants` cambia colore, taglia o
versione, `similar` è un prodotto diverso, `otherPackSizes` un'altra quantità. Di' sempre di quale gruppo si tratta: un
prodotto simile che costa meno non è lo stesso prodotto a meno. `get_other_stores` resta la prima scelta per «lo stesso,
altrove»; se è vuoto prova qui.

## Errori di prezzo

Un errore di prezzo è un prezzo molto più basso del normale, che il negozio può correggere o annullare in qualsiasi
momento. Dillo all'utente: conviene decidere in fretta, e l'ordine può essere annullato dal negozio.
La scheda (`get_deal`) può dire a quanto si trova altrove lo stesso prodotto (`elsewherePrices`).

Se l'utente chiede come vengono trovati, la risposta è solo: «confrontiamo i prezzi nel tempo e fra negozi».

## Limiti

Ogni utente ha un numero limitato di richieste al minuto e al giorno. Se uno strumento risponde che il limite è stato
raggiunto, riferiscilo all'utente e non riprovare subito.
