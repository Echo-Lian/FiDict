# FiDict — AI Research Report

> Research date: 2026-06-13
> Project: Finnish Dictionary Desktop Application
> Features target: (1) Word/phrase comprehensive dictionary, (2) Translation (Google Translate-like)
> Scope: Architecture, data sources, free/fast options, LLM feasibility

---

## 1. Architecture Recommendation

Since FiDict is a desktop app that runs in the background and activates via global hotkeys, a **system-tray desktop application** is the right pattern.

### Two Viable Tech Stacks

| Approach | Size | Performance | Ecosystem | Notes |
|---|---|---|---|---|
| **Tauri** (Rust + web frontend) | ~5 MB | Excellent | Growing fast | Best for lightweight native apps |
| **Electron** (Node.js frontend) | ~100+ MB | Heavier | Huge & mature | Easier prototyping, more packages |

Both support:
- System tray icon
- Global hotkey (Ctrl+Shift+F / Alt+Space)
- Popup overlay window
- Cross-platform (macOS, Windows, Linux)
- Native notifications

### Recommended Architecture Pattern

```
┌─────────────────────────────────────────────────────┐
│                    Desktop App                       │
│  ┌────────────┐  ┌────────────────┐  ┌───────────┐ │
│  │ Dictionary  │  │   Translation   │  │ Settings  │ │
│  │   Lookup    │  │    Engine       │  │   Panel   │ │
│  └──────┬──────┘  └───────┬────────┘  └───────────┘ │
│         │                 │                            │
│  ┌──────▼─────────────────▼────────────────────────┐ │
│  │               API / Data Layer                    │ │
│  └──────┬─────────────────────┬────────────────────┘ │
│         │                     │                        │
│  ┌──────▼──────┐    ┌────────▼──────────┐            │
│  │  Local DB    │    │  Remote API       │            │
│  │  (SQLite)    │    │  Calls            │            │
│  └─────────────┘    └───────────────────┘            │
└─────────────────────────────────────────────────────┘
```

**Flow:**
1. User presses global hotkey → popup appears
2. Type/select word or phrase
3. App fetches dictionary data (local cache first, then API)
4. Translation runs in parallel or on demand
5. Results displayed in popup

---

## 2. Dictionary Lookup Engines

| Engine | Cost | Quality | FI↔EN | FI↔ZH | FI↔JA | Details |
|---|---|---|---|---|---|---|
| **Sanakirja API** (pythonanywhere) | **Free** | ⭐⭐⭐ Basic | ✅ | ❌ | ❌ | Simple word lookup, no auth needed. Community project. |
| **Suomi Sanakirja API** | **Free** | ⭐⭐⭐⭐ Good | ✅ (definitions in FI) | ❌ | ❌ | Finnish definitions, synonyms. Word of the Day API open. Full API docs need more investigation. |
| **MOT Sanakirjat** (Kielikone) | **Commercial** | ⭐⭐⭐⭐⭐ Excellent | ✅ | ✅ | ✅ | Industry standard in Finland. Full entries: definitions, POS, grammar, usage examples, inflections, lemmatization. Contact sales@kielikone.fi. |
| **FinnWordNet** (Kielipankki) | **Free** (CC-BY) | ⭐⭐⭐⭐ Good | ✅ | ❌ | ❌ | Downloadable lexical database. Synonyms, semantic relations, English translations. Can self-host in SQLite. |
| **Kielipankki / Language Bank of Finland** | **Free** | ⭐⭐⭐⭐ Various | ✅ | Limited | Limited | Government research infrastructure. Multiple open NLP tools and corpora. |
| **Apertium** | **Free** (GPL) | ⭐⭐⭐ Rule-based | ✅ | ❌ | ❌ | Open source rule-based MT + bilingual dictionaries. Can run locally. |
| **Omorfi** | **Free** (GPL) | ⭐⭐⭐⭐ NLP | N/A (morphology) | N/A | N/A | Open morphology of Finnish. Useful for analyzing inflected word forms. |
| **Free Dictionary API** (Wiktionary) | **Free** | ⭐⭐⭐ Basic | ✅ | Limited | Limited | General dictionary API. Finnish coverage is limited. |

### Key Insight — Finnish Morphology

Finnish is morphologically complex (cases, conjugation). A word like `talossanikin` = `talo` (house) + `-ssa` (in) + `-ni` (my) + `-kin` (also). **Your engine needs to handle lemmatization** — reducing inflected forms to their base form for lookup.

- **MOT API** has built-in lemmatization
- **Omorfi** can do this locally
- **FinnWordNet** only has base forms

---

## 3. Translation Engines

| Service | Free Tier | Finnish Support | Online/Local | Quality |
|---|---|---|---|---|
| **Google Cloud Translation** | 500K chars/month free | ✅ FI↔EN, FI↔ZH, FI↔JA all supported | Online only | ⭐⭐⭐⭐⭐ Best all-round |
| **DeepL API** | 500K chars/month free | ✅ FI↔EN only (no ZH/JA) | Online only | ⭐⭐⭐⭐⭐ Best for European languages |
| **LibreTranslate** (Argos Translate backend) | **Fully free & open source** | ✅ Finnish included | ✅ **Can run 100% locally** | ⭐⭐⭐ Decent |
| **Apertium** | **Free & open source** | ✅ FI↔EN | ✅ **Can run locally** | ⭐⭐⭐ Rule-based, less natural |
| **OpenAI / Claude API** | Pay per token | ✅ Excellent for all pairs | Online only | ⭐⭐⭐⭐⭐ But expensive for bulk |

