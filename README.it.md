# Home Hub OS

[English](README.md) | Italiano

Home Hub OS è un sistema operativo sperimentale per un hub di sensori domestici. L'obiettivo è raccogliere e gestire le misure dei sensori di casa, renderle accessibili anche da remoto e consentire il collegamento a servizi esterni, come HomeKit, Google Home e server remoti.

Il prototipo è sviluppato per NVIDIA Jetson Nano 4 GB A02 e comprende un kernel ARM64, una console su schermo e un pannello di stato consultabile dalla rete locale. L'accesso remoto, l'invio dei dati a server e le integrazioni con HomeKit e Google Home sono obiettivi futuri, non funzionalità già disponibili.

Questo repository presenta il progetto e il suo stato. Non contiene codice sorgente, firmware o immagini installabili.

Consulta il [changelog](CHANGELOG.it.md) per le modifiche significative delle versioni e i risultati delle verifiche.

## Anteprima

![Anteprima della console HDMI Home Hub OS](images/console-preview.png)

*Console HDMI generata in emulazione con dati simulati.*

![Anteprima del pannello di stato Home Hub](images/dashboard-preview.png)

*Pannello web con dati e indirizzo di rete simulati. L'immagine mostra un'anteprima, non una misurazione sul Nano.*

## Il progetto

Il Nano utilizza la catena di avvio NVIDIA già presente. Dopo U-Boot viene eseguito il kernel Home Hub, scritto in C e assembly ARM64, con primitive crittografiche Zig integrate. Il sistema non usa Ubuntu, una libreria C di sistema o servizi esterni durante l'esecuzione.

Il lavoro esplora alcuni componenti di base di un sistema operativo: gestione della memoria, interrupt, attività periodiche, video, tastiera USB, rete Ethernet e diagnostica hardware. Sono in corso anche prove sull'accesso alla GPU GM20B.

## Stato del progetto

| Area | Stato |
|---|---|
| Avvio e console | Kernel avviato sul Nano A02; console HDMI e tastiera fisica verificate. |
| Rete e pannello locale | Ethernet, DHCP e pagina di stato verificati sul Nano nelle versioni indicate sotto. |
| Memoria CPU aggiuntiva | Pool opzionale da 64 MiB preparato nella 0.7.727 e verificato sul PC; attivazione sul Nano ancora da collaudare. |
| Sensori domestici | Ricezione e abbinamenti sperimentali; necessarie ulteriori verifiche sul dispositivo e della sicurezza. |
| GPU | Con la 0.7.725 è stato verificato sul Nano un primo calcolo Maxwell; le correzioni per le serie della 0.7.726 sono integrate e verificate sul PC, ma richiedono il collaudo sul Nano. |
| Aggiornamenti dalla LAN | Passaggi A → B e B → A verificati sul Nano; il recupero dopo perdita di alimentazione non è stato collaudato. |
| Accesso remoto e invio a server | Obiettivi futuri; non disponibili come funzionalità complete. |
| HomeKit e Google Home | Integrazioni previste da valutare; non ancora disponibili. |

## Cosa è stato osservato

Le seguenti osservazioni provengono dalla documentazione di sviluppo del progetto e si riferiscono al dispositivo e alle versioni indicati:

