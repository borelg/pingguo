# Pingguo 苹果 — interprete vocale (PWA)

> **Aggiornamento 17/12 — strategia "online prima"**
> - **Modalità principale:** PWA che usa Qwen tramite Alibaba Cloud Model Studio (endpoint Singapore), con la chiave API inserita dall'utente e salvata solo sul telefono.
>   - Candidato 1: `qwen3-livetranslate-flash` (audio → testo + voce tradotti, un solo passaggio).
>   - Candidato 2: `qwen3-omni-flash` (multimodale, con istruzioni da interprete).
>   - Da verificare: CORS dal browser, supporto dell'italiano, tempi di risposta.
> - **Riserva senza rete:** app Traduci di Apple (cinese scaricato) su iPhone, RTranslator su Pixel.
> - **Modalità offline nel browser** (piano originale qui sotto): seconda priorità, solo se avanza tempo; realistica soprattutto sul Pixel.
> - Test immediato: `probe-qwen.html`.

---

## Obiettivo
Una PWA ospitata su GitHub Pages che, dopo il primo caricamento a casa, funziona **in modalità aereo** su:
- **Pixel 9a** (Chrome, 8 GB RAM) → dispositivo principale
- **iPhone 13** (Safari, iOS 26, 4 GB RAM) → dispositivo secondario, con modelli più leggeri

Uso: conversazione faccia a faccia **italiano/inglese ↔ cinese mandarino**.

---

## 1. Esperienza d'uso

```
┌──────────────────────────────┐
│  Pronto offline ✓      ⚙︎     │
│                              │
│  [storico conversazione]     │
│   他: 你有多高？              │
│       How tall are you?      │  ← grande
│   io: Sono alto 1,80         │
│       我身高一米八。 🔊 ⛶     │  ← grande
│                              │
│ ┌────────────┐┌────────────┐ │
│ │ 🇨🇳 他说话  ││ 🇮🇹 Parlo io │ │
│ └────────────┘└────────────┘ │
└──────────────────────────────┘
```

- **Due pulsanti fissi**: la direzione la decide il pulsante, non il modello → niente errori di riconoscimento lingua (il problema visto con Edge Gallery).
- **Tocca per iniziare, tocca per fermare** (max ~30 s): nessun taglio alle pause.
- Se parla lui: trascrizione cinese piccola + traduzione grande.
- Se parli tu: tua frase trascritta (per controllo) + cinese grande, con:
  - 🔊 lettura ad alta voce (voce cinese di sistema, offline)
  - ⛶ schermo intero per mostrarlo alla persona
- Impostazioni: lingua "io" (IT o EN), lingua di arrivo dal cinese (EN o IT), scelta modelli, pulsante "Scarica tutto per l'offline".

---

## 2. Architettura

```mermaid
flowchart LR
  MIC[Microfono<br/>MediaRecorder] --> ASR[Worker ASR<br/>Whisper<br/>lingua forzata]
  ASR -->|zh| CC[opencc-js<br/>tradiz.→sempl.]
  CC --> MT
  ASR -->|it / en| MT[Worker traduzione<br/>LLM piccolo]
  MT --> UI[UI: testo grande<br/>+ storico]
  UI --> TTS[speechSynthesis<br/>voce zh-CN offline]
  SW[Service worker<br/>Cache API + storage.persist] -.-> ASR
  SW -.-> MT
  SW -.-> UI
```

| Funzione | Pixel 9a | iPhone 13 | Libreria |
|---|---|---|---|
| Riconoscimento vocale | Whisper **small** (WebGPU) | Whisper **base** (WebGPU, fallback WASM) | transformers.js |
| Traduzione | **Hy-MT1.5-1.8B** q4 oppure **Qwen3-1.7B** q4 | Qwen3-0.6B q4, oppure opus-mt zh↔en (fallback) | WebLLM / wllama / transformers.js |
| Cinese tradizionale → semplificato | opencc-js | opencc-js | — |
| Lettura ad alta voce | speechSynthesis (Google TTS, voce cinese scaricata) | speechSynthesis (voce cinese iOS) | API del browser |
| Offline | service worker + Cache API + `navigator.storage.persist()` | idem, **solo da app installata in Home** | — |

