# Changelog

[English](CHANGELOG.md) | Italiano

Questo changelog riporta le versioni significative di Home Hub OS. Non è una cronologia completa di ogni modifica di sviluppo. I numeri di versione identificano il sistema, non le modifiche alla documentazione.

## In sviluppo

Non sono ancora state annunciate modifiche in questa sezione.

## 0.7.793 · Confronto modalità pacchetto INA

- A freddo A02 confronta BUSY con modalità pacchetto spenta prima di cambiare il bit 10 se libero, seguendo i2c-tegra-vi.c NVIDIA. LAB espone inaCmp. Protezioni, PARKED e tensione invariati, CBC disattivata.
- PC: 31/31 comandi mirati e due build identiche riusciti; corretto indice del test di iniezione pre-TX.
- Nano: aggiornamento e rilettura A, ripresa LAB riusciti, 0.7.792 conservata in B. Sette campioni liberi con bit spento, poi sette BUSY in circa 1,663 ms con bit attivo. Timing e divisore già corretti. Stop prima di INT_MASK e tegra_vi_init, nessun trasferimento o canale validato. Replay PC confermato. Stato interno e attività elettrica restano da distinguere. Vedi GPU-INA3221-793.md.

## 0.7.792 · Osservazione BUSY limitata

- SFIO a freddo qualificato osserva BUSY isolato fino a 2 ms prima di INT_MASK, richiedendo due zeri distanziati e tutti i controlli. LAB espone inaBusy, inaTicks e inaEnd. Il BSP programma INT_MASK dopo CNFG, poi attende FIFO e CONFIG_LOAD. PARKED e tensione invariati, CBC disattivata.
- PC: 29 comandi mirati, build identiche, 19 scenari, due guasti EL2 e aggiornamento/ripresa virtuale riusciti. FullRam escluso.
- Nano: 0.7.792 verificata e avviata in B, 0.7.791 conservata in A, LAB ripresa. BUSY in sette campioni in circa 1,639 ms; nessuna scrittura maschera, pacchetto al sensore o canale validato. Conferma da RAM senza tentativi ulteriori. GPU in reset. Causa e durata oltre la finestra ignote. Vedi GPU-INA3221-792.md.

## 0.7.791 · Diagnostica maschera interrupt I²C

- Il confronto BSP NVIDIA conferma ordine, scrittura zero e rilettura di I2C_INT_MASK. LAB USB inaMask e inaObs distinguono 18 cause prima, durante e dopo la scrittura. Blocco al primo errore conservato, PARKED e tensione invariati, CBC disattivata.
- PC: 26/26 comandi mirati, due build identiche, 22 arresti simulati, quattro scansioni complete del test maschera e aggiornamento/ripresa virtuale B verso A riusciti. FullRam escluso.
- Nano: 0.7.791 verificata in A, 0.7.790 conservata in B, ripresa automatica riuscita. Un tentativo fermato prima della scrittura I2C_INT_MASK dopo I2C_CNFG al controllo I2C_STATUS (bit 8 compatibile con BUSY). Nessun pacchetto al sensore o canale validato. Primo errore confermato in RAM, nessun altro tentativo, GPU in reset. Durata dello stato e canali da verificare. Vedi GPU-INA3221-791.md.

## 0.7.790 · Diagnostica APB_MISC e INA

- A02 a freddo qualificato usa HIDREV nativo in APB_MISC indipendentemente da EFUSE. INA conserva la visibilità iniziale, verifica clock e identità a ogni passo APB, senza scritture FUSE. LAB inaVis disponibile solo dopo ripristino verificato.
- PC: 23 test mirati e due build identiche riusciti, FullRam non ripetuto. Otto replay successivi hanno riprodotto lo stop.
- Nano: aggiornamento B, verifica e ripresa LAB riusciti, 0.7.789 conservata in A. HIDREV superato, poi INA BUS HOLD al passo 30 I2C_INT_MASK prima dei pacchetti. Ripristino VI e I2CSLOW incompleto, INA bloccato fino al riavvio. Nessun canale validato, visibilità indeterminata. GPU in reset, CBC disattivata, tensione e PARKED invariati. Vedi GPU-INA3221-790.md.

## 0.7.789 · Diagnostica APB

- Il passo 17 distingue clock FUSE, visibilità FUSE e HIDREV, con valori inattesi, eccezioni e letture tutte uno. Ordine MMIO e protezioni conservati.
- PC: 23 test mirati e build riproducibili riusciti, 14 sequenze MMIO identiche alla 0.7.788. FullRam non ripetuto.
- Nano: aggiornamento LAB USB e ripresa in A verificati, 0.7.788 conservata in B. INA fermato al secondo controllo APB per visibilità FUSE disattivata dopo il clock valido. HIDREV non interrogato, nessun pacchetto al sensore. Letture dei canali e dipendenza di HIDREV dalla visibilità da verificare. GPU in reset, CBC disattivata, PARKED e tensione invariati. Vedi GPU-INA3221-789.md.

## 0.7.788 · Qualifica ingressi periferici

- INA a freddo A02 ammette GPIO_IN 00 in modalità periferica solo con campioni coerenti e controlli ripetuti del controller. LAB USB aggiunge inaSf. Nessun pilotaggio forzato o modifica a PARKED, tensione e protezioni; CBC disattivata.
- PC: 21 comandi mirati e due build identiche riusciti. Trasferimento virtuale A verso B, nove tracce comuni e scritture LAB allineate corrispondono alla 0.7.787. FullRam non ripetuto con layout memoria invariato.
- Nano: installazione B e ripresa automatica verificate, 0.7.787 conservata in A. INA fermato al passo APB 17 dopo il primo campione, prima del secondo. Nessun cambio clock/reset o accesso al sensore; zero canali, GPU in reset. Sei guasti simulati su tre controlli riproducono il rifiuto, controllo positivo riuscito. Clock FUSE, visibilità, HIDREV e letture fisiche da verificare. Vedi GPU-INA3221-788.md.

## 0.7.787 · Diagnostica ingressi INA

- Il driver conserva la prima lettura anomala PS2/SCL o PS3/SDA, distinguendo posizione, bit validi, accesso fallito e registro tutto uno. LAB STATUS espone inaLine dalla RAM se disponibile. Testo del passo 15 corretto. PARKED, tensione e protezioni invariati, CBC disattivata.
- PC: due build identiche, 143 controlli FullRam, 49 aggiuntivi, 46 estesi e nove supplementari riusciti. Confronto PV4 storico limitato dalla memoria riuscito separatamente. Verificati dieci rifiuti e dieci sequenze MMIO.
- Nano: aggiornamento verificato in A, 0.7.786 conservata in B, ripresa LAB USB riuscita. Una scansione INA fermata al primo controllo ingressi prima dei clock o del sensore. Zero canali, GPU in reset. Attendibilità del registro GPIO in modalità periferica, commutazione, ripristino e letture fisiche da verificare. Vedi GPU-INA3221-787.md.

## 0.7.786 · Sorgente I2CSLOW e controllo linee

- INA a freddo seleziona temporaneamente CLK_32K da CLK_M solo con entrambi i clock spenti e reset attivi. Doppia verifica con attese di 64 µs in entrambe le direzioni, sorgente ripristinata per ultima e prima anomalia conservata in inaMux. Politica Home Hub limitata ad A02; tabella NVIDIA esplicita per B01. PARKED, tensione e protezioni invariati, CBC disattivata.
- PC: due build identiche, 141 comandi FullRam, 49 aggiuntivi, 46 estesi e nove supplementari riusciti con sovrapposizioni storiche. Sei passate e azzeramento sui due profili simulati; riusciti 18 casi di risposte corrotte e replay del rifiuto linee.
- Nano: aggiornamento B e ripresa LAB USB verificati, 0.7.785 conservata in A. INA fermato ai controlli PS2/SCL e PS3/SDA prima di scritture clock o accessi al sensore. Zero canali, GPU in reset. Otto casi indistinguibili riprodotti sul PC; valore e posizione del primo ingresso non valido ignoti. Selezione, ripristino e letture fisiche da verificare. Vedi GPU-INA3221-786.md.

## 0.7.785 · Gestione reset I2CSLOW

- INA rilascia e ripristina temporaneamente il reset I2CSLOW attorno al reset VI I²C nel percorso a freddo, nell’ordine BSP NVIDIA con attese e riletture. L’incertezza blocca la sequenza; LAB USB conserva inaSlow. PARKED, tensione e protezioni invariati, CBC disattivata.
- PC: due build identiche, 140 comandi FullRam, 49 regressioni aggiuntive, 46 verifiche estese e nove supplementari riusciti. Due scansioni simulate, 19 guasti e transizione virtuale riusciti. Sforamento del link risolto limitando l’inlining INA; corretto un test del vecchio veto al reset.
- Nano: aggiornamento LAB USB e ripresa in A verificati, 0.7.784 conservata in B. Controllo reset iniziale superato; unica scansione fermata al passo 15 su CLK_M ereditato invece di CLK_32K, prima delle scritture INA. Zero canali, GPU in reset. Replay PC confermato; sorgente attesa e ripristino riusciti solo in simulazione. Gestione della sorgente condivisa e letture fisiche da verificare. Vedi GPU-INA3221-785.md.

## 0.7.784 · Selezione temporanea della sorgente VI

- VI I²C 208 seleziona temporaneamente PLLP / 5 da clk_m / 1 ereditato, solo con reset attivo ed entrambi i clock spenti. Prima divisore, poi sorgente; ripristino in ordine inverso dopo reset e rilascio clock. Doppie riletture e attese proteggono la sequenza. LAB aggiunge inaSrc e passi 33–37. PARKED, tensione e protezioni invariati, CBC disattivata.
- PC: due build identiche, 139 comandi FullRam, 49 regressioni aggiuntive, 46 controlli estesi e nove supplementari riusciti con sovrapposizioni storiche. Sei passate e 16 lavori GPU simulati per profilo da 2.272 e 3.644 MiB. Due scansioni LAB simulate con ripristino, 46 rifiuti prima delle scritture, 21 anomalie e aggiornamento virtuale A verso B riusciti. Corretti overflow del link di 26 byte, modello registro VI e parser delle costanti C.
- Nano A02: aggiornamento LAB USB e rilettura in B riusciti, 0.7.783 conservata in A. Riavvio e ripresa automatica confermati. INA ha superato i passi 10–13 e si è fermato al 14 sul reset I2CSLOW, prima di commutazioni o letture. Due consultazioni RAM hanno confermato la diagnosi.
- Replay PC sulla stessa immagine: rifiuto senza scritture al controller. Con il bit iniziale azzerato, tre canali e ripristino riusciti in simulazione. Reset condiviso, controlli successivi e acquisizione fisica restano da verificare. GPU in reset, CBC disattivata, PARKED, tensione e protezioni invariati. Vedi GPU-INA3221-784.md.

## 0.7.783 · Reset VI I²C temporaneo

- INA rilascia, inizializza e ripristina temporaneamente il controller VI I²C 208 nell’ordine BSP NVIDIA, solo con reset ereditato e due clock inizialmente spenti. LAB espone inaRst e passi 27–32. Nessun reset forzato con bus incerto. Modello web compattato entro 6 MiB con HTML identico.
- PC: due build identiche, 138 comandi FullRam e 49 regressioni aggiuntive riusciti, oltre alle verifiche estese. Sei passate e 16 lavori GPU simulati per profilo da 2.272 e 3.644 MiB. Due scansioni LAB simulate con ripristino e prove di guasto riuscite.
- Nano: installazione e rilettura in A via LAB USB e ripresa automatica riuscite, 0.7.782 conservata in B. INA ha superato il passo 9 e si è fermato al 10: clk_m / 1 ereditato invece di PLLP / 5. Nessun canale letto o commutazione clock/reset. Replay PC confermato; profilo atteso riuscito solo in simulazione. Selezione sorgente e acquisizione fisica da verificare. GPU in reset, PARKED, tensione e protezioni invariati, CBC disattivata.

## 0.7.782 · Clock VI I²C temporaneo

- INA acquisisce i clock VI I²C e I2CSLOW mancanti nell’ordine BSP solo con reset già rilasciato. Verifica il bus, rilascia i clock in ordine inverso e conserva la prima causa in LAB USB. Il modello web compatto conserva HTML e layout DMA.
- PC: due build identiche, 137 comandi FullRam e 49 regressioni aggiuntive riusciti, oltre alle verifiche estese. Sei passate e riuso verificati sui profili simulati da 2.272 e 3.644 MiB. Corretti riferimenti dei test, simulazione client e iniezione del guasto.
- Nano: aggiornamento LAB USB verificato in B, 0.7.781 conservata in A, ripresa automatica riuscita. Scansione fermata al passo 9 con VI I²C in reset, prima della commutazione dei clock o dell’accesso INA. Due consultazioni RAM e replay PC hanno confermato il blocco. Il modello con reset rilasciato ha letto tre canali e ripristinato i clock. Inizializzazione e ripristino del controller e acquisizione fisica restano da verificare. GPU in reset, PARKED, tensione e protezioni invariati, CBC disattivata.

## 0.7.781 · Accesso temporaneo I2CSLOW per INA3221

- Nano A02: installazione e verifica in A via LAB USB, 0.7.780 conservata in B e ripresa automatica riuscita. Una richiesta INA si è fermata al passo 8, clock VI I²C spento, prima della commutazione I2CSLOW e del trasferimento al sensore. Nessun canale convalidato. GPU in reset, zero lavori, CBC disattivata e protezioni invariate.
- Il client PC ha decodificato la risposta; due replay con I2CSLOW inizialmente acceso o spento hanno confermato il rifiuto prima delle scritture. Gestione VI, ciclo I2CSLOW e tre canali fisici restano da verificare. Stato iniziale I2CSLOW e tensione reale non deducibili.

- La diagnostica INA può acquisire temporaneamente I2CSLOW per una lettura locale o per tre canali in una richiesta LAB USB. Il clock già attivo viene conservato. Se spento richiede reset rilasciato, sorgente 32 kHz senza divisione e prerequisiti VI. Attese, riletture e completamento APB verificati precedono il rilascio con bus certamente inattivo. Un trasferimento incerto può lasciare il clock attivo e blocca altre letture INA senza dati parziali.
- LAB aggiunge diagnostica per i passi 14–21. PARKED, tensione, protezioni e configurazione del monitor invariati, CBC disattivata.
- Solo PC: due build identiche, 136 comandi FullRam, 49 regressioni aggiuntive e 46 verifiche supplementari riusciti. Sei passate, azzeramento e riuso su entrambi i profili simulati. Verificati guasti driver e LAB, 61 tracce GPU invariate e aggiornamento/ripresa virtuale con scansioni consecutive. Due test L2/CBC riusciti dopo correzione delle tabelle di versione.
- Vedi GPU-INA3221-781.md.

## 0.7.780 · Diagnostica bus VI

- LAB USB aggiunge INA autenticato e richiesta singola opzionale dal PC dopo verifica di versione, slot e GPU in reset. STATUS indica il primo dei 13 prerequisiti VI falliti senza ripetere l’accesso. Il client PC può consultare automaticamente il motivo.
- PC: riusciti 28 comandi mirati per l’estensione 0.7.779 e 31 per la 0.7.780, inclusi 26 arresti, 59 profili DT sintetici e 61 tracce GPU invariate. Aggiornamento e ripresa simulati, FullRam non ripetuto.
- Nano A02: verificati aggiornamenti 0.7.779 in A e 0.7.780 in B e due riprese automatiche LAB USB. La richiesta automatica precedente si è fermata prima del trasferimento. INA e STATUS manuali sulla 0.7.780 hanno superato sei controlli e si sono fermati al settimo per clock I2CSLOW disabilitato. Automazione del nuovo client provata solo in simulazione. Da verificare controlli 8–13 e tre canali. GPU in reset, alimentazione, clock, pin, PARKED, tensione e protezioni invariati, CBC disattivata.

## 0.7.779 · Diagnostica INA3221 in sola lettura

- Aggiunti i comandi locali INA e INA 0–2 sul controller già alimentato, configurato e inattivo. Le letture sono sequenziali; un errore scarta la coppia e blocca gli accessi INA per l’avvio. Nessuna attivazione automatica, programmazione del sensore o lettura di registri che consumano eventi.
- Controlli DT distinti per conflitti di indirizzo sul bus PMIC e sul ramo VI I²C, liste BootROM e profilo A02. INA non autorizza il pilotaggio GPIO6. PARKED, tensione richiesta e protezioni invariati, CBC disattivata.
- Solo PC: due build identiche, 133 comandi FullRam, 49 controlli aggiuntivi, 46 prove estese e nove verifiche supplementari riusciti. Sei passate e 16 lavori GPU simulati per profilo da 2.272 e 3.644 MiB, azzeramento e riuso verificati. Aggiornamento virtuale dalla 0.7.778 e tre cicli GPU riusciti.
- Durante i test risolti la voce di versione nella mappa VPR e un nuovo tentativo locale Zig. Nessun aggiornamento o test Nano. Disponibilità reale del controller e corrispondenza dei canali da verificare; spegnimento del regolatore e assenza di conflitti elettrici non dimostrati. Vedi GPU-INA3221-779.md.

## 0.7.778 · Studio successivo GPIO6 per la 0.7.779

- Il nuovo confronto solo PC verifica 63 file NVIDIA da archivi e copie locali. In 512 sequenze GPIO6 simulate, 63 hanno un livello alto tra le letture e 16 stati composti assenti a tutti gli istanti campionati. Il replay ARM64 mantiene il rifiuto a freddo su PV4 senza pilotare il pin.
- Nei 176 casi VI I²C e INA3221 le acquisizioni sono separate; il controllo PC respinge 16 risposte apparentemente valide con errori di reset simulati. VI I²C non è mappato in emulazione. Nei test DT il kernel rifiuta in 14 casi un secondo utilizzatore esplicito GPIO6; due duplicazioni sullo stesso bus e quattro destinazioni BootROM alterate sono rilevate solo dall'analisi PC. Nessuna di queste anomalie è accertata nel profilo originale.
- Regressioni GPIO6 riuscite, inclusi 12 avvii virtuali. Nessuna nuova prova Nano, immagine o FullRam. EN al destinatario, scarica a valle e controllo esclusivo della linea restano da qualificare. Blocco PARKED, tensione richiesta, protezioni e CBC disattivata invariati. Rapporto: GPU-GPIO6-FEEDBACK-779.md.
- Il nuovo confronto ARM64 solo PC segue GM20B, DVFS, regolatori, PWM e GPIO. Lo stato software di spegnimento può coincidere dopo una scrittura GPIO riuscita o fallita. La scarica attiva appartiene al regolatore alternativo disabilitato; la posizione di INA3221 resta da confermare. Le letture passive non provano la scarica di VDD_GPU o il controllo esclusivo di GPIO6.
- Superate prove mirate su 58 file BSP da archivi e copie locali: 1.536 interrogazioni, 48 arresti simulati e 192 coppie di richieste al monitor. Servono evidenze indipendenti di rete, abilitazione, uscita e margini di corrente durante le transizioni. Nessun conflitto fisico accertato, nuova prova Nano, immagine o FullRam. Rapporto GPU-GPIO6-INDEPENDENT-779.md.
- Solo PC: 50 file NVIDIA R32.7.1, liste PMC e profilo A02 confermano abilitazione attiva alta e richiesta bassa all'inizializzazione. La funzione alternativa riguarda DDR SD1. La lettura in uscita può riflettere il comando; INA3221 non certifica lo spegnimento del regolatore.
- Superati 1.536 casi di lettura BSP, 8.192 codici per conversione, dieci cambi di direzione e replay dei 22 campi confrontabili. Un conflitto transitorio simulato può sfuggire alla rilettura; nessuna evidenza che sia avvenuto sul Nano.
- Nessuna nuova immagine, modifica al kernel o prova Nano; FullRam non ripetuto. PARKED a freddo resta in sola lettura, tensione richiesta e protezioni invariate, CBC disattivata. Cablaggio del modulo e margini elettrici restano da verificare. Rapporto locale: GPU-GPIO6-EXTERNAL-779.md.

## 0.7.778 · Inventario e diagnostica GPIO6

- Nano A02: installazione e rilettura in B riuscite via LAB USB, 0.7.777 conservata in A. Riavvio e riconnessione automatica verificati.
- Un solo GPU ON ha restituito la prima causa. Due serie diagnostiche identiche: GPIO6 MAX77620 in modalità GPIO, ingresso basso, pull interni disattivati. PV4 PARKED ha bloccato l'accensione al passo 2, prima di PWM e GPCPLL. Nessuna richiesta di spegnimento o calcolo; GPU in reset nei due controlli successivi. Tensione richiesta e protezioni invariate, CBC disattivata.
- PC: replay ARM64 coerente sui 22 campi escluso il tempo di attività, sette varianti di pull e ripristino bus riuscite. FullRam eseguito prima dell'installazione. Tensione effettiva, circuito, sicurezza della commutazione e stabilità PLL restano da verificare.

