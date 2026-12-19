# RTARS-31 — Secondo fallimento: alimentazione intermittente e scoppiettii (25 novembre 2026)

**Stato al 25 novembre: HOLD — EXTRUSION FAULT / PRINT FAILED.** Vedi aggiornamento del 19 dicembre in fondo al documento. Non procedere con le stampe dei componenti TARS e non modificare i preset di RTARS-30 fino alla localizzazione del guasto.

## Fatti direttamente dichiarati dall'operatore
- Il PLA Metallic ELEGOO Metal Bronze è stato asciugato **per 10 ore** per ridurne l'umidità. **Temperatura effettiva e setpoint di questa nuova essiccazione non specificati**; non assumere che fosse a 45 °C come l'evento precedente né sommare automaticamente 4 + 10 ore.
- L'operatore ha **rifatto la stampa con un solo pezzo**, anziché il lotto originario di tre.
- **Esito FAIL:** il flusso del filamento si è nuovamente bloccato, estrusione/stampa non uniforme, filamento percepito come «scoppiettava».
- Non sono stati forniti nuovo file G-code, hash, durata, letture reali temperatura nozzle, video, fotografie, nome univoco del pezzo, dimensioni o esito del feed a vuoto. Non inferirli.
- L'evento precedente (lotto di tre pezzi) è già documentato in [FIRST-LAYER-RESULTS.md](RTARS-31-FIRST-LAYER-RESULTS.md): interrotto per primo layer non uniforme. L'operatore ha dichiarato di avere già ripetuto il livellamento. Non richiederlo nuovamente senza diagnosi.

## Interpretazione tecnica, NON diagnosi conclusiva
1. **Rumore all'uscita ugello / bolle-vapore**: scoppiettii sono compatibili con umidità residua che vaporizza nel filamento, ma l'essiccazione di dieci ore non è di per sé una misura dell'umidità interna della bobina.
2. **Rumore tipo click dall'estrusore**: indica possibile perdita di presa ingranaggi o contropressione da parziale intasamento; non chiamarlo automaticamente filamento umido.
3. **Interruzione effettiva della portata**: possibile intasamento parziale di ugello/hotend, feed path o heat creep (verificare ventola dissipatore hotend); la macchina può anche presentare restrizione causata da cambio ugello.
4. **Flow ratio aumentato** aumenta la richiesta al sistema e non risolve un percorso del fuso ostruito. Il precedente esperimento A/B 0.98→1.03 o initial-layer 1.00→1.05 è **SOSPESO**, non eseguito/validato. Non modificare Z-offset, flow, temperatura e velocity in parallelo.

### Riferimenti produttore
- Scheda ELEGOO PLA Metallic: asciugatura **50 ± 5°C per 8 h**; hotend **190–230°C**: https://www.elegoo.com/products/pla-metal-filament-1-75-mm-colored-1-kg
- Guida ufficiale ELEGOO: nozzle clogging e controllo **ventola heatbreak** quando nozzle supera 50 °C: https://wiki.elegoo.com/en/neptune/nozzle-clogging
- ELEGOO, sblocco ugello / alimentazione: https://wiki.elegoo.com/en/neptune/neptune-3-series-unclog-the-nozzle
- Prusa, differenza tra ostruzione parziale e flusso insufficiente: https://help.prusa3d.com/article/clogged-nozzle-core-one-core-one-l-xl-mk4-s-mk3-9-s_411823