- Il kernel si è avviato sul Jetson Nano A02 mostrando la schermata Home Hub e il risultato positivo di una piccola prova sulla RAM. Questo controllo non verifica tutta la memoria della scheda.
- Nelle prove delle versioni 0.7.709 e 0.7.710, il Nano ha fornito informazioni di stato tramite Ethernet e una pagina web locale. Il pannello è di sola lettura e viene attivato dalla console.
- Nella versione 0.7.712, la diagnostica ha rilevato l'accessibilità della GPU e informazioni sul suo stato. Il riconoscimento del dispositivo non equivale alla riuscita di un calcolo sulla GPU.
- Sul Nano sono riusciti gli aggiornamenti via LAN dalla 0.7.718 alla 0.7.719 nella copia B e dalla 0.7.719 alla 0.7.720 nella copia A. Il recupero dopo un'interruzione di alimentazione non è stato verificato.
- Con la 0.7.721 il Nano ha completato un terzo aggiornamento dalla LAN, da A a B. La GPU ha superato l'autenticazione ACR, ma il lavoro non ha mostrato completamento entro la scadenza; il rilascio del canale non ha confermato lo stato inattivo. Nessun calcolo Maxwell è stato verificato. Dopo il collaudo, la suite sul PC ha superato 340 controlli, inclusi 42 di avvio GPU simulato; il confronto esteso con NVIDIA ha individuato differenze ancora da verificare sul Nano.
- La 0.7.722 è stata installata sul Nano via LAN. Nell'unica prova GPU, osservata due volte, ACR è riuscita ma il driver si è arrestato prima dell'invio del lavoro; il calcolo e il rilascio del canale non erano stati verificati in quella prova. Dopo il collaudo, a immagine invariata, la suite sul PC ha superato 349 controlli, inclusi 51 sul canale simulato, e il confronto esteso ne ha superati 35 separatamente.
- La 0.7.723 è stata installata e avviata sul Nano. Nell'unico tentativo GPU, osservato due volte, l'autenticazione è riuscita ma il controllo PBDMA ha fermato l'invio; nessun calcolo è stato confermato. Sul PC sono passati 351 controlli della suite e 46 verifiche APP separate; il confronto NVIDIA dopo la prova fisica ha superato 37 controlli.
- Con la 0.7.724 sul Nano, un tentativo GPU ha inviato il comando, mostrato un segnale di completamento nel campione finale e rilasciato il canale. Una discordanza tra le letture dell'indice ha fermato la verifica prima del confronto dei risultati: nessun calcolo è stato confermato. Sul PC sono passati 354 controlli della suite e 51 APP separati; il confronto NVIDIA finale ha superato 41 controlli.
- Con la 0.7.725 è stato verificato sul Nano un primo lavoro Maxwell SM53: 128 marcatori e tutti i 16.384 pixel corrispondono al riferimento CPU; il canale è stato rilasciato. La prova riguarda un solo lavoro, non misura l'occupazione simultanea dei singoli core CUDA. Sul PC sono passati 357 controlli della suite, 56 APP separati e 42 controlli del confronto NVIDIA.
- La 0.7.726 introduce serie di lavori GPU e una prova FP32. Sul PC sono passati 377 controlli dell'immagine e 61 APP; le verifiche includono la gestione degli errori, il rilascio e la stima dei tempi. Riuso del canale, chiusura e misura FP32 restano da verificare sul Nano; l'occupazione simultanea dei 128 core non è confermata.
- La 0.7.727 migliora l'inventario della RAM e prepara un pool CPU opzionale da 64 MiB, disattivato all'avvio. Sul PC sono passati 391 controlli, inclusi 14 sulla memoria; la mappa effettiva e l'attivazione devono ancora essere verificate sul Nano, la cui ultima versione collaudata resta la 0.7.725.

## Stato e limiti

È un prototipo in evoluzione, destinato a prove sorvegliate. Le prove simulate aiutano a verificare singoli percorsi, ma non sostituiscono il collaudo sul dispositivo reale o una revisione indipendente della sicurezza. Funzionalità e risultati possono cambiare tra versioni.

Il pannello HTTP di prova non è autenticato ed è destinato a una rete locale fidata; non è pensato per essere esposto su Internet. Le funzionalità sperimentali di comunicazione e protezione richiedono ulteriori verifiche prima di un impiego pratico.

## Roadmap

Le tappe indicano la direzione del progetto; non rappresentano una promessa di disponibilità o un ordine vincolante.

1. **Sensori domestici:** sviluppare e verificare la raccolta e la gestione delle misure sul Nano.
2. **Sicurezza e dati:** verificare rete, abbinamenti e protezioni; definire il controllo sui dati condivisi.
3. **Accesso remoto:** progettare la consultazione a distanza e l'invio dei dati a server esterni.
4. **Integrazioni:** valutare HomeKit e Google Home, comprese le rispettive esigenze tecniche e di accesso.
5. **Hardware e distribuzione:** continuare il collaudo GPU, migliorare la diagnostica e valutare le condizioni di distribuzione dei componenti di terze parti prima di offrire eventuali immagini installabili.

## Disponibilità

Questa pagina è una presentazione del progetto, non una guida di installazione. Al momento non vengono distribuiti file per installare o eseguire Home Hub OS.