---

## 4. Do You Need a Language Model?

**Short answer: No, not for the two features you described.**

### Dictionary Feature (word/phrase lookup)
❌ **LLM not recommended.**
- Dedicated dictionary databases/APIs are faster, more accurate, and free
- LLMs can hallucinate word meanings or invent fake entries
- For comprehensive dictionary data, structured databases are far superior

### Translation Feature
❌ **LLM not needed.**
- Dedicated translation engines (Google, DeepL, LibreTranslate) are purpose-built
- They're cheaper and faster than running an LLM
- For a Finnish↔Chinese/Japanese pair, Google Translate is the best option (LibreTranslate lacks FI↔ZH/JA)

### Where an LLM *Would* Add Value (Phase 2)

| Use Case | LLM Needed? | Why |
|---|---|---|
| Contextual usage explanation | ✅ Yes | "Why is this word used here vs that word?" |
| Grammar breakdown | ✅ Yes | Explain case structures, verb conjugation in context |
| Idiom/cliché handling | ✅ Yes | LLMs understand cultural context |
| Paraphrasing alternatives | ✅ Maybe | Traditional engines can do this too |
| Learning-oriented feedback | ✅ Yes | Suggest flashcards, related words, difficulty level |

### Online vs Local LLM

If you add an LLM later:

| Type | Examples | Pros | Cons |
|---|---|---|---|
| **Online** | OpenAI GPT-4o, Claude, Gemini | Excellent Finnish quality, no hardware req | Cost, latency, privacy |
| **Local** | Llama 3, Mistral, Qwen (quantized) | Free forever, private, offline | Smaller models have weak Finnish; needs 4-8 GB RAM for decent quality |

**Recommendation:** For Finnish specifically, online LLMs are significantly better than local ones because Finnish is a low-resource language for most open models. If you go local, you'd need at least a **7B-13B parameter model** (quantized) for usable quality.

---

## 5. Recommended Approach — Free & Fast

### Phase 1 — MVP (No LLM, zero cost)

| Component | Choice | Rationale |
|---|---|---|
| **App Framework** | Tauri (Rust + HTML/JS) | Lightweight, native tray + hotkey |
| **Dictionary Data** | **FinnWordNet** (self-hosted in SQLite) + **Sanakirja API** (free fallback) | FinnWordNet = offline, comprehensive. Sanakirja = live, free, no auth. |
| **Lemmatization** | Voikko (free, open source Finnish NLP library) | Handles inflected word → base form locally |
| **Translation** | **Google Translate API** free tier (500K chars/mo) + optional **LibreTranslate** as local fallback | Google = best quality for EN/ZH/JA. LibreTranslate = offline when needed. |
| **Caching** | SQLite local cache | Avoid repeated API calls, enable offline mode for recent lookups |
| **LLM** | ❌ Not needed | Skip for v1 |

### Phase 2 — Enhancement

| Feature | Option | Notes |
|---|---|---|
| Contextual explanations | Online LLM (OpenAI/Claude API) or local Qwen 7B | Add "Explain in detail" button |
| User history / favorites | SQLite | Simple, no server needed |
| Sentence grammar analysis | Voikko + custom parser | Show case/conjugation breakdown |
| Spaced repetition flashcards | Local only | Export to Anki format |

---

## 6. Finnish-Specific Technical Considerations

1. **Lemmatization is critical.** Without it, `syömään` (to eat, illative) won't match `syödä` (to eat, base form). Use **Voikko** (libvoikko, open source) or **Omorfi**.

2. **Compound words.** Finnish loves compounds (`lentokone` = `lento` + `kone`, flight + machine). Dictionary needs to handle segmentation.

3. **FI→ZH/JA lack of open tools.** LibreTranslate and Apertium don't support Finnish↔Chinese or Finnish↔Japanese. For those pairs, Google Translate API is the only reliable free option.

4. **Keyboard input.** Finnish has ä, ö. Make sure the hotkey popup accepts these easily.

---

## 7. Summary

```
┌─────────────────────────────────────────────────────────────┐
│                    FiDict Recommendation                      │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Framework: Tauri (lightweight, native)                       │
│                                                               │
│  Dictionary:                                                 │
│    • FinnWordNet (offline, CC-BY, SQLite)                     │
│    • + Sanakirja API (free live fallback, no auth)            │
│    • + Voikko (local lemmatization for inflected forms)       │
│                                                               │
│  Translation:                                                │
│    • Google Translate API (500K chars/month free)             │
│    • → best for FI→EN/ZH/JA coverage                          │
│    • LibreTranslate (local fallback for FI↔EN only)           │
│                                                               │
│  LLM: Not needed for v1. Add later for contextual features.   │
│                                                               │
│  Total running cost for MVP: $0 (within free tiers)           │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

*Next steps: Decide on tech stack, then I can scaffold the project structure and start prototyping.*
