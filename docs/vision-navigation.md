# Visione, mappatura e ispezione

## MVP
ESP32-S3 camera + PSRAM, senza altri sensori inizialmente. Streaming verso PC, navigazione ed elaborazione server-side. Risoluzione iniziale indicativa QVGA per pilotaggio, VGA per visione, maggiore su richiesta per mappatura/ispezione; misurare latenza, compressione, FPS e qualità. Non promettere riconoscimento affidabile di buche da singola RGB.

## Mappa persistente
Prima esplorazione guidata, registrazione di fotogrammi e timestamp. Visual SLAM o teach-and-repeat visivo da confrontare. Salvare riferimenti stabili, pose e incertezze, geometria/scala metrica, grafo percorsi, aree consentite/vietate, ostacoli fissi, base e punti di ispezione. La mappa visiva non è da sola un sistema di localizzazione. Stimare scala e deriva; verificare robustezza a luce, ombre, stagioni, terreno ripetitivo. Se disponibili integrare odometria e sensori originali; aggiungere IMU, RTK o altro solo se necessario.

Navigazione: pianificatore deterministico su mappa, correzione di posizione, controllo locale del moto. IA semantica interpreta eventi, non genera comandi ai motori senza validazione. Perdita localizzazione o frame obsoleti => stato sicuro. Non rimuovere filo perimetrale nel prototipo.

## Ispezione intelligente
Rilevamento basilare locale come trigger; oggetti, animali, persone, cambiamento percorso, anomalie. Inviare al server fotogrammi, stato, posizione, immagine storica. Analisi semantica cloud, report, notifica e proposta di revisione mappa. Nessuna IA generativa necessaria su ogni frame. Rilevamento locale non certificato: non sostituisce le protezioni.

## Marcia invertita
Idea: ruote motrici originali posteriori diventano anteriori, trascinano le ruote pivottanti invece di spingerle. Ipotesi da testare su attrito, impuntamento, deriva, corrente, pendenza e stabilità. Camera vicina all'asse motore può semplificare calibrazione. Modalità originale per docking, marcia invertita solo per prove/ispezione a lame disabilitate; non assumere taglio in retromarcia né copertura equivalente dei sensori. Conservare comportamento originale di sicurezza.

## Software di riferimento
stella_vslam, Nav2, Fields2Cover, ESP-DL, ESP-Detection, OpenMower. Valutare compatibilità licenze prima di integrare codice.
