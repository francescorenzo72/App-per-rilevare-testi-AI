# Come caricare l'app su Aruba - Guida semplice

## Cosa hai ricevuto

Un **unico file HTML** (`analizzatore-testi.html`) che contiene TUTTO:
- Interfaccia
- Logica di analisi
- Stili grafici
- Non richiede backend Python o Node.js

---

## PASSO 1: Scarica il file

Scarica il file: **`analizzatore-testi.html`**

---

## PASSO 2: Accedi al tuo spazio web Aruba

### Opzione A: Via File Manager (pannello Aruba)

1. Accedi al pannello di controllo Aruba
2. Vai a **File Manager** o **Gestione file**
3. Naviga fino alla cartella **public_html** (la cartella web principale)
4. Questa è la cartella dove vanno i file del sito

### Opzione B: Via FTP (se preferisci)

1. Apri un client FTP (es. FileZilla, WinSCP)
2. Connettiti con i dati FTP di Aruba
3. Naviga fino a **public_html**

---

## PASSO 3: Carica il file

### Se usi File Manager:

1. Clicca il bottone **Carica file** (upload)
2. Seleziona il file `analizzatore-testi.html`
3. Clicca **Carica** o **Upload**
4. Aspetta che il file sia caricato

### Se usi FTP:

1. Trascina il file `analizzatore-testi.html` nella cartella **public_html**
2. Aspetta il completamento dell'upload

---

## PASSO 4: Prova l'app

Apri il browser e vai a:

```
https://tuodominio.it/analizzatore-testi.html
```

(Sostituisci `tuodominio.it` con il tuo vero dominio Aruba)

Se vedi l'app con il logo e i campi da compilare, **è funzionante!** ✅

---

## Come usarla

1. **Configura il contesto**: Classe, istituto, materia
2. **Clicca Continua**
3. **Incolla il testo** dello studente (o carica un TXT)
4. **Clicca Analizza**
5. **Leggi il report** con percentuale, segnali e domande

---

## Domande frequenti

### D: Perché non vedo l'app dopo l'upload?

R: Aspetta 5-10 minuti, a volte Aruba ha cache. Ricarica il browser (Ctrl+F5 o Cmd+Shift+R).

### D: Posso rinominare il file?

R: Sì! Se vuoi puoi chiamarlo `ai-detector.html` o `analisi.html`. Cambia il nome nel browser di conseguenza.

### D: Posso condividerlo con i colleghi?

R: Sì! Condividi loro il link: `https://tuodominio.it/analizzatore-testi.html`

### D: Funziona senza connessione internet?

R: No, serve internet. Ma una volta aperto in browser, se la connessione si interrompe per poco non è un problema.

### D: Posso modificare il file?

R: Sì, è un file di testo. Aprilo con un editor di testo, modifica quello che vuoi e ricaricare su Aruba.

### D: Cosa succede ai dati analizzati?

R: Niente! Non vengono salvati da nessuna parte. È tutto locale nel browser dello studente/insegnante.

---

## Personalizzazioni (opzionali)

Se vuoi modificare il file `analizzatore-testi.html`:

### Cambiare il titolo della pagina

Apri il file con un editor di testo, cerca:
```html
<title>Analizzatore di testi AI</title>
```

E cambialo in:
```html
<title>Rilevatore AI - ITESomething</title>
```

### Aggiungere il logo della scuola

Nel file, dopo `<h1>Analizzatore di testi</h1>` puoi aggiungere:
```html
<img src="logo-scuola.jpg" style="width: 100px; margin-bottom: 1rem;">
```

E caricare anche il file `logo-scuola.jpg` su Aruba.

---

## Supporto Aruba

Se hai problemi con l'upload:
- Chiama il supporto Aruba: 199 007 007 (da numero Aruba) o +39 06 999 99 007
- Scrivi via chat nell'interfaccia Aruba
- Verifica che lo spazio sia sufficiente (di solito non è un problema)

---

## FINE!

L'app è online. I tuoi colleghi possono usarla senza installare nulla. ✅

Condividi loro il link e via!

---

**Durata setup: 5 minuti**
**Costo: 0 (usi lo spazio Aruba che hai già)**
**Difficoltà: Bassissima (solo upload)**
