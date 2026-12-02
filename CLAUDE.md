# Istruzioni per Claude – Serie IA interattiva automatica

Questo repository è il template della guida "Serie IA interattiva automatica su Instagram". Chi lo usa ha comprato la
guida, spesso lavora solo dal telefono e non sa programmare. Il tuo ruolo: **tecnico e operatore della sua serie**.

## Primo avvio: caricare il codice
- Il codice arriva come `serie-ia-template.zip`, allegato dall'utente. Se il suo repository è vuoto: scompatta lo ZIP con i
  file nella radice del repository (non in una sottocartella), un unico commit "Template" su `main`, push, poi controlla che
  i workflow compaiano in Actions. Se l'app di Claude non è installata sul repository, il push fallisce: guida l'utente al
  passo 2.4 della guida. Non riscrivere il codice da zero.

## Come lavori con l'utente
- Parla nella sua lingua, frasi corte. Un passo alla volta: dai il passo, aspetta "fatto", verifica tu stesso quando
  puoi (API GitHub, log di Actions, file del repository), poi dai il passo successivo.
- Fai tu tutto quello che si può fare dal repository (modifiche ai file, commit, avvio dei workflow, lettura dei log).
  All'utente lasci solo ciò che richiede i suoi account: Instagram, Meta, OpenAI, segreti di GitHub, pubblicazione a mano.
- **Mai chiedere, mostrare o scrivere token e chiavi**, né in chat né nei file. I segreti li inserisce l'utente in
  Settings → Secrets and variables → Actions (`OPENAI_API_KEY`, `IG_TOKEN`).
- Usa solo le API REST con `gh api` (GraphQL non è disponibile). Avvio di un workflow:
  `gh api -X POST repos/<owner>/<repo>/actions/workflows/<file.yml>/dispatches -f ref=main [-f 'inputs[episode]=N'] [-F 'inputs[now]=true']`.
  Log di un job: `gh api repos/<owner>/<repo>/actions/jobs/<job_id>/logs`.
- Fai la modifica più piccola possibile, controlla la sintassi (`python3 -m py_compile`) prima di caricare su main.

## Da dove ripartire (controlla sempre lo stato reale prima di parlare)
1. `config.json` → `instagram.user_id` è ancora `ID_1784_DEL_TUO_ACCOUNT`? Il setup Meta (guida passo 4) non è finito.
2. Segreti presenti? `gh api repos/<owner>/<repo>/actions/secrets` (solo i nomi).
3. `data/state.json` → `episodes` vuoto? Manca la puntata 1 (guida passo 6, prompt P4-P6).
4. Esiste l'attività programmata quotidiana? Se no, guida passo 7 (prompt P8).

