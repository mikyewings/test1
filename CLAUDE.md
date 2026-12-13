# CLAUDE.md

Repository di lavoro per un servizio di consulenza sulla normativa AI (AI Act, L. 132/2025, D.Lgs 179/2026, D.Lgs 160/2026) rivolto a piccole aziende. Contiene documenti, non software da compilare.

## Struttura

- `consulenza-normativa-ai/`: il toolkit generico.
  - `strategia/`: piano marketing, sintesi dei riferimenti normativi, prossimi passi.
  - `materiali/`: brochure (`.md` + `.pdf`) e post LinkedIn.
  - `outreach/`: email di contatto per gli studi partner.
  - `modelli/`: i documenti operativi del percorso, numerati da `00` a `08` (vedi `modelli/README.md`).
- `clienti/<Nome>/`: un fascicolo per cliente, copia personalizzata dei modelli. `clienti/Demo/` è l'esempio, con dati fittizi.
- `altri-progetti/`: codice estraneo al toolkit, da non toccare salvo richiesta.

## Modelli

- Dal `00` al `06` ogni modello esiste in Markdown (sorgente) e in Word (`.docx`). Una modifica va fatta su entrambi.
- `07` è il deck di formazione: `.pptx` con i segnaposto, più una scheda `.md` con struttura e link al deck online originale.
- `08` è il questionario web per i dipendenti: solo una scheda `.md` con il link.
- I campi da compilare sono tra `[parentesi quadre]`.
- I riferimenti normativi citati nei modelli devono restare coerenti con `strategia/riferimenti-normativi.md`.

## Preparare un nuovo cliente

1. Copiare `consulenza-normativa-ai/modelli/` (escluso il `README.md`) in `clienti/<Nome>/`.
2. Sostituire i segnaposto con i dati del cliente sia nei `.md` sia nei `.docx` e nel `.pptx`, modificando i file originali per non perdere la formattazione.
3. Compilare solo i dati forniti (anagrafica, referente, contatti, date). Lasciare tra parentesi quadre consulente, formatore, partecipanti e risultati del percorso: non vanno inventati.
4. Aggiungere un `README.md` con la scheda cliente e il calendario, sul modello di `clienti/Demo/README.md`.
5. Se mancano dati, chiederli invece di usare valori di fantasia, a meno che non sia richiesto esplicitamente un esempio.

## Convenzioni di scrittura

- Documenti e risposte in italiano.
- Non usare mai il trattino lungo "—": sostituirlo con la punteggiatura adatta (virgola, due punti, punto, parentesi).
- Essere obiettivi e sinceri: segnalare problemi e dissensi invece di dare sempre ragione.
- I modelli non sono consulenza legale: per i casi dubbi (classificazione del rischio, basi giuridiche privacy) indicare di coinvolgere un legale o il DPO.
