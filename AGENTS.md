# LIFE 365 (ex LIFE OS online)

Istruzioni per l’assistente di programmazione. Rispondi sempre in italiano. Prima di modificare: fai una copia della cartella.
Dopo ogni modifica: prova che l’app si apra e funzioni da PC e da iPhone (versione web). Mai chiavi, password o dati personali nei commit.
Tutto deve restare gratuito: nessuna soluzione che richieda una carta o un piano a pagamento. Non cancellare file o servizi senza chiedere: spostali in `_da_eliminare/`.

## 1. A cosa serve
Gestionale di casa e vita: finanze, documenti, scadenze, salute, veicoli.
Ogni utente ha il proprio account e vede solo i propri dati.
Online su Vercel, dati su Supabase.

## 2. Struttura
- src/app – pagine
- src/lib – dati e logica (lib/ai/gemini.ts = modelli)
- supabase/ – schema SQL
- tests/ – prove
- vercel.json – deve mantenere "framework": "nextjs"

## 3. Avvio e pubblicazione
```
npm install
Locale:      npm run dev   (http://127.0.0.1:3000)
Controlli:   npm run typecheck && npm test
Pubblicare:  npx vercel deploy --prod
```

## 4. Dati e backup
Supabase (progetto "dog-app", condiviso): tabelle life365_archivio e life365_backup, archivio file life365-allegati. Backup: nell’app Impostazioni > esporta archivio.

## 5. Variabili d’ambiente e chiavi (solo i nomi)
- NEXT_PUBLIC_SUPABASE_URL
- NEXT_PUBLIC_SUPABASE_ANON_KEY (variabili Vercel)

## 6. Cosa NON va toccato
- Non pubblicare mai i dati di C:\LIFE-OS
- .vercelignore: le voci devono iniziare con / (es. /data)
- Non togliere gli indirizzi delle altre app dalla lista dei redirect di Supabase

## 7. Problemi più probabili
1. **Quota Gemini esaurita (errore 429)** – Si ricarica da sola ogni giorno (verso le 9 italiane). Controlla su aistudio.google.com/usage. Non attivare la fatturazione. La stessa chiave è usata da più app: conviene una chiave diversa per progetto.
2. **Deploy o avvio fallito** – Deploy fallito: npx vercel deploy --prod mostra l’errore. Prima verifica npm run build. Per tornare indietro: vercel.com > progetto > Deployments > versione precedente > Promote/Rollback.
3. **PC e iPhone non si sincronizzano** – Chiudi del tutto l’app sul telefono e riaprila; controlla di essere entrato con lo stesso account; in Safari: Impostazioni > Safari > Avanzate > Dati dei siti, cancella solo questo sito.
4. **Servizio gratuito in sospensione** – Supabase va in pausa dopo 7 giorni senza uso (pannello > Restore). Neon si risveglia da solo. GitHub spegne i lavori programmati dopo 60 giorni di inattività sui repository pubblici (Actions > Enable).
5. **Chiave scaduta, revocata o non valida** – Crea una nuova chiave su aistudio.google.com/apikey, mettila dove indicato nella sezione 5, riprova, poi elimina la vecchia.

## 8. Aggiornare il modello Gemini
Dove sono scritti i modelli:
- src/lib/ai/gemini.ts: MODELLI

Come aggiornare:
1. Pagina ufficiale delle dismissioni: https://ai.google.dev/gemini-api/docs/deprecations
2. Pagina dei modelli gratuiti: https://ai.google.dev/gemini-api/docs/pricing (colonna Free Tier)
3. Elenco dei modelli disponibili per la tua chiave (PowerShell):
   (Invoke-RestMethod "https://generativelanguage.googleapis.com/v1beta/models?pageSize=200" -Headers @{"x-goog-api-key"=$env:GEMINI_API_KEY}).models.name
4. Preferisci gli alias gemini-flash-latest e gemini-flash-lite-latest come riserva: seguono da soli le novità.
5. Voce (a dicembre 2026): gemini-3.8-flash-lite-tts e gemini-3.8-flash-tts; con due voci ogni battuta va in una "part" con speechMetadata.speaker.
6. Dopo la modifica: avvia i test, prova l’app, pubblica.

## Note tecniche precedenti
<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
