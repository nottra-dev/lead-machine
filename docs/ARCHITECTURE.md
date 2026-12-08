# Architettura di Lead Machine

CRM local-first per freelance e piccole agenzie: trova attività su
OpenStreetMap, le valuta, verifica i contatti e prepara il primo contatto.

## Stack

- **Next.js 16** (App Router) + TypeScript + Tailwind CSS + shadcn/ui
- **Prisma** con **SQLite** in locale (`prisma/dev.db`, un solo file)
- **Cloudflare Workers + D1** per il deploy pubblico (adapter OpenNext,
  `wrangler.jsonc`, migrazioni in `migrations/`)
- **Overpass / OpenStreetMap** e **Nominatim** per ricerca e geocoding, senza
  chiavi; **Geoapify** opzionale come seconda fonte

## Struttura

```text
src/app/            pagine e route handler (dashboard, crm, attivita, calendario,
                    cold-call, email, demo, guida, impostazioni, health, api/v1)
src/components/     UI (tabelle, mappe Leaflet, pannelli, form)
src/lib/            logica: ai, ai-finder, geoapify, geocode, contact-extract,
                    csv, followups, cold-call, demo-site, i18n, auth, health
prisma/             schema, seed TypeScript e seed SQL
migrations/         migrazioni D1 per il deploy su Cloudflare
scripts/            test, smoke, screenshot, demo video, backup/restore D1, QA
docs/               API, testing, chiavi, Cloudflare, lancio
```

## Flusso: dalla ricerca al contatto

```text
Città + categoria + raggio
        │
        ▼
Geocoding (Nominatim, nessuna chiave)
        │
        ▼
Overpass API (con mirror di riserva)  ──►  Geoapify (opzionale)
        │
        ▼
Deduplicazione a 3 livelli (OSM id → nome+città → fuzzy)
        │
        ▼
Punteggio 0–100 basato su dati reali (sito assente/rotto, social, recensioni,
telefono, email)
        │
        ▼
Verifica dei campi (telefono, email, sito, indirizzo, social) con verdetto,
fonte e spiegazione salvati per lead
        │
        ▼
CRM: stato, tag, promemoria, messaggi, export CSV
```

Nessun dato viene inventato: se manca un'area configurata la ricerca risponde
`400` con un messaggio esplicito, e i campi non verificabili restano
`da_verificare` invece di essere dati per buoni.

## Dati

In locale il database è un file SQLite: si copia, si sposta e si cancella senza
servizi esterni. Nel deploy su Cloudflare il database è **D1**, con le stesse
tabelle create dalle migrazioni; `scripts/backup-d1.mjs` e
`scripts/restore-d1-backup.mjs` esportano e ripristinano i dati.

L'autenticazione è una password d'accesso (`APP_PASSWORD`) con cookie firmato:
non ci sono account utente né dati personali di terzi oltre ai contatti che
l'utente inserisce.

## Superficie API

`/api/v1/*` è l'API pubblica per progetti esterni, documentata in
[`docs/API.md`](../API.md). Le route interne (`/api/leads`, `/api/crm`, …)
servono l'interfaccia. Le rotte protette rispondono `401` senza sessione.

## Scelte e compromessi

| Scelta | Perché | Alternativa scartata |
|---|---|---|
| SQLite locale | Zero configurazione, dati portabili, funziona offline | Postgres: un servizio da mantenere per un utente solo |
| OpenStreetMap + Nominatim | Dati aperti, nessuna chiave, nessun costo per richiesta | Google Places: a pagamento e con vincoli d'uso |
| Verifica con fonte e spiegazione | Si sa *perché* un telefono è `da_verificare` | Un booleano "valido": non dice nulla |
| Cloudflare Workers + D1 | Deploy pubblico gratuito senza server da gestire | VPS: costo e manutenzione |
| Nessuna città predefinita | Il progetto non è cucito su una sola città | Default hardcoded: inutile per chiunque altro |

## Debito tecnico noto

- Il deploy su Cloudflare ha limiti propri (dimensione del Worker, D1): le
  differenze rispetto al locale sono in `docs/CLOUDFLARE-FREE.md`.
- Le verifiche di sito e social dipendono dalla rete: un sito lento può risultare
  `non_raggiungibile` anche se esiste.
- Gli screenshot e il video demo richiedono Playwright, ffmpeg e ffprobe
  installati a mano.