- Il parser A02 distingue le linee Tegra e MAX77620 e rifiuta proprietari concorrenti o dichiarazioni ambigue. La diagnosi a freddo con PARKED rileva due serie AME, GPIO6, PUE e PDE, conta i byte e gestisce i pull. Un ripristino I²C5 incerto blocca la sequenza; OFF normale richiede rilettura esatta 01.
- La sequenza verso uscita bassa è verificata solo con un dispositivo in RAM. Sulla scheda il percorso PARKED è di sola lettura e l'accensione resta bloccata. Tensione richiesta e PWM invariati, protezioni mantenute, CBC disattivata. Pagina web ricodificata in build con contenuto e formato invariati.
- Solo PC: due build identiche, 132 comandi FullRam, 49 aggiuntivi e 46 confronti e regressioni riusciti, con sovrapposizioni e versioni storiche. Sei passate e 16 lavori GPU virtuali per profilo da 2.272 e 3.644 MiB, azzeramento e riuso. Transizione virtuale A verso B, ripresa LAB USB e tre cicli riusciti.
- Nella preparazione PC corretti DT fuori ordine, risposte LAB incomplete e registrazione APP. Problemi di compilazione e memoria del simulatore risolti con ripetizioni riuscite.

## 0.7.777 · Diagnostica PV4 e Device Tree

- Studio successivo solo PC per la futura 0.7.778. Il confronto con 43 sorgenti NVIDIA e DT A02 conferma in emulazione la sequenza GPIO6 MAX77620 da ingresso basso a uscita push-pull bassa. La routine di spegnimento da sola non garantisce il push-pull. Rimuovere PARKED dopo la verifica è una proposta, senza ordine globale dimostrato fra i driver NVIDIA.
- Cinque comandi mirati riusciti, incluse regressioni di 73 alberi e 16 avvii. Il modello si ferma su 25.632 anomalie di campionamento, 30 scritture incerte e tre errori di ripristino. Il controllo esistente accetta sei varianti DT sintetiche rifiutate dal nuovo inventario indipendente. Nessun secondo consumatore attivo GPIO6 identificato nell'export A02.
- Nessun cambio a kernel, immagine, tensione o protezioni; CBC disattivata e PARKED mantenuto. Nessuna nuova prova Nano o FullRam. Esclusività, pull interni e condizioni elettriche restano da verificare prima di consentire scritture. Le riletture digitali non escludono interferenze o impulsi.

- Nano A02: aggiornamento verificato da 0.7.776 in B a 0.7.777 in A, riavvio e ripresa LAB USB riusciti. Una sola accensione sorvegliata ha restituito il rifiuto al passo 2 per PV4 PARKED. PWM1 selezionato, porta V in modalità periferica; GPIO6 separato era un ingresso basso, senza conferma di uscita pilotata bassa.
- Due controlli successivi, l'ultimo oltre 100 secondi, hanno confermato GPU in reset, nessun calcolo o DMA e nessuna richiesta di spegnimento fisico. PARKED invariato, CBC disattivata, nessuna finestra TRIM. Tensione reale, forma d'onda e stabilità GPCPLL restano da verificare.
- Replay PC coerente sui 19 campi confrontabili escluso il tempo dall'avvio; sei varianti simulate hanno conservato il rifiuto. FullRam già eseguito prima dell'installazione, nessuna modifica al kernel durante il collaudo.

- Il kernel verifica riferimenti e conflitti DT A02 per PV4, PWM1 e GPIO6. Rifiuta letture CNF anomale anche con il bit della funzione speciale a zero. Nel ramo a freddo con PV4 a 0x21 conserva GPU OFF CHECK PV4 e il primo errore, senza rimuovere PARKED o abilitare la GPU.
- LAB USB autenticata espone pv4Check, pv4Cnf e pv4Gpio6, distinguendo uscita bassa, ingresso basso e dati incerti. Richiesta nominale 1 V, duty 121/256 e protezioni invariati, CBC disattivata. HTML compattato in build entro 6 MiB, contenuto ricostruito identico.
- Solo PC: 131 controlli FullRam, 49 aggiuntivi e 39 prove estese riusciti. Due build identiche. Verificati 73 DT, 16 risposte di avvio e 61 sequenze di accesso invariate sul percorso ordinario. Sei passate e azzeramento sui profili da 2.272 e 3.644 MiB; 49 lavori simulati sul profilo da 3.628 MiB.
- Aggiornamento virtuale B verso A, ripresa USB e tre cicli GPU simulati riusciti. Nella preparazione PC restavano da verificare configurazione GPIO6/PV4, esclusività del pin, comportamento elettrico e causa degli errori GPCPLL.

## 0.7.776 · Verifica preventiva PV4

- Studio successivo solo PC per la futura 0.7.777. NVIDIA R32.7.1 e DT A02 confermano PWM1 su PV4 e abilitazione separata del regolatore. Tegra richiede di azzerare il solo bit PARKED del gruppo; la 0.7.776 lo registra. Il rapporto omette LOCK del pin e può perdere variazioni successive all'ultima cattura.
- La rilettura di completamento non rileva da sola una scrittura ignorata. Due stati ammessi per GPIO6 sono ingressi bassi, insufficienti per dimostrare uscita push-pull bassa. Con PARKED attivo il codice si ferma prima di CNF.
- Verificati 30 file BSP, 16.420 vettori pinctrl, 1.792 casi GPIO6 BSP, 1.024 richieste ARM64 e 12 configurazioni sintetiche del parser. Il modello isolato di 15.160 prove rifiuta l'intervento con l'evidenza disponibile. HIGH resta possibile con PARKED azzerato.
- Nessuna modifica al kernel o immagine, nessuna nuova prova Nano o FullRam. Verifiche di proprietà, SFIO e uscita bassa prima e durante l'abilitazione restano raccomandazioni. Nesso elettrico non dimostrato; firmware, tensione richiesta, protezioni e CBC disattivata invariati.

- Nano A02: dopo un tentativo senza connessione, LAB USB ha verificato la 0.7.776 in B, conservando 0.7.775 in A. Riavvio e ripresa automatica riusciti, passaggio temporaneo cancellato.
- Un solo GPU ON ha confermato il blocco preventivo al passo 2: PV4 già PARKED all'ingresso. GPU OFF CHECK PV4, nessuna richiesta di spegnimento del Nano. GPU in RESET, nessun calcolo, memoria libera senza errori RAM. Nessun campione PWM o finestra TRIM. CBC disattivata.
- Il controllo si ferma prima della selezione SFIO e del comando al regolatore. PC: replay ARM64 coerente sui 16 campi diagnostici escluso il tempo di attività. FullRam non ripetuto. Forma d'onda, tensione reale, stabilità GPCPLL ed eventuale nesso con HIGH restano da verificare.

- Riscontro PC successivo: 19/19 scenari LAB simulati, cinque rifiuti prima di PWM1, quattro ripristini controllati, nove HOLD e un'accensione verificata. Nei nove rifiuti o ripristini il modello resta in RESET, LAB risponde e un nuovo ON viene negato senza scritture.
- PARKED al passo 6 consente ripristino al primo controllo, ma impone HOLD al controllo finale del regolatore. Un guasto a riposo invalida anche otto misure riuscite. Ripetuti confronto NVIDIA, matrice 16.388 ingressi, 61 tracce valide e passaggio virtuale A/B con tre cicli GPU. FullRam precedente verificato senza riesecuzione.

- A regolatore spento il driver verifica PV4 e selezione SFIO prima di preparare PWM1. PARKED, LOCK del pin, open-drain o ingresso non qualificato fermano la sequenza. Il primo guasto resta conservato nelle fasi successive e a riposo. LAB USB valida i dati per versione e conserva il valore iniziale nei nuovi cicli.
- Nessuna riscrittura del pin. Tensione richiesta, protezioni e CBC disattivata invariati. Tre tabelle costanti ricollocate entro il limite di avvio, senza spostare vettori, DMA o pool.
- Solo PC: due build identiche, 178/178 comandi riusciti, 129 FullRam e 49 aggiuntivi, più 33/33 confronti estesi. Sei passate e 16 lavori GPU simulati per profilo da 2.272 e 3.644 MiB, azzeramento e riuso verificati. 16.388 combinazioni iniziali, 66 scenari di accensione, sei guasti in arresto o riaccensione, 61 sequenze identiche nei percorsi ammessi.
- Nella preparazione PC corretti limite di collegamento, impronta APP e attese dei test; ripetute con successo le prove interrotte per memoria. Passaggio A verso B solo virtuale. Tensione fisica e stabilità GPCPLL restano da verificare.

## 0.7.775 · Interblocchi GPCPLL

- Studio successivo solo PC per la futura 0.7.776. Il DT A02 NVIDIA R32.7.1 conferma PWM1 su PV4 e abilitazione separata del regolatore. NVIDIA richiede la rimozione di PARKED; la 0.7.775 lo registra senza richiederne l'azzeramento. Il rapporto omette LOCK del pin e può perdere variazioni successive all'ultima cattura.
- La rilettura di completamento da sola non rileva una scrittura ignorata nel modello. Verificati 24 file BSP, 16.420 casi AArch64 pinctrl e 72 scenari sulla 0.7.775, inclusi 42 guasti respinti. Regressioni PWM e NVIDIA riuscite. Verificate 415 impronte FullRam senza ripetere la suite.
- Verificare il pin prima dell'abilitazione e durante l'accensione resta una raccomandazione da implementare. Nessuna nuova prova Nano. Firmware, tensione richiesta, protezioni e CBC disattivata invariati. Nesso elettrico tra PARKED e arresto non dimostrato.

- Nano A02: aggiornamento LAB USB verificato da B ad A, 0.7.774 conservata in B. Riavvio e ripresa automatica riusciti. Una sola accensione GPU sorvegliata. I due gruppi diagnostici PWM coincidono. SYNC superato, poi arresto PLL PRE SEL prima del VCO. Nessuna finestra TRIM, verifica a riposo o calcolo. LAB chiusa e spegnimento fisico confermato. Tensione configurata, protezioni e CBC disattivata invariate.
- PC: immagine identica alla build collaudata. Replay coerente su tutti i campi tranne il tempo dall'avvio. Le prove sintetiche isolano la decisione software. Resta da valutare la gestione PARKED del pin PWM1 rispetto a NVIDIA. Nessuna causa elettrica dimostrata; frequenza e stabilità non accertate.

- Il driver riconferma DFS e CAL_DONE prima di ENABLE e SYNC, ricontrolla la sorgente dopo SYNC e PRE prima del VCO e alla chiusura di RUN, TRIM e sospensione prima del lavoro. Tensione richiesta, protezioni e primo errore invariati, CBC disattivata.
- GPU ON via LAB USB e GPU COLD espongono i due campioni pwmClock prima di GPIO6 e ENABLE. Il client ricava le frequenze teoriche dal modello NVIDIA. LLD condivide i suffissi costanti entro i limiti e le posizioni DMA previsti. La diagnostica non misura la tensione fisica.
- Solo PC: due build identiche, 177 comandi riusciti, 128 FullRam e 49 aggiuntivi, più 30 confronti separati. Sei passate e azzeramento finale sui profili simulati da 2.272 e 3.644 MiB, 16 lavori GPU per mappa.
- Verificati 54 guasti prima di ENABLE/SYNC, 16 prima del VCO, otto tardivi a riposo e 24 al lancio. Le 61 sequenze MMIO mantengono scritture e attese. Corretti registrazione APP, riconoscimento delle fasi e arrotondamento client di 1 Hz; ripetizioni riuscite.

## 0.7.774 · Riconferme DFS e TRIM

- Studio successivo solo PC per la futura 0.7.775, senza nuova build. Verificati 60 file BSP NVIDIA R32.7.1, taratura ADC e percorso PWM, 615.401 richieste simulate, 126 avvii del modello GPCPLL e 32 chiamate a regime. La differenza di arrotondamento PWM da sola non spiega il blocco fisico.
- Tre criticità temporali restano da correggere: conferme DVFS e CAL_DONE prima di ENABLE e SYNC, campi stabili prima del VCO e chiusura TRIM prima di stabilità o lavoro. Dodici variazioni tardive hanno raggiunto L2 nell'emulatore, fermato prima dell'esecuzione. Tutti i 18 rifiuti simulati hanno conservato il primo errore prima del VCO. Restano da distinguere le condizioni del pin PWM e di PLLP.
- Kernel, protezioni, tensione e CBC disattivata invariati. Integrità FullRam verificata senza ripetere la suite. Nessun aggiornamento o prova Nano. Causa elettrica e stabilità GPCPLL restano da accertare.

- Nano A02: aggiornamento LAB USB verificato da 0.7.773 in A a 0.7.774 in B. Riavvio e ripresa automatica riusciti, B attivo e layout valido. Un solo GPU ON ha segnalato il primo blocco al passo 24 di SYNC, prima del VCO, come nelle 0.7.772 e 0.7.773. Zero finestre TRIM, nessun controllo a riposo o calcolo. LAB chiusa e spegnimento fisico confermato. CBC disattivata, protezioni invariate.
- PC: corrispondenza con l'immagine FullRam precedente verificata. Replay A02 coerente sui 21 campi confrontabili; due controlli sintetici hanno superato otto finestre e verifica a riposo. Causa fisica, frequenza e stabilità restano da accertare. PLL LOCK identifica la fase e non dimostra perdita di aggancio.

- Il GPCPLL gestito riconferma i parametri DFS prima di SYNC, selezione VCO e misure. Un controllo finale dopo la coppia TRIM precede l'accettazione della finestra, l'esito LAB a riposo e l'avvio. Verifica anche prima del bypass allo spegnimento. Primo errore, PWM, tensione richiesta, soglie, protezioni e CBC disattivata invariati.
- Solo PC: due build identiche, 176 comandi riusciti, 127 FullRam e 49 aggiuntivi, più 25 esecuzioni supplementari. Sei passate e azzeramento e riuso verificati sui profili simulati da 2.272 e 3.644 MiB. Rifiutate 528 alterazioni, otto guasti tardivi segnalati nella stessa risposta LAB.
- Dopo il lavoro simulato restituite 348 pagine DMA nel caso regolare, trattenute nei sei guasti. Scritture precedenti identiche su 61 tracce. Installazione e ripresa LAB USB A verso B, tre cicli GPU solo simulati. Corretti limite di avvio, conservazione del campione valido e due percorsi storici APP.
- Costo delle nuove letture e stabilità fisica restano da verificare. Impulsi tra campioni possono sfuggire.

## 0.7.773 · Verifiche anticipate di alimentazione

- Studio successivo solo PC per la futura 0.7.774. Confronto GPCPLL NVIDIA R32.7.1 identico da copia locale e archivio. Eseguiti 3.312 casi del regolatore, 42 letture simulate e 168 confronti aritmetici.
- In emulazione, parametri DFS alterati in PRE possono essere rifiutati dopo la selezione VCO. Variazioni a fine TRIM, inclusa perdita CAL_DONE, possono superare la conferma a riposo o il controllo prima del lavoro. Su 506 iniezioni e 88 tracciamenti, 44 variazioni tardive hanno raggiunto l'ingresso L2, dove l'emulatore è stato fermato. Confermati i blocchi indipendenti PWM, bus e contatori discordi. Alcune variazioni tardive allo spegnimento senza DMA non sono segnalate.
- Regressione CAL_DONE riuscita, impronte FullRam verificate senza ripetere la suite. Nessun lavoro GPU, nuova immagine o modifica al kernel. Le correzioni restano proposte. Tensione, protezioni e CBC disattivata invariate. Nano spento, nessun nuovo test fisico. Il precedente arresto al passo 24 precede questi problemi; causa elettrica indeterminata.

- Nano A02: aggiornamento LAB USB verificato da 0.7.772 in B alla build corretta 0.7.773 in A. Riavvio e ripresa automatica riusciti, passaggio temporaneo cancellato con verifica. A attivo, B conservato, struttura valida. 3.628 MiB liberi senza errori RAM segnalati, GPU in reset.
- Una sola accensione sorvegliata ha restituito il primo errore PLL al passo 24 di SYNC, prima del VCO e delle finestre TRIM. Nessun calcolo. LAB chiusa e spegnimento fisico confermato. Tensione, protezioni e CBC disattivata invariate.
- PC: impronte del pacchetto verificate. Replay ARM64 coerente sui 21 campi confrontabili, escluso il tempo dall'avvio. Due controlli sintetici hanno superato otto finestre e verifica a riposo. Causa elettrica e stabilità fisica restano da accertare; il nome della fase non dimostra perdita di aggancio o sovratensione.

- Il driver ricontrolla PWM1, PV4, PLLP, reset e isolamento prima di GPIO6 e durante l'uscita dal reset. Nei percorsi immediato e differito verifica dominio e inattività del client 34 dopo la transazione sul regolatore e ricontrolla prima di entrambe le letture ID. Primo errore conservato, blocco automatico, tensione e limiti invariati, CBC disattivata.
- Sulla GPU accesa da Home Hub, la seconda lettura richiede clock GPU e riferimento PLL validi e verifica l'intera parola PWM1 con clock e reset del controller. Il primo errore POWER blocca ulteriori accessi interni anche se il valore torna valido. Percorso ereditato, tensione, soglie, protezioni e CBC disattivata invariati. Il riuso della routine di cattura ha risolto il limite iniziale di avvio senza cambiare linker, memoria o dimensione Image.
- Solo PC, build corretta: due compilazioni identiche, 125 comandi FullRam e 48 controlli aggiuntivi riusciti, più 24 confronti separati. Sei passate e 16 lavori GPU simulati per profilo da 2.272 e 3.644 MiB, azzeramento e riuso. Dieci cicli B1 consecutivi simulati senza riavvio.
- La prima build accettava sei anomalie brevi e in tre casi concomitanti riportava PLL per primo. La correzione blocca tutti e nove con POWER. Passate 24 iniezioni su otto fasi, 64 alterazioni PWM e 61 confronti di accesso; sei sorgenti verificati con l'archivio NVIDIA R32.7.1. Il precedente verbale Supply riguarda solo la prima build.
- Variazioni interamente tra letture possono sfuggire.

## 0.7.772 · Primo errore GPU nella risposta LAB

- Studio successivo solo PC per la futura 0.7.773. Confronto NVIDIA R32.7.1 su 52 file e DT A02 identico da sorgenti locali e archivio. Verificati 972 scenari del regolatore, 256 conversioni del monitor e 10 regressioni.
- Dei 77 guasti persistenti simulati, 69 sono stati intercettati solo dopo due letture dell'identificativo GPU. Tutti bloccati prima di firmware e calcoli. Sei transitori restano indistinguibili nella risposta LAB.
- Proposti controlli anticipati PWM1, PV4 e PLLP e uniformità dei percorsi del controller memoria. Interventi ancora da implementare. Kernel e immagini invariati, nessuna nuova FullRam o prova Nano. Tensione, soglie e CBC disattivata invariate. Causa elettrica e stabilità restano aperte.

- Nano A02: aggiornamento LAB USB verificato da 0.7.771 in A a 0.7.772 in B, con A conservato. Riavvio e ripresa automatica riusciti. La risposta al singolo GPU ON ha comunicato il primo errore PLL al passo 24 di SYNC, prima del VCO e della prima finestra TRIM. Nessuna perdita CAL_DONE segnalata. PLL LOCK non dimostra uno sgancio fisico.
- LAB chiusa e alimentazione scollegata, Nano spento. Nessun comando successivo, calcolo o ulteriore tentativo. Una lettura preliminare separata è stata bloccata dalla revisione automatica senza raggiungere il dispositivo. Tensione, protezioni e CBC disattivata invariate.
- PC: impronte di pacchetto e server verificate. Simulazione locale con il dato acquisito: 21 campi confrontabili riprodotti salvo il tempo di attività. Causa elettrica e stabilità GPCPLL restano da accertare; nessuna attribuzione retroattiva del blocco precedente.

- Con server aggiornato e LAB USB autenticata, GPU ON restituisce automaticamente il primo errore nella stessa risposta, distinguendo alimentazione e controller memoria, bus, PLL e TRIM. Indica il punto di arresto e l'eventuale richiesta di spegnimento. Il successo richiede otto finestre e il primo controllo a riposo.
- Attesa asincrona fino a 15 secondi sul Nano. Avviso locale persistente in HOLD, prioritario se la comunicazione si interrompe. Nessun avvio automatico di ACR o calcolo, nessuna scrittura aggiuntiva su USB o SD. LAB ordinaria e kernel precedenti mantengono la risposta immediata. Tensione, CAL_DONE, protezioni e CBC disattivata invariati.
- Solo PC: due build identiche, 168 verifiche riuscite, 122 FullRam e 46 aggiuntive, più 22 esecuzioni estese. Sei passate e azzeramento sui profili emulati da 2.272 e 3.644 MiB. Verificati 35 blocchi, 11 perdite CAL_DONE, avviso HDMI a rete persa e 61 sequenze di accesso invariate. Aggiornamento virtuale e tre cicli GPU simulati riusciti.
- Durante la preparazione PC sono stati corretti il limite del linker e i problemi dei test di memoria, cache e immagine storica. Causa del precedente HOLD e stabilità GPCPLL reale restano da verificare.

