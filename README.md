# Regole del 730 per Bilancino

Qui ci sono **solo le regole pubbliche del 730**, un file per anno dei redditi
(`regole730_2026.json` = redditi del 2026, dichiarazione del 2027): aliquote,
franchigie, tetti di spesa e i punti della CU da leggere. Sono le stesse per
tutti e non contengono nessun dato personale.

L'app Bilancino legge questi file **solo quando premi «Cerca regole
aggiornate»** (Report > 730 > Regole). La richiesta è una semplice lettura:
l'app non invia niente. Il file viene controllato e usato solo dopo che hai
visto cosa cambia e hai premuto «Usa queste regole».

## Come si aggiornano

Quando l'Agenzia delle Entrate pubblica le istruzioni del 730:

1. si cambiano nel file dell'anno i numeri cambiati;
2. si mettono `"stato": "ufficiale"` e la data in `"aggiornato"` (aaaa-mm-gg);
3. si salva qui con lo stesso nome.

L'app considera più recente un file ufficiale rispetto a uno provvisorio e,
a parità, quello con la data di aggiornamento più recente.
