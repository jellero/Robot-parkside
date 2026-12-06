# Roadmap e modello di prodotto

## Obiettivi di prodotto
Kit economico per retrofit, adattatore interno specifico per modello, modulo Vision universale esterno. Tutorial di montaggio accessibile, pairing da smartphone, firmware aggiornabili senza riaprire il robot salvo guasto non recuperabile. Possibile supporto futuro di altri robot dopo verifica dei protocolli.

## Milestone
| Fase | Risultato atteso | Dipendenza |
|---|---|---|
| M0 — hardware | Identificazione PCB, alimentazione, pad, recovery | Smontaggio |
| M1 — UART | Risposte reali e catture riproducibili | M0 |
| M2 — WBR3 custom | Bridge remoto, OTA, watchdog collaudati | M1 |
| M3 — Vision | Streaming, link privato, log, OTA | M2 |
| M4 — pilotaggio | Comandi verificati, stop indipendente, confronto marcia originale/invertita senza lame | M2–M3 |
| M5 — mappa | Mappa persistente e localizzazione ripetibile | M4 |
| M6 — ispezione | Navigazione pianificata e analisi IA a eventi | M5 |
| M7 — prodotto | Montaggio validato, sicurezza, costi e servizi | M0–M6 |

Prima di acquistare sensori ulteriori, verificare ciò che fornisce la centralina originale. Se il pilotaggio direzionale non è accessibile, rivedere il perimetro del prodotto.

## BOM obiettivo (non preventivo)
| Componente | Costo indicativo |
|---|---:|
| WBR3 | 4 EUR |
| ESP32-S3 camera | 15 EUR |
| Adattatore interno (eventuale) | 3 EUR |
| Alimentazione (da definire) | 5 EUR |
| Contenitore e fissaggi | 8 EUR |
| Totale indicativo | 35 EUR |

Esclusi spedizioni, attrezzi, componenti imprevisti e costi server. Nessun IMU o sensore aggiuntivo nel primo prototipo.

## Servizi
- Base: controllo operativo verificato, video, diagnostica e aggiornamenti.
- Mappatura una tantum: acquisizione, mappa visiva persistente, percorsi e zone, esportazione e riuso. Deve essere possibile usare la mappa senza pagare inferenze generative continue; serve comunque un motore di localizzazione/navigazione locale o su server cliente, da valutare.
- Abbonamento IA: interpretazione semantica degli eventi, cambiamenti in ambienti dinamici, ispezioni, notifiche e report. Elaborare su evento anziché ogni fotogramma, limitare conservazione video e rendere trasparente il consumo.
- Costi cloud: analisi per ora × ore di attività × giorni × prezzo per analisi, oltre a hosting, storage, banda e navigazione. Prezzi finali e margine non stabiliti.

Decisioni aperte: SKU e licenze, alimentazione, meccanica, algoritmo di localizzazione, modello IA, backend, privacy e conformità. Non vendere un kit di movimento autonomo prima della validazione della sicurezza.