Note tecniche:
- Ogni modello gira in un **Web Worker** separato: l'interfaccia resta reattiva.
- Whisper viene chiamato con `language: 'zh'` / `'it'` / `'en'` secondo il pulsante: niente rilevamento automatico.
- Whisper a volte restituisce caratteri tradizionali → conversione con opencc-js.
- Prompt di traduzione fissi per direzione:
  - Hy-MT: `Translate the following segment into Chinese, without additional explanation.\n\n{testo}` (template ufficiale)
  - Qwen3: system "Sei un traduttore…", thinking disattivato (`/no_think`), temperatura 0–0,2.
- **Modelli scaricati da Hugging Face** al primo avvio (CDN con CORS), non da GitHub Pages (limite 100 MB per file).
- Librerie JS copiate nel repo (`vendor/`), nessun passaggio di build: deploy diretto su GitHub Pages come Bilancino.
- Opzione da verificare nella Fase 0: **riconoscimento vocale nativo** del browser (Web Speech API con `processLocally: true`), che su Chrome potrebbe essere più veloce e preciso di Whisper.

---

## 3. Rischi e contromisure

| Rischio | Impatto | Contromisura |
|---|---|---|
| iPhone 13 ha solo 4 GB: Safari chiude la pagina se si usa troppa memoria | Alto (iPhone) | Modelli piccoli, caricamento sequenziale, fallback opus-mt (~100 MB) |
| WebGPU assente o instabile su iPhone 13 | Medio | Serve iOS 26; altrimenti backend WASM (più lento) |
| Qualità Whisper sul cinese parlato reale | Medio | Whisper small su Pixel; test con audio reale; alternativa Web Speech locale |
| Su iOS la cache di Safari e quella dell'app in Home sono separate | Alto se ignorato | Scaricare i modelli **dall'app già installata in Home**, non da Safari |
| Lentezza nel browser rispetto a un'app nativa | Medio | Obiettivo ≤ 5 s per frase; misurare nella Fase 0 |
| Tempo: partenza domenica 20 | Alto | Prototipo oggi, test ven–sab, piani di riserva pronti |

---

## 4. Fasi di lavoro

### Fase 0 — Prova di fattibilità (gio 17, ~2 h)
Pagina `probe.html` che, su ciascun telefono:
1. rileva WebGPU, memoria, quota di archiviazione, Web Speech locale;
2. scarica Whisper + modello di traduzione;
3. trascrive e traduce 3 audio di prova (cinese, italiano, inglese) e mostra i tempi.

**Criteri per andare avanti** (Pixel): nessun crash, ASR ≤ 3 s per 10 s di audio, traduzione ≤ 3 s per frase, traduzione corretta su "你有多高？".
Qui si sceglie il modello di traduzione (Hy-MT1.5 vs Qwen3) e la configurazione iPhone.

### Fase 1 — MVP (gio 17 – ven 18)
- UI con due pulsanti, registrazione, storico
- Worker ASR + worker traduzione
- Lettura ad alta voce e modalità schermo intero
- Impostazioni lingua

### Fase 2 — Offline e installazione (ven 18)
- `manifest.webmanifest`, icone, service worker
- Pulsante "Scarica tutto per l'offline" con barra di avanzamento e indicatore "Pronto offline ✓"
- `navigator.storage.persist()` e controllo spazio con `navigator.storage.estimate()`

### Fase 3 — Test sul campo (ven 18 – sab 19)
- Modalità aereo su entrambi i telefoni
- 20 frasi tipo (ristorante, taxi, hotel, bambino, indicazioni) + audio reale da video cinesi
- Correzione prompt e scelta finale modelli

### Fase 4 — Prima della partenza (sab 19)
- Installare l'app in Home su Pixel e iPhone, scaricare i modelli col wi-fi di casa
- Verifica finale in modalità aereo, dopo aver chiuso e riaperto l'app
- Scaricare la voce cinese per la sintesi vocale (Android: Google TTS; iOS: Impostazioni → Accessibilità → Contenuto letto)
- **Riserve**: RTranslator sul Pixel; app Traduci di Apple con cinese scaricato sull'iPhone

---

## 5. Struttura del repo

```
pingguo/
├── index.html
├── app.js
├── styles.css
├── manifest.webmanifest
├── sw.js
├── icons/
├── workers/
│   ├── asr.worker.js
│   └── mt.worker.js
├── vendor/          # transformers.js, web-llm/wllama, opencc-js
├── probe.html       # Fase 0
├── PIANO.md
└── README.md
```

---

## 6. Decisioni aperte
- [ ] Versione iOS dell'iPhone 13 (serve iOS 26 per WebGPU)
- [ ] Nome del repo GitHub (proposta: `borelg/pingguo`)
- [ ] Modello di traduzione: deciso dopo la Fase 0
