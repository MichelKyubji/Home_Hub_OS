# Home Hub OS

[English](README.md) | Italiano

Home Hub OS è un sistema operativo sperimentale per un hub di sensori domestici. L'obiettivo è raccogliere e gestire le misure dei sensori di casa, renderle accessibili anche da remoto e consentire il collegamento a servizi esterni, come HomeKit, Google Home e server remoti.

Il prototipo è sviluppato per NVIDIA Jetson Nano 4 GB A02 e comprende un kernel ARM64, una console su schermo e un pannello di stato consultabile dalla rete locale. L'accesso remoto, l'invio dei dati a server e le integrazioni con HomeKit e Google Home sono obiettivi futuri, non funzionalità già disponibili.

Questo repository presenta il progetto e il suo stato. Non contiene codice sorgente, firmware o immagini installabili.

Consulta il [changelog](CHANGELOG.it.md) per le modifiche significative delle versioni e i risultati delle verifiche.

## Il progetto

Il Nano utilizza la catena di avvio NVIDIA già presente. Dopo U-Boot viene eseguito il kernel Home Hub, scritto in C e assembly ARM64, con primitive crittografiche Zig integrate. Il sistema non usa Ubuntu, una libreria C di sistema o servizi esterni durante l'esecuzione.

Il lavoro esplora alcuni componenti di base di un sistema operativo: gestione della memoria, interrupt, attività periodiche, video, tastiera USB, rete Ethernet e diagnostica hardware. Sono in corso anche prove sull'accesso alla GPU GM20B.

## Stato del progetto

| Area | Stato |
|---|---|
| Avvio e console | Kernel avviato sul Nano A02; console HDMI e tastiera fisica verificate. |
| Rete e pannello locale | Ethernet, DHCP e pagina di stato verificati sul Nano nelle versioni indicate sotto. |
| Sensori domestici | Ricezione e abbinamenti sperimentali; necessarie ulteriori verifiche sul dispositivo e della sicurezza. |
| GPU | Diagnostica verificata in parte sul Nano; autenticazione e calcolo ancora da collaudare. |
| Accesso remoto e invio a server | Obiettivi futuri; non disponibili come funzionalità complete. |
| HomeKit e Google Home | Integrazioni previste da valutare; non ancora disponibili. |

## Cosa è stato osservato

Le seguenti osservazioni provengono dalla documentazione di sviluppo del progetto e si riferiscono al dispositivo e alle versioni indicati:

- Il kernel si è avviato sul Jetson Nano A02 mostrando la schermata Home Hub e il risultato positivo di una piccola prova sulla RAM. Questo controllo non verifica tutta la memoria della scheda.
- Nelle prove delle versioni 0.7.709 e 0.7.710, il Nano ha fornito informazioni di stato tramite Ethernet e una pagina web locale. Il pannello è di sola lettura e viene attivato dalla console.
- Nella versione 0.7.712, la diagnostica ha rilevato l'accessibilità della GPU e informazioni sul suo stato. Il riconoscimento del dispositivo non equivale alla riuscita di un calcolo sulla GPU.
- La versione 0.7.717 è stata preparata e verificata sul PC: la suite del progetto riporta 310 controlli superati, comprese prove simulate dell'avvio GPU. Al momento della documentazione, l'autenticazione GPU e il primo calcolo SM 5.3 richiedono ancora una verifica sul Nano; sul dispositivo era presente la versione 0.7.715.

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