## 0.7.771 · Riconferma CAL_DONE

- Nano A02: aggiornamento LAB USB verificato in A, 0.7.770 conservata in B. Riavvio e ripresa automatica riusciti. Una sola accensione GPU: RESET CLEAR e MC WAIT, poi GPU HOLD. Spegnimento fisico confermato e LAB chiusa. Nessun calcolo, CBC disattivata, tensione e protezioni invariate.
- La revisione automatica ha fermato la lettura diagnostica successiva. Primo guasto, finestre completate ed esito CAL_DONE restano ignoti. Il conteggio a GPU spenta non è l'esito della prova. Stabilità GPCPLL non confermata.
- PC: verificati pacchetto e integrità del verbale FullRam esistente. Nel replay isolato il controllo regolare ha completato otto finestre e controllo a riposo. In 35 casi sintetici HOLD è comparso dopo zero-otto finestre, persistendo per tre controlli senza calcoli, DMA o CBC. Le simulazioni non identificano la causa Nano; serve acquisire il primo guasto.

- Il driver riconferma CAL_DONE e i bit stabili di DVFS1 dopo ogni CFG3 valido, prima del VCO e del consenso al lancio. La protezione vale per SYNC, TRIM, riposo e sospensione. COLD e TIME conservano le osservazioni originali, TRIM il primo errore. Nessuna seconda lettura sostituisce un valore respinto. Tensione, limiti, attese e blocchi invariati, CBC disattivata.
- Solo PC: 167 controlli riusciti, 121 FullRam e 46 aggiuntivi, più 22 esecuzioni estese. Due build identiche. Sei passate e azzeramento sui profili simulati da 2.272 e 3.644 MiB, 16 lavori GPU simulati per profilo. Scritture invariate su 61 percorsi.
- Verificati 13 punti di perdita calibrazione, 225 letture PRE e 75 conferme al lancio. GPU START resta bloccato senza conferma finale anche dopo otto finestre valide. Aggiornamento B verso A e ripresa USB solo virtuali. Corretti i test di profilo, ordine e impronta APP; ripetute con successo due prove interrotte per memoria.
- Nel replay del precedente HIGH il blocco resta prima della prima finestra. Letture separate possono non osservare impulsi brevi.

## 0.7.770 · Diagnostica GPU COLD

- Studio successivo solo PC per la futura 0.7.771, senza nuova immagine. Il confronto NVIDIA R32.7.1 copre calibrazione di fabbrica e interna, monitor e richieste di tensione del regolatore Linux. Banco AArch64 identico con sorgenti estratti e archivio; 15 regressioni mirate riuscite. Verificati quattro artefatti e 285 ingressi precedenti. FullRam non rieseguito.
- Il modello riproduce perdita tardiva di CAL_DONE tra DVFS1 e CFG3. Il blocco alla lettura successiva può seguire la selezione VCO o un controllo locale di lancio riuscito. Resta da valutare una conferma successiva al campione valido conservando il primo errore. L'anomalia simulata è distinta dall'arresto fisico prima del VCO. Nessuna nuova prova Nano. Tensione, protezioni e firmware invariati, CBC disattivata. Causa elettrica e stabilità ancora da verificare.

- Nano A02: aggiornamento LAB USB scritto, riletto e avviato in B, 0.7.769 conservata in A. Ripresa automatica riuscita. Al primo GPU ON il controllo del rilevatore ha fermato SYNC al passo 24, prima di PRE e VCO. Calibrazione segnalata, nessun errore temporale, bus o alimentazione precedente. Zero finestre TRIM completate. Nessun calcolo o ripetizione. Spegnimento fisico su richiesta del driver confermato.
- PC: impronte del rilascio verificate, primo errore riprodotto su ARM64 emulato, 27 prove mirate riuscite. FullRam appartiene alla precedente attività. Causa fisica del superamento della soglia e stabilità GPCPLL restano da accertare. Tensione, protezioni e CBC disattivata invariate.

- GPU COLD via LAB autenticata, selettore 29, legge solo dalla RAM. Registra gli istanti CPU intorno a DVFS1 e CFG3 nelle fasi SYNC e PRE, comando PWM verificato, CAL_DONE e primo campione rifiutato. Distingue valori mancanti e zero, conserva il primo errore e blocca anomalie temporali. Tensione, soglie e protezioni invariate, CBC disattivata.
- Solo PC: due build identiche, 166 controlli riusciti, 120 FullRam e 46 aggiuntivi. Sei passate e azzeramento sui profili simulati da 2.272 e 3.644 MiB. Distinte 49 collocazioni simulate; 256 decisioni identiche a 0.7.769 e stesso ordine degli accessi su 61 percorsi. Aggiornamento virtuale e ripresa LAB USB, tre cicli GPU simulati riusciti.
- I tempi CPU non misurano la conversione analogica.

## 0.7.769 · Tempi delle letture GPCPLL

- Studio successivo solo PC per la futura 0.7.770. Banco ARM64 su 49 sorgenti NVIDIA R32.7.1, risultati identici da archivio e cache. Superate 288 simulazioni con due inizializzazioni, 1.704 richieste consecutive e otto regressioni. Riprodotto il blocco precedente con 49 collocazioni temporali delle letture, sei guasti di registri o bus e cinque discrepanze PWM.
- Il modello mantiene la calibrazione di fabbrica e riprogramma il PLL alla riaccensione. In 90 di 120 sequenze con guasto al regolatore la richiesta finale diverge dallo stato della linea dopo una seconda azione riuscita. Riguarda la futura gestione dinamica, assente nella 0.7.769 a tensione fissa.
- Versione invariata, nessuna nuova immagine o prova Nano. FullRam non rieseguito, verificate 277 impronte precedenti. Tensione, soglie, protezioni e CBC disattivata invariate. Restano da datare gli accessi prima del VCO e verificare causa fisica e stabilità GPCPLL.

- Nano A02: primo tentativo LAB USB scaduto senza scritture; secondo riuscito. 0.7.769 verificata in A, 0.7.768 conservata in B. Riavvio e ripresa automatica riusciti, memoria senza errori.
- Una sola accensione GPU senza calcoli. Primo controllo del rilevatore dopo SYNC oltre il limite superiore al passo 24 di PLL LOCK, prima del VCO. Attesa minima rispettata, 0/8 finestre TRIM. Letture periodiche vuote perché RUN non raggiunta. Spegnimento fisico confermato, LAB chiusa.
- PC: impronte del rapporto e del pacchetto verificate. Replay TIME e TRIM ha confermato il blocco prima della commutazione anche dopo un successivo campione ammesso simulato. FullRam non ripetuto. Il dato non dimostra sovratensione o perdita fisica di aggancio; causa e stabilità restano da verificare.

- GPU TIME via LAB registra per otto controlli gli istanti CPU prima e dopo DVFS1 e CFG3 da ENABLE_ACK, con comando PWM verificato. Gestisce letture incomplete e blocca anomalie del timer. Tensione, soglie e protezioni invariate, CBC disattivata. Gli istanti descrivono gli accessi CPU, non la tensione o la conversione del rilevatore.
- Solo PC: due build identiche, 165 controlli riusciti, 119 FullRam e 46 aggiuntivi, più 15 esecuzioni supplementari. Sei passate e 16 lavori GPU simulati per profilo da 2.272 e 3.644 MiB, azzeramento e riuso. Aggiornamento virtuale B verso A, ripresa LAB USB e tre cicli GPU simulati riusciti.
- In 61 percorsi l'ordine degli accessi coincide con 0.7.768. Riprodotto lo stop dopo due finestre. Verificati 80 guasti timer, due limiti POST_END e 12 anomalie PWM. Corretti il vincolo sulla seconda lettura e il timer del simulatore, poi ripetute le prove interessate.

## 0.7.768 · Storico dei controlli GPCPLL

- Studio preparatorio 0.7.769 solo PC. Banco ARM64 su 49 file BSP NVIDIA R32.7.1, esiti identici da archivio e copie verificate. Superati il nuovo confronto e cinque controlli precedenti, incluso lo stop prima della terza finestra. Esaminati 128 codici, 864 richieste di frequenza, 432 combinazioni termiche, 288 casi di alimentazione e 768 sequenze di lettura. FullRam non rieseguito.
- Il modello distingue carico nullo e non valido. A riposo una riduzione di frequenza può lasciare invariata la tensione richiesta; una transizione termica può cambiarla senza riprogrammare il PLL. Il successo del cambio clock non garantisce quello della tensione in POST.
- Nessuna modifica a versione 0.7.768, binario, tensione, protezioni o firmware. CBC disattivata. Nessuna nuova prova Nano. Registrare gli istanti e verificare indipendentemente l'alimentazione sono proposte. Causa elettrica ancora aperta.

- Nano A02: primo trasferimento interrotto prima di UPDATE APPLY. Seconda sessione LAB USB riuscita, 0.7.768 verificata in B con 0.7.767 in A. Riavvio e ripresa automatica confermati.
- Una sola accensione GPU. Tre controlli iniziali con CAL_DONE attivo, ma solo due finestre TRIM accettate. HIGH ha bloccato il terzo conteggio al passo 26. Spegnimento fisico confermato e LAB chiusa. Nessun calcolo, CBC disattivata, tensione e protezioni invariate.
- Replay PC: riprodotti tutti i campi TIME e TRIM; perdita CAL_DONE e incoerenze CFG3 producono diagnosi diverse. Le letture non provano perdita fisica di aggancio o sovratensione. Causa elettrica e stabilità su otto finestre restano da verificare. FullRam non ripetuto.

- GPU TIME via LAB autenticata conserva fino a otto controlli iniziali con CAL_DONE e codice del rilevatore, distinguendo dati non attendibili da zero e registrando il punto di arresto. GPU TRIM conserva il primo errore. Nessun dato aggiunto al web pubblico. Tensione, soglie, blocchi e CBC disattivata invariati. Riposizionata una tabella di sola lettura senza cambiare indirizzi DMA.
- Solo PC: due build identiche, 164 controlli riusciti, 118 FullRam e 46 aggiuntivi, più 14 verifiche estese. Sei passate e 16 lavori GPU simulati per profilo da 2.272 e 3.644 MiB, azzeramento e riuso. In 61 percorsi gli accessi coincidono con la 0.7.767. Riprodotto lo stop a tre finestre, distinte 25 storie e provati 128 codici al quarto controllo, 123 bloccati. Aggiornamento virtuale e ripresa LAB USB riusciti.
- La simulazione non identifica la causa elettrica.

## 0.7.767 · Tempi di commutazione GPCPLL

- Nuovo collaudo Nano A02 via LAB USB: una sola accensione GPU. Passaggio VCO e attese iniziali riusciti. Tre finestre TRIM su otto valide, con coppie coerenti e nessuno scarto. Prima della quarta il rilevatore ha segnalato HIGH in esercizio. Protezione di spegnimento scattata e spegnimento fisico confermato. Nessun calcolo, aggiornamento o riavvio. CBC disattivata, tensione richiesta e protezioni invariate.
- PLL LOST non dimostra uno sgancio fisico. Stabilità su otto misure e causa elettrica restano da verificare. Replay PC sulla stessa immagine AArch64: confermati arresto prima della quarta misura, blocco del riavvio e distinzione dai guasti simulati CAL_DONE e CFG3. FullRam non ripetuto.

- Verifica successiva Nano: riapertura manuale LAB USB riuscita a 100 Mbit/s. Sei risposte autenticate su sei in due minuti, anche dopo 68 secondi senza richieste. Due verifiche confermano avvio A, destinazione B e layout valido. Kingston pronta senza scritture LAB, GPU in reset, 3.628 MiB liberi senza errori RAM. Nessun riavvio o aggiornamento.
- La caduta precedente non si è riprodotta nella breve osservazione. Causa, stabilità prolungata e funzionamento a 1 Gbit/s restano da chiarire. Sul PC verificata l'impronta del programma LAB; rapporto locale aggiornato. Nessuna modifica ai driver o nuova FullRam.

- L'operatore ha confermato il comando TIME digitato dalla tastiera sull'hub dopo la seconda ripresa automatica. La console ha risposto correttamente. Nella verifica successiva il PC ha perso la connessione mentre il Nano indicava LAB ACTIVE. Due nuovi accessi manuali autenticati, senza scritture sulla Kingston, hanno perso la risposta successiva. LAB sospesa su richiesta.
- Con il solo web, una lettura valida a 100 Mbit/s e quattro scadute. Il Nano indicava poi WEB OFF e tre scarti aggregati. Nessun aggiornamento o riavvio aggiuntivo; GPU spenta. Windows ha segnalato il vicino Ethernet irraggiungibile. Nel codice, perdita del link o invalidazione DHCP disattivano web e chiudono LAB; ERR somma scarti RX e indisponibilità dei descrittori TX. Mancano evidenze per attribuire il guasto a traffico, cavo o driver. Nessuna correzione software o nuova FullRam.

- Nano A02, 24 dicembre: la tastiera sull'hub esterno ha consentito l'accesso LAB USB. Kingston rilevata su SuperSpeed. Due riavvii LAB consecutivi e due riprese automatiche autenticate riusciti, senza nuovo codice. Cancellazione verificata, modalità WT, avvio da A con B di destinazione e 3.628 MiB liberi senza errori RAM. La seconda sessione rispondeva oltre due minuti. Nessun aggiornamento o cambio slot. GPU spenta, CBC disattivata.
- PC: corrispondenza delle 264 impronte precedenti e dell'immagine con il rapporto microSD. FullRam non ripetuto. Confermato il rilevamento della tastiera sull'hub usato, senza dedurre i tasti digitati dopo il riavvio. Più hub in serie, mouse, guasti e margini elettrici restano da verificare fisicamente. GPCPLL non collaudato in questa prova.

- MicroSD fisica A02 preparata nel lettore PC. Verificata la APP mista con 0.7.765 in A e 0.7.766 in B. Scritta e riletta la 0.7.767 in A, poi selezionata A modificando solo il settore di selezione. B conserva 0.7.766. Riapertura in sola lettura e ricostruzione indipendente dei 63 MiB riuscite; GPT e area di avvio NVIDIA invariate. Rapporto di avvio disattivato.

- La nuova build riconosce tastiere e mouse HID Boot su USB 2.0 fino a quattro hub esterni in cascata oltre U27, entro il limite degli slot. Resta il TT singolo. Memorie, CCID e CDC richiedono collegamento diretto. La Kingston abbinata deve restare direttamente sul Nano; una seconda periferica SuperSpeed può bloccare LAB USB.
- Il driver ricontrolla le porte della prima tastiera in cascata e blocca il riavvio se la verifica è incerta. Invariati abbinamento, cache, rilettura e CBC disattivata.
- Solo PC: 163 comandi riusciti, 117 FullRam e 46 aggiuntivi, più 14 esecuzioni estese. Due build identiche. 40 esiti mirati sulla cascata, inclusi riavvii LAB USB virtuali e perdita della tastiera durante salvataggio e cancellazione. Sei passate e riuso sui modelli da 2.272 e 3.644 MiB. Le vecchie immagini riproducono il blocco anche con prese vuote; la nuova rileva la tastiera nelle due configurazioni provate.

- Nella verifica precedente, le immagini originali 0.7.766 e 0.7.767 funzionavano con tastiera diretta ma si fermavano con un secondo hub. La causa fisica specifica resta da confermare.

- Il driver B1 ricontrolla CAL_DONE e il rilevatore prima della selezione VCO. GPU TRIM include pllPreDet solo se il controllo riesce. PLL PRE SEL identifica l'arresto precedente alla commutazione.
- GPU TIME via LAB autenticata legge dalla RAM fino a 17 istanti relativi e due attese misurate. Il PC mostra i microsecondi e distingue le sequenze parziali. Invariati tensione richiesta, soglie, attese programmate, blocco al primo errore e CBC disattivata.
- Solo PC: due build ARM64 identiche, 160 controlli riusciti, 116 FullRam e 44 aggiuntivi, più 14 prove estese. Sei passate e azzeramento sui profili simulati da 2.272 e 3.644 MiB. Aggiornamento virtuale e ripresa LAB USB riusciti dopo la correzione dell'impronta APP.
- Verificati 61 percorsi con scritture e attese invariate. Tutti i 150 guasti isolati sulle nuove letture hanno bloccato la selezione. Possibili transitori tra campioni; i tempi delimitano l'intervallo senza dimostrare la causa elettrica. Nessuna prova o installazione Nano. Tempi fisici e stabilità GPCPLL restano da verificare.

## 0.7.766 · Coppia diagnostica PLL

- Studio successivo solo PC per la futura 0.7.767, senza nuova immagine. Il confronto NVIDIA R32.7.1 conferma 40 µs prima di SYNC e 2 µs prima del ritorno a 1/1, senza attesa dedicata all'assestamento successivo nel ramo studiato. La lettura diagnostica Linux precede SYNC, quella Home Hub lo segue.
- Due verifiche nuove e sei regressioni riuscite. Trentadue istanti simulati producono gli stessi 23 campi del blocco precedente. Tutti i 74 guasti di lettura tra scritture del divisore hanno fermato la sequenza. Verificate 256 combinazioni delle otto finestre e 128 codici del rilevatore. La 0.7.755 emulata può accettare un calcolo senza misura clock; la 0.7.766 richiede qualificazione.
- Manifesto e quattro artefatti invariati, FullRam non rieseguito. Nessuna modifica a tensione, protezioni o CBC. Nessun accesso al Nano. Tempi fisici, origine del rialzo e stabilità GPCPLL restano da verificare. La registrazione dei tempi è solo proposta.

- Nano A02: installazione e rilettura in B riuscite, 0.7.765 conservata in A. Riavvio e ripresa LAB USB automatici confermati. Una sola accensione GPU: sincronizzazione iniziale valida, HIGH dopo la selezione VCO al passo 26 di PLL SWITCH, prima della prima finestra TRIM. Conservati pllSyncDet e pllDet; pllVcoDet omesso. Protezione di spegnimento scattata, LAB chiusa dal PC e spegnimento fisico confermato. Nessun calcolo, CBC disattivata, nessuna modifica a tensione, firmware o protezioni.
- PC: immagine collaudata verificata e 23 campi diagnostici riprodotti con ingressi simulati. Verificati casi limite, distinzione dalla perdita di calibrazione e blocco persistente. Replay mirato separato da FullRam. Con 0/8 finestre frequenza, stabilità e causa elettrica restano da accertare.

- GPU TRIM via LAB conserva in RAM pllSyncDet e pllVcoDet, letture accettate prima e dopo la selezione VCO. Le fasi non superate sono omesse; pllDet resta separato per il primo errore. POWER OFF NANO mantiene la precedenza. Il PC verifica e mostra la coppia.
- Solo PC: 159 controlli riusciti, 115 FullRam e 44 aggiuntivi, più 13 esecuzioni estese. Due build identiche, sei passate e azzeramento sui profili emulati da 2.272 e 3.644 MiB. Verificate 25 coppie, 56 guasti ai limiti delle scritture, 61 tracce identiche alla 0.7.765 e 960 capacità di risposta. Aggiornamento virtuale e cicli GPU simulati riusciti.
- Nella preparazione PC sono stati corretti il controllo dell'impronta APP e l'esaurimento dei campioni nel simulatore, poi ripetute le prove interessate. Nessuna modifica al web, alla tensione o alle protezioni.

## 0.7.765 · Verifiche di alimentazione e calibrazione

- Studio successivo solo PC per la futura 0.7.766. Il banco ARM64 con funzioni NVIDIA R32.7.1 e periferiche simulate ha superato 18.252 sequenze DVFS e 1.014 cambi annullati, con risultati identici da sorgenti locali e archivio. Ripetuti anche i test del rilevatore e dell’alimentazione. FullRam non ripetuto.
- Il singolo passo PWM di differenza non giustifica nel modello ideale una modifica della regolazione. Riprodotti 22 campi dell’arresto precedente e 48 guasti bloccanti. Le 25 coppie ammissibili restano indistinguibili con il protocollo installato; due campi aggiuntivi le distinguono solo sul PC.
- Nessuna nuova immagine, modifica al kernel o firmware, installazione o prova Nano. Tensione effettiva, andamento del rilevatore e otto finestre complete restano da verificare.

- Nano A02: installazione verificata in A con 0.7.764 in B, riavvio e ripresa LAB USB riusciti dopo una prima attesa scaduta. Una sola accensione GPU. Avvio e prima finestra TRIM superati; serie fermata a 1/8. Il rilevatore GPCPLL ha segnalato HIGH al passo 26 con CAL_DONE superato. PLL LOST non dimostra uno sgancio fisico. Nessun ACR o calcolo, CBC disattivata. LAB interrotta e spegnimento fisico confermato.
- PC: immagine corrispondente alla build collaudata. Replay ARM64 con 22 campi coerenti su 375 combinazioni e perdita CAL_DONE distinta. FullRam non ripetuto. Stabilità delle otto finestre, tensione reale e causa elettrica restano da accertare.

