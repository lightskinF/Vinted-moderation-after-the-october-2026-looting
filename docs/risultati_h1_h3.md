# Risultati sul database UE (H1-H3)

*Nota scritta il 10 dicembre 2026. Riassume i rapporti generati dal codice (`reports/placebo.md`, `reports/robustezza.md`, `reports/serie_evento.md`, `reports/qualita_tdb.md`), che restano la fonte dei numeri. Il questionario (H4, H5) è ancora aperto: i suoi risultati arriveranno dopo la chiusura, il 31 gennaio 2027.*

## In breve

- Nella finestra prestabilita (17-31 ottobre 2026), le restrizioni sugli account dichiarate da Vinted sono diventate molto più automatiche di quanto la serie si muova normalmente: H2a e H2b sono **sostenute**. Il volume totale dei provvedimenti non è cambiato oltre il normale (H1) e l'origine delle segnalazioni non dà un risultato utilizzabile (H3).
- Il cambiamento non segue subito i saccheggi: arriva con un **salto netto il 30 ottobre**, 13 giorni dopo. Dal 31 ottobre al 5 novembre il 74% delle restrizioni account è deciso interamente da un sistema automatico, contro il 5% dei giorni precedenti. L'ondata si chiude verso il 18 novembre e dai primi di dicembre la quota è intorno al 2%.
- **Non si può dire che il cambiamento sia una risposta ai saccheggi.** Il salto è un cambio strutturale dentro la finestra dell'evento e, per la regola fissata in anticipo, questo esclude il livello causale.

## Cosa si è misurato

Ogni provvedimento di moderazione che Vinted prende nell'UE (rimozione di un annuncio, sospensione o chiusura di un account) va dichiarato nel DSA Transparency Database, con alcuni campi: tipo di provvedimento, se il problema è stato rilevato da un sistema automatico, se la decisione è stata presa da un sistema automatico, chi ha fatto la segnalazione. Lo studio usa tutte le dichiarazioni di Vinted dal 1° luglio 2025 (76,8 milioni fino al 9 dicembre 2026).

