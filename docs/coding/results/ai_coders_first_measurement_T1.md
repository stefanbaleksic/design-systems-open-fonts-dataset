# Fonts: AI kodiranje, prvo merenje (T1), stanje 13. 12. 2026.

Dva AI kodera (ChatGPT/Codex gpt-6.2-sol i Qwen3.6:35b, Ollama, temperatura 0, seed 42, think=false). Treći "koder" je skripta; njene vrednosti su referentne, nisu gold standard. Skup: 112 jedinica, 904 deklaracije; protokol (kodbuk v0.2) zaključan 13. 12. 2026. Nema ljudskih kodera u ovom merenju; ovo nije dokaz pouzdanosti kodbuka.

## Tok
- Pilot v0.1 (28 jedinica): F1 kapa ChatGPT–Qwen 0,62; kodbuk je izmenjen u v0.2.
- Validacija v0.2 (27 jedinica, n = 151): F1 kapa ChatGPT–Qwen 0,960, ChatGPT–Skript 0,907, Qwen–Skript 0,894; F2 0,983, 1,000, 0,984.
- T1 (sve jedinice, n = 904): F1 kapa ChatGPT–Qwen 0,935 (CI 0,896–0,964), ChatGPT–Skript 0,748 (0,673–0,815), Qwen–Skript 0,718 (0,643–0,788); F2 0,957, 0,997, 0,977.

## Napomene
- "Nejasno" samo 7 puta (F2, ChatGPT).
- Neslaganja ChatGPT–Qwen: 27 od 31 su "brand_or_custom" (ChatGPT) naspram "os_or_browser_fallback" (Qwen).
- Dokaz (doslovnost navoda): ChatGPT 1797 doslovno, 1 nedoslovno; Qwen 217 nedoslovnih dokaza (oko 12 %).
- Skript nije gold standard: na primer Andale Mono, Lucida Console, Segoe UI Mono i Avenir označava kao brend.
- Slaganje parova koji uključuju skript prijavljuje se kao neslaganje skripte, ne kao greška kodbuka.