- Il driver verifica le attese PWM e di alimentazione anche durante arresto e ripristino, con contatore monotono e blocco su anomalie. GPU TRIM e GPU PROFILE via LAB mostrano validità, causa, stima e fasi CAL_DONE dello stesso campione. Una lettura fallita invalida il codice precedente.
- CAL_DONE copre entrambi gli accessi al cambio del riferimento al passo 20. Il profilo di fabbrica accetta il livello sempre alto. Soglie invariate, CBC disattivata.
- Solo PC: 158 controlli riusciti, 114 FullRam e 44 aggiuntivi. Due build identiche, sei passate e azzeramento sui profili simulati da 2.272 e 3.644 MiB, dieci cicli B1. Verificati 98 percorsi CAL_DONE e otto sequenze di fabbrica. Due aspettative del banco corrette e riprovate.
- Nessun accesso al Nano. Il caso fuori soglia precedente resta bloccato in simulazione. Origine elettrica e stabilità GPCPLL sulla scheda restano da verificare.

## 0.7.764 · Diagnostica dei guasti TRIM

- Studio successivo solo PC in preparazione della futura 0.7.765. Il confronto con NVIDIA R32.7.1 ha esaminato calibrazione, curva CVB, regolatore PWM, riferimento esterno e DET_MAX. Confermato nel modello il blocco prudenziale al passo 24 prima del VCO. PLL LOCK da solo non dimostra perdita di aggancio o sovratensione.
- Sette esecuzioni mirate riuscite, inclusi 128 codici sintetici, anomalie, cicli GPU, sequenze TRIM e confronto degli accessi. Restano da qualificare le attese di alimentazione, la validità del dato del rilevatore e il completamento CAL_DONE. Nessuna modifica a kernel, immagini, soglie o protezioni. FullRam non ripetuto, nessuna nuova prova Nano e nessuna immagine 0.7.765 prodotta. Tensione effettiva, causa fisica e stabilità GPCPLL restano aperte.

- Nano A02: aggiornamento LAB USB da A a B verificato, riavvio e riconnessione automatica riusciti. Layout verificato, CBC disattivata. Una sola accensione GPU. GPU TRIM ha conservato PLL LOCK al passo 24 e STOPPED 0/8. Il controllo del rilevatore CFG3 ha superato il limite superiore prima della selezione VCO. Nessun errore distinto di alimentazione o bus riportato. Nessun calcolo o ACR richiesto. Sessione interrotta e spegnimento fisico confermato.
- Verifica PC di immagine e pacchetto contro la build collaudata. Il modello ARM64 ha riprodotto i 18 campi diagnostici, con sei confronti, tre ammessi e tre bloccati. Il messaggio non dimostra una perdita di aggancio. Causa fisica, tensione effettiva e stabilità GPCPLL restano da accertare; nessuna attribuzione retroattiva alla 0.7.763.

- Il kernel conserva in RAM la prima anomalia di alimentazione, bus e GPCPLL, la sorgente iniziale e il numero di finestre completate. GPU TRIM via LAB legge la copia senza nuovi accessi hardware. Un guasto precoce è distinguibile da IDLE 0/8. POWER OFF NANO mantiene la priorità. CBC disattivata.
- Solo PC: due build identiche, 157 gruppi riusciti, 113 FullRam e 44 aggiuntivi. Sei passate e azzeramento sui profili simulati da 2.272 e 3.644 MiB. Verificati guasti precoci, interruzioni, LAB USB, aggiornamento virtuale e calcoli simulati. Il confronto fra immagini ha coperto 61 scenari. Corretti e ripetuti i controlli preliminari delle impronte APP.
- Nano spento, ultima versione 0.7.763 in A con IDLE 0/8 e HOLD. Nessuna prova fisica della 0.7.764. Causa e stabilità GPCPLL restano da accertare.

## 0.7.763 · Otto finestre TRIM

- Nano A02: aggiornamento LAB USB verificato da B ad A, riavvio e riconnessione automatica riusciti. Una sola accensione GPU. Dopo sei secondi GPU TRIM indicava IDLE 0/8; a dodici secondi STATUS ha richiesto GPU HOLD e spegnimento fisico. Nessuna frequenza convalidata, autenticazione, calcolo o vincolo DMA. CBC disattivata, nessun errore RAM. LAB interrotta e spegnimento confermato.
- Replay PC separato: cinque guasti simulati riproducono le due osservazioni, due controlli distinguono serie valida e rifiuto per frequenza bassa. La causa fisica resta indeterminata. Da verificare stabilità e frequenza reali.

- Prima di ACR il GPCPLL B1 richiede otto finestre indipendenti consecutive, a cadenza nominale di un secondo. Ogni finestra richiede due letture coerenti. Ammessi solo 4.533 e 4.534; il valore 4.532 blocca il calcolo per il ciclo. Resta il controllo separato al lancio. La prima anomalia è conservata in RAM, consultabile con GPU TRIM. CBC disattivata.
- Solo PC: 156 verifiche riuscite, incluse 112 FullRam. Due build identiche, sei passate sui profili sintetici da 2.272 e 3.644 MiB, azzeramento e riuso. Verificati 256 ordini ammessi, 30 interruzioni, dieci cicli GPU simulati e aggiornamento virtuale B verso A. Profilo da 3.628 MiB con 49 completamenti simulati riuscito.

## 0.7.762 · Avvio GPCPLL B1

- Nano A02: installazione verificata in B con 0.7.761 in A. Riavvio e ripresa LAB USB riusciti. Il PLL ha completato il passo 26 senza errori del bus. Due letture TRIM concordi indicavano 217,536 MHz contro 217,600 MHz richiesti, un conteggio sotto il minimo. PLL RATE e CLOCK HOLD hanno bloccato ACR. Nessun calcolo, DMA privato o CBC.
- La revisione PC ha impedito GPU OFF in CLOCK HOLD. LAB chiusa e spegnimento fisico confermato. Il replay ARM64 con la routine NVIDIA ha verificato conversione, soglia e conservazione del primo campione, inclusi valori adiacenti e discordanti. Immagine invariata. Restano da verificare causa dello scarto, stabilità sotto carico e ritorno in bypass.

- Implementato avvio a freddo e arresto del GPCPLL GM20B B1 su A02 per il profilo acquisito nella 0.7.761. Punto previsto di 217,6 MHz. Nessuna modifica alla tensione richiesta o al firmware.
- Verifiche del rilevatore e di due finestre TRIM prima del calcolo, riletture, permessi MMU temporanei e diagnostica GPU PROFILE via LAB. Ritorno in bypass prima dell'isolamento. Le anomalie bloccano la sequenza e mantengono il DMA vincolato se l'arresto è incerto. CBC disattivata.
- Solo PC: due build identiche, 155 comandi riusciti, 111 FullRam e 44 aggiuntivi. Sei passate sui profili sintetici da 2.272 e 3.644 MiB, azzeramento e riuso. Confronti NVIDIA su 1.107 casi e 720 profili. Dieci cicli B1 simulati e aggiornamento virtuale con ripresa LAB riusciti. I guasti di arresto hanno mantenuto vincolate 348 pagine private.
- Nano invariato alla 0.7.761. Valori broadcast, calibrazione, frequenza effettiva, calcolo e ritorno in bypass restano da verificare sulla scheda.

## 0.7.761 · Diagnostica Maxwell in sola lettura

- Nano A02: installazione verificata in A, 0.7.760 conservata in B, riavvio e ripresa LAB USB riusciti dopo tentativi iniziali scaduti o rifiutati. Una sola accensione GPU. Profilo B1, speedo 2, calibrazione ADC presente. I campi diagnostici sono rimasti in RAM dopo GPU OFF.
- Bus e tempi TRIM superati, ma GPCPLL disabilitato, bypass attivo, SVOP e override a zero, inattività 5. Due conteggi nulli hanno attivato CLOCK HOLD prima di ACR. Nessun calcolo, CBC disattivata. GPU in reset, nessuna pagina DMA occupata, 3.628 MiB liberi senza errori, VPR verificata e LAB chiusa.
- Replay ARM64 separato sul PC: blocco riprodotto e confronto con la sequenza NVIDIA. 217,6 MHz è un obiettivo simulato. Causa dello zero e comportamento elettrico non verificati; nessuna nuova programmazione PLL o tensione.

- GPU PROFILE in console e LAB autenticata, GPU ADC e GPU IDLE in console espongono profilo del silicio, calibrazione ADC, PWM e campi PLL, SVOP e THERM con validità. Le letture provengono dalla RAM. Il PWM non certifica la tensione reale.
- PRI tardivo invalida il campo e blocca la sequenza; STALE rifiuta conteggi positivi senza conferme TRIM. Protezioni attive, CBC disattivata, nessuna nuova programmazione di PLL, tensione o rallentamento.
- Solo PC: 69 comandi distinti riusciti, due build identiche, 720 combinazioni con funzioni NVIDIA, 64 valori di inattività e 24 guasti. Ripetuti i 1.107 casi precedenti, passaggio LAB USB virtuale B verso A e cicli GPU simulati. Corretti il limite di compilazione e la validazione anticipata su PRI tardivo. FullRam integrale non ripetuto.

## 0.7.760 · Temporizzazione TRIM

- Approfondimento successivo solo PC in preparazione della 0.7.761, con versione di progetto invariata. Il confronto GPCPLL con NVIDIA R32.7.1 ha verificato 29 file e 1.107 casi ARM64, inclusi guasti simulati. Tre regressioni riuscite. FullRam non è stato ripetuto.
- Restano da qualificare preparazione GPCPLL, bypass, VCO, rallentamento e protezioni termiche. Le matrici sintetiche non autorizzano una frequenza sul Nano; causa dello zero TRIM ancora aperta. Kernel e immagini invariati, CBC disattivata. Nessuna nuova prova sul Nano.

- Sul Nano A02 la 0.7.760 è stata installata e verificata in B, con 0.7.759 in A. Ripresa LAB USB riuscita. Una sola accensione GPU: superate le due attese e 16 verifiche del bus. TRIM ha restituito zero entrambe le volte, con blocco FIRST ZERO prima di ACR. Nessun calcolo o ciclo completo. GPU in RESET, riarmo subordinato a riavvio, zero pagine DMA, 3.628 MiB liberi e VPR verificata. LAB chiusa.
- Il timer usa un'unica origine e soglie arrotondate in eccesso. GPU INFO via LAB espone frequenza e durata delle attese. Restano i blocchi automatici e CBC disattivata.
- Solo PC: 152 comandi riusciti, di cui 108 FullRam. Build riproducibili, sei passate e 16 lavori simulati per profilo da 2.272 e 3.644 MiB, dieci cicli GPU simulati e aggiornamento A/B virtuale. Una verifica separata ha riprodotto i 26 campi fisici e confrontato bypass, selettore, GPCPLL e rallentamento con NVIDIA R32.7.1. La causa del conteggio nullo resta da accertare. Nessuna programmazione PLL sul Nano.

## 0.7.758 · Diagnostica di clock e bus

- Collaudo Nano A02 del 22 dicembre. Installazione in B, verifica, riavvio e ripresa LAB USB riusciti, con 0.7.757 conservata in A. VPR verificata, 3.628 MiB condivisi liberi e zero errori RAM. Al primo GPU ON il bus iniziale è passato, la misura del clock è stata rifiutata e al controllo successivo è comparso un errore PRI. Arresto prima di ACR, nessun calcolo o ciclo completo. Nessun campione L2/CBC; CBC disattivata. LAB chiusa normalmente e Nano spento fisicamente.
- Quattro riproduzioni PC sullo stesso kernel hanno confermato i 16 campi diagnostici. Corretto il conteggio delle finestre nel controllo senza guasti. NVIDIA configura PRIV_RING prima del clock, Home Hub più tardi. Il legame con il blocco resta da verificare sul Nano, insieme alla geometria L2/CBC e ai cicli GPU.

- Maxwell conserva in RAM la prima misura di clock rifiutata e la prima anomalia del bus di ogni ciclo. `GPU CLK` e `GPU BUS` in locale e le risposte LAB a `GPU INFO`, `GPU ACR` e `GPU OFF` mostrano fase, motivo e campi disponibili. Dopo un rifiuto a freddo il contatore non viene riarmato per ripetere la misura. CBC resta disattivata e le protezioni attive.
- Solo PC. Due compilazioni identiche e 35 gruppi selezionati superati. Tre scenari di errore prima indistinguibili sono ora distinti in emulazione. Aggiornamento virtuale A verso B, riconnessione LAB USB, tre cicli GPU consecutivi e dieci indipendenti riusciti, come il riuso della memoria con 49 lavori simulati sul modello da 3.628 MiB. FullRam non è stato ripetuto.
- La preparazione precedente si è svolta solo sul PC.

## 0.7.757 · Riaccensione esplicita della GPU

- Sul profilo A02, `GPU ON` può riaccendere Maxwell dopo `GPU OFF DMA RELEASED` o `GPU OFF NO DMA` verificati, senza riavviare la CPU. Il kernel verifica alimentazione, reset, isolamento, memoria, WPR e assenza di DMA pendenti. Ricostruisce il contesto, acquisisce nuovi campioni di clock e temperatura e ripete l'avvio autenticato. `GPU REARM` resta disponibile a GPU accesa. Se mancano garanzie serve un riavvio controllato o, con isolamento incerto, lo spegnimento fisico.
- Sulla build iniziale, due compilazioni PC identiche. Suite ordinaria con 921 righe PASS; due prove separate del blocco standard con 5 righe PASS. In un avvio ARM64 e una sessione LAB USB, dieci cicli con nove riaccensioni e 320 pagine private azzerate e restituite ogni volta. Prove separate hanno coperto tastiera, arresti senza DMA, 49 completamenti simulati su tre accensioni e 24 anomalie. Aggiornamenti virtuali da 0.7.755 e 0.7.756, riavvio e riconnessione USB dopo il secondo OFF riusciti.
- Corretti l'impronta APP mancante nell'utilità e la configurazione dell'hub HID simulato. Il confronto ha confermato il vecchio limite della 0.7.756. Nessun accesso al Nano o ai supporti fisici: alimentazione, clock, WPR, autenticazione e calcoli ripetuti con rilascio DMA restano da collaudare.

- Audit successivo solo PC su 28 file nvgpu, soctherm e DT A02: 49 riscontri statici. Invariati i 79 sorgenti del kernel e le impronte di Image, ELF, FAT e IMG. In ARM64 simulato sono riusciti cicli separati da due e dieci; respinta una conferma del ciclo precedente.
- Due esecuzioni identiche di 69 casi supplementari: 28 blocchi osservati, 7 controlli normali, 4 osservazioni da interpretare e 30 casi con controlli insufficienti, incluse varianti temporali. `--strict` fallisce. Prima del collaudo fisico servono verifiche su attività estranea prima di OFF senza calcolo, errori e messaggi PMU dopo ACR e ricontrollo finale BAR1/GR prima del rilascio DMA. Da allineare anche riavvio, aggiornamento, clock e identità al lancio.
- Nessuna corruzione fisica dimostrata. L'audit precedente riguarda la build iniziale.
- La build corretta risolve le cinque criticità: proprietà e motori attivi prima di OFF senza lavoro, errori e posizione della coda PMU fino all'arresto, ricontrollo di canale e contesto dopo la mascheratura FIFO prima del rilascio DMA, controlli elettrici e di memoria per ON/aggiornamento/riavvio, identità e clock al lancio. Le anomalie bloccano l'operazione. La copia dei colori del pannello risparmia 5.440 byte entro il limite di 6 MiB.
- Sul PC 55 gruppi e 925 righe PASS, confronto NVIDIA e quattro file identici in due build. Due esecuzioni dei 69 casi coincidono: 60 blocchi, 7 controlli e 2 osservazioni sul clock; tutti i 30 casi prima insufficienti sono bloccati. Superate 12 iniezioni PMU tardive, due variazioni GPIO6 prima della scrittura o scelta slot, 24 anomalie al secondo ciclo, 10 cicli, 49 lavori simulati e tre riconnessioni LAB USB virtuali dalla 0.7.756.
- Corretto nel banco il clock simulato del primo test lungo dopo OFF, a soglia kernel invariata. Le prove interrotte per memoria host esaurita in parallelo sono riuscite in sequenza. Nessun accesso al Nano; alimentazione, WPR, firmware, calcoli e rilascio reali restano da collaudare.
- Compilazione successiva `1a93fc2e7fb4`, solo PC. Il confronto R32.7.1 esteso ha rilevato 21 transizioni insufficientemente controllate su 30 nella build precedente. Ora 27 blocchi attesi, 3 percorsi positivi e 7 prove con transitori. Estesi inattività BAR1, GR, CE2, PBDMA e PMU, possesso delle code e del controller, isolamento da watchdog, PWM e clock. DMA incerto resta bloccante.
- Estesi USB 2/3 e xHCI, SDMMC1, PCIe/RTL8168, I²C5, sensori e GIC/timer prima di PSCI. Pannello con 16 KiB in meno di ingombro allineato e otto schermate identiche. Corrette le simulazioni di reset porta USB e dimensioni diverse dei kernel A/B.
- Superate 55 esecuzioni standard e 15 mirate, verifiche incrociate e due build identiche per quattro file. Dieci cicli GPU con 320 pagine restituite ogni volta; separatamente 49 completamenti simulati su 3.628 MiB e tre spegnimenti. Aggiornamenti simulati da 0.7.755 e 0.7.756 con tre riprese LAB USB e otto blocchi di reset per percorso. `FullRam` non è stato ripetuto integralmente.
- Nella compilazione `1a93fc2e7fb4` il controllo prudente BAR1 poteva fermare una configurazione ereditata innocua. Sul Nano restavano da verificare BAR1 iniziale, clock, GPIO6, PZ1, microSD, bus e interrupt. Nessuna misura dei core CUDA fisici.
- La nuova build PC `42ac88e016b4` distingue i bit di destinazione da un'istanza BAR1 preesistente, richiede stabilità attraverso il reset e verifica separatamente BAR1, USERD e percorso comandi. Se perde il controllo della traduzione mantiene i vincoli DMA. Gli eventi isolati BAR2 non fermano BAR1. La build precedente dava due falsi blocchi e in 30 casi scriveva prima della verifica del controllo BAR1.
- Superati 167 casi BAR1, 21 ammessi e 146 rifiuti previsti, i controlli su 511 canali e dieci cicli con restituzione di 320 pagine per OFF. I 16 casi BAR1 a riposo sono inclusi nei 167 e ora nel comando di test. Verificate immagini e slot A/B locali.
- `FullRam` con `ParallelRam` ha concluso con uscita 0 in 57 minuti e 36 secondi. Sei scritture e sei verifiche integrali per ciascun profilo simulato da 2.272 e 3.644 MiB, azzeramento e riuso riusciti, più un'allocazione da 2 GiB. I 3.644 MiB sono simulati; la misura precedente sul Nano resta 3.628 MiB.
- Nessun aggiornamento o test sul Nano. Restano da misurare registri al boot e dopo reset, latenza del bind, coerenza USERD e sequenza OFF/ON A02.
- Audit successivo solo PC dei cicli Maxwell con nvgpu e Tegra R32.7.1, a kernel e immagini invariati. Passati 109 riscontri sui sorgenti, 53 prove preesistenti su motori, transitori e BAR1 e verifiche degli artefatti. `FullRam` appartiene alla verifica precedente e non è stato ripetuto.
- Cinque esecuzioni rigorose ARM64 hanno restituito codice 1 in modo riproducibile. Su 210 osservazioni, 117 riguardano verifiche mancanti o tardive anche ripetute, 43 blocchi attesi, 18 controlli positivi e 32 casi da caratterizzare.
- Prima del Nano occorre correggere la perdita dello stato di isolamento al secondo `GPU ON`, il ripristino dopo rilascio incerto del reset senza conferma del controller di memoria e il controllo dei riferimenti privati prima del riuso. Due simulazioni hanno raggiunto la richiesta di riavvio e quattro hanno pubblicato un nuovo lavoro dove lo spegnimento si sarebbe bloccato. Da caratterizzare errori locali dei microcontrollori, bus, motore copia, PWM condiviso con la ventola, stabilità delle misure e possibile falso blocco per attesa breve del controller. Nessuna correzione del driver in questo audit, nessun accesso al Nano.
- La build corretta `1c4dd1959c8f` sostituisce `42ac88e016b4` e risolve le sette criticità del ciclo Maxwell. Include isolamento alla riaccensione, reset incerto, riferimenti privati, controlli locali PMU/FECS/GPCCS e contesto, PBUS/PRI/CE2, PWM condiviso con la ventola e stabilità del clock GPU e della taratura termica. `MC WAIT` attende il client Tegra 34 in modo asincrono durante ON/OFF, con scadenza di 1 s e limite di 100.000 controlli. LAB può leggere lo stato durante l'attesa; aggiornamento e riavvio restano bloccati, come il rilascio DMA con isolamento incerto.
- Sul PC, dopo correzioni del simulatore per reset PMU, clock e perdita del clock BAR1, sono riusciti tutti gli 83 comandi FullRam in gruppi separati. Sei gruppi rigorosi: 269 blocchi attesi, 66 controlli positivi, zero GAP. Le 12 note LTC e CBC non validano l'hardware.
- Dieci cicli hanno restituito 320 pagine private ogni volta. Sei passate integrali, azzeramento e riuso sui profili simulati da 2.272 e 3.644 MiB. Profilo separato da 3.628 MiB con 49 completamenti simulati. Aggiornamenti simulati da 0.7.755 e 0.7.756 con tre riconnessioni LAB USB ciascuno. Nessuna installazione o prova sul Nano: transizioni elettriche, latenza reale, recupero firmware e calcoli Maxwell restano da verificare.

