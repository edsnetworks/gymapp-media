# GymAPP — Kit di marketing

Cartella di lavoro della campagna di lancio di **GymAPP**, gestionale per palestra singola.
Offerta commerciale: **pagamento una tantum su preventivo dedicato + hosting concordato preventivamente, installazione inclusa, zero canone.** Il prezzo non è pubblicato nei materiali: si definisce con il cliente interessato. Target: piccole strutture (palestre di quartiere, studi boutique, box, ASD, personal trainer con studio), non grandi centri.

## Contenuto

| Cartella | Contenuto |
|---|---|
| `01-analisi-mercato/` | `confronto-soluzioni-2026.md` — confronto dei listini pubblici dei concorrenti (dic. 2026, con fonti e date), calcolo del costo a 5 anni, posizionamento consigliato. |
| `02-presentazione/` | `GymAPP-presentazione.html` e `GymAPP-presentazione.pdf` — presentazione commerciale in 10 slide (1280×720, pronta da allegare). |
| `03-flyer/` | `flyer-A4.html`/`.pdf` e `flyer-A5.html`/`.pdf` — flyer pronti da stampare e da allegare alle email. |
| `04-outreach/` | `sequenze-contatto.md` — sequenza email a 4 messaggi, messaggio WhatsApp, script telefonico, messaggio LinkedIn, gestione obiezioni, regole di deliverability e nota normativa Italia (consenso preventivo anche in B2B). `facebook-playbook.md` — **canale deciso per Roma**: messaggio pagina personalizzato, gruppi di quartiere, pagina vetrina, template e limiti anti-blocco. `invia-email.mjs` — invio SMTP con personalizzazione, allegato flyer e log; `smtp.env.example` — template credenziali da copiare in `smtp.env` (file locale, mai condividerlo). |
| `05-target/` | `target-list.csv` — 75 target reali (15 regioni) con fonte per riga; 75/75 URL fonte raggiungibili. `target-roma.csv` — **80 target solo Roma** (palestre di quartiere, box, studi boutique, ASD, personal trainer) con telefono dove pubblico; `target-roma-facebook.csv` — **45 attività più piccole SENZA sito web** (controllo incrociato 8/12/2026), escludi catene e "più grandi", pronte per il giro Messenger; `roma-strategia.md` — segmentazione, zone prioritarie e canale Facebook deciso per Roma. Validatori: `.validate-target-list.mjs`, `.validate-roma.mjs`, `.validate-csv.mjs`. |
| `06-relazione-sicurezza/` | `relazione-test-sicurezza.md` + log dei test (`test-typecheck.log`, `test-vitest.log`, `test-build.log`, `test-audit.log`). |

## Dati chiave per il commerciale

- Prezzo: non pubblicato nei materiali; **pagamento una tantum su preventivo dedicato**, installazione, migrazione dati e formazione incluse; **zero canone, zero costo per iscritto**.
- I canoni concorrenti (99–329 €/mese) salgono con la palestra; GymAPP resta un investimento fisso.
- Trasparenza: ricevute interne non fiscali, compensi istruttore teorici, WhatsApp non ufficiale opt-in, prodotto per sede singola.

## Stato

- Test 7 dic. 2026: typecheck OK, 413/413 test Vitest OK, build OK, `npm audit --omit=dev` 0 vulnerabilità.
- I test operativi isolati con PostgreSQL restano da rieseguire in WSL2/Docker prima del deploy (procedura in `AGENTS.md` del repository principale).