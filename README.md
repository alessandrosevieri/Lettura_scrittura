# Parole in Pratica

Allenamento alla lettura e alla scrittura per ragazzi delle medie e delle superiori, con attenzione a chi è dislessico o disortografico.

**È un allenamento. Non è una terapia e non dà diagnosi.**

Questo è un **prototipo**: c'è un solo argomento completo, le doppie. Gli altri arriveranno dopo la prova con i ragazzi e il parere di un logopedista.

Funziona nel browser, su computer, tablet e telefono. Tutto sta in `index.html`, senza librerie.

## Che cosa c'è

- **Turno di oggi**: dieci parole e un messaggio da capire, oppure una frase da rimettere in ordine. Chi sbaglia una parola la ritrova il giorno dopo.
- **Lezione**: otto gradini, cinque fasi (da dove partiamo, capire, insieme, da solo, correggi Ernesto) e la lettura ad alta voce, valutata da chi insegna.
- **La festa del signor Bruno**: storia comica a bivi.
- **Come leggo meglio**: carattere, grandezza, spazi, sfondo, velocità della voce.
- **Comandi per chi insegna**: difficoltà, dettato fatto dall'adulto, errori, compiti, schede da stampare, diario.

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

## L'archivio

400 parole, 50 per gradino, ognuna con la sua frase. In più 22 domande su brevi testi, 22 frasi da ordinare e 64 biglietti di Ernesto. Nella simulazione, con un turno al giorno le parole nuove durano circa 65 turni. La lezione usa le stesse parole, quindi chi fa anche lezione le finisce prima.

## I codici

| Codice | Comincia con | A cosa serve |
|---|---|---|
| Compiti | `DOP-C` | Chi insegna lo manda al ragazzo |
| Ritorno | `DOP-R` | Il ragazzo lo manda a chi insegna. Non contiene nomi |
| Progressi | `PIP1` | Sposta tutto su un altro dispositivo. Contiene soprannome e diario |

## Ripasso

- Una parola giusta torna dopo 3, 7, 16 e 35 giorni. Una sbagliata torna il giorno dopo.
- Il livello di un gradino sale con 8 parole giuste in 2 giorni diversi, poi con 20 in 4 giorni. Non scende mai.

## Dati

I dati restano nel browser (`parole-in-pratica-v1`). L'app non invia niente a nessuno. La voce è quella del dispositivo.

## Per chi modifica

Le parole sono in `ARCH`, i testi da capire in `CAP`, le frasi da ordinare in `ORD`, i biglietti di Ernesto in `ERN`, le spiegazioni in `LEZ`, la storia in `STORIA`, i disegni in `SCENE`. La posizione di una parola nell'archivio è il suo numero nei salvataggi: non cambiare l'ordine e non togliere righe. Se cambia il formato dei dati, la conversione va in `migra()`.