- Approfondimento L2/CBC solo PC sulla stessa immagine delle sette correzioni, senza modifiche a kernel o artefatti. Quattro banchi aggiuntivi e confronto GM20B R32.7.1. Delle 12 note iniziali, sei CBC persistenti richiedono attesa limitata e blocco se irrisolte; sei riepiloghi LTC isolati restano diagnostici. La serie pulita simulata completa quattro lavori e le 370 voci di pagina esaminate sono lineari e senza tag.
- 246 casi aggiuntivi con risultati identici nelle ripetizioni: 50 controlli, 34 blocchi previsti, 71 note e 91 avanzamenti rispetto alla politica prudenziale proposta. Tutti e quattro i banchi rigorosi terminano con codice 1. I 91 casi includono finestre diverse dello stesso guasto.
- Nell'audit della build precedente cinque interventi restavano aperti. Priorità all'integrità delle traduzioni private prima di `GP_PUT` e alla verifica finale FB/L2 al rilascio o riuso. Seguivano CBC persistente, dettaglio degli interrupt LTC e numero di controller. Da verificare anche configurazione GPC e aperture della memoria. Nessuna prova fisica o di corruzione nell'audit.
- La nuova build corregge le cinque criticità. Prima di ogni `GP_PUT` ricontrolla traduzioni private, grandi se attive e proprietà del canale. Attende FB, L2 e CBC globale con limite e ricontrollo dopo transitori. Gestisce gli interrupt LTC senza riconoscimenti alla cieca e verifica il profilo cache a ogni accensione. Restano blocchi automatici, pagine vincolate su errore e compressione disattivata.
- Quattro banchi, 330 scenari: 193 arresti attesi, 91 controlli positivi, 46 osservazioni, zero GAP. Tutti i 91 casi prima ammessi erroneamente sono bloccati.
- Solo PC, ARM64 e periferiche simulate. Riusciti 87/87 comandi FullRam per gruppi e 10 aggiuntivi, confronto NVIDIA R32.7.1 e due build identiche. Due gruppi interrotti per memoria host esaurita sono riusciti ripetendoli integralmente con minore concorrenza. Sei schemi e azzeramento sui pool simulati da 2.272 e 3.644 MiB, profilo separato da 3.628 MiB e prova da 2 GiB. Dieci cicli GPU simulati e aggiornamenti da 0.7.755 e 0.7.756 con tre riprese USB per percorso.
- Nell'approfondimento delle 46 osservazioni sono state verificate le impronte di 62 file NVIDIA e DT. I quattro banchi hanno ripetuto i 330 casi senza scostamenti. Altre 99 combinazioni simulate hanno dato 68 transizioni proseguite e 31 bloccate; riuscite otto prove TLB e l'ispezione di 58.048 PTE SWEEP lineari senza tag. Kernel e immagini invariati, `FullRam` non ripetuto.
- CBC resta disattivata per i buffer attuali. Restano da implementare e validare il controllo locale CTRL1 per sezione e la verifica delle cause LTC con riepilogo presente ma bitmap incompleta. Non è dimostrato che tali combinazioni si presentino sul silicio. Un futuro uso CBC richiederebbe formato idoneo, gestione dei metadati e conversione lineare per la CPU. Nessun aumento RAM dimostrato.
- Nessun accesso o aggiornamento del Nano. Restano da verificare su A02 configurazione reale, tempi di cache, ritorno dei dati, calcoli consecutivi, OFF/ON ed eventuale beneficio di banda.
- Prototipo successivo isolato sul PC, non integrato nel kernel distribuibile. CBC resta disattivata. Dopo l'abilitazione del bus interno controlla CTRL1 per sezione, cause LTC con riepilogo presente anche con bitmap incompleta e scadenza anche sui campioni liberi. Il kernel originale accettava un ritorno tardivo a riposo; il prototipo accetta 3.999 µs e rifiuta 4.000 e 4.001 µs.
- Ripetuti i quattro banchi su 330 casi senza scostamenti obbligatori. Il prototipo blocca 15 delle precedenti 46 osservazioni. Nelle 99 combinazioni i blocchi passano da 31 a 63; verificata la tenuta dei vincoli al nuovo tentativo. Riusciti dieci cicli con restituzione di 320 pagine per volta, avvio, alimentazione, otto casi TLB, 58.048 PTE, periferiche virtuali e impronte originali.
- Corretti nel banco la scrittura della cache di compilazione e il messaggio per zero controller. Le letture di ciascuno dei tre registri di geometria crescono da 66 a 186 nello scenario stabile. Restano da ottimizzare e validare accessibilità a freddo e tempi reali. Nessuna nuova FullRam integrale, installazione o autorizzazione alla compressione.
- La build `0958066628c3` integra e ottimizza le tre protezioni: dopo PRIV_RING verifica attività locale per sezione, cause LTC omesse dalla bitmap e scadenza anche sui campioni liberi con conferma finale. In caso di anomalia mantiene blocco e buffer vincolati. Compressione CBC disattivata.
- Su 330 casi: 208 blocchi richiesti, 91 controlli, 31 osservazioni, zero scostamenti. Su 99 combinazioni, 63 arresti inclusi i 31 precedenti. Passati 42 casi mirati.
- Al primo `GP_PUT`, 53 letture per campo di geometria contro 174 nel prototipo e 62 prima delle correzioni; fino al ritorno 56 contro 186 e 66. Nella finestra MMIO, 471 letture in meno del prototipo e 61 o 117 in più della vecchia versione con uno o due controller simulati. Corretto il contatore per distinguere azzeramento USERD e invio BAR1.
- Sul PC, 89/89 comandi FullRam e 12/12 aggiuntivi per gruppi, più tre misure MMIO separate. Sei cicli e azzeramento sui profili da 2.272 e 3.644 MiB, allocazione da 2 GiB, prova condivisa da 3.628 MiB e dieci cicli GPU simulati con 320 pagine restituite ogni volta. Due build identiche, immagini e passaggi di versione simulati verificati. Nessun accesso al Nano; registri e tempi effettivi A02 restano da verificare.

- Nuovo audit PC delle 31 osservazioni residue L2/CBC. Solo strumenti diagnostici e documentazione, kernel e immagini invariati, CBC disattivata. I quattro banchi hanno riprodotto i 330 casi, con 208 arresti, 91 controlli e 31 osservazioni. Ripetuti i confronti NVIDIA su 63 file nvgpu più sorgente termico e DT A02. `FullRam` completo non è stato ripetuto.
- Il banco AArch64 precedente ha riprodotto 123 scenari: 39 controlli, 49 osservazioni e 35 casi fuori dai criteri proposti. La modalità rigorosa terminava con codice 1. Le tre criticità riguardavano 15 casi di errori tardivi PBUS/PRIV_RING, 10 di modalità MMU transitoria e 10 di risposte alla scadenza o oltre nelle attese MMU, L2 e FB. Non sono guasti confermati sul Nano.
- Prima di CBC restano da qualificare accessi a freddo, coerenza FB/GPC, base e bypass, proprietà e azzeramento dei tag per risorsa, formato e ritorno lineare alla CPU. Nessun accesso al Nano.

- La build `d30ef4b5bb9b` integra le tre correzioni. Ricontrolla PBUS/PRIV_RING prima di invio, rilascio, avvio firmware e spegnimento, anche dopo `GP_PUT` senza ripetere scritture incerte. Verifica entrambi i bit della modalità MMU durante l'invalidazione e rifiuta completamenti da 4.000 µs compresi per MMU, L2 e FB. Restano blocco automatico, buffer trattenuti e CBC disattivata.
- Solo PC, periferiche e GPU simulate. Tutti i 35 casi originali ora bloccati. Il banco rigoroso integrato in FullRam dà 61 arresti obbligatori, 47 controlli, 43 osservazioni e zero mancate protezioni su 151 casi. In quattro errori dopo l'invio le pagine restano trattenute senza secondo comando. Due build identiche.
- Riusciti per gruppi 90/90 comandi FullRam e 15/15 aggiuntivi, prova da 2 GiB e sei passate con azzeramento e riuso a 2.272 e 3.644 MiB. Verificate mappature simulate a 3.628 MiB e dieci cicli da 16.384 pixel con 320 pagine restituite ogni volta. Immagini e aggiornamenti simulati da 0.7.755 e 0.7.756 verificati. Controllo opzionale 7-Zip non eseguito. Restano collaudo fisico e requisiti della compressione.

- Nuovo confronto PC delle 43 osservazioni residue, con kernel e immagini invariati e CBC disattivata. Dodici comandi mirati riusciti. I quattro banchi hanno riprodotto i 330 casi, i 151 esiti precedenti con 61 arresti attesi, firmware, topologia, conteggio accessi e rilascio. Verificati 68 file nvgpu R32.7.1, sorgente termico, DT A02 e tabelle NETB effettive. `FullRam` resta quello della prova precedente.
- 150 scenari sintetici, 282 esecuzioni considerando i due cicli. Restano da correggere o qualificare il ricontrollo del bus prima di PRIV_RING, il debug MMU ereditato su FB/GPC e la finestra degli eventi locali tardivi nella consegna dei buffer.
- Nelle prove persistenti a freddo, 72 arresti prima di ACR, di cui 36 dopo due scritture. In 14 riarmi il blocco arriva dopo un invio e in 14 rilasci la RAM torna libera nonostante lo stimolo tardivo. Sono iniezioni sul modello, senza guasti o corruzione dimostrati sul Nano. Nessuna correzione al driver in questa attività. Leggibilità dei registri nelle varie fasi e propagazione degli eventi restano da verificare sul silicio.

- La nuova build `c07ab868e6fa` integra i tre controlli GM20B. Ricontrolla il bus prima di PRIV_RING, legge i bit debug MMU FB/GPC nelle fasi previste e ricontrolla sezioni L2 ed eventi pendenti dopo le letture globali, prima di avvio firmware, invio o restituzione memoria. Blocco persistente su errore, nessun reinvio ambiguo. CBC resta disattivata.
- Sul PC, 93 comandi FullRam per gruppi e 17 controlli aggiuntivi superati. Due build indipendenti identiche per Image, ELF, APP e immagine di avvio. Sei passate su 2.272 e 3.644 MiB con guardie, azzeramento e riuso; dieci cicli GPU simulati con 320 pagine private restituite ogni volta.
- Nei 156 casi comuni di consegna, 54 decisioni sono diventate più restrittive, incluse 14 fermate prima di GP_PUT. Le 43 osservazioni di regressione scendono a 31, sei arresti esistenti diventano obbligatori e sei segnali tardivi sono bloccati. Superati i problemi del banco con cache Zig, percorsi sorgenti e messaggio LTC COUNT.
- Nessun aggiornamento o test sul Nano. Da qualificare visibilità dei registri al primo avvio, latenze e cicli GPU. Metadati compressi e alcune letture GPC restano da verificare.

- Confronto PC successivo, stessa build, kernel, immagini e firmware invariati. Il verificatore `serve_lab.py` ora richiede per COMBINED, DIRECT, SWEEP e stima FP32 canale verificato e rilasciato, completamento, ultima immagine verificata e riuso coerente con la versione. Risposte alterate su canale, confronto, immagine o avanzamento potevano passare; HOLD era già respinto. Nessun falso successo dimostrato sul Nano.
- Verificati 82 file nvgpu R32.7.1, sorgente termico e DT A02. L'istanza PMU seleziona SYS; confermate due sequenze di cinque scritture. Quattro differenze negli indirizzamenti di USERD, lista canali e due pagine debug restano da qualificare. Su 54 casi di conclusione, riarmo e spegnimento: 31 blocchi mantenuti, 8 controlli, 15 osservazioni sui soli selettori DMA non riletti dalla CPU.
- Il modello ARM64 del codice NVIDIA per le linee CBC conferma 29.024 linee per un oggetto con 11 viste, cinque a cavallo dei lavori, e 29.029 per 11 oggetti separati. Riprodotti pulizia fallita, spazio frammentato e assegnazione senza linee. CBC resta disattivata.
- Passati 17 programmi mirati dopo la correzione dell'invocazione unmap. FullRam integrale non ripetuta. Nessun test o installazione sul Nano. Selettori, metadati, coerenza L2 e lettura CPU di dati compressi restano da qualificare su hardware.

- Confronto successivo degli indirizzamenti DMA solo PC, a kernel, immagini e firmware invariati. A parità di indirizzo fisico, le quattro differenze di USERD, runlist e debug MMU WR/RD sono nei bit di destinazione. Verificati 511 canali, 160 casi dei codificatori e 51 cambi di indirizzo o destinazione, con 43 blocchi persistenti e 8 controlli su lista vuota.
- Nella build precedente, per la VM PMU NVIDIA forza 128 KiB e Home Hub usa 64 KiB. Cambiare solo il bit perderebbe 13 traduzioni nel modello; la tabella ricollocata le conserva. I cinque valori iniziali FBIF coincidono. Le 15 variazioni artificiali precedenti sono comprese in 105 alternative dei bit bassi con risposte simulate regolari. Con un errore PMU esplicito il blocco persiste in tutti i 15 controlli.
- La build `f1ff92311065` applica 128 KiB solo alla PMU GM20B. 2.048 voci di directory, 32.768 traduzioni, 13 pagine da 4 KiB, due spazi di guardia, 82 pagine PMU invece di 54 (+112 KiB). Destinazioni fisiche e geometrie di calcolo e BAR1 restano invariate. CBC disattivata.
- Verificati avvii autenticati HS e LS. Il driver rilegge i cinque selettori FBIF e blocca prosecuzione e rilascio pagine su errore. Bloccate tutte le 105 variazioni, incluse le 15 prima accettate. Superati anche 35 errori tardivi e 35 eccezioni di accesso simulati.
- Sul PC riusciti 119 comandi distinti, inclusi 98 FullRam e 21 aggiuntivi. Prova da 2 GiB e profili sintetici da 2.272 e 3.644 MiB con sei passate, 16 lavori ciascuno, azzeramento e riuso. Dieci cicli GPU simulati. Due build identiche per Image, ELF, APP e MBR. Sette tentativi sono riusciti dopo correzioni dei conteggi, impronta APP, attesa del test dopo PUT e concorrenza delle emulazioni.
- Nessuna prova o installazione sul Nano. Leggibilità dei registri, autenticazione e ciclo reale di calcolo e riaccensione restano da verificare.
- Superati 19 programmi su 19, inclusi i 17 precedenti con esiti identici. Ripristinato l'emulatore dopo il problema iniziale di importazione. `FullRam` non è stato ripetuto e CBC resta disattivata. Nessun test sul Nano. Leggibilità e stabilità dei selettori, comportamento interno PMU e traduzioni effettive restano da verificare sul silicio prima di modificare il driver.

- Approfondimento PC sui consumatori PMU, a immagine ARM64 ed ELF invariati. Completati 14 programmi mirati, quattro nuovi, con anomalie diagnostiche registrate. La sonda NVIDIA R32.7.1 conferma geometria PMU 128 KiB, cinque valori FBIF, intestazione e comando DMA GPCCS. A parità di pagina coincidono 28 scritture su 30; NEW_CTX e ARB_CTX_PTR differiscono solo nei bit di destinazione.
- Nell'analisi precedente, quattro priorità restavano aperte. In 22 casi su 51 il rifiuto della mappa privata cambiata arriva dopo altri comandi Falcon, pur bloccando tutti il primo lavoro. Dopo attesa alla chiusura, GPU OFF salta la rilettura e accetta 7 dei 10 cambiamenti simulati. In 30 variazioni FBIF durante due attese, GPCCS e FECS ricevono l'avvio prima del blocco, senza PUT. Due punti accettano pronto a 10,3 ms con limite di 4 ms.
- La build `35b0a6acae8a` corregge i quattro punti. Verifica mappa privata, istanza e registri FB prima di LS, INIT, GPCCS, FECS e al rilascio. Ricontrolla i cinque selettori FBIF dopo le attese e blocca campioni pronti da 4.000 µs compresi. Modificate solo le attese GPU, con blocco persistente su anomalia. PMU resta a 128 KiB e CBC disattivata.
- In Unicorn ARM64 respinte 51 alterazioni iniziali, 68 all'ultimo accesso ai dati, 60 cambi di bit nelle quattro attese e 100 alterazioni tra cache e controllo finale. Dopo l'attesa GPU OFF, i rilasci anomali scendono da 7 su 10 a zero. Dieci cicli simulati hanno restituito 348 pagine private per ciclo.
- Suite PC per gruppi: 101 comandi FullRam e 22 controlli aggiuntivi riusciti. Profili da 2.272 e 3.644 MiB con sei passate, 16 lavori GPU simulati ciascuno, azzeramento e riuso; verificato il blocco da 2 GiB. Due build identiche. Risolti errori di cache Zig e memoria del banco Unicorn. Restano 7 variazioni accettate nella prova con CBC spenta. Nessuna qualifica della compressione attiva o prova sul Nano. Temporizzazione, DMA e cicli di alimentazione fisici restano da verificare.
- Le 40 osservazioni con cambiamento artificiale dopo l'ultima lettura restano separate, senza prova di concorrenza reale. Confermate le sette osservazioni CBC con compressione spenta. Corretto il banco dopo due esecuzioni parziali; il controllo GPU OFF coincide con la ripetizione completa. Nessuna nuova FullRam, modifica al kernel o prova sul Nano. Leggibilità e stabilità CTXEN e selettori, tempi e comportamento interno PMU restano da verificare su hardware.

- Nuovo confronto L2 solo PC. Su 250 esperimenti ARM64, sette variazioni in dieci punti sono state caratterizzate, con 60 blocchi attesi. Segnali locali persistenti di pulizia o invalidazione TSTG iniettati isolatamente possono consentire al modello di avanzare e restituire pagine condivise e private. Resta da accertare se questi stati siano indipendenti sull'hardware. Le altre cinque variazioni riguardano bypass, interrupt locale senza riepilogo e tre campi dei metadati CBC.
- Nell'audit precedente, 11 funzioni NVIDIA R32.7.1 sono state confrontate in 46 casi simulati. Un prototipo isolato in sola lettura ha superato 90 confronti appaiati, 36 ammessi e 54 blocchi attesi. Le 127 impronte e i quattro artefatti coincidevano con la precedente FullRam, non ripetuta in quell'audit.
- La build `615006887df6` integra i due controlli L2. Dopo PRIV_RING legge pulizia e invalidazione TSTG per ogni controller attivo, attende due campioni a riposo e ricontrolla la proprietà. Scadenza a 4 ms, lettura non valida o attività al controllo finale bloccano l'operazione e mantengono i vincoli DMA. CBC resta disattivata.
- Su 250 casi simulati, 50 nuovi blocchi attesi e 200 decisioni invariate. Restano cinque osservazioni su bypass, interrupt locale senza riepilogo e metadati CBC.
- Sul PC 126 comandi riusciti, 102 FullRam e 24 aggiuntivi. Sei passate su 2.272 e 3.644 MiB per profilo, 16 lavori GPU simulati ciascuno, azzeramento e riuso. Dieci cicli GPU simulati. Dopo problemi di cache Zig e impronta APP nel test LAB, due build identiche e gruppo di 27 comandi ripetuto con successo. Nessun accesso al Nano. Tempi, DMA e cicli reali restano da verificare.

