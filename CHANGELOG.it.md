# Changelog

[English](CHANGELOG.md) | Italiano

Questo changelog riporta le versioni significative di Home Hub OS. Non è una cronologia completa di ogni modifica di sviluppo. I numeri di versione identificano il sistema, non le modifiche alla documentazione.

## In sviluppo

Non sono ancora state annunciate modifiche in questa sezione.

## 0.7.726 · Serie di lavori GPU e prova FP32

- Il comando locale `GPU SERIES` prepara tre maschere sintetiche con soglie diverse e una prova FP32. Sono previste fino a quattro serie e 16 lavori consecutivi, uno alla volta, con un solo avvio autenticato e un canale; ogni lavoro ha uscita e segnale di completamento propri. La sessione prevede la chiusura con `GPU END`, dopo 120 secondi di inattività fra serie o al sedicesimo lavoro. Le pagine DMA restano riservate fino allo spegnimento; `GPU START` conserva la modalità singola. La verifica successiva descritta sotto ha rilevato limiti nei controlli tra lavori e nella segnalazione della chiusura.
- La prova di picco cronometrata usa 32 warp sull'unico SM, controlla 8.192 risultati su 1.024 thread e calcola un limite inferiore ai cicli secondo un modello Maxwell con quattro warp FP32 pieni. È una deduzione dipendente dal modello, senza contatori per singolo core; un risultato zero è inconcludente.
- Sul PC sono passati 371 controlli della suite, incluso il modello ARM64 di 16 lavori con una sola autenticazione simulata e prove negative. Separatamente sono riusciti 61 controlli APP, 14 prove nell'interfaccia Edge, verifiche della diagnostica JSON e delle immagini, e 44 controlli sui sorgenti NVIDIA con 33 file verificati; restano tre differenze note nella classificazione degli interrupt. Il codice SM53 disassemblato contiene 64 istruzioni FFMA per giro.
- La GPU reale del PC, con eseguibile SM86, ha verificato dodici maschere e quattro prove numeriche. I tempi del PC e quelli sintetici non dimostrano il picco sul Nano.
- Il 16 dicembre una verifica aggiuntiva sul PC, con registri e tempi simulati, ha rilevato che la prima immagine può inviare un altro lavoro con un errore pendente, segnalare la chiusura come riuscita senza conferma del rilascio e accettare una cronologia impossibile nella stima del picco. Una patch sperimentale separata affronta questi casi nel modello; non è integrata nell'immagine. La variante ha superato 134 controlli, che comprendono anche verifiche già esistenti, e prove JSON simulate della chiusura. Occorrono integrazione e nuovi controlli dell'immagine e della partizione APP prima del collaudo sul Nano.
- La 0.7.726 resta da installare e collaudare sul Nano: il pannello non ha risposto alla lettura e non è stata effettuata alcuna scrittura sulla scheda. L'ultimo collaudo hardware riuscito resta il lavoro singolo della 0.7.725; l'occupazione simultanea dei 128 core non è confermata.

## 0.7.725 · Primo calcolo Maxwell verificato

- Dopo l'invio il driver legge GP_GET da BAR1, mantenendo USERD in RAM per la diagnosi. Restano attivi i controlli di generazione e proprietà, le scadenze, lo stop su eventi e il limite di un tentativo. `GPU VERIFY` e i campi di stato mostrano l'esito; il Nano confronta ogni byte con il riferimento CPU e controlla i 128 marcatori.
- Sul PC sono passati 357 controlli, inclusi 59 GPU, oltre a 56 verifiche APP e 42 controlli del confronto esteso con 33 file NVIDIA verificati. Restano tre differenze note di classificazione degli interrupt. Una prova CUDA reale con eseguibile SM86 ha prodotto sulla GPU del PC gli stessi 16.384 pixel del riferimento CPU. La simulazione ARM64 ha distinto risultati integri, errori ai bordi, firme mancanti e segnali tardivi.
- Sul Nano A02 la prima sessione di aggiornamento è scaduta con la 0.7.724 ancora attiva; il secondo trasferimento TLS è riuscito e la 0.7.725 si è avviata da B. Dopo una richiesta iniziale scaduta, il pannello ha risposto regolarmente.
- Il 15 dicembre 2026 un singolo lavoro Maxwell SM53 è stato verificato sul Nano: autenticazione riuscita, generazione corretta, 128 marcatori e 16.384 pixel corrispondenti al riferimento CPU. L'impronta FNV-1a `A5C506C9` coincide con i riferimenti CPU e GPU del PC. Le due letture descrivono lo stesso tentativo; nessun evento nelle fasi osservate e canale rilasciato.
- Restano da verificare riuso e lavori consecutivi. La prova non misura l'occupazione simultanea dei singoli core CUDA; le pagine DMA restano riservate fino allo spegnimento.

## 0.7.724 · Motore di copia e sospensione del canale

