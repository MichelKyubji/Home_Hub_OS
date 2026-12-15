# Changelog

[English](CHANGELOG.md) | Italiano

Questo changelog riporta le versioni significative di Home Hub OS. Non è una cronologia completa di ogni modifica di sviluppo. I numeri di versione identificano il sistema, non le modifiche alla documentazione.

## In sviluppo

Non sono ancora state annunciate modifiche in questa sezione.

## 0.7.717

Preparata e verificata sul PC. La documentazione di sviluppo riporta che in quel momento sul Jetson Nano A02 era ancora installata la versione 0.7.715.

### Modifiche

- Proseguito il lavoro sull'avvio GPU della 0.7.716, con controlli su entrambi i motori e sul trasferimento dei comandi.
- Aggiunti il reset del contesto, la configurazione dei tempi e la sincronizzazione della cache L2 prima e dopo il salvataggio del contesto FECS.

### Verifiche

- La suite del progetto ha riportato 310 controlli superati, inclusi 35 controlli simulati sull'avvio GPU. Un verificatore indipendente ha superato altri sette confronti con le definizioni NVIDIA.
- Una simulazione sul PC ha verificato l'aggiornamento della partizione APP dalla 0.7.715 e dalla 0.7.716 e il ritorno a entrambe le versioni.

### Limiti noti

- L'autenticazione GPU e il primo calcolo SM 5.3 richiedevano ancora il collaudo sul Nano. Le prove simulate non dimostrano che funzionino sul dispositivo.
- L'avvio della GPU richiede un comando dalla tastiera locale; il rapporto diagnostico su microSD è disattivato.

## 0.7.710–0.7.716 · Diagnostica e avvio GPU

- Il lavoro si è concentrato su alimentazione, reset, clock, controller di memoria e avvio della GPU Maxwell. La 0.7.716 ha aggiunto la selezione di un canale libero e ulteriori controlli.
- Sul Nano, la 0.7.712 ha rilevato la GPU accessibile; la 0.7.715 ha segnalato un arresto durante il controllo del canale. Il riconoscimento non conferma l'esecuzione di calcoli GPU. La 0.7.716 è stata preparata sul PC e richiedeva ancora il collaudo sulla scheda.

## 0.7.709 · Rete sul Nano

- Il collaudo sul Nano A02 ha confermato Ethernet, negoziazione a 1 Gbit/s e assegnazione DHCP. Il PC ha ricevuto la pagina web e le risposte di stato.
- Il pannello HTTP è di sola lettura e senza autenticazione: è destinato a una rete di prova fidata.

## 0.7.1–0.7.7 · Prove TLS e sensori

- La 0.7.1 ha introdotto una prova TLS 1.3 in uscita, avviata dalla tastiera, senza invio di misure dei sensori. La 0.7.2 ha introdotto un server TLS locale sperimentale, con abbinamenti conservati in RAM.
- Le versioni successive hanno sviluppato abbinamenti e protezioni sperimentali. La 0.7.7 è stata installata sulla microSD del Nano e verificata in rilettura; questo non equivale a una verifica completa della sicurezza su scheda.

## 0.6–0.7 · Ethernet e pannello

- La 0.6 ha introdotto il lavoro su Ethernet e DHCP; la 0.7 ha aggiunto TCP e una pagina di stato HTTP locale.
- Le immagini e i test furono preparati sul PC. La conferma di Ethernet e DHCP sul Nano è documentata più avanti, nella 0.7.709.

## 0.5–0.5.3 · USB e tastiera

- Le versioni 0.5–0.5.2 hanno proseguito la diagnostica dell'alimentazione e della configurazione USB sul Nano.
- Il 13 dicembre 2026 la 0.5.3 ha riconosciuto una tastiera fisica e risposto ai comandi sulla console HDMI. Le prove a temperatura elevata sono state eseguite solo in emulazione.

## 0.3–0.4 · Timer e temperatura

- La 0.3 si è avviata sul Nano in EL2. Con la 0.3.1 è stato osservato il funzionamento degli interrupt periodici sul primo core.
- La 0.4 ha mostrato sul Nano MMU attiva e letture di temperatura aggiornate. Il test HID interno non dimostrava ancora il funzionamento di una tastiera fisica.

## 0.2 · Primo avvio

- Il 13 dicembre 2026 è stato confermato il primo avvio sul Nano con la schermata Home Hub e il risultato positivo di una piccola prova RAM. La prova non verificava tutta la memoria; tastiera ed Ethernet non erano ancora gestite.
