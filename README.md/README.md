# WERPRINCI Digital — Sito commerciale indipendente (statico, 0 €)

Sito pronto per GitHub + Cloudflare Pages. Nessun account creato, nessun form inviato, nessun termine accettato, nessun pagamento fatto.

## Verifiche ufficiali (8 dicembre 2026, da pagine ufficiali systeme.io)

- **Registrazione** — `https://systeme.io/register`: primo passo = solo indirizzo email, pagina «Create your account now». Nessun nome, password o carta in quel passo (verifica testuale della pagina; i passi successivi non sono stati completati).
- **Piano gratuito** — `https://systeme.io/pricing` (ultimo aggiornamento dichiarato: aprile 2026): $0, non scade, nessuna carta di credito; fino a 2.000 contatti, email illimitate, 3 funnel, 1 blog, 1 sito, 1 dominio personalizzato, 1 corso (500 studenti), 1 campagna email, 1 regola di automazione, 1 programma di affiliazione proprio, 0% commissioni di piattaforma. Piani a pagamento: Startup $17/mese, Webinar $47/mese, Unlimited $97/mese.
- **Affiliazione** — `https://help.systeme.io/article/162-how-the-systeme-io-affiliate-program-works` (aggiornato 20 novembre 2026): 60% lifetime su vendite systeme.io e corsi; l'account gratuito entra automaticamente nel programma e riceve un ID unico nella dashboard affiliati (`systeme.io/dashboard/affiliate-dashboard`); link = `https://systeme.io/?sa=TUO_ID` **senza «www»**; cookie 1 anno; pagamenti PayPal/bonifico il 10 del mese, minimo $30, attesa minima 30 giorni; vietato essere affiliati di sé stessi.
- **Cloudflare Pages (gratuito)** — da documentazione Cloudflare riportata in guide verificate a novembre 2026: richieste statiche illimitate, 500 build/mese, 20.000 file/sito, max 25 MiB/file, 100 domini personalizzati/progetto, indirizzo `*.pages.dev`. Il sito qui è puramente statico (HTML + CSS, nessuna funzione server), quindi resta a $0.

## File

| File | Contenuto |
|---|---|
| `index.html` | Home bilingue (IT/ES), con link alle due guide |
| `it/index.html` | «Systeme.io cos'è» — guida completa in italiano |
| `es/index.html` | «Systeme.io qué es» — guida completa in spagnolo |
| `styles.css` | Unico foglio di stile, nessuna dipendenza esterna |
| `404.html` | Pagina di errore |
| `README.md` | Questo file |

## Cosa NON contiene (di proposito)

- **Nessun link Temu.** Temu è in PAUSA: ChatGPT ha scritto a influencer@temu.com chiedendo autorizzazione per Metricool/IA/pubblicazioni automatiche. Fino alla risposta, nessun link Temu viene pubblicato.
- **ID affiliato reale (8 dicembre 2026):** `sa0288410942a099b707897312cf8e5b32df95a09f` — link `https://systeme.io/?sa=sa0288410942a099b707897312cf8e5b32df95a09f` (senza «www»), già inserito nei 4 pulsanti (2 in `it/index.html`, 2 in `es/index.html`).
- **Link Amazon reali (aggiunti l'8 dicembre 2026).** I 10 link sono quelli generati da Werner con SiteStripe dal suo PC e verificati uno a uno in chat (tag `wernerprinci2-21`); nessun ASIN, prezzo o consegna inventati. Prezzi del 7 dicembre 2026 (Band 11 verificata l'8 dicembre: 44,90 €, consegna sabato 12 dicembre); Instax Mini 12 e LEGO Bonsai 10281 senza prezzo perché non verificato — da ricontrollare il giorno della pubblicazione.
- **Nessun modulo di raccolta email finto.** Non c'è backend: la call-to-action è il link affiliato systeme.io (segnaposto finché non c'è l'ID reale).

## Passi esatti per pubblicare a 0 € (dopo la decisione di Werner)

