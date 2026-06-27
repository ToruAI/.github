# ToruAI

[![Website](https://img.shields.io/badge/website-toruai.com-1f6feb?style=flat-square)](https://toruai.com)
[![License: MIT](https://img.shields.io/badge/core-MIT-green?style=flat-square)](https://opensource.org/licenses/MIT)
[![Made in EU](https://img.shields.io/badge/hosted-EU%20%E2%80%A2%20GDPR-blueviolet?style=flat-square)](https://toruai.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ToruAI-0a66c2?style=flat-square&logo=linkedin)](https://www.linkedin.com/company/toruai)

**ToruAI** is a Polish technology company from Wrocław. We build **TORIS** — an agentic system that talks to your company's data.

> **TORIS asks, answers, and shows you what matters — and sometimes speaks up on its own, because it found something.**

---

## What is TORIS

Most companies generate operational data for years — ERP, CRM, warehouse, service, invoices, emails — yet decisions still get made from a spreadsheet or from memory. TORIS closes that gap. It watches the data, analyzes it, and surfaces what changed. In a loop. All the time.

You ask in plain language, the way you'd ask an analyst. TORIS translates the question into a query against your data and answers in a way you can act on — in Polish or English, no SQL required. Every answer comes from your real data, with the source cited, so you can check the numbers yourself.

### The category: "what changed, since when, and why"

Classic BI shows you *what is happening* on a chart someone has to open and interpret. TORIS is built around a different question — **what changed, since when, and why.** It connects margin per product with lead time, supplier, returns and the text buried in tickets and emails, then tells you where to look first. The form of the answer adapts to the question: conversation, a view, an alert, a morning briefing.

---

## How it's built

- **Single-tenant by design.** Every client gets their own instance on a **dedicated VPS in the European Union**. One client's data never meets another's. GDPR-aligned.
- **Open core (MIT).** The TORIS core is public on GitHub. Each client runs their own instance on their own server — if they ever leave, the application, the data and the server stay with them.
- **Extensible via `toru-plugin-api`.** A plugin SDK for building modules — independent agents, each with its own scope. Start with one, add more as the business needs them.
- **Built in Rust.** A single compiled binary: memory-safe, fewer classes of bugs than typical web stacks, high stability.
- **Model-agnostic LLM layer.** The right model for the task. Client data does not train any language model — knowledge accumulates only inside the client's own instance.

---

## Repositories

| Repo | What it is |
|------|------------|
| `toru-steering-center` | The open-source TORIS core (MIT). |
| `toru-plugin-api` | Plugin SDK for building TORIS modules. |

> Note: `toru-steering-center` is the repository name only — externally the product is **TORIS**.

---

## Who's behind it

ToruAI is led by its founder and lead advisor, **Tomasz Pijanowski** — one point of contact, from the first conversation to production. The principle: **business first, technology second.** A deterministic core where reliability matters, AI as the decision layer where judgment, language and ambiguity actually need it.

---

## Links

- Website: **https://toruai.com**
- Contact: **toru@toruai.com**
- LinkedIn: **https://www.linkedin.com/company/toruai**
- Founder: **https://www.linkedin.com/in/tomaszpijanowski**

---

## PL — w skrócie

**ToruAI** to polska firma technologiczna z Wrocławia. Tworzymy **TORIS** — system agentowy, który rozmawia z danymi Twojej firmy: pyta, odpowiada, pokazuje — a czasem sam się odzywa, bo coś znalazł.

Kategoria własna: **„co się zmieniło, od kiedy i dlaczego"**. TORIS obserwuje dane operacyjne, analizuje je i podpowiada — w pętli, cały czas. Pytasz po ludzku (PL/EN, bez SQL), odpowiedź pochodzi z Twoich rzeczywistych danych, ze wskazanym źródłem.

- **Osobna instancja dla każdego klienta** na dedykowanym **VPS w Unii Europejskiej** — zgodność z GDPR, dane jednego klienta nie spotykają się z innymi.
- **Otwarty rdzeń (MIT)** na GitHubie + SDK **`toru-plugin-api`** do budowy modułów. Wszystko zostaje u klienta.
- Zbudowany w **Rust** (jeden skompilowany plik binarny). Dane klienta nie trenują żadnego modelu językowego.

Założyciel i doradca prowadzący: **Tomasz Pijanowski**. Strona: **https://toruai.com** · kontakt: **toru@toruai.com**