- La build `54061ccf97c9` corregge i due punti L2 ad alta priorità. Dopo PRIV_RING campiona gli interrupt di ogni sezione attiva anche senza riepilogo, ammette solo i bit di abilitazione e verifica a zero il bit 28 di bypass. Errori di lettura o anomalie mantengono il blocco, senza ritentare il comando o restituire prima le pagine. Nessuna scrittura correttiva ai registri. CBC disattivata; quantità, dimensione e base dei tag restano da qualificare.
- Su 250 casi, 60 nuovi blocchi attesi, 110 blocchi mantenuti e 80 avanzamenti invariati. Passati 288 campioni di interrupt, 120 casi combinati, otto stati anomali ereditati e dieci cicli simulati.
- Sul PC 128 comandi riusciti, 103 FullRam e 25 aggiuntivi. Sei passate su ciascun profilo simulato da 2.272 e 3.644 MiB, 16 calcoli GPU simulati per profilo, azzeramento e riuso. Risolti accesso cache Zig e indentazione dell'impronta APP nei test LAB e aggiornamento, mantenendo il controllo esatto. Due build identiche. Nessun accesso al Nano; valori iniziali, tempi e cicli GPU fisici restano da verificare.

- Approfondimento PC delle tre osservazioni CBC, senza modifiche al kernel o ai blocchi. Sonda ARM64 con 20 funzioni NVIDIA R32.7.1 e ramo dei tag: 189 scenari distinti, 7 ingressi respinti dal controllo preliminare. Riusciti 21 controlli mirati. Le 132 impronte e i quattro artefatti coincidono con la precedente FullRam, non ripetuta.
- Nel modello, due geometrie possono avere la stessa capienza e la base salvata non conferma la destinazione effettiva. Nove timeout di invalidazione non sono propagati dalla funzione iniziale; 18 timeout di azzeramento fermano la mappatura. Con i limiti del secondo blocco invariati restano 12.640 tag scoperti. Sono guasti iniettati, non osservati sul Nano. Il percorso lineare emulato ha bloccato 38 alterazioni di tabelle e istanze e 12 casi con trasferimenti CBC pendenti.
- CBC resta disattivata, nessun dato compresso reale generato. Il primo collaudo fisico da predisporre misura solo i parametri già letti a CBC spenta. Prima dell'attivazione servono area privata qualificata, conferme di invalidazione, azzeramento e svuotamento finale, e verifica indipendente dei dati in uscita lineare. Nessun accesso al Nano.

- La build `fe596d38d1ad` aggiunge `GPU L2` e `GPU CBC` alla tastiera e i parametri L2/CBC alla risposta LAB USB `GPU IRQ`. Le letture dopo PRIV_RING sono conservate in RAM, consultabili anche dopo `GPU OFF`. Nessuna nuova lettura GPU o estensione HTTP. CBC resta disattivata, memoria lineare.
- La scadenza comprende le letture lente, richiede due campioni liberi e ricontrolla i due bit globali dopo le tabelle private. Anomalie tardive bloccano invio, riarmo e restituzione pagine. Nessuna pulizia forzata o scrittura su tag di proprietà incerta.
- Nel confronto simulato, i 20 casi di attività tardiva prima ammessi sono tutti bloccati; cinque controlli regolari riusciti su entrambe le immagini. Tre cicli diagnostici, 58 prove mirate sui tempi e regressione di dieci riaccensioni riusciti.
- Sul PC 134 comandi distinti, 104 FullRam e 30 aggiuntivi, tutti riusciti. Sei passate su ciascun profilo simulato da 2.272 e 3.644 MiB, 16 calcoli GPU simulati per profilo, azzeramento e riuso. Due build identiche. Risolti problemi preliminari di cache, impronta APP, tempi, risorse dell'emulatore e aspettative del lettore PC; prove interessate ripetute con successo.
- Nessun accesso o installazione sul Nano. Geometria, stabilità e tempi a CBC spenta restano da misurare. Prima della compressione servono proprietà e intervalli dei tag, conferme di base e operazioni, verifica indipendente dei dati lineari restituiti alla CPU.

- Collaudo fisico del 21 dicembre. Sul Nano A02 la 0.7.757 è stata installata e avviata in A via LAB USB, mantenendo la 0.7.755 in B. Ripresa automatica riuscita, VPR verificata, 3.628 MiB liberi e zero errori RAM.
- GM20B uscita dal reset, ma il controllo preliminare ha bloccato l'avvio prima di ACR per frequenza non valida. Nessun calcolo o campione L2/CBC. Allo spegnimento controllato è comparso BUS FAULT con richiesta di spegnimento fisico, confermato dall'operatore. Nessuno dei tre cicli previsti è completato. CBC disattivata.
- Quattro prove ARM64 sul PC riuscite. Tre combinazioni di anomalie sintetiche di clock e bus riproducono il blocco; il solo contatore instabile su bus regolare consente lo spegnimento e richiede riavvio. Il registro responsabile sul Nano non è identificato. Restano da verificare prima anomalia di clock e bus, geometria L2/CBC, drenaggio e stabilità fra cicli.

## 0.7.756 · Spegnimento terminale della GPU

- Dopo una sessione Maxwell verificata, `GPU REARM` consente altri calcoli e `GPU OFF` avvia lo spegnimento terminale. Il kernel controlla canale, PMU, motori e controller di memoria, isolamento, reset e GPIO6. I buffer privati sono inventariati, azzerati e riletti prima del rilascio. L'area DMA statica resta riservata.
- Dopo `GPU OFF` con `DMA RELEASED`, LAB USB può richiedere un aggiornamento o un riavvio software. Per riaccendere Maxwell serve un riavvio. Un esito incerto mantiene i blocchi e può richiedere lo spegnimento fisico. La 0.7.755 mantiene le limitazioni precedenti.
- Solo PC, con periferiche e completamenti GPU simulati. Superati 53 programmi e 920 righe PASS, incluse 33 verifiche di spegnimento con 25 guasti iniettati. Provati 320, 428 e 542 pagine private. SWEEP e DIRECT consecutivi sulla mappa da 3.628 MiB hanno completato 32 lavori simulati, preservando le pagine CPU. Due build identiche. Riusciti il riavvio virtuale con riconnessione allo stesso slot e, separatamente, l'aggiornamento virtuale allo slot inattivo con rilettura completa e richiesta PSCI intercettata.
- Risolti un limite di spazio del linker senza ampliare il pool e un problema di isolamento degli eventi USB nel simulatore. La 0.7.756 non è installata sul Nano, rimasto spento per questa fase. Arresto elettrico, riavvio, riconnessione e aggiornamento dopo il calcolo restano da collaudare sulla scheda.
- Evitato il salvataggio della credenziale USB quando il reset GPU viene meno durante la chiusura TLS. Il kernel ricontrolla i blocchi di riavvio alla chiusura, l'isolamento prima della scrittura USB e lo stato GPU dopo l'arresto delle periferiche prima di PSCI. Una perdita rilevata resta bloccante.
- Sul PC sono passati anche 40 esiti della prova di ciclo separata. In emulazione ARM64, aggiornamento 0.7.755 B → 0.7.756 A con rilettura di 2.048 settori e B invariato; tre riprese LAB USB con credenziali distinte. Dopo 32 lavori simulati sono state restituite 542 pagine DMA private e verificato il trasferimento in RAM della stessa versione. Dopo il riavvio simulato sono riusciti il confronto di 16.384 pixel e il rilascio di 320 pagine.
- Otto guasti tardivi hanno impedito PSCI senza modificare la microSD virtuale. In sei casi non è avvenuta alcuna scrittura USB. Negli altri due la scrittura era già avvenuta e la successiva accensione a freddo simulata ha cancellato e rifiutato il passaggio, anche entro 12 secondi. Nessun accesso al Nano o ai supporti fisici in questa attività.

- Studio separato sul PC con 12 sorgenti nvgpu R32.7.1 e Device Tree A02. Un prototipo ARM64 non avviabile sulla scheda ha completato dieci cicli simulati nello stesso avvio e nella stessa sessione LAB USB, distinguendo il recupero del descrittore ACR dalla reinizializzazione PMU e FECS. Verificati azzeramento delle pagine private, integrità CPU, mappa DMA e registri SMMU leggibili rispetto al primo avvio. Il clock richiede due campioni validi.
- Riusciti 49 completamenti sintetici in tre cicli e due spegnimenti senza invio. Bloccati 20 guasti al secondo ciclo. Il registro comprende 151 riscontri PASS, inclusi controlli subordinati e regressioni. Il banco ha isolato i guasti per rispettare i limiti di memoria e comandi di Unicorn e LAB.
- Build originale invariata. Il vincolo `GPU OFF` → riavvio software → nuovo `GPU ON` resta valido. Alimentazione, clock, sensori, persistenza WPR, autenticazione e calcoli reali restano da verificare sul Nano.

## 0.7.755 · Rilascio e riuso della RAM condivisa

- Dopo verifica, scollegamento del canale, controllo delle tabelle, pulizia e invalidazione L2 e invalidazione TLB della VM di calcolo, il kernel restituisce le pagine all'allocatore. Senza conferme il riuso è bloccato. `GPU REARM` ricostruisce le mappature e `GPU ACR` verifica la GPU già attiva per una nuova connessione autorizzata. La memoria DMA privata resta vincolata; `GPU OFF`, riavvio software e aggiornamenti restano bloccati dopo il calcolo.
- Sul PC sono passati 52 programmi e 887 righe PASS, inclusa la ripetizione del gruppo dopo la correzione della simulazione SYN con cache ARP. Confronto nvgpu R32.7.1, errori di rilascio simulati e riapertura LAB con GPU attiva riusciti. Dati di sola lettura riordinati entro il limite di avvio.
- Sul Nano A02 la 0.7.755 è stata verificata in B, preservando la 0.7.754 in A. Ripresa LAB USB riuscita dopo l'installazione. Quattro sessioni nello stesso avvio, tre riarmi e 64 lavori Maxwell completati. Due `GPU SWEEP` in 193,699 e 193,184 s, con 951.058.432 parole verificate per ciclo e zero differenze.
- Due `RAM DIRECT` hanno usato 432 KiB GPU, 16 allocazioni e rilasci CPU e 96 KiB verificati per serie, con attività simultanea osservata su quattro lavori per serie. Dopo ogni prova tutti i 3.628 MiB erano liberi, senza pagine condivise vincolate o errori. VPR verificata, `ACR LIVE OK` sulla stessa connessione e LAB chiusa con GPU READY. Le osservazioni non misurano direttamente 128 unità FP32 contemporanee.
- Sul Nano A02 una seconda connessione LAB USB, autorizzata manualmente con nuovo codice, ha confermato GPU autenticata e pronta nello stesso avvio. Dati di avvio e sonde, 64 lavori precedenti e contatore scritture USB invariati. `GPU ACR`, `GPU REARM` e `RAM DIRECT` hanno consentito la quinta sessione, con 16 nuovi lavori, 80 totali. Verificati 16 allocazioni e rilasci CPU, 96 KiB e sovrapposizione GPU su quattro lavori. Restituiti 432 KiB, tutti i 3.628 MiB liberi, VPR verificata, GPU READY senza errori.
- Il PC ha verificato entrambe le connessioni e confrontato indipendentemente `DIRECT INFO` e `GPU INFO` con `PC DIRECT MATCH`. Nessuna nuova build o modifica al kernel. Nessun riavvio durante la prova; restano riservati i buffer DMA privati e invariati i blocchi di GPU OFF, riavvio e aggiornamento dopo il calcolo.

## 0.7.754 · Verifica GPU dell’intero pool

- Corretto il timeout di `GPU SWEEP`: 4 s per gli intervalli del test da almeno 128 MiB, 1 s per il resto della coda. Aggiunti tempi minimi e massimi e conteggio dei blocchi da almeno 1 s.
- Sul Nano A02 la 0.7.753 in B si era fermata al lavoro 15 per scadenza, con memoria in HOLD e senza rilettura CPU. Dopo spegnimento fisico, la 0.7.754 in A ha superato la prova in 199,787 s. Confermati 3.628 MiB su 3.628, 58.048 pagine GPU e 951.058.432 parole verificate senza differenze. VPR, WPR e aree riservate restano escluse.
- Completati 16 lavori su 16, confronto di 16.384 pixel, 11 blocchi e quattro sonde FP32. Un solo intervallo oltre la vecchia scadenza, di 169 µs. Doppia conferma PC a 51 s di distanza, canale rilasciato e LAB chiusa. Il pool resta vincolato al DMA fino allo spegnimento fisico.
- Nel modello di emissione per warp interi, le sonde FP32 danno un minimo di 937.462 cicli su 1.085.614 (86,35%) a quattro warp da 32. È una deduzione limitata alle sonde, senza misura diretta delle 128 unità per ciclo o della simultaneità durante gli accessi RAM.

## 0.7.753 · Sweep esclusivo del pool condiviso

- `GPU SWEEP` e `SWEEP INFO` in LAB riservano il pool in pagine da 64 KiB. La CPU inizializza ogni parola, Maxwell la inverte sul posto e la CPU confronta tutto dopo il rilascio del canale. VPR, WPR e aree riservate sono escluse. La prova esclusiva è distinta dalle allocazioni CPU concorrenti della 0.7.752.
- Sul PC sono passati 862 controlli nella 0.7.753 e 871 nella 0.7.754, su 52 gruppi senza fallimenti. Verificati immagini riproducibili, parole, descrittori e traduzioni NVIDIA, protezioni, timeout e casi negativi. Corretti la selezione dei comandi nella console PC e il confronto offline dei permessi FECS.

## 0.7.752 · Uso diretto della RAM condivisa

- `RAM DIRECT` e `DIRECT INFO` in LAB, con verifica `PC DIRECT MATCH`, provano pagine distinte dello stesso pool per CPU e Maxwell.
- Sul PC sono passati 851 controlli Python e un autotest PowerShell, 852 in totale. Due build identiche. Sei casi diretti verificano assenza o sola attività iniziale di GR, corruzioni CPU/GPU e mappature alterate. Verificate anche mappa, esclusione VPR e ripresa USB.
- Sul Nano A02 la 0.7.752 è stata verificata in A, con ripresa automatica LAB USB dalla 0.7.751 in B. VPR verificata, 3.628 MiB disponibili. Una serie autenticata di 16 lavori è riuscita: primo risultato nel kernel, risultati e completamenti 2–16 nel pool condiviso. La GPU ha vincolato 52 pagine basse e 56 alte, 432 KiB totali.
- La CPU ha eseguito 16 allocazioni e 16 rilasci, verificando 96 KiB cumulativi con picco 8 KiB. GR era attivo e il completamento pendente prima e dopo l'allocazione e la verifica iniziale CPU nei lavori FP32 4, 8, 12 e 16, su RAM bassa e alta. Verificati 196.608 pixel e quattro lavori FP32. `PC DIRECT MATCH` confermato due volte.
- Canale rilasciato, zero errori RAM e nessun guasto nei cinque campioni IRQ. Quattro controlli in 75 secondi hanno trovato zero pagine CPU residue e 432 KiB DMA ancora vincolati. Restano il blocco del riavvio software dopo il DMA e il limite delle misure: nessuna prova dell'occupazione istantanea dei singoli core CUDA o dell'accesso GPU a tutti i 3.628 MiB.

## 0.7.751 · Riserva VPR tramite monitor NVIDIA

- Sul profilo A02 idoneo il kernel richiede una sola volta al monitor NVIDIA una riserva VPR da 400 MiB all'avvio, con VPR vuota, CTRL 3 e GPU isolata in reset. Verifica due volte il controller e le altre riserve. Recupera solo blocchi liberi esterni alla VPR e mantiene esclusa la WPR. Un rifiuto stabile conserva la capacità di base; un esito ambiguo blocca le allocazioni aggiuntive. Nessuna modifica al firmware o ridimensionamento a caldo.
- `RAM FW`, `RAM INFO` via LAB e la mappa web temporanea espongono la diagnostica della riserva.
- Sul PC sono passati 846 controlli standard, inclusa la ripetizione del gruppo LAB dopo la registrazione dell'impronta APP mancante. Quattro file identici nella seconda compilazione. Le prove con TF-A e registri simulati hanno riprodotto 29 intervalli, verificato 347.136 traduzioni e l'esclusione di 102.400 pagine protette. I 16 completamenti GPU erano simulati.
- Sul Nano A02 la 0.7.751 è stata verificata in B, preservando la 0.7.750 in A. Riavvio e ripresa automatica LAB USB riusciti. Monitor verificato, CTRL 3, esito 0. La RAM condivisa è passata da 2.272 a 3.628 MiB (+1.356), di cui 1.594 MiB bassi e 2.034 alti. Restano esclusi 400 MiB VPR, 36 MiB per altre occupazioni e allineamenti, 32 MiB fuori dai banchi dichiarati, inclusi 256 KiB WPR. La differenza di 16 MiB rispetto al modello 480p deriva dalla posizione del kernel e dall'ingombro video allineato, 8 MiB ciascuno.
- Quattro controlli a riposo tra 22 e 228 secondi hanno trovato tutta la RAM condivisa libera e zero errori. Mappa WEB RAM verificata durante LAB, con HTTP 404 alla scadenza. GPU spenta.
- Nella stessa accensione, LAB USB ha completato `RAM GPU` con `COMBINED PASS` in 18 minuti e 40 secondi. Sei passate su 928.768 pagine: 21.768 MiB scritti e altrettanti riletti, zero errori, VPR e WPR escluse. Firmware autenticato e 16 lavori Maxwell completati: 12 confronti da 16.384 pixel e quattro prove FP32 da 1.024 thread.
- Durante la terza passata la CPU ha verificato altri 57,75 MiB. Registrati 755 campioni validi da 256 byte con GR occupato sui lavori 1, 4, 8, 12 e 16. Canale rilasciato, GPU READY e 3.628 MiB di nuovo liberi. LAB USB è rimasta attiva senza riavvio. Il PC ha confermato `PC COMBINED MATCH`, ricalcolato A0DD38B9 e respinto sette varianti incoerenti. Nessuna modifica al kernel.
- Il campionamento conferma la sovrapposizione con la GPU senza misurare i singoli core CUDA. In questa prova la GPU ha usato buffer DMA separati dal pool riservato allo stress. Il collaudo dell'uso diretto è riportato nella 0.7.752.

## 0.7.750 · Web e LAB contemporanei

- Sul PC il pannello web locale di sola lettura può restare attivo durante LAB e LAB USB. `WEB OFF` cancella storico e autorizzazioni web senza interrompere LAB. Esc o `LAB OFF` chiudono LAB lasciando attivo il pannello. `WEB RAM` e `WEB GPU` richiedono ancora consenso locale temporaneo. Dopo il riavvio LAB USB può riprendere con il web spento.
- Superati sul PC 817 controlli standard, inclusi sette di coesistenza, sei avvii simulati e 17 controlli Edge. Seconda build identica.
- Sul Nano A02 la 0.7.750 è stata trasferita via LAB USB, scritta, riletta e avviata in A, preservando la 0.7.749 in B. LAB USB si è riconnessa automaticamente e il web è rimasto spento fino all'abilitazione locale. Sei letture HTTP riuscite, comprese pagina HTML e metriche. RAM INFO ha risposto tra due letture web: entrambi indicavano 2.272 MiB liberi e zero errori RAM.
- Dopo 60 secondi `WEB RAM` ha restituito HTTP 404 per la sola mappa; il pannello conservava 60 campioni e LAB rispondeva ancora al secondo 239. Nessun errore di coesistenza osservato a riposo, GPU spenta. Restano da verificare sul Nano la coesistenza sotto carico GPU o stress RAM e lo spegnimento indipendente dei servizi nei due ordini, già provato sul PC.

## 0.7.749 · Monitoraggio della RAM condivisa

- Sul Nano A02 la 0.7.749 è stata installata in B via LAB USB, preservando A. Dopo il riavvio la riconnessione autenticata ha confermato B. A riposo RAM INFO e web concordano su 2.272 MiB liberi, zero errori e picco 4 KiB. L'allocatore interno usa 252 dei 4.096 KiB. `VPR NO LOCK` impedisce il recupero aggiuntivo dalla finestra. I 3.644 MiB restano un risultato simulato.
- Verificati la pagina HTML reale e 60 campioni validi in `/status.json`. Dopo la scadenza `/ram.json` ha restituito HTTP 404 mentre il pannello rispondeva ancora. Sulla 0.7.749 serve uscire da LAB per usare il web. Nessuna prova fisica sotto carico o di resa HDMI.

- HDMI mostra la percentuale di RAM condivisa usata. `RAM USAGE` aggiorna uso, picco e quota GPU in KiB. I 4 MiB dell'allocatore interno hanno contatori separati. La capacità condivisa dipende dalla mappa di avvio.
- Il web bilingue e `/status.json` mostrano stato, capacità, spazio libero, uso, picco e ripartizione tra CPU, pagine vincolate dalla GPU e stress esclusivo. Le pagine GPU sono già comprese nell'uso. Lo storico volatile conserva 60 campioni al secondo con lacune esplicite; la media usa solo valori validi e `WEB OFF` cancella lo storico. La mappa fisica resta nella diagnostica temporanea `WEB RAM`.
- `RAM INFO` in LAB include i contatori quando c'è spazio. Il controllo PowerShell offre `-Ram`. Riserve VPR/WPR, assegnazione e ingombro del kernel restano invariati. Nessuna metrica viene salvata su scheda.
- Sul PC sono passati 810 controlli standard, inclusi otto sul monitoraggio, sei avvii simulati, 17 controlli Edge a otto larghezze in due lingue e una ricompilazione identica. Nel modello 432 KiB GPU e 4 KiB CPU danno 436 KiB usati. HTML e JSON concordano anche con storico pieno e 16 calcoli simulati conclusi. `-FullRam` non è stato ripetuto. Nessuna installazione sul Nano: HDMI, web, LAB e conteggi durante calcoli reali restano da verificare.

