# Mazzetta

**La palette di una foto, in pochi clic / Extract a photo's color palette in a few clicks**

Versione / Release **1.0.0** · macOS Apple Silicon (ARM64) · Windows x64 · Italiano / English

> **Stato del repository / Repository status — Distribuzione binaria / Binary distribution**
>
> **IT:** Questo repository ospita documentazione e pacchetti compilati nelle [Releases](../../releases). I link automatici di GitHub «Source code (zip)» e «Source code (tar.gz)» sono snapshot dei file del repository, **non** gli archivi dei sorgenti dell'applicazione. I sorgenti originali non sono pubblicati qui; di conseguenza, non è possibile verificare o riprodurre la compilazione a partire da questo repository. La licenza MIT dichiarata nel manifest e nel file `LICENSE` riguarda il software dell'autore; non implica la disponibilità dei sorgenti in questo repository né concessioni sui dati e componenti di terzi. Gli hash SHA-256 consentono di confrontare i pacchetti con i valori pubblicati; non attestano sicurezza, firma o riproducibilità.
>
> **EN:** This repository hosts documentation and compiled packages in [Releases](../../releases). GitHub's automatic “Source code (zip)” and “Source code (tar.gz)” links are repository snapshots, **not** application source archives. Original source code is not published here; therefore builds cannot be audited or reproduced from this repository. The MIT license declared in the manifest and `LICENSE` applies to the author's software; it does not imply source availability in this repository or grant rights to third-party data or components. SHA-256 hashes enable users to compare packages against the published values; they do not establish security, signing or reproducibility.

## Italiano

Estrai i colori dominanti da un'immagine, campiona singoli pixel e costruisci una palette. Mazzetta confronta i colori campionati con un insieme incorporato di riferimenti cromatici per proporre il riferimento più vicino.

### Funzionalità

- Importa PNG, JPG e WebP, anche tramite trascinamento o incollando uno screenshot.
- Estrazione automatica dei colori dominanti e campionamento manuale sulla foto.
- Schede colore modificabili e rimovibili, con codici cromatici e distanza dal riferimento.
- Copia singolo riferimento o palette completa. Interfaccia in italiano e inglese.

### Download e installazione

Apri la sezione **[Releases](../../releases)** e scegli il pacchetto della versione desiderata.

| Sistema | Pacchetto |
| --- | --- |
| macOS — Apple Silicon (M1 o successivo) | `Mazzetta-macOS.zip` |
| Windows — 64 bit (x64) | `Mazzetta-Windows.zip` |

**macOS:** scarica lo ZIP, estrailo, sposta `Mazzetta.app` in Applicazioni e aprilo. Se macOS mostra un avviso di sicurezza, verifica la provenienza e la firma prima di procedere; non disabilitare le protezioni di sistema. La build ARM64 non è una build nativa per Mac Intel.

**Windows:** scarica lo ZIP ed estrai tutto in una cartella a tua scelta. Apri `Mazzetta.exe` dalla cartella estratta. Mantieni i file e le DLL insieme: non eseguire il singolo EXE dall'archivio. Se SmartScreen segnala il file, verifica provenienza e firma prima di procedere. Non è previsto un installer separato.

Per verificare l'integrità dei download confronta SHA-256 con [SHA256SUMS.txt](SHA256SUMS.txt). Su Windows: `Get-FileHash -Algorithm SHA256 <file.zip>`. Su macOS: `shasum -a 256 <file.zip>`.

### Come si usa

Carica una foto, controlla i colori dominanti e clicca sull'immagine per aggiungere un campione. Seleziona una scheda per sostituirla con un nuovo campione, oppure copia l'intera palette.

### Note importanti

I riferimenti Pantone sono indicativi e dipendono dai valori digitali, dalla foto, dallo schermo e dalla gestione del colore. Non sostituiscono una mazzetta fisica certificata, una verifica di stampa o un riferimento ufficiale. Pantone è un marchio del rispettivo titolare; Mazzetta è un'app indipendente, non affiliata né approvata da Pantone. Il titolare del progetto ha confermato il diritto di redistribuzione del dataset; ciò non implica che parti di terzi siano concesse in licenza MIT.

