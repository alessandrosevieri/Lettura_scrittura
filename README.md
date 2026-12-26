# Parole in Pratica

Allenamento alla lettura e alla scrittura per ragazzi delle medie e delle superiori, con attenzione a chi è dislessico o disortografico.

**È un allenamento. Non è una terapia e non dà diagnosi.**

Questo è un **prototipo**: ci sono tre argomenti completi: **doppie**, **frasi** e **testi** (con le mappe). Gli altri arriveranno dopo la prova con i ragazzi e il parere di un logopedista.

Funziona nel browser, su computer, tablet e telefono. Tutto sta in `index.html`, senza librerie.

## Che cosa c'è

- **Turno di oggi**: quattro parole, quattro frasi e due domande su un testo. Si può scegliere di allenare solo le doppie, solo le frasi o solo i testi (quattro domande su due testi). Quello che si sbaglia torna il giorno dopo.
- **Lezione**: otto gradini per argomento, cinque fasi (da dove partiamo, capire, insieme, da solo, correggi Ernesto) e la lettura ad alta voce, valutata da chi insegna.
- **Scrivi tu** (solo nelle frasi): sedici spunti per scrivere un testo breve. L'app controlla maiuscole, segni, lunghezza delle frasi e la parola richiesta. Il resto lo legge chi insegna.
- **Fai la mappa** (solo nei testi): si costruisce una mappa concettuale da un testo dell'app o da un testo proprio, poi si passa al riassunto. L'app controlla la forma della mappa, non il contenuto.
- **Storie** a bivi: La festa del signor Bruno (doppie), La visita dell'ispettrice (frasi), Il forno nuovo (testi).
- **Come leggo meglio**: carattere, grandezza, spazi, sfondo, velocità della voce.
- **Comandi per chi insegna**: difficoltà, dettato fatto dall'adulto, errori, compiti, schede da stampare, diario.

### Doppie

| Gradino | Argomento |
|---|---|
| 1 | Pala o palla (coppie di parole vere) |
| 2 | Una doppia |
| 3 | Due doppie, parole lunghe |
| 4 | Dove la doppia non va: -zione, -gione, -bile |
| 5 | Prefissi: soprattutto, raffreddare |
| 6 | Vorremo o vorremmo |
| 7 | Menu, moduli, cartelli |
| 8 | Rileggere |

### Frasi

| Gradino | Argomento |
|---|---|
| 1 | Chi fa che cosa |
| 2 | Pezzi in ordine |
| 3 | Qui ci va un punto |
| 4 | Perché, quindi, ma |
| 5 | Che, dove, a cui |
| 6 | Parole d'accordo (verbi e tempi) |
| 7 | Virgole e altri segni |
| 8 | Messaggi chiari |

### Testi

| Gradino | Argomento |
|---|---|
| 1 | Di che cosa parla |
| 2 | Trovare l'informazione |
| 3 | Parole e rimandi |
| 4 | Quello che non è scritto |
| 5 | L'idea principale |
| 6 | Prima, dopo, perché |
| 7 | Leggere una mappa |
| 8 | Il riassunto |

## L'archivio

- **Doppie**: 400 parole, 50 per gradino, ognuna con la sua frase, e 64 biglietti di Ernesto.
- **Frasi**: 240 esercizi, 30 per gradino, 48 biglietti di Ernesto e 16 spunti per scrivere.
- **Testi**: 32 testi brevi con 8 domande ciascuno, 256 in tutto, e 24 fogli letti male da Ernesto.
- **Messaggi finali**, quando nel turno non ci sono i testi: 22 domande e 22 frasi da ordinare.

Nella simulazione, con un turno al giorno, prima di finire le novità passano circa:

| Che cosa si allena | Parole | Frasi | Domande sui testi |
|---|---|---|---|
| Tutto | 198 turni | 118 turni | 199 turni |
| Un solo argomento | 66 turni | 47 turni | 96 turni |

Lo stesso testo torna più volte, ma con domande diverse. La lezione usa lo stesso archivio, quindi chi fa anche lezione lo finisce prima.

## I codici

| Codice | Comincia con | A cosa serve |
|---|---|---|
| Compiti | `DOP-C`, `FRA-C`, `TES-C` | Chi insegna lo manda al ragazzo |
| Ritorno | `DOP-R`, `FRA-R`, `TES-R` | Il ragazzo lo manda a chi insegna. Non contiene nomi |
| Progressi | `PIP1` | Sposta tutto su un altro dispositivo. Contiene soprannome e diario |

## Ripasso

- Una parola o una frase giusta torna dopo 3, 7, 16 e 35 giorni. Una sbagliata torna il giorno dopo.
- Il livello di un gradino sale con 8 risposte giuste in 2 giorni diversi, poi con 20 in 4 giorni. Per i testi bastano 4, poi 10. Non scende mai.

## Dati

I dati restano nel browser (`parole-in-pratica-v1`). L'app non invia niente a nessuno. La voce è quella del dispositivo.

## Per chi modifica

Le parole sono in `ARCH`, i testi da capire in `CAP`, le frasi da ordinare in `ORD`, i biglietti di Ernesto in `ERN`, le spiegazioni in `LEZ`, la storia in `STORIA`, i disegni in `SCENE`. Per le frasi: `ARCHF`, `ERNF`, `LEZF`, `SCRIVI`, `STORIAF`. Per i testi: `TESTI`, `ERNT`, `LEZT`, `STORIAT`. La posizione di una parola nell'archivio è il suo numero nei salvataggi: non cambiare l'ordine e non togliere righe. Se cambia il formato dei dati, la conversione va in `migra()`.

## Versioni precedenti

Ogni versione importante resta in un ramo: `versione-1-doppie` è quella con le sole doppie. `versione-2-frasi` è quella con doppie e frasi.