## 0.7.748 · Riserva VPR scelta all'avvio

- Studio separato sul PC con ELF ARM64 sperimentale. Con VPR hardware vuota e bloccata (`CTRL=1`), il prototipo presta reversibilmente fino a 368 dei 400 MiB riservati, mantenendo un minimo sperimentale di 32 MiB. Il modello raggiunge 4.012 MiB a 480p e 4.004 MiB a 1080p, poi ritorna a 3.644 e 3.636 MiB. Con la coda da 16 MiB occupata conserva 48 MiB.
- Verificati 41.402 piani, allocazione e azzeramento di 94.208 pagine, due sessioni da 16 lavori Maxwell simulati con scritture CPU adiacenti. La restituzione è rifiutata con 432 KiB ancora vincolati; cambi di protezione isolano il pool. Confrontati 101 file R32.7.1 e 11 TF-A v2.4, con routine NVIDIA compilate e 8.192 maschere Linux e 8.372 configurazioni e transizioni TF-A simulate. Il firmware pubblico richiede `CTRL=3` e GPU in reset per il ridimensionamento. Il risultato va verificato indipendentemente dalla notifica.
- Dopo un esaurimento della memoria host, le prove sono riuscite in sequenza in sette gruppi, incluse sei simulazioni di avvio. La suite generale non è stata ripetuta. I quattro artefatti installabili restano invariati e conservano la riserva intera. Nessun test o aggiornamento sul Nano. Firmware, registri reali, DMA, restituzione delle pagine GPU e tempi di sospensione restano da verificare.

- Il kernel sceglie una sola riserva contigua da 400 MiB nella finestra VPR di 1.792 MiB dopo le esclusioni del Device Tree e del controller. La conserva per tutta la sessione. Richiede VPR hardware inattiva e bloccata anche per le scritture sicure, senza riprogrammazione o ridimensionamento a caldo. Se il controllo fallisce non concede nuove pagine. Se la protezione cambia durante l'uso, blocca le richieste e conserva i buffer DMA vincolati. Diagnostica con `RAM VPR` e `WEB RAM`, verificata indipendentemente. Confronto statico su 92 file NVIDIA T210 R32.7.1.
- Sul PC, a parità di mappa, il modello passa da 2.560 MiB a 3.644 MiB a 480p e 3.636 MiB a 1080p. Con controllo VPR 3 restano 2.272 MiB. Il guadagno dipende dalla mappa. Su 183.172 geometrie e 366 esecuzioni ARM64 rappresentative varia da 620 a 1.112 MiB, superando 1 GiB in 146.308 casi. I 400 MiB restano esclusi.
- Suite generale con 800 controlli superati, due build identiche. Verificate 344 collocazioni, 351.232 pagine recuperate a 480p e 102.400 escluse nella riserva. Sei passate su 3.644 e 2.272 MiB hanno confermato azzeramento e riuso. I 16 lavori GPU simulati usano buffer separati durante le scansioni; altre due sessioni da 16 usano pagine nuove e alte con CPU attiva. Superata la prova al confine della riserva spostata. Corretto il simulatore del framebuffer 720p e ripetuti i test.
- Nessun intervento su Nano o supporti fisici. Valore del controllo VPR, capacità reale e DMA con GM20B fisica restano da verificare.

## 0.7.747 · Recupero automatico della RAM condivisa

- Il kernel convalida Device Tree, WPR, riserve e blocco VPR stabile a ogni avvio. Esclude tutte le posizioni possibili dei 400 MiB video e recupera solo blocchi da 4 MiB interamente liberi. Se la protezione è incerta non recupera pagine. Se la mappa cambia, si ferma e mette in quarantena le pagine DMA già pubblicate. `RAM VPR` e i campi `vprPolicy` e `recoveredKiB` di `WEB RAM` mostrano la diagnosi.
- Nel modello PC A02 il pool passa da 2.272 a 2.560 MiB, con 288 MiB recuperati secondo la mappa di avvio. La suite ha superato 800 controlli. Sei passate hanno scritto e verificato 15 GiB per direzione, con rilettura a zero e riutilizzo. Riuscite la saturazione di 655.360 pagine, due sessioni da 16 lavori GPU simulati con CPU attiva, verifica PTE con NVIDIA, sei avvii e dieci mappe. Due build identiche.
- Corretti ordine e impronta APP nella suite, preparazione delle riserve di test e controllo dell'ultima passata, poi ripetute con successo le prove. Nessun aggiornamento o collaudo sul Nano. Blocco VPR, guadagno reale e funzionamento CPU e GPU sul dispositivo restano da verificare. Nessuna misura dei core CUDA attivi.
- Uno studio separato sul PC ha esaminato i 1.536 MiB esclusi, confrontando 85 file NVIDIA e Linux R32.7.1. Prototipi isolati recuperano altri 6 MiB con blocchi da 2 MiB senza nuovi metadati, oppure 8.692 KiB a 480p e 9.972 KiB a 1080p con pagine da 4 KiB e guardie, usando 20 o 24 KiB interni in più. Una riserva VPR di un byte ha spostato la base simulata di 4 MiB.
- Sei passate sulle pagine aggiuntive, 128 lavori GPU simulati e controlli di traduzioni, sovrapposizioni e blocchi sono riusciti. Corretti nel banco di prova il doppio conteggio delle esclusioni e un indirizzo nella pagina di guardia. L'inventario attuale rifiuta entrambe le geometrie sperimentali. Oltre 1 GiB ulteriore resta ipotetico e richiede una riserva VPR massima vincolante per tutti i client. Prima dell'integrazione servono validazione aggiornata, precisione della console per le pagine, suite completa e collaudo Nano. La build mantiene 2.560 MiB nel modello.

## 0.7.746 · Memoria condivisa CPU e GM20B

- Nel modello A02 il kernel verifica a ogni avvio 238 MiB bassi e 2.034 MiB alti, per 2.272 MiB aggiuntivi oltre al pool interno da 4 MiB. Conserva le riserve MC, WPR, video e firmware e la finestra VPR. Il confronto con 55 file NVIDIA R32.7.1 ha guidato la codifica degli indirizzi e dei permessi Maxwell.
- Il driver vincola 432 KiB dal pool per la serie simulata e mappa solo i buffer assegnati. `RAM SHARE` e `WEB RAM` mostrano la quantità vincolata. La prova esclusiva `RAM GPU` usa buffer privati separati e richiede il pool libero. Ridotto l'ingombro della copia interna del fotogramma entro il limite residente di 6 MiB.
- Sul PC sono passati 789 controlli di base, le prove mirate e il confronto di due build identiche. Sei passate complete hanno verificato l'azzeramento e il riutilizzo del pool. Due serie da 16 lavori hanno usato pagine condivise con attività CPU; altre due hanno concentrato i buffer in un solo banco ciascuna. Verificata la codifica AArch64 per ogni pagina con assegnazioni simulate.
- Corretti il controllo di una traduzione CPU persa durante un lavoro e due limiti del simulatore. Le prove negative bloccano invii e riutilizzo dopo anomalie. GPU, DMA e occupazione del motore sono simulati. Nessun aggiornamento o test sul Nano: quantità reale, coerenza dei trasferimenti, risultati e contemporaneità restano da verificare. Nessuna misura dei 128 core fisici.

## 0.7.745 · RAM alta per la CPU

- Il kernel abilita automaticamente le pagine verificate da 4 KiB nella RAM alta, anche oltre 1 GiB e in intervalli separati. Restano distinti il pool base da 4 MiB, le riserve di avvio e firmware e le aree GPU e DMA. I controlli MMU e delle riserve del controller T210 bloccano il pool in caso di incoerenze. Capacità variabile in console, web, LAB e stress test. Corretta anche la gestione del limite della pagina web.
- Sul PC sono passati 751 controlli generali e 21 aggiuntivi, con build ripetibile. Il modello A02 con 4.064 MiB dichiarati ha attivato 2.034 MiB aggiuntivi usando 136 KiB di metadati dal pool base. Sei passate su 520.704 pagine hanno trasferito 12.496.896 KiB per direzione, con verifica finale dello zero e riutilizzo. Completati 16 lavori GPU simulati.
- Riuscite l'allocazione limite da 2 GiB su banco artificiale e le verifiche di frammentazione, alias, esaurimento delle tabelle e avvio. Il confronto con NVIDIA R32.7.1 copre 21 registri oltre a WPR su 30 file. Il collaudo Nano è rinviato: disponibilità effettiva, lettura MC, tempi di avvio, costo dell'azzeramento sincrono e stress con GPU reale restano da misurare.
- Uno studio successivo sul PC, a kernel invariato, ha verificato sei passate su 60.928 pagine basse candidate, pari a 238 MiB fuori dalla finestra VPR. Con i 2.034 MiB alti si arriverebbe a 2.272 MiB aggiuntivi. Una prova separata a 1080p ha alternato accessi CPU e 16 lavori GPU simulati. La RAM bassa resta disattivata in produzione.
- Sono passati 23 controlli di confronto e modello su 46 file NVIDIA e 16 controlli AArch64. La finestra VPR da 1.792 MiB può ospitare la richiesta da 400 MiB, ma resta esclusa finché proprietà delle pagine e coordinamento con il firmware non saranno dimostrati. Restano da gestire pool separato, DMA e invalidazione sui quattro core. Mappa effettiva e funzionamento sul Nano restano da verificare.
- La build PC corregge inventario e LAB `RAM INFO` oltre 2 GiB verificando le zone separatamente. `extraLowKiB` è incluso in `extraKiB`; `WEB RAM` verifica anche delimitazioni e riserve. Rapporti precedenti senza il nuovo campo restano limitati alla zona alta. La copertura delle sei passate usa 64 bit, correggendo l'overflow riprodotto a 2.796.204 KiB.
- La suite finale ha superato 779 controlli e due build sono risultate identiche. Il primo controllo LAB ha respinto la vecchia APP; il pacchetto rigenerato ha superato le prove. Nove capacità sintetiche fino a 4 GiB e il rapporto da 2.272 MiB sono stati verificati. Le sei passate integrali riguardano i 2.034 MiB alti; i 238 MiB bassi sono stati provati separatamente in emulazione e restano disattivati.
- Due serie simulate da 16 lavori GPU hanno riutilizzato 1.712 KiB del pool base, oltre a 352 KiB statici, preservando la pagina CPU alta. CPU e GPU condividono LPDDR4. I valori dipendono dal contesto e non sono misure fisiche. Nessun aggiornamento o test sul Nano.

## 0.7.744 · Continuità del pannello durante l'avvio

- Corrette le quattro criticità dell'avvio: scadenze di rete con tempo aggiornato, cancellazione LAB quando mancano i prerequisiti, attese cooperative per USB, PCIe, Ethernet e disco, servizio della tastiera durante l'enumerazione e gestione ordinata degli eventi xHCI. Le operazioni lunghe cedono il controllo, con protezione delle risorse e arresto in caso di esito incerto. Otto tempi restano in RAM, leggibili con `RAM INFO` e, se c'è spazio, `STATUS`.
- Sul PC sono passati 751 controlli della suite, 92 prove dei driver, 12 profili di avvio con cifre da 0 a 4 in ordine e tre prove del ciclo completo. Verificati limiti delle risposte LAB, isolamento DMA, riproducibilità delle immagini e riferimenti NVIDIA. I controlli preliminari hanno portato a separare le aree DMA e correggere l'aspettativa senza disco.
- Sul Nano la 0.7.744 è stata installata e riletta in A, conservando la 0.7.743 in B. Due avvii a caldo hanno confermato riconnessioni LAB USB automatiche e cancellazioni verificate del passaggio. Intervallo massimo del servizio pannello e del controllo termico 1.000 ms in entrambi gli avvii, HID 107 e 108 ms. Verifica locale conclusa a 4.655 e 4.706 ms dall'origine del kernel. Confermati 64 MiB aggiuntivi online senza errori e GPU in reset. Sono intervalli software.
- Restano da verificare sul Nano l'avvio a freddo e senza disco, la misura ottica HDMI e la latenza dal tasto al pixel. I guasti sono stati provati sul PC.

## 0.7.743 · Diagnostica dell'orologio e riavvio controllato

- Sul Nano in B, una lettura LAB in sola lettura ha misurato 901 ms per la fase dell'hub SuperSpeed. I tempi dei singoli fotogrammi non sono disponibili. Nessun riavvio o modifica al firmware durante l'indagine.
- Sul PC, nove scenari ARM64 hanno riprodotto il salto delle cifre 0 → 1 → 2 → 4 a entrambe le risoluzioni. Il modello somma 3,353 s di attese esplicite dal primo secondo, inclusi 750 ms per la seconda ricerca USB 2.0 e 1 s per il disco. Le attese ritardano tastiera e controllo termico; il ciclo riutilizza il tempo iniziale. Con letture lente il modello riproduce un timeout TX anticipato. In WARM prolungato il passaggio LAB rimane in RAM fino al rientro e viene cancellato senza aprire la sessione.
- Sono riusciti i 92 controlli dei driver già documentati e la verifica dei file di rilascio. Il confronto statico NVIDIA R32.7.1 copre 31 file e 68 intervalli, di cui 18 file ulteriori rispetto all'analisi dell'arresto. Restano da implementare e provare attese basate su scadenze, tempi aggiornati, cancellazione immediata del passaggio interrotto e misure per fase sul Nano.

- `USB RTC` e il campo LAB `rtcBus` espongono la diagnosi in RAM. La configurazione del bus viene confrontata con quella osservata durante l'avvio PCIe e viene verificato lo stato inattivo prima di accedere all'orologio. Nessuna modifica dell'ora o apertura di servizi Internet.
- Un confronto con Linux e U-Boot NVIDIA per Tegra210 ha portato a integrare la verifica dell'arresto e del reset xHCI prima del riavvio. Il kernel richiede `HCHalted` senza errori prima di `HCRST`, poi verifica fine del reset, `CNR` azzerato, controller fermo e `MaxSlotsEn` a zero. Se manca conferma blocca il riavvio, segnala `POWER OFF NANO` e conserva i buffer DMA. Dopo la chiusura TLS non ripete la scrittura né annulla la selezione dello slot verificata; anche il secondo tentativo di enumerazione dopo STALL richiede conferma dell'arresto.
- Una precedente analisi sul PC aveva rilevato, in 50 scenari ARM64, 25 proprietà confermate, 20 casi riconducibili a tre lacune e cinque differenze da valutare. Il confronto ha verificato due archivi NVIDIA, 46 file e 19 sequenze dei sorgenti. Nella stessa revisione sono stati rieseguiti 105 controlli preesistenti, in parte già compresi nella suite precedente; non vanno sommati ai nuovi risultati.
- Le lacune sono state corrette sul PC: I²C5 conserva il primo errore dopo GO; il driver Realtek verifica code, arresto, reset e revoca del DMA PCIe; xHCI distingue le porte USB 2.0 e SuperSpeed e ricontrolla la presa associata al disco prima delle scritture e dopo la rilettura. Il riavvio attende i core la cui accensione è stata accettata e si blocca se manca una conferma, senza ripetere una scrittura USB già eseguita.
- La microSD richiede il controllo di DAT0 e usa anche CMD13 solo se l'indirizzo relativo della scheda è verificabile. Un completamento incerto blocca ulteriori operazioni. La rilettura non dimostra la persistenza dopo un taglio di alimentazione.
- Una prima build raggiungeva il limite di avvio di 6 MiB: l'allineamento dei descrittori e l'ottimizzazione del codice hanno riportato l'immagine sotto il limite invariato, con 4 KiB di margine. Sono stati corretti anche i modelli di temporizzazione e delle porte USB.
- La suite finale sul PC ha superato 751 controlli, inclusi 44 sull'arresto xHCI. Altri 92 scenari mirati sono riusciti su due compilazioni indipendenti con esiti identici; includono i 50 iniziali e non vanno contati due volte. Kernel, ELF e immagini APP e MBR sono identici byte per byte tra le due compilazioni.
- Sono riusciti in simulazione l'aggiornamento dalla 0.7.742 in A alla 0.7.743 in B con A intatto e due riprese LAB USB in B con chiavi diverse e ripristino del file virtuale.
- Sul Nano la 0.7.742 in A ha ricevuto la 0.7.743, scritto e riletto B e accettato il riavvio. La 0.7.743 è stata confermata in B con chiavetta SuperSpeed, GPU in reset e memoria aggiuntiva online senza errori. Il campo `rtcBus` ha indicato `PACKET` e il controllo dell'orologio ha consentito l'apertura di LAB USB.
- Due riavvii consecutivi richiesti da LAB USB hanno prodotto ciascuno una riconnessione autenticata, `CLEAR OK` e `BOOT B TARGET A SD LAYOUT OK`. Il server ha creato un nuovo codice successore per ogni riavvio; i codici non sono stati registrati né confrontati. Dopo il secondo riavvio LAB rispondeva ancora oltre due minuti.
- Il primo tentativo LAB è rimasto in attesa di rete e un successivo tentativo con il codice precedente ha ricevuto un rifiuto della negoziazione; un nuovo codice ha permesso l'installazione e le prove. La causa del precedente `RTC BUS` sulla 0.7.742 resta incerta: non erano stati acquisiti i dettagli dei registri e la correzione I²C5 dopo GO interviene più avanti. Il collaudo sul Nano copre il percorso normale; i casi di guasto dei driver restano verificati sul PC. Nel resoconto non è riportata una prova distinta del comando locale `USB RTC`.

## 0.7.742 · Orologio e verifica exFAT

- Il kernel usa l'orologio MAX77620 sulla A02, confrontandolo con il timer CPU e autenticando la sorgente senza regolare la data, modificare allarmi o alimentazioni, o sincronizzarsi via Internet. Verifica checksum di entrambe le regioni di avvio exFAT e firme estese. Sul PC sono passati 646 controlli, inclusi 31 sul calendario e 26 su exFAT; due ritorni automatici sono stati simulati con chiavi diverse.
- Sul Nano la versione è stata scritta e riletta in A, con la 0.7.741 conservata in B, e confermata tramite LAB ordinaria dopo il riavvio di installazione. La chiavetta SuperSpeed ha superato exFAT; il controllo si è fermato all'accesso I²C5 prima di leggere il calendario. Due richieste hanno letto la stessa diagnosi, senza riavvio USB di prova. Cinque condizioni simulate sul PC riproducono l'esito; la causa fisica resta ignota.

## 0.7.740–0.7.741 · Scrittura e diagnosi della ripresa

- La 0.7.740 verifica identità della chiavetta e stato della cache prima e dopo salvataggio e cancellazione, con rilettura dell'intero settore. Sul Nano il riavvio e la cancellazione sono stati verificati, ma non la riconnessione entro 90 secondi. Una prova con riavvio software non misura la persistenza dopo un taglio di alimentazione. Sul PC sono passati 567 controlli.
- La 0.7.741 ha aggiunto diagnostica della ripresa; sul Nano ha confermato riavvio software e cancellazione, rilevando che l'orologio Tegra era arretrato rispetto al campione salvato. Il tentativo si è fermato prima della rete e la seconda prova è stata sospesa. I test su volumi sintetici hanno anche rilevato che il parser accettava alcune regioni di avvio exFAT danneggiate. Sul PC sono passati 589 controlli.

## 0.7.737–0.7.739 · Collegamento SuperSpeed

- Sul Nano la 0.7.737 ha riattivato la porta radice SuperSpeed senza rilevare il disco a valle. La 0.7.738 ha aggiunto letture delle quattro porte e attesa di stabilizzazione: la chiavetta SuperSpeed e il file exFAT abbinato sono stati riconosciuti, ma il primo riavvio LAB USB è stato bloccato dalla verifica della scrittura. Nessuna ripresa è stata completata; la fase esatta dell'errore resta incerta.
- La 0.7.739 ha separato scrittura, sincronizzazione e rilettura, superando 535 controlli sul PC. Sul Nano la prova preventiva USB ha riscontrato il rifiuto della sincronizzazione con cache di scrittura dichiarata disattivata; in quella sessione non sono stati eseguiti scrittura o riavvio di prova.

## 0.7.736 · Chiavetta LAB su USB 3.0