I pacchetti sono build Electron autonome. Le versioni minime dei sistemi operativi e la firma/notarizzazione non sono state validate in un test di installazione indipendente. Per aggiornare, chiudi l'app, scarica il pacchetto della nuova release ed estrailo in una nuova cartella; su Mac sostituisci l'app solo dopo aver verificato il nuovo pacchetto.

### Licenza e attribuzioni

Il manifest dell'app dichiara MIT per il software dell'autore; i dati e i componenti di terzi mantengono le rispettive condizioni. Questa repository distribuisce i pacchetti compilati; non contiene il progetto sorgente originale.

## English

Extract dominant colors from a photo, sample individual pixels, and build a palette. Mazzetta compares sampled colors with a bundled reference set to suggest the closest match.

### Features

- Import PNG, JPG or WebP by file picker, drag and drop, or pasted screenshot.
- Automatically extract dominant colors and manually sample points on a photo.
- Edit or remove color cards; inspect color codes and distance from the reference.
- Copy individual references or the entire palette. Italian and English UI.

### Download and installation

Open **[Releases](../../releases)** and choose the matching ZIP for your operating system.

| Platform | Package |
| --- | --- |
| macOS — Apple Silicon (M1 or later) | `Mazzetta-macOS.zip` |
| Windows — x64 | `Mazzetta-Windows.zip` |

**macOS:** download and extract the ZIP, move `Mazzetta.app` into Applications, then launch it. If macOS displays a security warning, verify the origin and signature first; do not disable system protections. This ARM64 build is not a native Intel Mac build.

**Windows:** extract the full ZIP into a folder, then launch `Mazzetta.exe` from the extracted location. Keep all accompanying files together. Do not launch the EXE directly inside the ZIP. Investigate any SmartScreen warning and verify provenance and signature before continuing. No separate installer is supplied.

Verify the download using [SHA256SUMS.txt](SHA256SUMS.txt): `Get-FileHash -Algorithm SHA256 <file.zip>` (PowerShell) or `shasum -a 256 <file.zip>` (macOS).

### Quick start

Load a photo, review the dominant colors and click the image to add a sample. Select a card to replace it with a new sample, or copy the whole palette.

### Important notes

Pantone references are approximate and depend on the digital values, image, display and color management. They do not replace certified physical swatches or official print color matching. Pantone is its owner's trademark; Mazzetta is independent and is not affiliated with or endorsed by Pantone. The project owner confirmed dataset redistribution rights; this does not imply that third-party material is MIT-licensed.

These are standalone Electron packages. Minimum OS versions and code signing/notarization have not been independently installation-tested. To update, quit the application, download the new release and extract it to a new folder; on macOS, replace the app only after verifying the new package.

### License and credits

The app manifest declares MIT for the author's software; third-party data and components retain their own terms. This repository distributes compiled packages; the original source project is not included.

## Release integrity / Integrità dei rilasci

**IT:** Verifica tutti i pacchetti scaricati con Python 3 (senza dipendenze esterne): `python tools/verify_release.py --directory PERCORSO_DOWNLOAD`. Il controllo automatico in Actions confronta esclusivamente i digest SHA-256 dichiarati dall'API GitHub con il manifest; i test associati verificano il verificatore, non l'applicazione. Non sostituisce test di installazione, firma o revisione dei sorgenti.

**EN:** Verify all downloaded release packages using Python 3 (no third-party dependencies): `python tools/verify_release.py --directory DOWNLOAD_PATH`. The Actions check compares GitHub-reported SHA-256 digests with the manifest; accompanying tests cover the verifier, not the application. This does not replace installation testing, signing or source review.

---

Un progetto di / A project by **Francesco Pollasto**.
