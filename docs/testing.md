# Collaudo e sicurezza

Le soglie seguenti sono proposte da validare, non esiti ottenuti. Il robot originale conserva tutte le protezioni. Test a banco, con motori/lame disabilitati quando possibile; movimento solo in area controllata, lame disabilitate e arresto fisico disponibile. Non bypassare sensori, PIN o interlock.

| Test | Obiettivo preliminare |
|---|---|
| UART continuativa | 48 h senza overflow o errori su sequenze note |
| Wi-Fi sotto carico | Nessuna perdita UART nel carico definito |
| Riconnessione | 100 cicli, nessuna ripartenza autonoma |
| OTA | 10 aggiornamenti consecutivi, recupero da immagine errata e power loss |
| Perdita server/rete | Stop locale entro limite misurato e validato |
| Frame congelati | Inibizione della navigazione |
| Comando scaduto/duplicato | Rifiutato, nessun replay |
| Riavvio e brownout | Stato sicuro |
| Contatti adattatore | Resistenza stabile con vibrazione/umidità/cicli termici |
| Marcia invertita | Confronto con originale su trazione, corrente, sensori e traiettoria |
| Visione | Valutazione falsi negativi, luce variabile e perdita localizzazione |

Verificare distanza reale di arresto: v * latenza + distanza di frenata; includere età dei frame e ritardo di rilevamento. Una velocità ridotta non rende il cloud affidabile come sicurezza. Non abilitare controllo remoto se non esiste arresto indipendente affidabile. Non riprendere movimento dopo caduta connessione senza nuova autorizzazione.

## Registro dei rischi
- UART o comando direzionale assente: progetto limitato a telemetria e funzioni documentate.
- Alimentazione o componenti mancanti: identificazione prima della modifica.
- Bootloop OTA: recovery fisica, immagine precedente e test preinstallazione.
- Wi-Fi perso, ritardo o dati obsoleti: inibizione movimento e arresto verificabile.
- Visione insufficiente: fermarsi; sensori aggiuntivi se necessari.
- Modifica meccanica: non compromettere ricarica, tenuta, STOP e protezioni.
- Prodotto commerciale: valutare sicurezza, conformità, responsabilità e privacy prima della vendita.
