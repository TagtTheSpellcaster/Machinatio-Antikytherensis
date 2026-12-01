# Machinatio Anticytherensis

![Versione](https://img.shields.io/badge/versione-1.1.1-b08a45)
![Formato](https://img.shields.io/badge/formato-HTML%20singolo-lightgrey)
![Rete](https://img.shields.io/badge/rete-non%20necessaria-lightgrey)

Emulatore cinematico del Meccanismo di Antikythera in un unico file HTML (Canvas 2D), per studenti delle scuole medie inferiori e superiori. Fa parte della serie OFFICINA DEGLI ENIGMI (Machina N° 014). Il piè di pagina riporta «OFFICINA DEGLI ENIGMI · Machina N° 014» e «VERSIONE 1.1.1».

L'applicazione di partenza è stata fornita dall'autore (versione 0.9). Grafica e struttura sono rimaste quelle originali; le modifiche riguardano tutorial, correzioni dei contenuti e del modello, font.

## Contenuto

- **Cinque viste**: complessiva (fronte e retro), perno e asola (anomalia lunare), ciclo metonico e callippico, Saros ed Exeligmos, zodiaco/calendario/fasi.
- **Controlli**: manovella trascinabile, avvia/pausa, inverti marcia, +1 giorno, +1 mese sinodico, +1 anno, azzera, velocità; interruttori per ingranaggi interni, vettori e sigle.
- **Percorso guidato** (6 passi, sempre in cima alla barra laterale): manovella e tempo; il Sole e l'anno; la Luna e le fasi; la Luna non è regolare; 19 anni e 235 mesi; le eclissi. Ogni passo ha «Prova», «Mostra», Avanti e Indietro, e porta vista e data nella posizione giusta.
- **Introduzione storica** (scheda 1): ritrovamento, che cosa resta, datazione e scopo, funzionamento generale, fronte e retro, glossario.
- **Etichette di affidabilità** nelle tabelle: *misurato*, *stimato*, *ricostruito*.
- **Valori e opzioni fuori dall'area di disegno**: tempo trascorso, longitudini, fasi e interruttori stanno in una fascia sopra il disegno e non coprono più gli ingranaggi (nell'originale erano sovrapposti).
- **File autonomo**: font Inter e JetBrains Mono (latino e greco) incorporati. Nessuna richiesta di rete. L'originale non usava Tailwind: non è stato aggiunto.

## Correzioni rispetto all'originale

1. **Segno dell'equazione del centro**: nel calcolo era invertito rispetto al disegno e alla teoria lunare. Ora Δλ = φ − θ è negativo fra apogeo e perigeo. Il verso della velocità istantanea era già corretto.
2. **Perno e asola**: distanza fra gli assi 1,1 mm (era 1,3), variazione massima circa 6,6° (era 7,78°); velocità +12,9% al perigeo e −10,3% all'apogeo (erano +15,7% e −11,9%).
3. **Precessione degli apsidi**: usato il rapporto del meccanismo, 0,112579655 giri/anno (8,88 anni), non 8,8474.
4. **Ciclo di Callippo**: spiegazione aritmetica corretta (4 × 6940 = 27760; 76 × 365,25 = 27759).
5. **b1**: indicata come stima (219–225); 224 resta valore nominale per la manovella disegnata.
6. **Tabelle dei denti**: tolte le ruote non verificate (b3, l1, m1, n1, p1, q1, f1, f2, g1, h1, i1). Il numero di denti di e3 è dichiarato non confermato.
7. **Eclissi del Saros**: la tabella originale, con ore inventate, è sostituita da un calcolo semplificato (periodi medi e limiti dai nodi: Sole entro 17°, Luna entro 11°), dichiarato come tale. Non riproduce i glifi incisi.
8. **Quadrante dei giochi**: settori numerati da 1 a 4 (i nomi un-per-quadrante dell'originale non corrispondevano alle iscrizioni).
9. **Ipotesi dichiarate**: sferetta di fase, differenziale, anello egizio mobile, quadrante callippico; pianeti non simulati.
10. **Mese sinodico** del pulsante +1 mese coerente con l'anno usato (29,5306 giorni); contatore del tempo corretto sui multipli esatti dell'anno.

## Verifiche

Verificato con test automatici (Chromium, Playwright): nessun errore di script e nessuna richiesta di rete; font incorporati caricati; 5 viste; 6 passi del percorso (viste, date, valori mostrati; passo 5 e 6 con il risultato indicato nella «Prova»); equazione del centro −6,54° a un quarto d'anomalia; nessuna barra di scorrimento orizzontale a 375, 768 e 1366 px; layout a tutta altezza con piè di pagina a 1366×768.
Verificato su fonti (WebFetch): Freeth et al. 2006 (Nature), supplemento Freeth 2008 (solo parte del testo), Scientific American, CACM: ritrovamento 1900/1901, 82 frammenti, 30 ingranaggi, datazione 70–50 a.C. del relitto e 205–50 a.C. del meccanismo, 235 e 223 divisioni, 125+110 mesi, o1 = 60 denti, k1/k2 = 50 denti, assi distanti circa 1,1 mm, 0,112579655 giri/anno.

Non verificato:
- Dal solo ricordo: conservazione dei frammenti ad Atene, Price 1974 con 27 ingranaggi (la fonte consultata lo conferma), AMRP dal 2005 con tomografia, glossario e valori astronomici (mesi, equazione del centro 6,3°), Metone 432 a.C. e Callippo IV sec. a.C.
- Conteggi di b2, c1, d1, d2 (citati da fonti secondarie), e dettagli della catena di ruote: lo schema dell'app è semplificato.
- Il supplemento Freeth 2008 è stato letto solo in parte: la tavola completa dei denti non è stata controllata.
- Soglie 17° e 11° del calcolo delle eclissi: scelte approssimative, non tarate sulle iscrizioni.
- Dispositivi reali, tocco, Safari, Firefox; comprensibilità dei testi per le scuole non provata. Su schermi stretti (375 px) l'area di calcolo resta tagliata a destra (difetto già presente nell'originale, non corretto).
- Alcune etichette si sovrappongono nelle viste (già nell'originale, non corretto).

## Cronologia delle versioni

- **0.9**: applicazione fornita dall'autore.
- **1.0**: nome Machinatio Anticytherensis, percorso guidato, introduzione storica, correzioni elencate sopra, font incorporati.
- **1.0.1**: valori e interruttori spostati fuori dall'area di disegno.
- **1.0.2**: nome Machinatio Anticytherensis; caselle dei valori a larghezza fissa; manovella sempre intera nell'area di disegno, scritta sopra.
- **1.0.3**: sovrapposizioni nelle viste corrette (quadranti ausiliari, titoli delle spirali, ruote, legenda del Saros, testo sotto il grafico); segno «+-0.0%» corretto.
- **1.0.4**: più spazio fra il quadrante callippico e il titolo della spirale del Saros nella vista complessiva.
- **1.1**: tooltip nello stile dell'app su schede, interruttori, pulsanti di controllo, cursore di velocità, pulsanti del percorso guidato e manovella; opzione «Mostra tooltip» accanto a «Sigle ruote dentate» (ricordata nel browser).
- **1.1.1**: tolto l'anno dal piè di pagina (il meccanismo fu scoperto nel 1900).

## Licenza

Da definire con l'autore.

---
OFFICINA DEGLI ENIGMI · Machina N° 014 · VERSIONE 1.1.1