## Test incrementali senza G-code MakerWorld
| Gate | Procedura | PASS | FAIL/conseguenza |
|---|---|---|---|
| E01 — origine rumore | Distinguere crepitio/bolle **alla punta ugello** da click/slittamento **dentro estrusore** | Origine osservata | UNKNOWN: nessuna attribuzione causale |
| E02 — feed libero senza stampa | Con ugello distante dal piatto, riscaldare a **210 °C** (setpoint già usato) e usare comando di carico macchina per ~**30–50 mm** di estrusione, senza forzare manualmente e senza toccare parti calde | Filamento esce continuo e regolare, senza arresti/click/bolle | Stop test; possibile ostruzione/trascinamento/umidità |
| E03 — verifica heatbreak | Controllare se ventola di dissipazione hotend gira quando dovrebbe, come da ELEGOO; verificare percorso bobina/PTFE/ingranaggi solo a macchina ferma/fredda | Ventola e feed path liberi, niente residui | STOP; riparare prima di stampare |
| E04 — controllo materiale | Solo se percorso estrusione libero e sicuro: caricare un **PLA base noto per funzionare**, usare setpoint appropriato a quel PLA, eseguire breve estrusione statica | PLA base uniforme: più probabile bobina Metallic specifica; non convalida del tutto hotend | Entrambi difettosi: più probabile guasto macchina |
| E05 — eventuale pulizia o cambio ugello | Se E02 fallisce: seguire procedura ufficiale di rimozione ostruzione Neptune 4; in caso di hotend smontato attenersi a precauzioni termiche/elettriche | Portata torna regolare con test a vuoto | Blocca ogni stampa TARS |
| E06 — qualità primo layer | Solo dopo E02+E03 PASS, quadrato semplice (non geometria MakerWorld), parametri invariati, osservare estrusione e adesione | Layer uniforme | Riprendere diagnosi Z-offset/flow separatamente |

**Vincoli:** Non effettuare stampe di più ore, non alzare il flow, non riessiccare indiscriminatamente e non aumentare la temperatura oltre i range produttore. Non dare per risolto un intasamento senza prova di estrusione libera. PLA base di controllo è suggerimento, non prova eseguita. Evitare contatto con ugello e hotend caldi; non forzare l'estrusore a caldo.

## Registro gate RTARS-31 al 25 novembre
- First attempt 3 parts: **ABORTED**.
- Second attempt 1 part: **FAIL — flow stopped / irregular, popping reported**.
- Drying 10 h: **OPERATOR_REPORT**, material moisture **NOT MEASURED**.
- Feeding/partial clog/heatbreak diagnostics: **NOT TESTED**.
- Successful printed parts / dimensional measurements / fit: **NOT TESTED**.
- RTARS-31 **In corso**, PR #32 **Draft**, RTARS-32 produzione **BLOCKED**.

Al momento il passo discriminante minimo è il **test E02** e la localizzazione del rumore E01: solo allora la diagnosi può essere aggiornata.


## Aggiornamento 2026-12-19 — estrusione libera (evidenza operatore)

**Fonte:** risultato test dichiarato dall'operatore in chat, non misura strumentale indipendente. Setpoint 210 °C; lunghezza effettivamente estrusa non riportata. Nessuna foto/video o misura della temperatura reale forniti.

| Gate | Risultato aggiornato |
|---|---|
| E01 | PASS per localizzazione osservata: bolle all'uscita ugello, nessun click estrusore; causa non confermata |
| E02 | FAIL complessivo (flusso regolare, ma bolle presenti; criterio richiede anche assenza di bolle) |
| E03 | PARTIAL: ventola hotend PASS dichiarativo; verifica percorso bobina/PTFE/ingranaggi non esplicitamente riportata |
| E04 | PLA base disponibile; test NOT TESTED |
| E05 | NOT TESTED; non smontare o sostituire ugello preventivamente; rivalutare dopo E04 |
| E06 | NOT TESTED / HOLD; richiede E02 e E03 PASS |

### Decisione e prossima prova
Il flusso regolare e l'assenza di click riducono il sospetto di ostruzione importante o slittamento durante questa breve prova, senza escludere guasti intermittenti o heat creep. Le bolle rendono più plausibile un problema del materiale (umidità residua o degradazione), non lo dimostrano. Nessuna misura di umidità.

