# Changelog

[English](CHANGELOG.md) | Italiano

Questo changelog riporta le versioni significative di Home Hub OS. Non è una cronologia completa di ogni modifica di sviluppo. I numeri di versione identificano il sistema, non le modifiche alla documentazione.

## In sviluppo

Non sono ancora state annunciate modifiche in questa sezione.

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
