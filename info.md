# M17Gateway — Asynchronous reflector reload

**Author of the experimental changes:** IV3SCP  
**Test station:** IR3ZZO — Monte Sabotino, Gorizia, Italy  
**Upstream:** [G4KLX/M17Gateway](https://github.com/g4klx/M17Gateway)  
**Base revision:** `c72b989` (M17Gateway-20250607)  
**Branch:** `fix/async-reflector-reload`  
**Test revision:** `7116d0b`  
**Date:** 2026-12-28  
**Updated:** 2026-12-29  
**Status:** Periodic reload fix field-validated on IR3ZZO; other tests remain open.

[English](#english) | [Italiano](#italiano)

## English

### 1. Problem description

During normal operation at IR3ZZO, M17Gateway unexpectedly disconnected from reflector M17-ITA A immediately after the periodic reflector-list reload. The gateway remained running, but the link was lost. A short local INFO transmission was observed shortly afterwards, consistent with the gateway's unlink announcement.

The original gateway performs periodic DNS resolution synchronously in its main processing loop. With a large reflector list, slow or unsuccessful DNS lookups can prevent the loop from processing network packets and keepalive timers promptly. This is a confirmed architectural limitation; its causal relationship to the observed remote disconnection is a hypothesis strongly supported by the subsequent field test, though not independently proven.

### 2. Evidence from the original gateway

The following selected log lines are from 27 December 2026 (UTC):

```text
M: 2026-12-27 22:21:30.100 Linked to M17-ITA A
E: 2026-12-27 23:21:31.313 Cannot find address for host m17.goip.de
E: 2026-12-27 23:21:53.742 Cannot find address for host m17-nzd.dvnz.nz
I: 2026-12-27 23:21:59.237 Loaded 186 M17 reflectors
M: 2026-12-27 23:21:59.284 Received a DISC from reflector M17-ITA A
M: 2026-12-27 23:21:59.289 Link failed with M17-ITA A
```

The reload took approximately 28 seconds from the first logged DNS error. A DISC was processed only 47 ms after the list finished loading. This does not establish when the remote packet was originally sent. Both failing hostnames returned NXDOMAIN during independent DNS checks. The total delay includes resolution of the entire list, not necessarily just the two failing entries.

### 3. Root-cause analysis

Original execution path:

```mermaid
flowchart TD
    A[Gateway main loop] --> B[Reflectors clock]
    B --> C{Reload due?}
    C -->|Yes| D[Load hosts files and resolve DNS synchronously]
    D --> E[Replace reflector list]
    C -->|No| F[Process network and timers]
    E --> F
    F --> A
```

`CReflectors::clock()` calls `load()` when its timer expires. `load()` resolves hostnames sequentially through `CUDPSocket::lookup()`, which uses blocking `getaddrinfo()`. While this runs, the main loop cannot service its normal network duties. The original implementation also deletes the old list before loading the new one.

A separate pre-existing defect was found in the inactivity-based return to the startup reflector: `reflectors.find(startupReflector)` could return `nullptr`, which was dereferenced without checking. This could occur if the configured reflector disappeared from a refreshed list.

### 4. Implemented changes

| Commit | Files | Purpose |
|---|---|---|
| `b3f0a9c` | `Log.cpp` | Make logging thread-safe |
| `e79f42d` | `Reflectors.cpp`, `Reflectors.h` | Reload M17 reflector list asynchronously |
| `7116d0b` | `M17Gateway.cpp` | Guard against unavailable startup reflector |

**Thread-safe logging:** A shared `std::mutex` protects logging, initialization, finalization and file rotation. The closed file pointer is reset to null and fatal-error cleanup checks it before closing. This protects the shared logging state when both the main loop and the reload worker write messages.

**Asynchronous reload:** `CReflectors` privately inherits the existing `CThread` abstraction. A separate temporary `CReflectors` instance loads the hosts files and resolves DNS in a worker thread. The active list remains available to the main loop. An atomic completion flag signals that the worker has finished; the main thread joins it and swaps the lists only on success. If loading produces no usable entries, the old list is retained. The temporary instance is destroyed after the swap, releasing the previous list. Only one reload can run at a time; the timer is restarted after completion or thread-start failure. Destruction joins an outstanding worker before releasing its resources.

The parser now uses local `std::istringstream` objects rather than `strtok()`, avoiding shared tokenizer state. Primary/secondary file precedence is preserved. The initial startup load remains synchronous.

```mermaid
flowchart TD
    A[Gateway main loop] --> B{Reload due?}
    B -->|Yes| C[Start worker with separate list]
    B -->|No| D[Continue network and timers]
    C --> D
    C --> E[Worker: read files and resolve DNS]
    E --> F[Signal completion]
    F --> G[Main thread joins worker]
    G --> H{Load successful?}
    H -->|Yes| I[Swap active list]
    H -->|No| J[Retain old list]
    I --> D
    J --> D
    D --> A
```

**Startup reflector guard:** The inactivity-revert path now checks the lookup result before unlinking the current reflector. If the startup reflector is unavailable, the current link is left untouched, a warning is logged and the hang timer is restarted for a later retry.

No change was made to the M17 protocol, explicit DISC handling, reconnect policy, configured DNS servers, reflector-list contents or reload interval. This isolates the proposed fix and avoids masking disconnections with automatic reconnects.

### 5. Build and deployment

The patch uses existing C++11 and pthread support. A full rebuild is required because the class layout in `Reflectors.h` changed.

```sh
make clean && make -j2
```

On the IR3ZZO Raspberry Pi 3 (32-bit ARM hard-float), compilation and linking completed without reported errors or warnings. The experimental binary was installed at `/opt/bin/M17Gateway` after verifying a backup of the original. Other gateways and MMDVMHost were not restarted.

Example rollback for the IR3ZZO installation (adapt paths for other systems):

```sh
systemctl stop m17gateway &&
cp -a /opt/bin/M17Gateway.pre-async /opt/bin/M17Gateway.rollback &&
mv -f /opt/bin/M17Gateway.rollback /opt/bin/M17Gateway &&
systemctl start m17gateway
```

### 6. Field validation

Test configuration: `ReloadTime=60`, `FileLevel=1`, `FileRotate=1`, `Startup=M17-ITA_A`. The two unresolved hostnames were intentionally left in the list. The service started on 28 December 2026 at 09:58:53 CET.

| Test | Result as of 29 December 2026 |
|---|---|
| Full ARM build | Passed |
| Original binary backup / checksum | Passed |
| Experimental GitID 7116d0b in startup log | Passed |
| Initial load of 186 reflectors despite DNS errors | Passed |
| Startup link to M17-ITA A confirmed by ACKN | Passed |
| Periodic asynchronous reload and link retention | Passed — 14/14 reloads; no logged DISC or Link failed; dashboard confirmed linked |
| Remote status responsiveness during reload | Pending |
| RF/network RX and TX during reload | Pending |
| Empty-list reload retains previous list | Pending |
| Missing startup reflector / inactivity revert | Pending |
| Repeated reloads, CPU and memory stability | 14 reloads passed; CPU and memory not measured |
| Shutdown during active reload and log rotation | Pending |
| Extended 48-hour field test | Not performed; 14-hour observation accepted for periodic reload fix |

#### Field results — 28 December 2026 (UTC)

- Initial link confirmed at 08:59:17.531; last observed reload completed at 23:05:46.441 (14 h 6 min observation).
- All 14 periodic asynchronous reloads completed successfully, taking approximately 24–31 seconds each.
- No DISC or Link failed events appeared in the inspected log output; the dashboard subsequently showed M17-ITA_A with confirmed login.
- The 28 December log occupied approximately 11 KiB.

```text
I: 2026-12-28 09:59:18.550 Starting asynchronous M17 reflector reload
I: 2026-12-28 09:59:43.776 M17 reflector list updated asynchronously
I: 2026-12-28 23:05:20.285 Starting asynchronous M17 reflector reload
I: 2026-12-28 23:05:46.441 M17 reflector list updated asynchronously
```

These results support the fix for the original periodic disconnection. They do not establish continuous RF/audio performance or validate the remaining edge cases.

Expected periodic log sequence:

```text
Starting asynchronous M17 reflector reload
[DNS warnings, if applicable]
Loaded 186 M17 reflectors
M17 reflector list updated asynchronously
```

The number of entries may vary. Check the actual connection status as well as logs; absence of a DISC message alone is insufficient to prove uninterrupted service.

```sh
tail -30 /opt/log/M17Gateway-$(date -u +%F).log
systemctl status m17gateway --no-pager
```

### 7. Known limitations and upstream review

- Startup still blocks on DNS resolution.
- Shutdown waits for an outstanding worker. The IR3ZZO service has `TimeoutStopSec=15`, which may be shorter than a DNS reload; graceful shutdown during reload must be tested.
- A partially populated non-empty list can still replace the old list, consistent with the existing loader's success criterion. Individual failed entries are not preserved automatically.
- Explicit remote DISC semantics remain unchanged.
- Windows and other architectures have not yet been tested.

The periodic reload fix is ready for publication as a field-tested patch; an upstream pull request remains subject to review. This experimental patch is not an official upstream release.

---

## Italiano

### 1. Descrizione del problema

Durante il funzionamento del ripetitore IR3ZZO, M17Gateway ha perso il collegamento al reflector M17-ITA A subito dopo l'aggiornamento periodico della lista dei reflector. Il processo è rimasto attivo, ma il collegamento è risultato disconnesso. Una breve trasmissione locale verso INFO è compatibile con l'annuncio di scollegamento.

Il log originale riportato nella sezione inglese mostra che il caricamento della lista si è concluso alle 23:21:59.237 UTC del 27 dicembre 2026. Dopo appena 47 ms è stato elaborato un pacchetto DISC. Non è noto quando il reflector lo abbia effettivamente inviato. Due domini non risolvibili hanno restituito NXDOMAIN anche nelle verifiche DNS indipendenti.

### 2. Analisi tecnica

La funzione `CReflectors::clock()` richiama direttamente `load()` alla scadenza del timer. La funzione carica i file dei reflector ed esegue sequenzialmente le risoluzioni DNS mediante `CUDPSocket::lookup()` e `getaddrinfo()`, che è bloccante. Durante questa operazione il ciclo principale non può gestire normalmente pacchetti di rete e timer di mantenimento del collegamento.

Il blocco del ciclo principale è confermato dall'analisi del sorgente. Il collaudo successivo rafforza questa ipotesi causale, senza dimostrarla in modo indipendente. Il ritardo complessivo riguarda l'intera lista, non necessariamente soltanto i due domini inesistenti.

È stato inoltre individuato un difetto preesistente nel ritorno automatico al reflector di startup: il risultato di `find()` veniva dereferenziato senza verificare che fosse diverso da `nullptr`.

### 3. Modifiche apportate

| Commit | Modifica |
|---|---|
| `b3f0a9c` | Logging protetto mediante mutex |
| `e79f42d` | Aggiornamento asincrono della lista reflector |
| `7116d0b` | Protezione del ritorno al reflector di startup |

**Logging:** protezione delle operazioni condivise di scrittura, apertura, rotazione e chiusura del log mediante `std::mutex`, con gestione del puntatore al file chiuso.

**Aggiornamento asincrono:** utilizzo della classe `CThread` già presente nel progetto. Un'istanza temporanea di `CReflectors` carica una nuova lista in un thread separato, mentre il ciclo principale continua a utilizzare quella attiva. Un flag atomico segnala il completamento. Il thread principale attende la conclusione del worker e sostituisce la lista mediante `swap()` soltanto se il caricamento è riuscito. In caso di lista vuota conserva quella precedente. Non possono essere avviati due aggiornamenti contemporaneamente. Il timer viene riavviato al termine e il distruttore attende il worker prima di liberare le risorse.

Il parser utilizza `std::istringstream` al posto di `strtok()`, evitando lo stato condiviso del tokenizer. Rimane invariata la precedenza dei due file hosts. Il caricamento iniziale all'avvio resta sincrono.

**Protezione del ritorno automatico:** se il reflector di startup non è disponibile nella lista aggiornata, il gateway non scollega quello corrente, registra un avviso e riavvia l'HangTime per un successivo tentativo. Si evita così la dereferenziazione di un puntatore nullo.

Non sono stati modificati il protocollo M17, la gestione dei DISC, la politica di riconnessione, i DNS, i file hosts o l'intervallo di aggiornamento. Una riconnessione automatica aggiuntiva avrebbe potuto mascherare il difetto originale.

### 4. Compilazione e installazione

```sh
make clean && make -j2
```

Compilazione completa riuscita su Raspberry Pi 3 ARM 32 bit, senza errori o avvisi riportati. Il binario sperimentale `7116d0b` è stato installato su IR3ZZO dopo aver verificato il backup dell'originale. La procedura di ripristino è riportata nella sezione inglese. Nessun altro gateway o MMDVMHost è stato riavviato.

### 5. Collaudo

Il 28 dicembre 2026 alle 09:58:53 CET è stato avviato il servizio sperimentale. Sono stati caricati 186 reflector e il collegamento a M17-ITA A è stato confermato mediante ACKN. Il caricamento iniziale ha richiesto circa 23,4 secondi, nonostante i due errori DNS attesi.

Il collaudo del 28 dicembre 2026 ha dato esito positivo per il difetto originale:

- Collegamento iniziale alle 08:59:17.531 UTC; ultimo reload completato alle 23:05:46.441 UTC (14 ore e 6 minuti di osservazione).
- 14 aggiornamenti asincroni completati su 14, con durata di circa 24–31 secondi.
- Nessun evento DISC o Link failed nei log esaminati; dashboard con login confermato su M17-ITA_A.
- File di log giornaliero di circa 11 KiB.

Il periodo osservato è stato ritenuto sufficiente per il difetto di disconnessione periodica, senza attendere 48 ore. Restano da verificare la risposta ai comandi remoti durante il reload, RX/TX, lista vuota, reflector di startup assente, consumo di risorse, rotazione dei log e arresto durante il reload. La tabella inglese distingue le prove completate da quelle ancora aperte.

### 6. Limitazioni e pubblicazione

Il caricamento iniziale resta bloccante. L'arresto attende il thread DNS e potrebbe superare i 15 secondi configurati in systemd. Una lista parziale ma non vuota può sostituire quella precedente; non vengono conservate automaticamente le singole voci non risolte. Non sono ancora state effettuate prove su Windows o altre architetture.

La modifica relativa al reload periodico è collaudata sul campo e pronta per la pubblicazione. Le verifiche residue e la revisione del codice restano aperte per un'eventuale pull request a G4KLX. Non si tratta di una release ufficiale del progetto originale.

73 de IV3SCP