E04: verificare visivamente il percorso accessibile del filamento a macchina ferma/fredda, quindi usare PLA normale noto per funzionare e conservato asciutto. Caricare secondo procedura macchina senza forzare; scegliere 210 °C solo se ammesso dal produttore del PLA di controllo, altrimenti il suo setpoint appropriato (registrarlo). Spurgare il cambio materiale fino a estrusione del nuovo PLA senza residui visibili, quindi eseguire un breve feed osservato di circa 30–50 mm, nozzle lontano dal piatto. Registrare materiale, temperatura, flusso, bolle, click, eventuali anomalie. Interrompere se blocco, rumori anomali o perdita di materiale attorno all'hotend; evitare parti calde.
- PLA base regolare e senza bolle: più probabile problema del Metallic Bronze; verificare conservazione/asciugatura secondo scheda corrente del materiale e ripetere E02 col Bronze prima di calibrare.
- PLA base con bolle o flusso irregolare: non isolato al Bronze; verificare asciuttezza/qualità del controllo e seguire diagnostica ufficiale ELEGOO per macchina/ugello.
- In entrambi i casi nessuna produzione TARS, nessun aumento flow, nessuna variazione preset RTARS-30 finché non soddisfatti i gate.

Stato: HOLD — bolle persistenti; RTARS-31 In corso, RTARS-32 bloccata operativamente; PR #32 Draft. AC misure/foto/fit ancora non soddisfatti.


## Aggiornamento 2026-12-19 — E04 controllo comparativo PLA nero

Fonte: dichiarazione operatore in chat. ELEGOO PLA Nero, setpoint 210 °C, percorso alimentazione PASS, flusso regolare, nessuna bolla, nessun click estrusore. Durata/lunghezza di estrusione reale, temperatura misurata e umidità del materiale non fornite.

| Gate | Stato attuale |
|---|---|
| E01 | PASS (origine osservata, causa non provata) |
| E02 Bronze | FAIL storico ancora valido: bolle presenti nonostante flusso regolare |
| E03 | PASS operativo dichiarativo: ventola (test precedente) e percorso di alimentazione (E04); nessun collaudo prolungato |
| E04 | PASS per PLA Nero a 210 °C: flusso regolare, senza bolle/click |
| E05 | DEFERRED: nessuna evidenza attuale che giustifichi pulizia invasiva o sostituzione ugello; riesaminare se il difetto ricompare anche sul PLA nero |
| E06 | HOLD per Bronze: attendere E02 PASS dopo ricondizionamento |

Interpretazione: con la stessa macchina e lo stesso setpoint il controllo nero non manifesta il difetto. L'ipotesi materiale Bronze (umidità, stato della bobina o caratteristiche del materiale) è prioritaria; non dimostra causalità esclusiva né esclude un problema intermittente a carico prolungato. Nessun preset alterato.

### Prossimo gate — ricondizionamento controllato Bronze e ripetizione E02
La scheda specifica ELEGOO PLA Metallic, consultata il 19/12/2026, indica 50 ± 5 °C per 8 h e conservazione/stampa con umidità relativa ambiente del materiale ≤20% in contenitore sigillato con essiccante: https://www.elegoo.com/en-gb/products/pla-metal-filament-1-75-mm-colored-1-kg . Non confondere RH dell'aria con umidità interna del filamento. Il ciclo storico di 10 h non ha setpoint documentato.

- Se non esiste un ciclo recente documentato conforme con conservazione successiva asciutta, eseguire un singolo ciclo controllato a 50 °C per 8 h in essiccatore idoneo, secondo istruzioni della bobina e del dispositivo; registrare setpoint, durata, temperatura reale se misurabile, RH e conservazione. Non sommare tempi né aumentare indiscriminatamente temperatura o durata. Se già eseguito e documentabile, non ripeterlo automaticamente.
- Ripetere E02 con Bronze, stessa macchina e 210 °C: spurgo finché il nuovo colore è stabile, poi circa 30–50 mm di feed libero con ugello lontano dal piatto, senza forzare; annotare flusso/bolle/click. Operatore presente, evitare contatti con parti calde.
- PASS = estrusione regolare senza bolle/click/arresti; dopo PASS E02 ed E03, avviare E06 su semplice quadrato, non componenti TARS.
- FAIL = bolle persistenti o irregolarità: sospendere produzione Bronze; valutare confronto con altra bobina Bronze nota, assistenza produttore o materiale alternativo da qualificare; nessun ulteriore ciclo arbitrario. Se anche il PLA nero diventa irregolare riesaminare E05 come da guida ufficiale.

RTARS-31 In corso, PR #32 Draft, RTARS-32 HOLD operativo. Nessun fit/dimensione/stampa definitiva qualificati.
