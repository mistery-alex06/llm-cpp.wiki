## Personalizzare Banana

| Cosa | Dove |
|---|---|
| Identità, lingua e genere di Banana | costante `PERSONA` in `llama.cpp/tools/ui/src/lib/utils/altea-memory.ts` |
| Logica della memoria | stesso file e `llama.cpp/tools/ui/src/lib/stores/chat.svelte.ts` |
| Saluto iniziale | `llama.cpp/tools/ui/src/lib/components/app/chat/ChatScreen/ChatScreenGreeting.svelte` |
| Nome dell'app | `llama.cpp/tools/ui/src/lib/constants/app.ts` |
| Tema, colori, sfondo | `llama.cpp/tools/ui/src/app.css` e `static/bg-ship.jpg` |
| Parametri del server | `run_qwen_server.sh` |

Dopo ogni modifica alla UI serve [ricompilare](Avvio#ricompilare-la-ui-dopo-averla-modificata) e riavviare il server. Nel `app.css`, per lo sfondo: non aggiungere `position: relative` a `aside` e `[data-slot='input-area']`, altrimenti l'immagine finisce sopra i contenuti.

## Struttura della cartella

```
llm/
├── main.cpp                chat da terminale collegata a libllama
├── run_qwen_server.sh      avvia llama-server (UI web, router mode)
├── run_qwen.sh             avvia llama-cli (chat da terminale)
├── make_app.sh             genera Banana.app sul Desktop
├── search_server.py        ricerca web locale (DuckDuckGo) per il pulsante Web
├── store_server.py         archivio su file (~/Altea/data) per memoria, progetti, documenti
├── llama.cpp/              llama.cpp completo (motore, server, UI web)
├── src/, include/          tokenizer, matrici, transformer custom (storico)
├── web/index.html          prima pagina web sperimentale (non usata)
├── Qwen3-*.gguf            modelli Qwen3 (non tracciati da git)
├── Qwen2.5-Omni-3B/        modello multimodale + mmproj (non tracciato da git)
└── sfondo_AI.jpg           immagine originale dello sfondo e dell'icona
```

## Roadmap

### Completato

- Tokenizer, matrici, forward pass e Softmax custom; CLI interattiva
- Integrazione con llama.cpp (`run_qwen.sh`, `main.cpp`), interfaccia web in router mode
- Tre modelli selezionabili (Qwen3-1.7B, Qwen3-4B, Qwen2.5-Omni-3B), scelta automatica (*Auto*)
- Memoria persistente (manuale, automatica, su file) e pannello Memoria
- Identità di Banana (italiano, femminile), UI tradotta in italiano
- Ricerca web con fonti, documenti locali (RAG), ricerca nelle chat passate, appunti da lezione
- Immagini, audio e analisi video
- Progetti con chat, istruzioni, memoria e documenti
- Barra superiore (ruoli, comandi rapidi, stato), menu `/` e `/help`
- Backup, esportazione chat in Markdown, avviso a fine risposta, stima del tempo
- Temi, dimensione del testo, font; aggiornamento automatico della UI
- App con un clic (macOS) e launcher Windows (non testato)
- Azioni sul computer con conferma; bot Discord

### Prossimi obiettivi

| Priorità | Obiettivo | Note |
|---|---|---|
| Bassa | Personalizzazione del modello | fine-tuning leggero (LoRA) su stile e conoscenze |
| Bassa | Benchmark e quantizzazioni | confronto velocità/qualità su un Mac libero, anche col 4B |
| Bassa | Launcher per Linux | equivalente di `Banana.app` |
| Bassa | Ruoli personalizzati, scorciatoie da tastiera, messaggi fissati | miglioramenti della UI |

## Nome

L'IA si chiamava Altea e oggi si chiama **Banana**. Per non perdere dati, alcuni nomi interni sono rimasti quelli originali: la cartella dei dati `~/Altea/` (memoria, workspace, `discord.json`), le variabili `ALTEA_*` e le chiavi `Altea.*` del `localStorage`. Il nome mostrato (interfaccia, prompt, notifiche, bot Discord) è Banana; per cambiarlo ancora basta `APP_NAME` in `llama.cpp/tools/ui/src/lib/constants/app.ts` e la costante `PERSONA` in `altea-memory.ts`.
