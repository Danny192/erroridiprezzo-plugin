---
name: price-alerts
description: Creare, elencare e spegnere gli avvisi di prezzo di Errori Di Prezzo e leggere le notifiche dell'utente. Usare quando l'utente dice «avvisami quando scende», «fammi sapere se torna disponibile», chiede quali avvisi ha, vuole toglierne uno o chiede se è scattato qualcosa.
---

# Avvisi di prezzo

Gli avvisi vivono sull'account dell'utente: sono gli stessi che vede sul sito e nell'app, dove arrivano le notifiche.

## Creare un avviso: `create_price_alert`

1. Serve il `dealId` dell'offerta. Se l'utente nomina un prodotto, prima trovalo con la ricerca delle offerte e
   fagli confermare qual è.
2. La soglia è **una** delle due: un prezzo obiettivo in euro («sotto i 50 €») oppure un calo in percentuale rispetto
   a oggi («se scende del 20 %»). Se l'utente non dice la soglia, chiedila: non sceglierla tu.
3. Di default avvisa anche quando l'offerta torna disponibile.
4. È una scrittura sull'account: fai ciò che l'utente ha chiesto, una volta, e conferma con prodotto e soglia.
   Conserva il `favoriteId` della risposta: serve per spegnere l'avviso.

## Vedere e spegnere

- `list_my_alerts`: gli avvisi attivi (i 20 preferiti più recenti che ne hanno uno).
- `remove_alert` con il `favoriteId`: spegne l'avviso. Il prodotto **resta nei preferiti** di sito e app: dillo, e
  di' che da lì si toglie del tutto.
- `get_my_notifications`: le notifiche già arrivate, dalle più recenti.

## Cosa dire all'utente

L'avviso arriva come notifica sul sito e nell'app, non in questa chat: l'assistente non viene richiamato quando il
prezzo scende. Per sapere se è scattato qualcosa basta chiederlo, e si leggono le notifiche.