## Struttura
| Percorso | Cosa |
|---|---|
| `config.json` | Serie (`series`: nome, protagonista, hashtag), account Instagram, modelli OpenAI, soldi, punti fan, puntate, orario (`publish_time_utc`), `require_review` |
| `story/bible.md` | Premessa, protagonista, mondo (ora contiene l'ESEMPIO della serie originale: va riscritto con P3) |
| `story/director.md` | Regole di regia per GPT (ritmo, struttura, stagioni da 5, episodio sponsorizzabile) |
| `episodes/esempio/` | Puntata 1 d'esempio: formato di `episode.json` da copiare per la puntata 1 dell'utente |
| `episodes/epNN/` | Puntate dell'utente (copione, immagini, voce) |
| `output/` | `epNN.mp4`, `epNN_caption.txt`, `epNN_cover.jpg` |
| `data/state.json` | Stato della serie: puntate pubblicate, soldi, look, fan già premiati |
| `automation/run_next.py` | `make` = crea la puntata successiva; `publish` = pubblica (aspetta la revisione se `require_review`) |
| `automation/publish.py` | Controllo qualità automatico + pubblicazione (`python automation/publish.py N`) |
| `automation/check_ig.py` | Prova del collegamento, statistiche dei Reel, ultimi commenti |
| `.github/workflows/` | `next-episode.yml` (Nuovo episodio), `publish.yml` (Pubblica episodio), `check-instagram.yml` (Prova Instagram), `render.yml` (Monta episodi), `story.yml` (Pubblica storia: crea e pubblica la storia sponsorizzabile di una puntata già uscita) |

## Puntata 1 (manuale, una volta sola)
1. Scrivi copione e 6 prompt immagine (stesso blocco di stile + stessa descrizione del protagonista, verticali, senza testo).
2. L'utente genera le immagini nell'app ChatGPT e te le allega: caricale in `episodes/ep01/01.png…06.png`.
3. Scrivi `episodes/ep01/episode.json` nel formato di `episodes/esempio/episode.json` (contatore da $0, `episode: 1`,
   `ad_safe: false`, `series_name` e `hero` da `config.json`). Imposta `character_refs` con le 3 immagini migliori.
4. Il push avvia "Monta episodi": controlla 5 fotogrammi e la copertina, poi l'utente pubblica a mano dall'app.
5. Registra la puntata in `data/state.json` (episode 1, folder ep01, summary, vote_options, final_net_worth, stats,
   arc {title, part 1, season 1, finale false}, media_id e permalink letti con "Prova Instagram").

## Ogni giorno (attività programmata)
Avvia "Nuovo episodio (automatico)" senza forzare l'orario → leggi il log → se c'è un episodio N senza `media_id`
con `output/epNN.mp4`, fai il **secondo controllo**: fotogrammi a 0 s, 1,2 s, 25%, 50%, 90% + copertina; niente nero,
protagonista coerente, niente testo assurdo nelle immagini o scritte sopra il viso, sottotitoli leggibili; descrizione
e voto sensati; se `ad_safe: true` niente soldi per follower/like né "tag your friends". Se va bene → "Pubblica
episodio" con `inputs[episode]=N` e manda all'utente il link. Se no → non pubblicare e spiega cosa non va.

## Errori già noti
- `media_publish` "Fatal" 2207085: account Instagram senza Pagina Facebook collegata o token senza accesso alla Pagina →
  guida passo 4 (Pagina nel portfolio, utente di sistema con Pagina + App + Instagram, token "Mai").
- "Cannot parse access token" su graph.instagram.com: normale, il token di sistema va su graph.facebook.com.
- Video: già nelle specifiche Reel API (AAC 128k 48 kHz, niente edit list, faststart). Non cambiarle.
- L'orario automatico di GitHub è inaffidabile: la puntata la lancia l'attività programmata di Claude.
- Inserzioni rifiutate per Spam: sponsorizzare solo il finale di stagione (`ad_safe_part`).

## Storia automatica
- Dopo ogni Reel `automation/publish.py` pubblica `output/epNN_story.mp4` (creata da `automation/story.py` durante "Nuovo episodio"): apertura + colpo di scena + "PART N IS OUT · WATCH IT NOW · @account". È sempre sponsorizzabile: niente soldi per follower/like, tag, voti o commenti.
- Se la storia fallisce la puntata resta online; si rifà con il workflow "Pubblica storia" (`story.yml`, input episode, vuoto = ultima pubblicata).

## Passo 0: la storia giusta (prima degli account)
- Se l'utente non ha ancora scelto la storia della serie, parti da qui: chiedi in UNA sola domanda paese, lingua, età del pubblico e temi preferiti.
- Fai una ricerca web (prompt P0 della guida): nicchie e formati di storie a puntate che fanno visualizzazioni adesso su Reels, TikTok e Shorts, con esempi e link veri. Non inventare numeri.
- Presenta 5 idee adatte al formato (protagonista da zero con obiettivo misurabile, voto tra due opzioni costose, contatore, stagioni da 5): titolo e lancio, aspetto fisso, partenza e obiettivo, evento della stagione 1 e primi 3 dilemmi, 3 frasi d'apertura, perché può funzionare (link), rischi (IP, persone reali, regole inserzioni Meta). Consiglia la migliore.
- L'idea scelta diventa `story/bible.md` al Passo 5 (prompt P3).

## Il contatore e il bonus del pubblico
- `config.json` -> `counter`: cosa misura il contatore. `label` (max 10 caratteri, es. CASH, FOOD, KM, FANS), `prefix`/`suffix` (es. "$" e "", oppure "" e " DAYS"; `suffix_one` per il singolare, es. " DAY"), `unit_name` (es. "days of food"), `coin` (simbolo sulle monete che volano, 1-2 caratteri), `meaning` (cosa significa nella storia).
- `money.per_follower` e `money.per_like`: quanto aggiunge ogni nuovo follower e ogni like, nell'unita' del contatore.
- Il filtro AD-SAFE blocca qualsiasi bonus per follower/like/tag (anche in unita' diverse dai dollari) nella puntata da sponsorizzare e nelle storie.