- Aggiunto il ramo USB 3.0 dell'hub A02 dopo l'avvio PCIe. Il supporto è limitato a una unità SCSI Bulk-Only con settori logici da 512 byte e al profilo exFAT di LAB; non comprende montaggio generale, hotplug o UAS. Nuovi comandi `USB SS` e `USB DISK` e diagnostica in `USB INFO` e LAB.
- Sul PC sono passati 468 controlli, inclusi 72 controlli mirati USB, di cui 18 su LAB USB. Le simulazioni hanno coperto la tastiera USB 2.0, due riavvii con rinnovo delle chiavi e guasti di scrittura, sincronizzazione e rilettura. Sono riusciti il passaggio virtuale dalla 0.7.735 in B verso A e il confronto delle compilazioni. Una verifica isolata ha inizialmente rifiutato il pacchetto per un'impronta precedente nello script; la ripetizione con lo script definitivo è riuscita con 468 esiti concordi.
- Dopo un primo tentativo LAB scaduto, una nuova sessione ordinaria ha verificato il pacchetto in RAM, scritto e riletto la 0.7.736 in A preservando B e accettato il riavvio. Sul Nano la tastiera USB 2.0 funziona, ma il disco non è rilevato: la porta radice SuperSpeed è rimasta in `SS.Disabled`, prima dell'hub, della lettura della capacità e di exFAT. Il riavvio di installazione non costituisce una prova di ripresa USB.
- Sul PC il modello ARM64 ha riprodotto il blocco; una candidata isolata richiedeva una transizione RxDetect, verificava la stabilità del collegamento e separava gli errori del disco dalla tastiera. Sono passati 475 controlli, inclusi 79 USB. La successiva prova sul Nano è descritta per la 0.7.737.

## 0.7.734–0.7.735 · Ripresa LAB con USB

- LAB USB richiede un primo consenso locale; dopo ogni riavvio richiesto dalla sessione il PC genera un'autorizzazione monouso. La chiavetta exFAT dedicata contiene un file preallocato da 512 byte per la ripresa; non vengono scritti segreti di ripresa sulla microSD. La riconnessione allo stesso PC richiede un nuovo TLS entro 90 secondi e il consumo verificato del ticket. La chiavetta è copiabile. Ogni sessione riparte con 100 minuti e massimo 64 richieste; LAB ordinaria termina al riavvio.
- Sul PC le suite hanno superato rispettivamente 458 e 463 controlli; due chiavette reali sono state preparate e rilette senza formattazione. Sul Nano LAB ordinaria ha aggiornato e avviato entrambe le versioni. Le prove USB si sono fermate prima del filesystem: tastiera presente, nessun disco rilevato sul ramo USB 2.0. La 0.7.735 usa la seconda chiavetta e ripete la scansione delle porte inizialmente vuote.

## 0.7.733 · Durata della sessione LAB

- Preparata sul PC con 450 controlli superati; il limite della sessione passa a 100 minuti, mentre il codice iniziale resta valido per 5 minuti.

## 0.7.732 · Riserva GPU e sessione LAB

- Il kernel conserva l'intera riserva bloccata dal controller e ammette il caso specifico A02 GM20B di 256 KiB riservati e 128 KiB per il firmware alla stessa base. Rilegge i limiti e isola il pool se cambiano.
- La prima versione `LAB01` è una sessione opzionale TLS 1.3 aperta dal Nano verso un PC sulla stessa LAN e autorizzata dalla tastiera con codice monouso. Dura fino a 10 minuti e 64 richieste, arrestabili con Esc o `LAB OFF`, e ammette un elenco chiuso di prove e diagnostica. Il web resta in sola lettura e si disattiva durante LAB; in LAB01 aggiornamento e riavvio richiedevano la tastiera locale. Le credenziali rimangono locali.
- Sul PC sono passati 438 controlli, inclusi 8 LAB. In emulazione ARM64 due prove combinate hanno completato 32 lavori GPU sintetici con una sola autenticazione; verificate anche protezioni da duplicati e interruzioni. Una prova separata ha eseguito 32 sessioni singole nel modello e respinto un risultato corrotto alla 33ª. Simulato inoltre il cambio slot A → B con conferma locale. Restano 4 KiB di margine allineato prima della soglia di boot.
- Inizialmente il trasferimento sul Nano non era stato confermato. Successivamente, sul Nano in B, LAB02 ha verificato la stessa versione in RAM senza scrittura e il riavvio ordinario. LAB02 consente anche il trasferimento TLS iniziato dal Nano, `UPDATE APPLY` distinto e `REBOOT`; le versioni successive sono state installate tramite LAB ordinaria. Nessuna nuova prova diretta dell'uso simultaneo dei 128 core è documentata qui.

## 0.7.731 · RAM automatica e riuso GPU

- La versione abilita il pool volatile CPU da 64 MiB all'avvio dopo i controlli sulla riserva GPU. Dopo una chiusura pulita, `GPU REARM` consente nuove sessioni mantenendo contesto autenticato e pagine DMA riservate. Sul PC sono passati 429 controlli.
- Sul Nano i 64 MiB si sono attivati a GPU spenta. Alla verifica GPU, un limite WPR diverso dalla riserva fisica di 256 KiB ha fatto isolare il pool e fermare la prova prima di ACR; nessun nuovo calcolo è stato eseguito.

## 0.7.730 · Prova RAM e GPU combinata

- I comandi locali `RAM TEST`, `RAM GPU` e `RAM STATUS` preparano e monitorano sei passate su tutte le 16.384 pagine dei 64 MiB aggiuntivi, con 384 MiB scritti e altrettanti riletti. La RAM è riservata esclusivamente alla prova, azzerata alla fine e isolata in caso di errore; le aree DMA GPU rimangono separate.
- La prova combinata comprende 16 lavori Maxwell: dodici su 16.384 pixel e quattro FP32. `COMBINED PASS` richiede copertura RAM, risultati verificati, rilascio pulito e almeno un blocco di 256 byte controllato con il motore GR occupato prima e dopo e il completamento ancora pendente. È una sovrapposizione campionata, non una misura diretta dei 128 core. I dettagli sono leggibili per 60 secondi con `WEB RAM`; il rapporto su microSD è disattivato.
- Sul PC sono passati 421 controlli della suite, inclusi 15 della prova integrata. Con ARM64 emulato e GPU simulata sono riusciti passate complete, isolamento dei guasti e 16 risultati, con 14 lavori campionati. Le prove aggiuntive hanno escluso falsi positivi quando GR è attivo su un solo lato della lettura o quando il rilascio presenta un errore DMA; il monitor indipendente ha riconosciuto la firma attesa e respinto quella alterata.
- Sono passati anche 23 controlli sulle riserve NVIDIA, 72 mappe e l'aggiornamento simulato dalla 0.7.729 in A, con verifica di B e A invariato. Un limite di versione nello script che impediva i controlli del rapporto di avvio è stato corretto.
- Nel successivo collaudo fisico l'aggiornamento TLS dalla 0.7.729 in A e l'avvio della 0.7.730 in B sono riusciti. Una sessione `RAM GPU` ha restituito `COMBINED PASS` in 11,390 secondi: sei passate sui 64 MiB, 384 MiB scritti e 384 MiB riletti senza errori, e 16 lavori Maxwell consecutivi verificati nella stessa sessione.
- La prova ha raccolto 1.144 confronti validi da 256 byte con sovrapposizione campionata al motore GR, almeno uno per ciascun lavoro. Il canale è stato rilasciato; due letture successive hanno confermato il pool CPU interamente libero e le riserve invariate. Le pagine DMA restano riservate fino allo spegnimento fisico. Non è stata eseguita una seconda sessione nello stesso avvio.
- Sul PC, le firme dei dati fisici corrispondevano ai riferimenti ricostruiti. Le quattro prove FP32 sono compatibili con l'uso simultaneo delle 128 unità secondo il modello a warp; il limite basato sui risultati scalari rimane inconcludente. Non c'è una misura diretta per core e i campioni GR non misurano la durata totale della sovrapposizione.

## 0.7.729 · Attivazione del pool CPU sul Nano

- Dopo gli aggiornamenti via LAN, la 0.7.729 è stata avviata nello slot A, con la 0.7.728 conservata in B. Riconosce un initrd vuoto quando entrambi i limiti coincidono, sono validi e appartengono a un banco dichiarato; restano i controlli sugli intervalli malformati e sulle sovrapposizioni.
- Sul Nano il controllo preliminare GPU ha portato la mappa da `WAIT WPR` a `READY`; il comando locale `RAM ON` ha attivato i 64 MiB CPU, lasciati liberi dopo una prova di due pagine. La MMU usa 4 KiB del pool originario. Due letture dopo `GPU OFF` hanno confermato mappa invariata, GPU in reset, zero errori e nessun lavoro GPU. L'estensione resta opzionale a ogni avvio.
- Il boot dichiara 4.064 MiB su 4.096 MiB. WPR1 e BPMP ricadono nella prima delle due lacune non dichiarate e non vanno sottratti due volte. Restano 2.208 MiB candidati fuori dagli allocatori. La prova fisica ha campionato 64 punti: non verificava ogni cella né tutte le riserve del firmware; una successiva prova con GPU è descritta per la 0.7.730.
- Sul PC sono passati 401 controlli della suite, cinque prove mirate dell'initrd e 23 verifiche NVIDIA supplementari, oltre al trasferimento simulato B → A e al confronto indipendente delle mappe ricevute dal Nano.

## 0.7.728 · Diagnostica degli intervalli RAM

- Dopo il blocco dell'estensione nella 0.7.727, la 0.7.728 ha aggiunto `RAM WHY` e una diagnosi limitata degli intervalli nella finestra locale `WEB RAM`. Sul Nano ha identificato un initrd vuoto, con limiti coincidenti, affrontato nella 0.7.729.

## 0.7.727 · Mappa RAM e pool CPU opzionale

- Il parser legge tutti i banchi attivi e combina le riserve del Device Tree, del boot e della GPU senza doppi conteggi, distinguendo pagine fisse, trattenute, candidate e non dichiarate.
- Il pool CPU opzionale da 64 MiB è separato dai 4 MiB esistenti dei driver e parte disattivato. L'attivazione richiede una mappa valida, il controllo WPR tramite GPU ACR, verifiche MMU e il comando locale `RAM ON`. Con il pannello attivo, `WEB RAM` rende consultabile l'inventario sulla LAN per 60 secondi, senza esporre contenuti di memoria. Il pannello è aggiornato in italiano e inglese.
- Sul PC sono passati 391 controlli, inclusi 14 sulla memoria. In emulazione ARM64 sono state assegnate e liberate insieme 16.384 pagine, testati errori MMU e di rilettura e simulati 16 lavori GPU. Sono state verificate 72 mappe contro una bitmap indipendente, il riferimento statico A02, entrambi gli slot e il trasferimento TLS in memoria dalla 0.7.726.
- Durante lo sviluppo sono stati corretti un possibile doppio conteggio della finestra video e il limite del simulatore per Device Tree grandi; nessun errore residuo è stato riportato nelle prove finali.
- Un successivo confronto sul PC con 30 file NVIDIA T210 R32.7.1, verificati negli archivi originali, ha individuato nella prima build rischi di sovrapposizione con LUT video e dati del boot e fra WPR1 e altre riserve. Il parser è stato corretto per superfici, LUT, dati diagnostici, nvdumper e vettore LP0. La build corretta blocca i conflitti, rilegge WPR1 prima di `RAM ON` e ritira la mappatura se una verifica successiva rileva variazioni o perdita di validità.
- I 64 MiB restano opzionali, solo CPU e separati dalla CMA Linux. La finestra di posizionamento VPR del riferimento statico è esclusa per prudenza; WPR1 GM20B è distinta dalla VPR e dalle aree di altri motori. Sono passati sul PC 23 controlli dedicati separati, inclusi 6 sui sorgenti e 17 gruppi in emulazione. Il confronto aggiuntivo fra GPU e controller di memoria usa valori sintetici, senza nuove letture sul Nano.
- Nel primo collaudo sul Nano la 0.7.727 ha bloccato l'estensione per un errore di intervallo. La diagnosi e l'attivazione successiva sono riportate nelle voci 0.7.728 e 0.7.729.

## 0.7.726 · Serie di lavori GPU e prova FP32

- Il comando locale `GPU SERIES` prepara tre maschere sintetiche con soglie diverse e una prova FP32. Sono previste fino a quattro serie e 16 lavori consecutivi, uno alla volta, con un solo avvio autenticato e un canale; ogni lavoro ha uscita e segnale di completamento propri. La sessione prevede la chiusura con `GPU END`, dopo 120 secondi di inattività fra serie o al sedicesimo lavoro. Le pagine DMA restano riservate fino allo spegnimento; `GPU START` conserva la modalità singola.
- La prova di picco cronometrata usa 32 warp sull'unico SM, controlla 8.192 risultati su 1.024 thread e calcola un limite inferiore ai cicli secondo un modello Maxwell con quattro warp FP32 pieni. È una deduzione dipendente dal modello, senza contatori per singolo core; un risultato zero è inconcludente.
- Nella prima build sono passati 371 controlli della suite sul PC. Il codice SM53 disassemblato contiene 64 istruzioni FFMA per giro.
- La GPU reale del PC, con eseguibile SM86, ha verificato dodici maschere e quattro prove numeriche. I tempi del PC e quelli sintetici non dimostrano il picco sul Nano.
- La verifica successiva ha individuato nella prima build possibili invii con errori pendenti, false conferme di rilascio e tempi impossibili. Le correzioni sono ora integrate: il driver si ferma su tre ulteriori errori GR/FIFO, distingue il risultato dal rilascio e rifiuta durate FP32 impossibili; il lettore rifiuta conferme contraddittorie.
- Sul PC la build integrata ha superato 376 controlli della suite, 61 APP e 15 browser. Nel confronto A/B sono state riprodotte cinque differenze sulla prima build e superati 140 controlli sulla build integrata; i gruppi di prova si sovrappongono. La verifica estesa copre 384 combinazioni bit/fase, 128 casi di tempo e 16 lavori anche su ulteriori canali simulati. Tutte le 48 risposte simulate contraddittorie sono rimaste senza conferma.
- Un confronto successivo sul PC ha superato 8 controlli di visibilità e 44 controlli SM53/CUDA. Sui 16 lavori coincidono tra modello SM53 e GPU reale del PC 196.608 pixel, 4.096 indici di thread e 32.768 somme FP32; tempi e identificativi SM sono esclusi. I quattro moduli SM53 e SM86 sono stati ricompilati identici.
- Nell'emulazione ARM64 sono stati letti in ordine 399.360 byte di risultati e marcatori. Un lavoro 9 con dati assenti, nonostante il completamento segnalato, non ha avviato il lavoro 10; otto risultati alterati sono stati respinti. Un verificatore esterno ha rilevato nove alterazioni delle tabelle simulate. Non sono emersi nuovi errori nel kernel; la visibilità DMA reale resta da verificare sul Nano.
- Un confronto successivo fra tre build sul PC ha portato a ulteriori correzioni: ricontrollo di completamento, proprietà e scadenza dopo la lettura, nuova verifica prima dell'invio e campione IRQ in sola lettura dopo il rilascio. Il lettore richiede ora `gpuFinalIrq` per confermare la chiusura della 0.7.726; le build precedenti prive del campo rimangono senza conferma.
- In emulazione ARM64 sono stati respinti 160 risultati invalidati durante la lettura e 150 invii anomali sui 15 passaggi; 132 campioni IRQ finali sono stati classificati e la sequenza normale di 16 lavori è riuscita. Sono stati risolti un'interruzione di Unicorn durante un'iniezione simulata e il rifiuto iniziale dell'impronta APP, aggiornata dopo il confronto delle copie locali. Gli eventi fra due letture o dopo l'ultima possono comunque sfuggire.
- Un confronto offline di quattro build ha riprodotto nella precedente un difetto con IRQ pulite: uno stato GR o CE `FAULTED` o illeggibile poteva consentire un nuovo invio o una falsa conferma della chiusura. Il kernel ora controlla i motori durante il lavoro, prima dell'invio e alla chiusura; lo stato `BUSY` durante il calcolo resta ammesso. Il lettore verifica anche la coerenza di percorso, FIFO, GET e riepilogo motori; dopo lo scollegamento lo stato motore finale resta una diagnosi testuale.
- In emulazione ARM64 sono stati riprodotti e corretti 4 casi al primo invio, 64 durante il confronto, 60 nei passaggi successivi e 16 alla chiusura; in 12 guasti combinati è stata conservata la causa iniziale. Il lettore ha respinto 105 ulteriori contraddizioni. Con dati numerici della GPU RTX del PC, il kernel ha scartato 144 sostituzioni di risultati e 96 di pagine e ignorato 272 segnali errati; le correzioni sono state accettate solo in tempo.
- Il controllo iniziale del pacchetto ha rilevato l'impronta APP precedente. Dopo il confronto delle copie locali e l'aggiornamento dell'impronta sono passati nuovamente i 376 controlli della suite, i 61 controlli APP e la verifica locale del pacchetto. Nessuna prova fisica o aggiornamento sul Nano è stato effettuato in questa attività.
- Un ulteriore confronto sul PC fra cinque build ha esteso i controlli di proprietà del canale, associazione PBDMA, invio e rilascio. La build precedente tentava una scrittura in 255 alterazioni simulate prima degli invii; quella aggiornata le blocca tutte senza ripetizioni e mantiene i 16 invii regolari. Durante il rilascio, 15 alterazioni sono ora arrestate o impediscono la conferma finale; cinque perdite della mappa DMA potevano prima produrre una falsa conferma.
- Le quattro attese sono state provate anche al limite locale di 4 ms e oltre; il lettore conserva 12 esiti distinti senza confermare il picco quando il rilascio è incerto. Il confronto delle cinque build, i 376 controlli dell'immagine e i 61 APP sono passati sul PC. Registri e tempi del Nano restano simulati; nessuna immagine è stata inviata al dispositivo durante questa attività.
- Un nuovo confronto sul PC fra sei build ha verificato l'arresto `GET REGRESSED` in tutte le 16 posizioni simulate quando l'indice BAR1 arretra durante l'attesa; i normali ritardi restano ammessi. La regola vale per questa prova con al massimo 16 invii su 512 voci: il giro completo della coda richiederebbe una gestione distinta.
- La cronologia `gpuPeakHistory`, conservata in RAM, registra le finestre FP32 dei lavori accettati 4, 8, 12 e 16. Il lettore confronta la ripetibilità secondo modelli a warp e scalare: sono deduzioni, non misure dei singoli core. Sul PC sono stati verificati 7 riepiloghi validi, 16 sonde scartate e 56 alterazioni. La nuova build ha superato 377 controlli dell'immagine e 61 APP; la serie completa e le quattro finestre restano da misurare sul Nano.
- Sulla GPU del PC, 16 lanci in un unico stream e l'esecuzione sincronizzata dopo ogni lavoro hanno prodotto risultati numerici identici. Registri e tempi del Nano erano simulati; nessun aggiornamento o test sul dispositivo è stato effettuato.
- Secondo il modello temporale, a 349.525 cicli sintetici il limite inferiore è un ciclo pieno; da 349.526 cicli la sola durata è inconcludente. Questa deduzione non misura il picco sulla Maxwell fisica.
- Ulteriori verifiche sul PC hanno superato 16 controlli sul confronto dei contatori NVIDIA, 8 regressioni del monitor e 9 verifiche RAM; il pacchetto è stato controllato in sola lettura, senza modificare l'immagine ARM64. Sono stati esaminati 42 riferimenti nvgpu/open-gpu-doc e il catalogo globale CUPTI per Windows, senza profilare un dispositivo; le sonde PTX dei registri PM sono state solo assemblate e disassemblate.
- Non è stato identificato un evento pubblico verificato che conti direttamente i 128 core FP32 simultanei sul GM20B. Nel modello, a parità di durata e totali per partizione, sono possibili sia zero sia 131.072 cicli pieni: `FULL` rimane un minimo condizionato al modello.
- I 4 MiB del pool dinamico sono compresi nei 6.132 KiB dell'immagine in RAM; i 4.092 MiB esterni al pool includono anche aree occupate o riservate. Restano 8 KiB di crescita allineata prima del limite di validazione A/B. Simulando 16 lavori e HDMI 1080p restano liberi 2.288 o 1.456 KiB a seconda del contesto FECS; la frammentazione può impedire allocazioni contigue.
- Un primo test del device tree è stato corretto eseguendo il parser prima dell'attivazione della MMU; tre DTB sintetici con e senza riserve danno la stessa struttura di avvio. Il parser della 0.7.726 non permetteva di scegliere in sicurezza altra RAM. In quella fase uno spazio CPU separato di 64 MiB era una proposta, subordinata all'inventario delle riserve reali; la 0.7.727 ne prepara l'attivazione opzionale.
- Durante questa attività la 0.7.726 non è stata installata sul Nano: il pannello non ha risposto alla lettura e non è stata effettuata alcuna scrittura sulla scheda. In quel momento il calcolo GPU verificato era il lavoro singolo della 0.7.725; la successiva prova di 16 lavori è descritta per la 0.7.730.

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