Ipotesi, soglie e codice sono stati registrati su OSF il 22 ottobre 2026, prima di guardare i dati dal 17 ottobre in poi (https://osf.io/4grmp). Ogni ipotesi confronta la finestra dell'evento (17-31 ottobre, 15 giorni) con 436 finestre di 15 giorni dello storico, prese prima dell'evento: è la distribuzione placebo, che mostra quanto la serie cambia normalmente. Un'ipotesi è sostenuta se il valore dell'evento supera il 95° percentile del placebo (per H3, a due code, il 2,5° o il 97,5°). L'analisi registrata usa i file fino al 15 novembre.

## Verdetti registrati

| Ipotesi | Cosa misura | Evento | Soglia | Finestre placebo con valore uguale o maggiore | Esito |
| --- | --- | --- | --- | --- | --- |
| H1 | Dichiarazioni totali, rispetto all'atteso | +11,2% | +14,5% | 11,2% | Non distinguibile dal rumore |
| H2a | Quota di restrizioni account con rilevamento automatico | +13,1 punti | +9,6 punti | 1,6% | **Sostenuta** |
| H2b | Quota di restrizioni account con decisione tutta automatica | +15,4 punti | +7,4 punti | nessuna | **Sostenuta** |
| H3 | Quota di restrizioni account nate da "altra segnalazione" (due code) | -13,3 punti | -22,0 / +40,9 punti | - | Inconcludente (dichiarato in anticipo: le soglie sono più larghe dell'effetto minimo rilevante) |

Le stesse prove sulle sole chiusure definitive danno gli stessi esiti (+13,4 e +16,0 punti per H2a e H2b). Le quattro ipotesi non hanno correzione per test multipli, come registrato. Le finestre placebo si sovrappongono: i blocchi senza giorni in comune sono circa 13 (registro delle modifiche), quindi le percentuali della colonna "finestre placebo" non vanno lette come p-value precisi. Per H2b si scrive "nessuna delle 436 finestre", non "p = 0".

**Livello raggiunto** (sezione 6 della preregistrazione): associativo per H2a e H2b. Il livello causale è escluso: il rilevatore di cambi strutturali, applicato ai dati fino al 30 novembre, trova un cambio il 30 ottobre, dentro la finestra dell'evento.

## Prove di robustezza

| Scenario | H1 | H2a | H2b | H3 |
| --- | --- | --- | --- | --- |
| Registrato (finestra di 15 giorni) | sotto la soglia | sopra | sopra | entro le soglie |
| Base di 14 giorni validi | sotto | sopra | sopra | entro |
| Finestra di 7 giorni (17-23 ottobre) | sotto | sotto | sotto | entro |
| Finestra di 21 giorni (17 ottobre - 6 novembre) | sopra (+27,8%) | sopra | sopra (+42,0 punti) | sotto la soglia bassa |

H2a e H2b reggono in 3 scenari su 4. Spariscono con la finestra di 7 giorni, che finisce prima del salto del 30 ottobre: il risultato dipende da quando inizia il cambiamento, non da un aumento graduale dal 17 ottobre. Le prove di robustezza non sostituiscono i verdetti registrati.

## La serie giorno per giorno (descrittiva, non un test)

Quota di restrizioni account decise interamente da un sistema automatico. I periodi sono stati scelti dopo aver visto i dati; la tabella completa è in `reports/serie_evento.md`.

| Periodo | Restrizioni account al giorno | Decisione tutta automatica |
| --- | --- | --- |
| Base registrata (23 settembre - 16 ottobre) | 41.212 | 7,4% |
| 17-29 ottobre | 38.944 | 4,7% |
| 30 ottobre | 61.463 | 42,9% |
| 31 ottobre - 5 novembre | 153.672 | 73,9% |
| 6-17 novembre | 81.094 | 57,6% |
| 19-23 novembre | 56.728 | 4,1% |
| 24-28 novembre | da 46.000 a 80.000 | dal 10% al 30% |
| 3-9 dicembre | circa 31.000-44.000 | circa 2% |

Il rilevatore di cambi strutturali segna due date: il 30 ottobre (inizio dell'ondata: chiusure definitive da circa 37.500 a 104.800 al giorno, in media su 14 giorni) e il 18 novembre (fine: da circa 101.300 a 52.900).

## Cosa si può dire e cosa no

**Si può dire:** secondo quanto Vinted stessa dichiara all'UE, tra il 30 ottobre e il 18 novembre 2026 la piattaforma ha preso molte più restrizioni sugli account, e in gran parte con decisioni interamente automatiche, a un livello mai osservato nei 15 mesi precedenti. Poi è tornata ai livelli di prima.

**Non si può dire:**
- che sia stata una risposta ai saccheggi: il salto arriva 13 giorni dopo, ed è un cambio strutturale che può avere altre cause (un nuovo sistema antifrode, un cambio nel modo di compilare le dichiarazioni, altro);
- quante di queste restrizioni fossero sbagliate: il database non lo dice;
- che riguardino la merce rubata: le motivazioni di Vinted sono 5 testi fissi e non citano mai la merce rubata.

## Limiti

- I dati sono dichiarati da Vinted: lo studio misura come Vinted riporta le sue decisioni, non le decisioni viste dall'interno.
- L'8 e il 9 novembre sono incompleti nel database UE e sono esclusi; stanno fuori dalla finestra registrata.
- 168 righe hanno un identificativo ripetuto (0,0002%): non incidono sui risultati.

## Prossimi passi

Il questionario per i venditori (casi e controlli) resta aperto fino al 31 gennaio 2027. Le risposte di chi ha ricevuto un provvedimento tra il 30 ottobre e il 18 novembre sono quelle più utili per capire se l'ondata ha prodotto errori, nei limiti di un campione volontario. Il rapporto finale, con H4 e H5, è previsto per febbraio 2027.
