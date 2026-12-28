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
| Memoria CPU e GPU | Il Nano ha verificato rilascio e riuso del pool da 3.628 MiB sulla 0.7.755. Lo spegnimento terminale della 0.7.756 è verificato solo sul PC. |
| Sensori domestici | Ricezione e abbinamenti sperimentali; necessarie ulteriori verifiche sul dispositivo e della sicurezza. |
| GPU | Con la 0.7.730 il Nano ha verificato 16 lavori Maxwell consecutivi e il rilascio del canale; nessuna misura diretta dell'attività dei singoli core. |
| Aggiornamenti dalla LAN | Passaggi A → B e B → A verificati sul Nano; il recupero dopo perdita di alimentazione non è stato collaudato. |
| Sessione di prova LAB | Ripresa USB autenticata e coesistenza con il web a riposo verificate sul Nano con la 0.7.750. |
| Accesso remoto e invio a server | Obiettivi futuri; non disponibili come funzionalità complete. |
| HomeKit e Google Home | Integrazioni previste da valutare; non ancora disponibili. |

## Cosa è stato osservato

La 0.7.793 si è avviata in A. INA ha osservato BUSY con modalità pacchetto attiva e si è fermato prima dell’accesso al sensore. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.792 si è avviata in B. INA ha osservato BUSY per tutta la finestra limitata prima dell’accesso al sensore. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.791 si è avviata sul Nano in A. INA si è fermato al controllo I2C_STATUS prima della scrittura della maschera interrupt. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.790 si è avviata in B. INA ha superato HIDREV ma si è fermato prima dei pacchetti al sensore, con ripristino incompleto. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.789 si è avviata sul Nano in A. INA si è fermato sulla visibilità FUSE prima dell’accesso al sensore. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.788 si è avviata sul Nano in B. INA si è fermato alla verifica APB prima dell’accesso al sensore. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.787 si è avviata sul Nano in A. INA si è fermato al primo controllo ingressi senza leggere canali. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.786 si è avviata sul Nano in B. INA si è fermato al controllo SCL/SDA prima dell’accesso al sensore. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.785 si è avviata sul Nano in A. INA si è fermato sulla sorgente I2CSLOW ereditata prima dell’acquisizione. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.784 si è avviata sul Nano in B. INA si è fermato sul reset I2CSLOW prima dell’acquisizione. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.783 si è avviata sul Nano in A. INA si è fermato sulla sorgente clock VI ereditata prima dell’acquisizione. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.782 si è avviata sul Nano in B. INA si è fermato con VI I²C in reset prima dell’accesso al sensore. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.781 si è avviata sul Nano in A. INA si è fermato al clock VI I²C disabilitato prima dei trasferimenti. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.780 riporta il primo prerequisito VI fallito tramite LAB STATUS. Sul Nano la prova si è fermata al clock I2CSLOW disabilitato; acquisizione dei canali ancora da verificare. Vedi il [changelog](CHANGELOG.it.md).

La 0.7.779 aggiunge diagnostica INA3221 in sola lettura dalla console. Disponibilità reale del controller e corrispondenza dei canali restano da verificare. Vedi il [changelog](CHANGELOG.it.md).

Lo studio successivo GPIO6 solo PC per la 0.7.779 lascia invariata la 0.7.778. Segnali separati o intermittenti possono sfuggire ai campioni; scarica elettrica e controllo esclusivo restano da verificare. Vedi il [changelog](CHANGELOG.it.md).

- Home Hub OS si è avviato sul Jetson Nano A02 con console HDMI, tastiera USB e pannello web locale.
- Gli aggiornamenti tra slot e la ripresa LAB USB sono stati verificati sul dispositivo.
- La 0.7.755 ha completato cinque sessioni Maxwell nello stesso avvio e restituito il pool condiviso da 3.628 MiB dopo ogni prova.
- La 0.7.778 si è avviata sul Nano in B. Il controllo preventivo ha bloccato GPU ON per PV4 PARKED. Il [changelog](CHANGELOG.it.md) riporta i dettagli.

Per la cronologia, i risultati dettagliati e i limiti delle singole prove consulta il [changelog](CHANGELOG.it.md).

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