1. **Werner conferma l'email per systeme.io** (decisione 1, vedi sotto) e completa la registrazione gratuita su `systeme.io/register` — solo lui può accettare i termini e verificare l'account.
2. **ID affiliato reale inserito l'8 dicembre 2026** (vedi sopra).
3. **GitHub (gratuito):** creare un repository pubblico `werprinci-digital`, caricare tutti i file di questa cartella nella radice del repository.
4. **Cloudflare Pages (gratuito):** creare un account Cloudflare gratuito → Pages → «Connect to Git» → scegliere il repository `werprinci-digital` → framework «None» / nessuna build (sito statico) → directory di output: radice `/` → Deploy. Indirizzo iniziale: `https://werprinci-digital.pages.dev`.
5. **Verifica:** aprire `werprinci-digital.pages.dev`, `/it/` e `/es/`; controllare che i pulsanti puntino a `https://systeme.io/?sa=<ID REALE>` senza «www».
6. **Collegare alla pagina Facebook** Werprinci Digital (`https://www.facebook.com/profile.php?id=61597078212210`) e passare il link del sito a ChatGPT per i contenuti/metricool.
7. **Fatto l'8 dicembre 2026:** i 10 link Amazon reali sono già nella sezione «Offerte Amazon» delle pagine IT/ES. Resta da ricontrollare prezzo e consegna il giorno della pubblicazione.

## Decisioni che servono da Werner (niente è stato deciso al suo posto)

1. **Quale email usare per systeme.io?** Opzioni: la sua email abituale `tony081982@hotmail.com` oppure un'altra. Non è stata registrata nessuna email.
2. **Chi completa la registrazione?** La registrazione richiede che Werner accetti i termini e verifichi l'account. Filo può preparare tutto, ma non può registrarsi al suo posto senza la sua conferma esplicita per quel passo.
3. **Nome del progetto Cloudflare/GitHub:** proposto `werprinci-digital` (indirizzo `werprinci-digital.pages.dev`). Confermare o cambiare nome.
4. **Dominio personalizzato:** NO per ora (costa). Il sito usa solo `*.pages.dev`, gratuito. Un dominio si compra solo con autorizzazione esplicita.
5. **Link Amazon:** FATTO l'8 dicembre 2026 — Werner ha generato dal suo PC i link dei 10 prodotti con tag `wernerprinci2-21` e sono già inseriti nelle pagine IT/ES. Nessun link Amazon è stato inventato.

## Stato — aggiornato 8 dicembre 2026, 16:12 CET

- ✅ Sito statico pronto (IT + ES), verifiche ufficiali fatte, disclosure di affiliazione inclusa.
- ✅ Pagina Facebook Werprinci Digital verificata via Facebook CLI: https://www.facebook.com/profile.php?id=61597078212210, categoria Shopping e vendita, bio corretta, Werner amministratore, 0 post pubblicati alle 16:12 (ChatGPT ha preparato 20 post IT/ES fino al 24 dicembre, ancora da pubblicare).
- ✅ Amazon: i 10 link reali sono nelle pagine IT/ES (8 dicembre 2026). Da ricontrollare prezzo e consegna il giorno della pubblicazione; Instax Mini 12 e LEGO Bonsai 10281 ancora senza prezzo verificato.
- ⏳ Amazon — canale da autorizzare: aggiungere l'URL della pagina Facebook (e poi l'URL del sito desplegado) in Associates Central → Account Settings → Edit your website list, solo da PC di Werner (il browser cloud di Filo è bloccato da amazon.it). Vedi PAGINA-COMERCIAL-METRICOOL.md per i passi esatti e l'avvertenza sulla revisione dopo 3 vendite.
- ⏳ Metricool: connessione pronta per ChatGPT (accesso diretto, plan gratis: 1 Brand, 20 post/mese — esattamente i 20 post preparati). Filo non riprova il login (fallito 2 volte con "Credentials error").
- ⏳ In attesa: email systeme.io di Werner → registrazione → ID affiliato reale → sostituzione segnaposto → deploy GitHub/Cloudflare.
- ⏸️ Temu in pausa fino alla risposta di influencer@temu.com (nessun link Temu in questo sito).