- Il driver controlla in sola lettura la tabella TOP del GM20B e, prima del canale, abilita CE2 se trattenuto in reset sulla lista condivisa con GR. Aggiunti sei campi diagnostici in RAM sulla LAN; l'avvio GPU resta locale e il rapporto su SD spento. Nessuna cancellazione forzata di eventi: restano lo stop PBDMA e il limite di 4 ms.
- Sul PC sono passati 354 controlli della suite, inclusi 56 GPU e 16 TCP/HTTP. Separatamente sono passati 51 controlli APP, 16 combinazioni di interrupt e 41 controlli del confronto finale con 33 file NVIDIA verificati, inclusi i 39 iniziali. Restano tre differenze di classificazione note; lo stallo precedente e il nuovo arresto dopo l'invio sono stati riprodotti in simulazione.
- Il 15 dicembre 2026 l'aggiornamento TLS da B ad A e l'avvio sul Nano A02 sono riusciti. Dopo due richieste iniziali scadute il pannello ha risposto regolarmente. Due letture dello stesso tentativo hanno confermato autenticazione, lista comune GR/CE2 e uscita di CE2 dal reset. Il bit 24 era assente nelle fasi osservate; sospensione e rilascio del canale sono riusciti. Il risultato sostiene l'ipotesi del motore in reset, ma il nome specifico del bit non compare nell'header GM20B.
- Il comando è stato inviato: l'indice GET è avanzato tramite BAR1 e nel motore, ma non nella copia RAM. Il campione finale mostrava il segnale di completamento; la discordanza ha causato un timeout prima della verifica dei 128 blocchi e dei 16.384 pixel. In questa prova nessun lavoro è stato verificato e la visibilità di USERD restava da chiarire.

## 0.7.723 · Diagnostica GPU via LAN

- La diagnostica conserva in RAM il primo controllo che blocca l'invio e i campioni completi dei registri nelle successive fasi raggiunte. Il pannello locale espone i dati in sola lettura; le letture HTTP non richiedono accesso hardware e non inviano comandi GPU. Protezioni e vincoli DMA restano invariati.
- Il 15 dicembre 2026 è riuscito il quinto cambio di slot via TLS, dalla 0.7.722 in A alla 0.7.723 in B, confermato da console e LAN dopo due richieste iniziali scadute.
- Nell'unico tentativo GPU, riletto due volte dal PC, l'autenticazione è riuscita ma PBDMA ha bloccato l'invio prima di GP_PUT. Nei tre campioni acquisiti era attivo solo il bit 24 del primo registro di interrupt PBDMA. Il canale 1 si è disabilitato; dopo 4 ms il salvataggio del contesto e la sospensione del gruppo 1 erano ancora in attesa. La fase di controllo del canale libero non è stata raggiunta. Nessun lavoro è stato inviato e nessun calcolo è stato confermato.
- Restano da chiarire l'origine del bit 24 sul GM20B e da verificare sospensione, invio, completamento e rilascio. Il bit non dimostra un reset del motore.
- Sul PC sono passati 351 controlli della suite, inclusi 53 sul canale e 16 su TCP e HTTP, e separatamente 46 verifiche APP. Il lettore riconosce le 16 varianti della precedente diagnosi B24. Il confronto con 28 file NVIDIA a revisione fissa è passato da 36 controlli prima dell'installazione a 37 dopo la prova fisica, includendo la riproduzione degli stati osservati in un modello che distingue disabilitazione e richiesta di sospensione. Il kernel installato è rimasto invariato.

## 0.7.722 · Pianificazione e controllo della coda GPU

- Implementati sei interventi sulla coda Maxwell: gruppo TSG con un canale; lista attiva verificata prima dell'associazione e dell'abilitazione; confronto di GP_GET via BAR1 e RAM; lettura PBDMA0 in sola lettura con arresto prudenziale senza ritentare; campionamento finale di FIFO, GR e PBDMA alla scadenza; sospensione del TSG confermata prima di rimuovere la lista e sganciare il canale. Corretta anche una possibile variazione della lettura RAM durante il campionamento.
- La diagnostica è disponibile dalla console e, in sola lettura, dal pannello locale. Le pagine DMA restano riservate fino allo spegnimento fisico. Rimangono aperte le verifiche di priorità media sugli eventi firmware, PIO e semaforo.
- Sul PC sono passati 348 controlli, inclusi 50 sul percorso GPU simulato. Separatamente sono passati 27 controlli del confronto esteso con 25 file NVIDIA a revisione fissa, 41 verifiche APP e la prova della piattaforma simulata. I 27 comprendono il confronto ordinario.
- Il 15 dicembre 2026 l'aggiornamento TLS via LAN dalla 0.7.721 in B alla 0.7.722 in A è riuscito; B è la destinazione successiva. Il pannello ha risposto al secondo tentativo.
- Nell'unica prova GPU, osservata due volte, ACR è riuscita e PBDMA riportava un contesto del TSG selezionato sul canale 1. Il driver si è fermato a `PUT GUARD` prima dell'invio; la sospensione non è stata confermata entro 4 ms. Nessun calcolo Maxwell è stato confermato. Invio, completamento e rilascio del canale richiedono ulteriori verifiche sul Nano.
- La diagnosi accumulata identifica il bit 24 come quello di indice più basso nel primo registro PBDMA, ma lascia 16 combinazioni possibili per gli altri eventi. Non dimostra un reset del motore; per isolare la causa serve una misura distinta nel punto di arresto.
- Dopo il collaudo, senza cambiare kernel o immagine, sono stati estesi test, confronto e documentazione: sul PC sono passati 349 controlli, inclusi 51 sul canale, e separatamente 35 controlli del confronto su 28 sorgenti e intestazioni con impronta verificata. La simulazione ha coperto tutte le 128 posizioni di quattro registri. Il controllo APP precedente resta di 41 prove. Rimangono da valutare tre differenze su PIO, semaforo e metodo firmware; nessun bit è stato ignorato nel driver.

## 0.7.721 · Diagnostica GPU

- Migliorata la diagnostica delle fasi di invio, risultato e rilascio del canale GPU. Sul PC sono passati 339 controlli, inclusi 41 con registri simulati, oltre a 9 confronti NVIDIA e 36 verifiche APP separate.
- Sul Nano A02 è riuscito il terzo aggiornamento via LAN, dalla 0.7.720 in A alla 0.7.721 in B. Dopo il riavvio il layout era valido, A era la destinazione e il pannello confermava la versione.
- La GPU ha superato l'autenticazione ACR, ricevuto la risposta FECS attesa e selezionato il canale 1. L'indice di invio è stato scritto e riletto in RAM; alla scadenza mancavano l'avanzamento dell'indice di lettura e il segnale di completamento. Il successivo rilascio non ha confermato il canale inattivo: istanza e pagine DMA restano riservate fino allo spegnimento. Nessun calcolo Maxwell è stato verificato.
- Dopo il collaudo, la suite sul PC ha superato 340 controlli, inclusi 42 di avvio GPU simulato. Il confronto esteso, basato su 25 file a revisione e impronta fisse, ha superato 22 gruppi di controlli, inclusi gli 11 ordinari, e documentato 8 differenze. L'immagine installata è rimasta invariata.
- Le differenze riguardano tra l'altro il gruppo di pianificazione, l'ordine di abilitazione e la lettura dell'indice tramite BAR1 o RAM. Sono ipotesi da verificare sul Nano con letture distinte di BAR1, RAM e stato interno PBDMA; la diagnosi finale può precedere un evento tardivo. La simulazione non dimostra l'esecuzione sulla GPU.

## 0.7.720 · GPU e ritorno alla copia A

- Sul Nano è riuscito l'aggiornamento LAN dalla 0.7.719 nella copia B alla 0.7.720 nella copia A. Il recupero da perdita di alimentazione non è stato verificato.
- Confermata la prima autenticazione ACR GPU sul Nano; un errore alla chiusura del canale ha nascosto la causa iniziale e i lavori verificati erano zero. Sul PC sono passati 337 controlli, più 9 confronti NVIDIA e 31 verifiche APP separate.

## 0.7.719 · Primo aggiornamento alla copia B

- Il Nano ha ricevuto via LAN la 0.7.719 dalla 0.7.718, scritto la copia B e avviato da B. La diagnostica GPU ha rilevato un transitorio nel controllo dei canali; non è stato avviato un calcolo.
- Sul PC sono passati 335 controlli, più 8 confronti NVIDIA e 24 verifiche APP separate.

## 0.7.718 · Aggiornamento dalla LAN

Preparata sul PC, installata sulla microSD tramite lettore e avviata sul Nano A02 dalla copia A.

### Modifiche

- Preparato un percorso di aggiornamento dalla rete locale verso la copia inattiva del kernel, con codice monouso. Installazione e riavvio richiedono comandi dalla tastiera locale.
- Incluse le modifiche della 0.7.716 e della 0.7.717 per la GPU Maxwell.

### Verifiche e limiti

- La suite generale ha riportato 333 controlli superati, inclusi 23 sull'aggiornamento. Altri 17 controlli APP hanno coperto transizioni e integrità in memoria.
- Il 15 dicembre 2026 il PC ha aggiornato la microSD fisica direttamente dalla 0.7.715 alla 0.7.718, modificando 279 blocchi da 4 KiB nella sola APP. La rilettura dei 63 MiB ha confermato lo SHA-256 atteso; GPT e partizioni NVIDIA sono rimaste invariate. Questa verifica riguarda la scrittura della scheda.
- Le prove precedenti hanno usato OpenSSL sul PC, emulazione ARM64 e settori simulati; il riavvio era stato verificato intercettando la richiesta PSCI.
- Sul Nano fisico, il 15 dicembre 2026, `UPDATE CHECK` ha riconosciuto A attiva e B come destinazione con layout valido. Il Nano ha ricevuto dal PC via TLS 1.3 la stessa versione, confermando la verifica in RAM senza scrittura sulla microSD. Il comando locale `REBOOT` ha riavviato dalla copia A e il controllo del layout è riuscito nuovamente.
- La successiva scrittura e il primo avvio da B sono stati verificati con la 0.7.719; il ritorno ad A con la 0.7.720.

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
